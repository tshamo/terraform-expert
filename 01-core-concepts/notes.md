# 01 - Core Concepts

Terraform is an Infrastructure as Code tool that lets you define cloud resources in HCL (HashiCorp Configuration Language) and manage their full lifecycle: create, update, destroy.

---

## The mental model

```
HCL files (.tf)  →  terraform plan  →  terraform apply  →  Real infrastructure
                          ↑
                     Reads state
                     Calls provider APIs
                     Shows diff
```

Terraform is DECLARATIVE — you describe what you want, not how to create it.

---

## HCL syntax

```hcl
# Single-line comment
/* Multi-line
   comment */

# Block syntax
resource "aws_instance" "web" {      # resource <type> <local_name>
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t3.micro"

  tags = {
    Name = "web-server"
    Env  = "production"
  }
}

# Reference another resource
resource "aws_eip" "web" {
  instance = aws_instance.web.id     # <type>.<name>.<attribute>
}
```

### Types

```hcl
# Primitive types
name    = "Alice"       # string
count   = 3             # number
enabled = true          # bool

# Collection types
availability_zones = ["us-east-1a", "us-east-1b", "us-east-1c"]   # list(string)

tags = {                                                             # map(string)
  Name = "my-resource"
  Team = "platform"
}

# Object (mixed types)
ingress_rule = {
  port     = 443          # number
  protocol = "tcp"        # string
  enabled  = true         # bool
}
```

---

## Core resource blocks

```hcl
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = {
    Name = "main-vpc"
  }
}

resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id   # implicit dependency
  cidr_block              = "10.0.1.0/24"
  availability_zone       = "us-east-1a"
  map_public_ip_on_launch = true

  tags = {
    Name = "public-subnet-1"
  }
}
```

### Data sources — read existing infrastructure

```hcl
# Read an existing resource (not managed by this Terraform)
data "aws_vpc" "existing" {
  tags = {
    Name = "legacy-vpc"
  }
}

data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["amzn2-ami-hvm-*-x86_64-gp2"]
  }
}

# Use it
resource "aws_instance" "web" {
  ami           = data.aws_ami.amazon_linux.id
  instance_type = "t3.micro"
  subnet_id     = data.aws_vpc.existing.id
}
```

---

## The lifecycle: init → plan → apply → destroy

```bash
# 1. Initialize — downloads providers, sets up backend
terraform init

# 2. Plan — shows what would change (dry run)
terraform plan
terraform plan -out=tfplan    # save plan to file

# 3. Apply — executes the plan
terraform apply
terraform apply tfplan        # apply saved plan (no re-plan)
terraform apply -auto-approve # skip interactive confirmation (CI only)

# 4. Destroy — removes all managed resources
terraform destroy
terraform destroy -target=aws_instance.web  # destroy one resource

# Other useful commands
terraform fmt             # format all .tf files
terraform validate        # validate syntax and logic
terraform show            # show current state in human-readable form
terraform output          # show output values
terraform refresh         # sync state with real infrastructure
```

---

## Resource lifecycle meta-arguments

```hcl
resource "aws_instance" "web" {
  ami           = data.aws_ami.amazon_linux.id
  instance_type = "t3.micro"

  lifecycle {
    create_before_destroy = true   # create new before destroying old (zero-downtime replace)
    prevent_destroy       = true   # block terraform destroy (production protection)
    ignore_changes        = [      # don't update if these change outside Terraform
      tags["LastModified"],
      user_data,
    ]
    replace_triggered_by = [       # replace this resource when another changes
      aws_launch_template.web.latest_version
    ]
  }
}
```

### `create_before_destroy` — zero downtime

```
Normal replace:
  DESTROY old EC2  →  CREATE new EC2
  (downtime during transition)

With create_before_destroy:
  CREATE new EC2  →  DESTROY old EC2
  (brief overlap, but no downtime)

Use for: EC2 instances behind a load balancer, RDS replicas.
```

---

## `terraform_data` and `null_resource`

```hcl
# Run local commands or scripts as part of apply
resource "terraform_data" "bootstrap" {
  triggers_replace = [
    aws_instance.web.id   # re-run when instance is replaced
  ]

  provisioner "remote-exec" {
    connection {
      host        = aws_instance.web.public_ip
      type        = "ssh"
      user        = "ec2-user"
      private_key = file("~/.ssh/id_rsa")
    }

    inline = [
      "sudo yum update -y",
      "sudo yum install -y nginx",
      "sudo systemctl start nginx",
    ]
  }
}
```

Provisioners are a last resort — prefer user_data, cloud-init, or configuration management tools (Ansible, SSM).

---

## Implicit vs explicit dependencies

```hcl
# IMPLICIT — Terraform detects the dependency automatically via reference
resource "aws_subnet" "public" {
  vpc_id = aws_vpc.main.id   # depends on aws_vpc.main
}

# EXPLICIT — use depends_on when Terraform can't detect it
resource "aws_s3_object" "config" {
  bucket  = aws_s3_bucket.config.bucket
  key     = "app-config.json"
  content = jsonencode({ db_host = aws_db_instance.main.endpoint })

  depends_on = [aws_db_instance.main]   # explicit dependency
}
```

---

## File structure

```
project/
├── main.tf          # main resources
├── variables.tf     # input variable declarations
├── outputs.tf       # output value declarations
├── locals.tf        # local values
├── providers.tf     # provider and backend config
├── versions.tf      # required_providers and terraform version
└── terraform.tfvars # variable values (DO NOT commit secrets)
```

---

## Best practices

### Always version-pin providers
```hcl
# WRONG — unpinned, breaks on provider releases
terraform {
  required_providers {
    aws = { source = "hashicorp/aws" }
  }
}

# RIGHT — use ~> to allow patch updates, block major
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"   # allows 5.x, blocks 6.x
    }
  }
}
```

### Format before committing
```bash
terraform fmt -recursive   # formats all .tf files in subdirectories
terraform validate         # validates syntax and internal consistency
```

### Use `terraform plan -out` in CI/CD
```bash
# CI pipeline
terraform plan -out=tfplan -detailed-exitcode
# Exit codes: 0 = no changes, 1 = error, 2 = changes pending

# Apply exactly what was reviewed
terraform apply tfplan
```

### Tag every resource
Use `default_tags` in the provider block so every resource gets base tags without repetition:
```hcl
provider "aws" {
  region = var.region
  default_tags {
    tags = {
      ManagedBy   = "terraform"
      Environment = var.environment
      Repository  = "github.com/org/repo"
    }
  }
}
```

### Protect production resources
```hcl
resource "aws_rds_cluster" "main" {
  lifecycle {
    prevent_destroy = true   # blocks terraform destroy on this resource
  }
}
```

### Never hardcode secrets
```hcl
# WRONG
resource "aws_db_instance" "main" {
  password = "hardcoded_password"
}

# RIGHT — read from Secrets Manager
data "aws_secretsmanager_secret_version" "db" {
  secret_id = "prod/db/password"
}
resource "aws_db_instance" "main" {
  password = data.aws_secretsmanager_secret_version.db.secret_string
}
```

### Use `terraform.tfvars` files per environment
```
environments/
├── dev.tfvars
├── staging.tfvars
└── prod.tfvars
```
```bash
terraform apply -var-file=environments/prod.tfvars
```

---

## Exam preparation (Terraform Associate 003)

The exam has 57 questions in 60 minutes. Multiple choice, multi-answer, and true/false.

### Key topics and common traps

| Topic | Common Exam Trap |
|-------|-----------------|
| `terraform init` | Downloads providers AND modules AND sets up backend |
| `terraform plan` | Never modifies state or infrastructure |
| `terraform apply` | Runs an implicit plan unless given a saved plan file |
| State file | Contains sensitive data — must encrypt at rest |
| `terraform.tfstate.backup` | Automatically created before every state update |
| Workspaces | Each workspace has its own state file — NOT separate directories |
| `count` vs `for_each` | `for_each` is preferred — stable resource addressing |
| `depends_on` | Only needed when dependency can't be detected via references |
| `terraform refresh` | Deprecated in TF 1.x — use `terraform apply -refresh-only` |
| Provider alias | Use `provider = aws.alias_name` inside the resource block |
| `terraform fmt` | ONLY formats — does not validate logic |
| `terraform validate` | Does NOT access remote state or provider APIs |
| `terraform console` | Interactive REPL for testing expressions — great for debugging |

### Commands you must know cold

```bash
terraform init            # initialize working directory
terraform init -upgrade   # upgrade provider versions to match constraints
terraform plan            # dry run
terraform plan -destroy   # preview what destroy would do
terraform apply           # apply
terraform apply -auto-approve  # skip confirmation (CI only)
terraform destroy         # destroy all resources
terraform fmt             # format
terraform validate        # validate
terraform show            # show current state human-readable
terraform output          # show output values
terraform output -json    # machine-readable outputs
terraform state list      # list resources in state
terraform state show      # show a specific resource
terraform state mv        # rename/move resource in state
terraform state rm        # remove resource from state
terraform import          # import existing resource
terraform taint           # DEPRECATED: force resource replacement
terraform untaint         # DEPRECATED
terraform workspace new   # create new workspace
terraform workspace list  # list workspaces
terraform workspace select  # switch workspace
terraform console         # interactive expression evaluator
```

### Workspace exam traps

```bash
# Workspaces share code — only state is isolated
terraform workspace new prod
terraform workspace new staging

# Reference current workspace in code
resource "aws_s3_bucket" "logs" {
  bucket = "logs-${terraform.workspace}"   # logs-prod, logs-staging
}

# Conditional config by workspace
locals {
  instance_type = terraform.workspace == "prod" ? "t3.large" : "t3.micro"
}
```

---

## Interview questions

**Q: What is the difference between `terraform plan` and `terraform apply`?**

`plan` is a dry run. It reads current state, calls provider APIs to verify real resource state, diffs desired vs actual, and prints what would be created/updated/destroyed. Nothing is modified. `apply` executes the plan — it creates, updates, or destroys real infrastructure and updates state. In production, always save the plan with `-out=tfplan` and apply the exact saved file (`terraform apply tfplan`) so that exactly what you reviewed in CI is what gets executed, with no re-plan between review and apply.

**Q: What is the Terraform state file and why is it important?**

The state file (`terraform.tfstate`) is Terraform's record of what it manages — it maps every HCL resource address (`aws_instance.web`) to the real cloud resource ID (`i-0abc123`) along with all its attributes. Without state, Terraform can't know whether a resource exists or what needs to change. It enables incremental updates instead of recreating everything on each apply. Never edit state manually — use `terraform state mv/rm`. Store it remotely (S3 + DynamoDB) with encryption and locking in production.

**Q: What does `create_before_destroy` do?**

By default, when Terraform needs to replace a resource (e.g., changing an immutable attribute), it destroys the old resource first, then creates the new one. This causes downtime. `create_before_destroy = true` reverses the order — creates the replacement first, then destroys the old. Essential for EC2 instances behind a load balancer, security groups, RDS instances in Multi-AZ — anywhere downtime is unacceptable.

**Q: What is the difference between `count` and `for_each`?**

Both create multiple instances of a resource. `count = 3` creates three instances addressed as `resource[0]`, `resource[1]`, `resource[2]`. If you remove index 1, Terraform destroys index 1 and re-creates index 2 as index 1 — this causes unnecessary churn. `for_each` uses a map or set, addressing instances by key (`resource["web"]`, `resource["api"]`). Removing one key only destroys that specific resource. Use `for_each` for anything where stability of addressing matters (almost always). Use `count` only for simple N-identical-resources patterns.

**Q: What is the purpose of `depends_on`?**

Terraform automatically detects dependencies when you reference one resource's attribute in another (`vpc_id = aws_vpc.main.id`). `depends_on` is for hidden dependencies Terraform can't detect — e.g., an S3 object that contains an RDS endpoint in its content, but the object itself only references the bucket. Overuse of `depends_on` can serialize what should be parallel creation, slowing applies. Only use it when the implicit detection fails.

**Q: What happens during `terraform init`?**

Three things: (1) Downloads and installs provider plugins that match `required_providers` constraints into `.terraform/providers/`. (2) Downloads any modules referenced in `module` blocks into `.terraform/modules/`. (3) Configures the backend — if a remote backend (S3, Terraform Cloud) is specified, it migrates or initializes the state there. Must be re-run after adding providers, changing backend config, or updating module sources.

**Q: How does Terraform handle resource replacement vs. in-place update?**

Some resource attributes can be updated in-place (e.g., adding an EC2 tag). Others are immutable — changing them forces replacement (destroy + create). Terraform shows these as `-/+ update` in the plan with `forces replacement` next to the changed attribute. You control the order of destroy/create with `create_before_destroy`. Some replacements can be avoided by `ignore_changes` if the drift is intentional (e.g., tags managed externally).

---

## My notes
<!-- Write your observations after running the examples -->
