# 04 - Modules

Modules are the primary unit of reuse in Terraform. A module is any directory with `.tf` files.

---

## Module structure

```
modules/
└── vpc/
    ├── main.tf        # resources
    ├── variables.tf   # input variables (the API)
    ├── outputs.tf     # return values
    ├── versions.tf    # provider requirements
    └── README.md      # usage documentation
```

---

## Writing a reusable VPC module

```hcl
# modules/vpc/variables.tf
variable "name" {
  type        = string
  description = "Name prefix for all resources"
}

variable "cidr" {
  type    = string
  default = "10.0.0.0/16"
}

variable "azs" {
  type    = list(string)
}

variable "private_subnets" {
  type    = list(string)
}

variable "public_subnets" {
  type    = list(string)
}

variable "enable_nat_gateway" {
  type    = bool
  default = true
}

variable "tags" {
  type    = map(string)
  default = {}
}
```

```hcl
# modules/vpc/main.tf
locals {
  tags = merge(var.tags, { Module = "vpc" })
}

resource "aws_vpc" "this" {
  cidr_block           = var.cidr
  enable_dns_support   = true
  enable_dns_hostnames = true
  tags                 = merge(local.tags, { Name = "${var.name}-vpc" })
}

resource "aws_internet_gateway" "this" {
  vpc_id = aws_vpc.this.id
  tags   = merge(local.tags, { Name = "${var.name}-igw" })
}

resource "aws_subnet" "public" {
  count                   = length(var.public_subnets)
  vpc_id                  = aws_vpc.this.id
  cidr_block              = var.public_subnets[count.index]
  availability_zone       = var.azs[count.index]
  map_public_ip_on_launch = true
  tags                    = merge(local.tags, { Name = "${var.name}-public-${count.index + 1}", Tier = "public" })
}

resource "aws_subnet" "private" {
  count             = length(var.private_subnets)
  vpc_id            = aws_vpc.this.id
  cidr_block        = var.private_subnets[count.index]
  availability_zone = var.azs[count.index]
  tags              = merge(local.tags, { Name = "${var.name}-private-${count.index + 1}", Tier = "private" })
}

resource "aws_eip" "nat" {
  count  = var.enable_nat_gateway ? length(var.azs) : 0
  domain = "vpc"
  tags   = merge(local.tags, { Name = "${var.name}-nat-eip-${count.index + 1}" })
}

resource "aws_nat_gateway" "this" {
  count         = var.enable_nat_gateway ? length(var.azs) : 0
  allocation_id = aws_eip.nat[count.index].id
  subnet_id     = aws_subnet.public[count.index].id
  tags          = merge(local.tags, { Name = "${var.name}-nat-${count.index + 1}" })
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.this.id
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.this.id
  }
  tags = merge(local.tags, { Name = "${var.name}-public-rt" })
}

resource "aws_route_table" "private" {
  count  = var.enable_nat_gateway ? length(var.azs) : 0
  vpc_id = aws_vpc.this.id
  route {
    cidr_block     = "0.0.0.0/0"
    nat_gateway_id = aws_nat_gateway.this[count.index].id
  }
  tags = merge(local.tags, { Name = "${var.name}-private-rt-${count.index + 1}" })
}

resource "aws_route_table_association" "public" {
  count          = length(var.public_subnets)
  subnet_id      = aws_subnet.public[count.index].id
  route_table_id = aws_route_table.public.id
}

resource "aws_route_table_association" "private" {
  count          = var.enable_nat_gateway ? length(var.private_subnets) : 0
  subnet_id      = aws_subnet.private[count.index].id
  route_table_id = aws_route_table.private[count.index].id
}
```

```hcl
# modules/vpc/outputs.tf
output "vpc_id" {
  value = aws_vpc.this.id
}

output "public_subnet_ids" {
  value = aws_subnet.public[*].id
}

output "private_subnet_ids" {
  value = aws_subnet.private[*].id
}

output "nat_gateway_ids" {
  value = aws_nat_gateway.this[*].id
}
```

---

## Calling the module

```hcl
# root/main.tf
module "vpc" {
  source = "./modules/vpc"         # local path
  # source = "git::https://github.com/org/terraform-modules.git//vpc?ref=v1.2.0"
  # source = "registry.terraform.io/hashicorp/vpc/aws"   # Terraform Registry

  name            = "prod"
  cidr            = "10.0.0.0/16"
  azs             = ["us-west-2a", "us-west-2b", "us-west-2c"]
  public_subnets  = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
  private_subnets = ["10.0.11.0/24", "10.0.12.0/24", "10.0.13.0/24"]
  enable_nat_gateway = true
  tags = { Environment = "prod" }
}

# Use module outputs
resource "aws_security_group" "app" {
  vpc_id = module.vpc.vpc_id
  ...
}

resource "aws_lb" "main" {
  subnets = module.vpc.public_subnet_ids
  ...
}
```

---

## Module sources

```hcl
# Local path
source = "./modules/vpc"
source = "../shared/modules/rds"

# Git (specific tag = reproducible)
source = "git::https://github.com/org/modules.git//vpc?ref=v2.1.0"
source = "git::ssh://git@github.com/org/modules.git//vpc?ref=v2.1.0"

# Terraform Registry (official modules)
source  = "terraform-aws-modules/vpc/aws"
version = "~> 5.0"

# S3 bucket (private registry)
source = "s3::https://s3.amazonaws.com/my-bucket/modules/vpc.zip"
```

---

## Terraform Registry — AWS modules

```hcl
# Official AWS VPC module (most used)
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"

  name = "my-vpc"
  cidr = "10.0.0.0/16"

  azs             = ["us-east-1a", "us-east-1b", "us-east-1c"]
  private_subnets = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
  public_subnets  = ["10.0.4.0/24", "10.0.5.0/24", "10.0.6.0/24"]

  enable_nat_gateway   = true
  single_nat_gateway   = false  # one per AZ for HA
  enable_dns_hostnames = true

  public_subnet_tags = {
    "kubernetes.io/role/elb" = 1
  }

  private_subnet_tags = {
    "kubernetes.io/role/internal-elb" = 1
  }
}

# Official EKS module
module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "~> 20.0"

  cluster_name    = "prod-cluster"
  cluster_version = "1.29"
  vpc_id          = module.vpc.vpc_id
  subnet_ids      = module.vpc.private_subnets

  eks_managed_node_groups = {
    general = {
      instance_types = ["m5.large"]
      min_size       = 2
      max_size       = 10
      desired_size   = 3
    }
  }
}
```

---

## Module versioning

```hcl
# versions.tf in a module — declare what providers it needs
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = ">= 4.0, < 6.0"   # compatible range
    }
  }
}
```

Git tagging strategy for private module registries:
```bash
git tag v1.0.0
git push origin v1.0.0

# In caller
source = "git::https://github.com/org/modules.git//vpc?ref=v1.0.0"
```

---

## Module composition patterns

### Hub-and-spoke

```hcl
# Root module calls child modules and wires them together
module "vpc"     { source = "./modules/vpc" ... }
module "bastion" { source = "./modules/bastion"; vpc_id = module.vpc.vpc_id }
module "rds"     { source = "./modules/rds"; subnet_ids = module.vpc.private_subnet_ids }
module "app"     { source = "./modules/app"; vpc_id = module.vpc.vpc_id; db_host = module.rds.endpoint }
```

### Environment wrapper

```hcl
# environments/prod/main.tf — thin wrapper, just sets variables
module "infra" {
  source = "../../modules/infra"

  environment = "prod"
  instance_type = "t3.large"
  min_size = 3
}
```

---

## Interview questions

**Q: What is a Terraform module and when should you create one?**

A module is any directory with `.tf` files. The root module is your working directory. Child modules are directories you call via `module` blocks. Create a module when you want to reuse a set of resources with different configurations, or when a group of resources logically belong together (VPC + subnets + routing, EKS cluster + node groups + add-ons). Don't prematurely modularize — a module adds overhead (separate state traversal, versioning). Three uses of the same pattern = time to extract a module.

**Q: How do you version modules in a team environment?**

Use Git tags and reference them in the source URL: `source = "git::https://github.com/org/modules.git//vpc?ref=v1.2.0"`. Every caller pins to a specific tag. Bumping to a new version is a deliberate PR. For public modules, use the Terraform Registry with a version constraint: `version = "~> 5.0"`. Never use `?ref=main` in production — main can change without notice.

**Q: How does Terraform handle module outputs and cross-module references?**

Each module has its own state scope. To pass data between modules: the child module declares `output` blocks, the parent module references them as `module.<name>.<output_name>`. For cross-workspace data (separate state files), use `data "terraform_remote_state"`. Direct resource references (`aws_vpc.main.id`) only work within the same module scope.

---

## My notes
<!-- Write your observations after running the examples -->
