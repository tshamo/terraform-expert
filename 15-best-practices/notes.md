# 15 - Best Practices

DRY patterns, Terragrunt, repository structure, and team workflows at scale.

---

## Repository structure patterns

### Pattern 1: Monorepo with modules and environments

```
infra/
├── modules/                    # reusable modules (your own)
│   ├── vpc/
│   ├── eks/
│   ├── rds/
│   ├── alb/
│   └── lambda/
├── environments/
│   ├── dev/
│   │   ├── vpc/
│   │   ├── eks/
│   │   └── app/
│   ├── staging/
│   │   ├── vpc/
│   │   ├── eks/
│   │   └── app/
│   └── prod/
│       ├── vpc/
│       ├── eks/
│       └── app/
├── global/
│   ├── iam/
│   ├── route53/
│   └── ecr/
└── .github/
    └── workflows/
        └── terraform.yml
```

### Pattern 2: Terragrunt monorepo

```
infra/
├── terragrunt.hcl             # root config (backend, provider)
├── modules/                   # same as above
└── live/
    ├── dev/
    │   ├── env.hcl            # env-level vars
    │   ├── vpc/
    │   │   └── terragrunt.hcl
    │   └── eks/
    │       └── terragrunt.hcl
    └── prod/
        ├── env.hcl
        ├── vpc/
        │   └── terragrunt.hcl
        └── eks/
            └── terragrunt.hcl
```

### Pattern 3: Separate module registry repo

```
terraform-modules/           # github.com/org/terraform-modules
├── aws/
│   ├── vpc/      → v2.1.0
│   ├── eks/      → v1.3.0
│   └── rds/      → v1.0.0
├── CHANGELOG.md
└── .github/
    └── workflows/
        └── release.yml      # auto-release on merge

terraform-live/              # github.com/org/terraform-live
└── environments/
    └── prod/
        └── main.tf          # source = "git::...@v2.1.0"
```

---

## Naming conventions

```hcl
# Resources: <resource_type>_<purpose>
resource "aws_vpc" "main" {}
resource "aws_security_group" "alb" {}
resource "aws_iam_role" "app_server" {}

# Modules: noun (what it is, not what it does)
module "vpc" {}
module "eks_cluster" {}
module "rds_postgres" {}

# Variables: snake_case, no abbreviations
variable "availability_zones" {}   # not: var.azs
variable "instance_type" {}        # not: var.inst_type
variable "enable_nat_gateway" {}   # not: var.nat

# Outputs: resource_attribute
output "vpc_id" {}
output "cluster_endpoint" {}
output "load_balancer_dns" {}
output "private_subnet_ids" {}

# Locals: snake_case, same as variables
locals {
  name_prefix  = "..."
  common_tags  = {}
  az_count     = 3
}
```

---

## Module design principles

### Single responsibility

```hcl
# WRONG — too much in one module
module "everything" {
  source = "./modules/everything"
  # creates VPC + EKS + RDS + ALB + IAM + Route53
  # blast radius: everything
}

# RIGHT — separate modules with clear boundaries
module "vpc"     { source = "./modules/vpc" }
module "eks"     { source = "./modules/eks"; vpc_id = module.vpc.vpc_id }
module "rds"     { source = "./modules/rds"; subnet_ids = module.vpc.private_subnet_ids }
module "alb"     { source = "./modules/alb"; vpc_id = module.vpc.vpc_id }
```

### Versioned interface

```hcl
# Version your module variables — don't rename them without a deprecation path
variable "instance_types" {
  type        = list(string)
  description = "List of instance types for the node group"
  default     = ["m5.large"]
  # Previously: instance_type (string) — renamed in v2.0.0
}
```

### Accept, don't create dependencies

```hcl
# WRONG — module creates its own VPC
module "eks" {
  # module creates VPC internally — caller can't reuse existing VPC
}

# RIGHT — accept IDs as input
module "eks" {
  vpc_id     = var.vpc_id
  subnet_ids = var.subnet_ids
}
```

---

## Code quality

### Document with terraform-docs

```bash
# Install
brew install terraform-docs

# Generate README
terraform-docs markdown table . > README.md

# Auto-generate with pre-commit hook (updates README on commit)
# .pre-commit-config.yaml:
# - id: terraform_docs
#   args: [--args=--output-file=README.md]
```

### Standardize with a Makefile

```makefile
.PHONY: init plan apply destroy fmt validate test lint

ENV ?= dev
DIR = environments/$(ENV)

init:
	terraform -chdir=$(DIR) init

plan:
	terraform -chdir=$(DIR) plan -var-file=$(ENV).tfvars -out=$(ENV).tfplan

apply:
	terraform -chdir=$(DIR) apply $(ENV).tfplan

destroy:
	terraform -chdir=$(DIR) destroy -var-file=$(ENV).tfvars

fmt:
	terraform fmt -recursive

validate:
	terraform -chdir=$(DIR) validate

lint:
	tflint --chdir=$(DIR)
	checkov -d $(DIR)

test:
	cd test && go test -v -timeout 30m ./...
```

---

## State management at scale

### State segmentation by blast radius

```
Segment state by: lifecycle, team ownership, risk level

global/
├── iam/            # Low-risk, rarely changes, all teams affected
├── route53/        # DNS records, shared
└── ecr/            # Container registries, shared

networking/
├── transit_gateway/    # Very stable, team: platform
├── vpc/prod/           # Changes rarely
└── vpc/dev/

compute/
├── eks/prod/           # Changes on K8s upgrades
└── rds/prod/

application/
├── services/api/       # Frequent deployments
└── services/web/       # Frequent deployments
```

### State backup and recovery

```bash
# Backup state
aws s3 cp s3://bucket/prod/terraform.tfstate ./backup-$(date +%Y%m%d).tfstate

# List state versions (S3 versioning)
aws s3api list-object-versions \
  --bucket my-terraform-state \
  --prefix prod/terraform.tfstate \
  --query 'Versions[*].[VersionId,LastModified]' \
  --output table

# Restore a previous version
aws s3api copy-object \
  --bucket my-terraform-state \
  --copy-source "my-terraform-state/prod/terraform.tfstate?versionId=abc123" \
  --key prod/terraform.tfstate
```

---

## Team workflow

```
Developer workflow:
  1. Branch from main
  2. Make changes to .tf files
  3. Run: terraform fmt && terraform validate && tflint
  4. Push → Atlantis/CI runs terraform plan and posts to PR
  5. Team reviews the plan (not just the code diff)
  6. Approval → terraform apply (automated or via comment)
  7. Merge to main

Release workflow:
  Feature branch → PR (plan) → Review → Merge
                                              ↓
                                   Atlantis applies automatically
                                              ↓
                              State updated in S3
                              Slack notification
```

### Dependency ordering in Terragrunt

```hcl
# environments/prod/eks/terragrunt.hcl
dependency "vpc" {
  config_path = "../vpc"

  mock_outputs = {
    vpc_id             = "vpc-00000000000000000"
    private_subnet_ids = ["subnet-00000000000000000"]
  }
  mock_outputs_allowed_terraform_commands = ["validate", "plan"]
}

inputs = {
  vpc_id     = dependency.vpc.outputs.vpc_id
  subnet_ids = dependency.vpc.outputs.private_subnet_ids
}
```

```bash
# Apply all in dependency order
terragrunt run-all apply --terragrunt-working-dir environments/prod

# Plan all
terragrunt run-all plan

# Apply only changed
terragrunt run-all plan --terragrunt-log-level info 2>&1 | grep "has changes"
```

---

## Common pitfalls and fixes

| Pitfall | Fix |
|---------|-----|
| Hardcoded AMI IDs | Use `data "aws_ami"` with filters |
| Hardcoded account IDs | Use `data "aws_caller_identity"` |
| Hardcoded region | Use `data "aws_region"` or `var.region` |
| `count` on named resources | Switch to `for_each` with a map key |
| Circular module dependencies | Restructure — pass outputs up, not sideways |
| Large monolithic state | Split by service and lifecycle |
| Secrets in `.tfvars` committed to git | Use Secrets Manager or env vars |
| `provider` blocks in child modules | Only configure providers in root; pass via `providers` argument |
| Missing `depends_on` for hidden dependencies | Use `check` blocks to validate postconditions |
| Forgetting `lifecycle { prevent_destroy }` on production databases | Add it from day 1 |

---

## Interview questions

**Q: How do you structure Terraform for a large organization with 10+ teams?**

Separate repos for modules vs. live infrastructure. Modules repo is versioned and tagged — teams reference specific tags. Live infrastructure uses directory-per-environment, directory-per-service. State is segmented by blast radius: networking state is separate from compute, application state is separate from platform. Terragrunt manages the DRY root config (backend, provider). Each team owns their directories; platform team owns networking and shared services. CI/CD enforces: fmt check, validate, security scan, plan on PR, apply on merge.

**Q: What is the blast radius problem in Terraform and how do you mitigate it?**

Blast radius = how much infrastructure can be accidentally destroyed or modified in a single `terraform apply`. A monolithic state file containing 500 resources means one bad plan can destroy all 500. Mitigate by: (1) Splitting state into small scopes (VPC state, EKS state, app state separate). (2) `prevent_destroy` on critical resources. (3) Requiring PR approval for plans. (4) Using `-target` for emergency scoped applies (not for routine use). (5) `delete_before_create = false` + `create_before_destroy = true` to avoid downtime on replacements.

**Q: Should provider configurations live in modules or in the root?**

Root only. Child modules should declare `required_providers` in `versions.tf` (for dependency documentation) but never configure them with `provider` blocks. Configuring providers in modules makes it impossible to use module-level provider aliasing from the root. Pass non-default providers into modules via the `providers` argument: `module "us_east" { source = "..."; providers = { aws = aws.us_east_1 } }`.

**Q: How do you handle a Terraform state lock that won't release?**

First: investigate. Don't blindly force-unlock. The lock record in DynamoDB contains the run ID, principal, and timestamp. Check if the process is actually still running (check CI logs, AWS Console for running instances). If the process is definitively dead: `terraform force-unlock <LOCK_ID>`. The lock ID is in the error message. If DynamoDB is the issue, you can also delete the item directly: `aws dynamodb delete-item --table-name terraform-locks --key '{"LockID": {"S": "..."}}'`. Document the incident — stuck locks usually indicate a process that died mid-apply, which may mean partial changes.

---

## My notes
<!-- Write your observations after running the examples -->
