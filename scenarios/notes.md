# Scenarios — Real-World Terraform Challenges

Try to solve each before reading the solution.

---

## Scenario 1: Bootstrap a new AWS account with Terraform

**Problem:** You have a brand new AWS account. You need to set up: remote state backend (S3 + DynamoDB), a Terraform CI/CD IAM role, CloudTrail, and Config. The catch: state must be stored remotely, but you need Terraform to create the S3 bucket first.

**Solution: Two-stage bootstrap**

```bash
# Stage 1 — apply with local state to create the backend infrastructure
cd bootstrap/
terraform init   # local backend (no backend block)
terraform apply  # creates S3 bucket + DynamoDB table

# Stage 2 — add the backend block and migrate
# Add to main.tf:
# terraform {
#   backend "s3" {
#     bucket = "my-account-terraform-state"
#     key    = "bootstrap/terraform.tfstate"
#     region = "us-west-2"
#   }
# }

terraform init -migrate-state   # migrates local state to S3
# Answer "yes" to migrate
```

```hcl
# bootstrap/main.tf
terraform {
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 5.0" }
  }
}

provider "aws" {
  region = "us-west-2"
}

resource "aws_s3_bucket" "terraform_state" {
  bucket = "my-company-terraform-state-${data.aws_caller_identity.current.account_id}"

  lifecycle {
    prevent_destroy = true
  }
}

resource "aws_s3_bucket_versioning" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id
  versioning_configuration { status = "Enabled" }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id
  rule {
    apply_server_side_encryption_by_default { sse_algorithm = "AES256" }
  }
}

resource "aws_s3_bucket_public_access_block" "terraform_state" {
  bucket                  = aws_s3_bucket.terraform_state.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_dynamodb_table" "terraform_locks" {
  name         = "terraform-state-locks"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "LockID"
  attribute { name = "LockID"; type = "S" }

  lifecycle { prevent_destroy = true }
}

# IAM role for CI/CD
resource "aws_iam_role" "terraform_ci" {
  name = "TerraformCI"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Federated = "arn:aws:iam::${data.aws_caller_identity.current.account_id}:oidc-provider/token.actions.githubusercontent.com" }
      Action    = "sts:AssumeRoleWithWebIdentity"
      Condition = {
        StringLike = {
          "token.actions.githubusercontent.com:sub" = "repo:my-org/*:*"
        }
      }
    }]
  })
}

data "aws_caller_identity" "current" {}
```

---

## Scenario 2: Zero-downtime database migration

**Problem:** You have a PostgreSQL RDS instance at `db.t3.medium`. You need to upgrade to `db.r6g.xlarge` without downtime. The instance has a read replica and Multi-AZ.

**Solution: Blue/green deployment**

```hcl
# Step 1 — create the new instance (keep old running)
resource "aws_db_instance" "main_v2" {
  identifier             = "prod-postgres-v2"
  instance_class         = "db.r6g.xlarge"
  snapshot_identifier    = "prod-postgres-pre-migration"  # start from snapshot

  # same config as main, different class
  engine         = "postgres"
  engine_version = "14.9"

  db_subnet_group_name   = aws_db_subnet_group.main.name
  vpc_security_group_ids = [aws_security_group.rds.id]

  multi_az = true

  lifecycle {
    prevent_destroy = true
  }
}

# Step 2 — route traffic to new instance via DNS
resource "aws_route53_record" "database" {
  zone_id = aws_route53_zone.private.zone_id
  name    = "db.internal.example.com"
  type    = "CNAME"
  ttl     = 60   # low TTL for fast failover

  # Switch this from old to new instance
  records = [aws_db_instance.main_v2.address]
}

# Step 3 — verify, then remove old instance
# resource "aws_db_instance" "main" { ... }  # remove after validation
```

**Key insight:** Applications connect to `db.internal.example.com`, not the RDS endpoint directly. Switching the DNS CNAME redirects traffic in 60 seconds (TTL). Zero downtime because new instance is warmed up from snapshot, read replica promoted if needed.

---

## Scenario 3: Multi-region active-active setup

**Problem:** Deploy the same application stack in `us-west-2` and `eu-west-1`. Traffic is distributed by Route53 geolocation routing.

**Solution: Module with provider alias**

```hcl
# providers.tf
provider "aws" {
  region = "us-west-2"
  alias  = "us_west_2"
}

provider "aws" {
  region = "eu-west-1"
  alias  = "eu_west_1"
}

# Single module, two providers
module "us_west_2" {
  source    = "./modules/region"
  providers = { aws = aws.us_west_2 }

  region      = "us-west-2"
  environment = "prod"
  cidr_block  = "10.0.0.0/16"
}

module "eu_west_1" {
  source    = "./modules/region"
  providers = { aws = aws.eu_west_1 }

  region      = "eu-west-1"
  environment = "prod"
  cidr_block  = "10.1.0.0/16"
}

# Route53 geolocation routing
resource "aws_route53_record" "api_us" {
  zone_id        = aws_route53_zone.public.zone_id
  name           = "api.example.com"
  type           = "A"
  set_identifier = "us"

  geolocation_routing_policy {
    continent = "NA"   # North America → US West
  }

  alias {
    name                   = module.us_west_2.alb_dns
    zone_id                = module.us_west_2.alb_zone_id
    evaluate_target_health = true
  }
}

resource "aws_route53_record" "api_eu" {
  zone_id        = aws_route53_zone.public.zone_id
  name           = "api.example.com"
  type           = "A"
  set_identifier = "eu"

  geolocation_routing_policy {
    continent = "EU"
  }

  alias {
    name                   = module.eu_west_1.alb_dns
    zone_id                = module.eu_west_1.alb_zone_id
    evaluate_target_health = true
  }
}

# Catch-all — default to US
resource "aws_route53_record" "api_default" {
  zone_id        = aws_route53_zone.public.zone_id
  name           = "api.example.com"
  type           = "A"
  set_identifier = "default"

  geolocation_routing_policy {
    country = "*"
  }

  alias {
    name                   = module.us_west_2.alb_dns
    zone_id                = module.us_west_2.alb_zone_id
    evaluate_target_health = true
  }
}
```

---

## Scenario 4: Importing existing infrastructure

**Problem:** Your team has been manually creating resources in AWS for a year. You need to bring all of them under Terraform management without destroying and recreating anything.

**Solution: Incremental import strategy**

```bash
# Step 1 — discover existing resources
aws ec2 describe-vpcs --output json | jq '.Vpcs[].VpcId'
aws ec2 describe-instances --output json | jq '.Reservations[].Instances[].InstanceId'

# Step 2 — write the Terraform code that matches the existing resource
# (just the required attributes initially)

# Step 3 — import
terraform import aws_vpc.main vpc-0abc123def456

# Step 4 — plan to see what drifts
terraform plan
# Terraform shows what it would change to match your .tf code
# Iterate: update your .tf to match actual state

# Step 5 — use import blocks (TF 1.5+) for bulk imports
```

```hcl
# import.tf — declarative imports (reviewable in PR)
import {
  to = aws_vpc.main
  id = "vpc-0abc123def456"
}

import {
  to = aws_subnet.public["us-west-2a"]
  id = "subnet-0111222333"
}

import {
  to = aws_subnet.public["us-west-2b"]
  id = "subnet-0444555666"
}

import {
  to = aws_db_instance.main
  id = "prod-postgres"
}
```

```bash
# Generate HCL for imported resources (TF 1.6+)
terraform plan -generate-config-out=generated.tf
# Review generated.tf — it has all attributes
# Clean up: remove computed attributes, move to proper files
```

---

## Scenario 5: EKS cluster upgrade with zero downtime

**Problem:** Upgrade EKS from 1.28 to 1.29 in production with active workloads.

**Solution:**

```hcl
# 1. Update cluster version — control plane upgrades first (managed by AWS)
resource "aws_eks_cluster" "main" {
  version = "1.29"   # was 1.28
  # Triggers in-place control plane upgrade
  # No node group changes yet
}

# 2. Update node groups after control plane
resource "aws_eks_node_group" "app" {
  cluster_name    = aws_eks_cluster.main.name
  release_version = data.aws_ssm_parameter.eks_optimized_ami_1_29.value
  version         = "1.29"

  update_config {
    max_unavailable_percentage = 25   # 25% of nodes unavailable at a time
  }
}

# 3. Update add-ons
resource "aws_eks_addon" "coredns" {
  cluster_name  = aws_eks_cluster.main.name
  addon_name    = "coredns"
  addon_version = "v1.11.1-eksbuild.4"   # 1.29-compatible version

  resolve_conflicts_on_update = "OVERWRITE"
}
```

```bash
# Pre-upgrade checklist:
# 1. Review deprecation guide for 1.29 API changes
kubectl get --all-namespaces ingress -o yaml | grep apiVersion
# Remove any deprecated API versions from manifests

# 2. Check PodDisruptionBudgets
kubectl get pdb --all-namespaces

# 3. Verify pod disruption tolerance
kubectl get pdb -o yaml | grep minAvailable

# 4. Take etcd snapshot (handled by AWS for EKS)

# 5. Apply the Terraform change
terraform apply -target=aws_eks_cluster.main

# 6. Wait for control plane
aws eks wait cluster-active --name prod-cluster

# 7. Then update node groups
terraform apply -target=aws_eks_node_group.app
```

---

## Interview questions — scenario challenges

**Q: You accidentally ran `terraform destroy -auto-approve` on production. What do you do?**

Immediately: (1) Check if `prevent_destroy` was set — if yes, destroy was blocked (check the error). (2) Check S3 versioning on the state bucket — restore the previous state version. (3) Re-run `terraform apply` — Terraform will recreate all destroyed resources from scratch. (4) For stateful resources (RDS, S3): check AWS backup/snapshot capabilities — RDS automated backups and final snapshots, S3 versioning. Long-term fix: `prevent_destroy` on critical resources, IAM policies that prevent destroy in production, require two-person approval for destroy operations.

**Q: Terraform apply is taking 45 minutes. How do you debug it?**

(1) `terraform apply -parallelism=20` — default is 10 concurrent operations; increase for faster applies. (2) Run `terraform plan -refresh=false` to skip the AWS API calls that verify current state — if this is fast, the bottleneck is reconciliation. (3) Use `-target` to apply only the slow resource in isolation, check its specific wait condition. (4) Common culprits: EKS cluster creation (15-20 min), RDS multi-AZ (10-15 min), CloudFront distribution (15 min). These are AWS API wait times — not Terraform inefficiency.

**Q: How do you handle a resource that keeps drifting (someone keeps manually changing it)?**

Options: (1) `ignore_changes` in the lifecycle block — Terraform ignores changes to those attributes. Use sparingly. (2) AWS Config rule + auto-remediation SSM document that reverts the change. (3) Lock down the resource with IAM — remove manual change permissions from humans, only Terraform CI/CD role can modify. (4) Investigate *why* it's being changed — maybe the Terraform config is wrong and the manual change is fixing something.

---

## My notes
<!-- Write your observations and answers -->
