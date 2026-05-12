# 02 - Providers and State

Providers are plugins that translate Terraform HCL into API calls. State is the record of what infrastructure Terraform manages.

---

## Provider configuration

```hcl
# versions.tf — pin provider versions
terraform {
  required_version = ">= 1.6.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"   # allows 5.x, blocks 6.x
    }
    kubernetes = {
      source  = "hashicorp/kubernetes"
      version = "~> 2.24"
    }
    helm = {
      source  = "hashicorp/helm"
      version = "~> 2.12"
    }
  }
}

# providers.tf — configure providers
provider "aws" {
  region = var.aws_region

  default_tags {
    tags = {
      ManagedBy   = "terraform"
      Environment = var.environment
      Team        = "platform"
    }
  }
}

# Second provider in a different region — alias
provider "aws" {
  alias  = "us_east_1"
  region = "us-east-1"
}

resource "aws_acm_certificate" "cert" {
  provider    = aws.us_east_1   # use aliased provider
  domain_name = "*.example.com"
  ...
}
```

### Multiple AWS accounts

```hcl
# Production account
provider "aws" {
  alias   = "prod"
  region  = "us-west-2"
  profile = "prod-admin"   # from ~/.aws/config
}

# Staging account
provider "aws" {
  alias   = "staging"
  region  = "us-west-2"
  assume_role {
    role_arn = "arn:aws:iam::123456789012:role/TerraformRole"
  }
}

resource "aws_s3_bucket" "prod_logs" {
  provider = aws.prod
  bucket   = "prod-logs-bucket"
}

resource "aws_s3_bucket" "staging_logs" {
  provider = aws.staging
  bucket   = "staging-logs-bucket"
}
```

---

## State — the source of truth

### What state contains

```json
{
  "version": 4,
  "terraform_version": "1.6.0",
  "resources": [
    {
      "type": "aws_vpc",
      "name": "main",
      "provider": "provider[\"registry.terraform.io/hashicorp/aws\"]",
      "instances": [
        {
          "attributes": {
            "id": "vpc-0a1b2c3d4e5f",
            "cidr_block": "10.0.0.0/16",
            "tags": { "Name": "main-vpc" }
          }
        }
      ]
    }
  ]
}
```

State maps: `resource_type.local_name` → real resource ID + all attributes.

---

## Remote state backends

### S3 + DynamoDB (production standard)

```hcl
# backend.tf
terraform {
  backend "s3" {
    bucket         = "my-company-terraform-state"
    key            = "prod/us-west-2/vpc/terraform.tfstate"
    region         = "us-west-2"
    encrypt        = true
    kms_key_id     = "arn:aws:kms:us-west-2:123456789012:key/abc123"
    dynamodb_table = "terraform-state-lock"   # prevents concurrent applies
  }
}
```

Create the backend infrastructure first (chicken-and-egg: use local state, then migrate):

```hcl
# bootstrap/main.tf — create the S3 + DynamoDB for all other workspaces
resource "aws_s3_bucket" "terraform_state" {
  bucket = "my-company-terraform-state"
}

resource "aws_s3_bucket_versioning" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "aws:kms"
    }
  }
}

resource "aws_s3_bucket_public_access_block" "terraform_state" {
  bucket                  = aws_s3_bucket.terraform_state.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_dynamodb_table" "terraform_state_lock" {
  name         = "terraform-state-lock"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "LockID"

  attribute {
    name = "LockID"
    type = "S"
  }

  tags = {
    Name = "Terraform State Lock Table"
  }
}
```

### Terraform Cloud / HCP Terraform backend

```hcl
terraform {
  cloud {
    organization = "my-company"

    workspaces {
      name = "prod-vpc"
    }
  }
}
```

---

## Remote state data source

Read outputs from another Terraform workspace without hardcoding values:

```hcl
# Read VPC outputs from the networking workspace
data "terraform_remote_state" "networking" {
  backend = "s3"
  config = {
    bucket = "my-company-terraform-state"
    key    = "prod/us-west-2/vpc/terraform.tfstate"
    region = "us-west-2"
  }
}

# Use the VPC ID in the application workspace
resource "aws_security_group" "app" {
  vpc_id = data.terraform_remote_state.networking.outputs.vpc_id
  ...
}
```

In the networking workspace, expose what you want to share:

```hcl
# outputs.tf in networking workspace
output "vpc_id" {
  value = aws_vpc.main.id
}

output "private_subnet_ids" {
  value = aws_subnet.private[*].id
}
```

---

## State commands

```bash
# List all resources in state
terraform state list

# Show details of a specific resource
terraform state show aws_instance.web

# Move a resource within state (rename or refactor)
terraform state mv aws_instance.web aws_instance.app_server

# Move to a different state file
terraform state mv -state-out=other.tfstate aws_instance.web aws_instance.web

# Remove a resource from state (stop managing, don't destroy)
terraform state rm aws_instance.web

# Pull remote state to local (debugging)
terraform state pull > current-state.json

# Push local state to remote (dangerous, bypasses locking)
terraform state push modified-state.json
```

---

## Importing existing infrastructure

```bash
# Import an existing resource into Terraform management
# Syntax: terraform import <resource_address> <real_resource_id>
terraform import aws_instance.web i-0123456789abcdef

# Import with -var or -var-file if needed
terraform import -var-file=prod.tfvars aws_vpc.main vpc-0a1b2c3d4e5f
```

Terraform 1.5+ — import blocks (declarative, reviewable in plan):

```hcl
import {
  to = aws_instance.web
  id = "i-0123456789abcdef"
}

# After import: run `terraform plan` to see what attributes differ
# Run `terraform apply` to bring state in sync
```

Terraform 1.6+ — `terraform generate-config-out` generates the HCL for you:

```bash
terraform plan -generate-config-out=generated.tf
# generates generated.tf with all attributes — review and clean up
```

---

## State locking

```
Without locking:
  Engineer A: terraform apply (starts)
  Engineer B: terraform apply (starts simultaneously)
  Both read same state → both make changes → state corruption

With DynamoDB locking:
  Engineer A: terraform apply → acquires lock → modifies state → releases lock
  Engineer B: terraform apply → lock already held → WAIT → retries after A finishes
```

```bash
# If a lock is stuck (e.g., process killed mid-apply)
terraform force-unlock LOCK_ID   # LOCK_ID from error message

# Lock info in DynamoDB
aws dynamodb get-item \
  --table-name terraform-state-lock \
  --key '{"LockID": {"S": "my-bucket/path/terraform.tfstate"}}'
```

---

## Sensitive state values

```hcl
# Mark outputs as sensitive — hidden in plan/apply output
output "db_password" {
  value     = random_password.db.result
  sensitive = true
}

# Mark variables as sensitive
variable "db_password" {
  type      = string
  sensitive = true
}
```

State files contain sensitive values in plaintext — encrypt at rest (S3 SSE + KMS) and restrict access with IAM.

---

## State file structure best practices

```
project/
├── bootstrap/          # S3 bucket + DynamoDB — manage with local state first
├── networking/         # VPC, subnets, routing
│   ├── main.tf
│   └── backend.tf      # key = "prod/networking/terraform.tfstate"
├── compute/            # EC2, ASGs — reads networking remote state
│   ├── main.tf
│   └── backend.tf      # key = "prod/compute/terraform.tfstate"
└── application/        # App-level resources — reads compute remote state
    ├── main.tf
    └── backend.tf      # key = "prod/application/terraform.tfstate"
```

Split state by blast radius: networking changes shouldn't risk destroying compute, compute changes shouldn't risk destroying application.

---

## Interview questions

**Q: Why should Terraform state be stored remotely in production?**
Local state is a single point of failure — if lost, Terraform can't reconcile what it manages. Remote state (S3) enables team collaboration, survives machine failures, and supports state locking via DynamoDB to prevent concurrent apply conflicts. It also enables state versioning (S3 versioning) for disaster recovery. Never use local state in production.

**Q: What happens if two engineers run `terraform apply` simultaneously?**
Without a lock: both read the same state, both make changes, last write wins — state becomes corrupted, real infrastructure diverges from state. With DynamoDB locking: the second engineer's apply waits until the lock is released. If a lock gets stuck (process killed), it's manually cleared with `terraform force-unlock`.

**Q: How do you move a resource to a new module without destroying and recreating it?**
Use `terraform state mv`. E.g., `terraform state mv aws_instance.web module.compute.aws_instance.web`. This updates the state mapping without touching real infrastructure. Then update your HCL to match the new address, and `terraform plan` should show no changes.

**Q: What is the remote state data source used for?**
It reads output values from another Terraform workspace's state file. Instead of hardcoding VPC IDs or subnet IDs across teams, the networking team exposes `output "vpc_id"` and the application team reads it via `data.terraform_remote_state.networking.outputs.vpc_id`. This is the Terraform equivalent of service discovery for infrastructure values.

---

## My notes
<!-- Write your observations after running the examples -->
