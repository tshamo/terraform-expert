# 05 - Workspaces and Environments

Two approaches: Terraform workspaces (lightweight) and directory-per-environment (explicit). Both have real production use cases.

---

## Terraform workspaces

A workspace is a named state file. The code is the same; only state differs.

```bash
# Default workspace is called "default"
terraform workspace list       # * default
terraform workspace new prod   # creates prod workspace
terraform workspace new staging
terraform workspace select prod
terraform workspace show       # shows current: prod
terraform workspace delete staging  # must not be current, must be empty
```

```
.
├── main.tf
└── .terraform/
    └── environments/     # local backend: one state per workspace
        ├── default/
        ├── prod/
        └── staging/

# Remote backend: states at separate S3 keys
s3://bucket/path/env:/prod/terraform.tfstate
s3://bucket/path/env:/staging/terraform.tfstate
```

### Using `terraform.workspace` in code

```hcl
locals {
  env_config = {
    prod = {
      instance_type  = "t3.large"
      min_size       = 3
      enable_backups = true
    }
    staging = {
      instance_type  = "t3.small"
      min_size       = 1
      enable_backups = false
    }
    dev = {
      instance_type  = "t3.micro"
      min_size       = 1
      enable_backups = false
    }
  }

  config = local.env_config[terraform.workspace]
}

resource "aws_instance" "app" {
  instance_type = local.config.instance_type
}

resource "aws_autoscaling_group" "app" {
  min_size = local.config.min_size
}

resource "aws_s3_bucket" "logs" {
  bucket = "my-app-logs-${terraform.workspace}"   # unique per env
}
```

### When to use workspaces

```
Good for:
  - Identical infrastructure in multiple envs (cost-saving experiments)
  - Feature branch environments (spin up a copy for a PR, destroy it after merge)
  - Ephemeral environments (previews, QA)

Bad for:
  - Environments with fundamentally different configs (prod vs dev differ too much)
  - Multi-account AWS (can't change provider config per workspace)
  - Large teams where a mistake in workspace selection is catastrophic
```

---

## Directory-per-environment (recommended for production)

Each environment is its own directory with its own state and its own variable file:

```
infrastructure/
├── modules/
│   ├── vpc/
│   ├── eks/
│   └── rds/
├── environments/
│   ├── dev/
│   │   ├── main.tf          # calls modules
│   │   ├── variables.tf
│   │   ├── terraform.tfvars # dev-specific values
│   │   └── backend.tf       # state key: "dev/terraform.tfstate"
│   ├── staging/
│   │   ├── main.tf
│   │   ├── terraform.tfvars
│   │   └── backend.tf       # state key: "staging/terraform.tfstate"
│   └── prod/
│       ├── main.tf
│       ├── terraform.tfvars # prod-specific values
│       └── backend.tf       # state key: "prod/terraform.tfstate"
└── global/
    ├── iam/
    └── route53/
```

```hcl
# environments/prod/main.tf
module "vpc" {
  source = "../../modules/vpc"

  name            = "prod"
  cidr            = var.vpc_cidr
  azs             = var.availability_zones
  public_subnets  = var.public_subnet_cidrs
  private_subnets = var.private_subnet_cidrs
}

module "eks" {
  source = "../../modules/eks"

  cluster_name   = "prod-cluster"
  vpc_id         = module.vpc.vpc_id
  subnet_ids     = module.vpc.private_subnet_ids
  instance_types = var.node_instance_types
  min_size       = var.node_min_size
}
```

```hcl
# environments/prod/terraform.tfvars
vpc_cidr              = "10.0.0.0/16"
availability_zones    = ["us-west-2a", "us-west-2b", "us-west-2c"]
public_subnet_cidrs   = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
private_subnet_cidrs  = ["10.0.11.0/24", "10.0.12.0/24", "10.0.13.0/24"]
node_instance_types   = ["m5.xlarge"]
node_min_size         = 3
```

```hcl
# environments/dev/terraform.tfvars
vpc_cidr              = "10.1.0.0/16"
availability_zones    = ["us-west-2a"]
public_subnet_cidrs   = ["10.1.1.0/24"]
private_subnet_cidrs  = ["10.1.11.0/24"]
node_instance_types   = ["t3.medium"]
node_min_size         = 1
```

---

## Terragrunt (DRY approach)

Terragrunt wraps Terraform to eliminate repetition in directory-per-environment setups:

```hcl
# terragrunt.hcl — root config
locals {
  account_id  = get_aws_account_id()
  region      = "us-west-2"
  environment = basename(dirname(get_terragrunt_dir()))
}

remote_state {
  backend = "s3"
  config = {
    bucket         = "my-terraform-state-${local.account_id}"
    key            = "${path_relative_to_include()}/terraform.tfstate"
    region         = local.region
    dynamodb_table = "terraform-locks"
    encrypt        = true
  }
  generate = {
    path      = "backend.tf"
    if_exists = "overwrite_terragrunt"
  }
}

generate "provider" {
  path      = "provider.tf"
  if_exists = "overwrite_terragrunt"
  contents  = <<EOF
provider "aws" {
  region = "${local.region}"
}
EOF
}
```

```hcl
# environments/prod/vpc/terragrunt.hcl
include "root" {
  path = find_in_parent_folders()
}

terraform {
  source = "../../../modules/vpc"
}

inputs = {
  name            = "prod"
  cidr            = "10.0.0.0/16"
  azs             = ["us-west-2a", "us-west-2b", "us-west-2c"]
  public_subnets  = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
  private_subnets = ["10.0.11.0/24", "10.0.12.0/24", "10.0.13.0/24"]
}
```

```bash
# Run all envs
terragrunt run-all plan
terragrunt run-all apply --terragrunt-working-dir environments/prod
```

---

## Multi-account AWS strategy

```
aws_accounts/
├── management/       # AWS Organizations root, SCPs
├── shared-services/  # Transit Gateway, Route53 private zones, Artifactory
├── prod/             # production workloads
│   ├── us-west-2/
│   └── eu-west-1/
├── staging/
└── dev/
```

```hcl
# Each account uses assume_role to provision
provider "aws" {
  region = "us-west-2"
  assume_role {
    role_arn = "arn:aws:iam::${var.account_id}:role/TerraformRole"
  }
}
```

---

## Interview questions

**Q: What is the difference between Terraform workspaces and directory-per-environment?**

Workspaces: one set of `.tf` files, multiple state files keyed by workspace name. Fast to set up but the same code runs for all environments — `terraform.workspace` conditionals get messy. Good for ephemeral/feature environments. Directory-per-environment: completely separate directories with separate state, variables, and backends. More duplication in code, but each environment is fully explicit and auditable — no risk of accidentally applying dev variables to prod. Most teams start with workspaces and migrate to directories as environments diverge.

**Q: What problem does Terragrunt solve?**

Terragrunt removes the boilerplate that gets copy-pasted across directories in a directory-per-environment layout. Without it, every environment has identical `backend.tf` and `provider.tf` with only the state key changed. Terragrunt's `remote_state` block generates these files dynamically based on the directory path. It also enables `run-all plan/apply` to operate on multiple modules in dependency order. It's a thin wrapper — it doesn't reinvent Terraform, just adds DRY patterns on top.

**Q: How would you manage 10+ AWS accounts with Terraform?**

Use AWS Organizations with separate Terraform state per account. A root Terragrunt config generates provider and backend configs, using `assume_role` in each provider block to cross into the target account. Store state in a central S3 bucket in the management account, scoped by account ID and region. Use `run-all` for coordinated applies across accounts. Keep account-level resources (IAM, VPC) in separate modules from application resources.

---

## My notes
<!-- Write your observations after running the examples -->
