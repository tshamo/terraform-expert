# 03 - Variables, Outputs, Locals

Variables are the API of a module. Outputs are its return values. Locals are internal computed values.

---

## Input variables

```hcl
# variables.tf

# Simple variable with type and default
variable "instance_type" {
  type        = string
  description = "EC2 instance type"
  default     = "t3.micro"
}

# Required variable (no default)
variable "environment" {
  type        = string
  description = "Deployment environment: dev, staging, prod"

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Environment must be dev, staging, or prod."
  }
}

# Number with validation
variable "min_capacity" {
  type    = number
  default = 1

  validation {
    condition     = var.min_capacity >= 1 && var.min_capacity <= 100
    error_message = "min_capacity must be between 1 and 100."
  }
}

# List
variable "availability_zones" {
  type    = list(string)
  default = ["us-west-2a", "us-west-2b", "us-west-2c"]
}

# Map
variable "tags" {
  type    = map(string)
  default = {}
}

# Object with required shape
variable "database_config" {
  type = object({
    instance_class    = string
    allocated_storage = number
    multi_az          = bool
    engine_version    = string
  })
  default = {
    instance_class    = "db.t3.medium"
    allocated_storage = 20
    multi_az          = false
    engine_version    = "14.9"
  }
}

# Sensitive — never shown in plan/apply output
variable "db_password" {
  type      = string
  sensitive = true
}
```

### Passing variable values

```bash
# CLI flag
terraform apply -var="environment=prod"

# Var file
terraform apply -var-file="prod.tfvars"

# Environment variable (TF_VAR_ prefix)
export TF_VAR_environment=prod
terraform apply
```

```hcl
# prod.tfvars
environment = "prod"
instance_type = "t3.large"

database_config = {
  instance_class    = "db.r6g.xlarge"
  allocated_storage = 100
  multi_az          = true
  engine_version    = "14.9"
}
```

### Variable precedence (lowest → highest)

```
1. Default values in variable block
2. terraform.tfvars
3. *.auto.tfvars (alphabetical)
4. -var-file flag
5. -var flag
6. TF_VAR_ environment variables
```

---

## Output values

```hcl
# outputs.tf

output "vpc_id" {
  description = "ID of the created VPC"
  value       = aws_vpc.main.id
}

output "private_subnet_ids" {
  description = "IDs of private subnets"
  value       = aws_subnet.private[*].id
}

output "load_balancer_dns" {
  description = "DNS name of the load balancer"
  value       = aws_lb.main.dns_name
}

# Sensitive output — shown as (sensitive) in plan
output "rds_password" {
  value     = random_password.db.result
  sensitive = true
}

# Structured output
output "database" {
  value = {
    endpoint = aws_db_instance.main.endpoint
    port     = aws_db_instance.main.port
    name     = aws_db_instance.main.db_name
  }
}
```

```bash
# Show all outputs after apply
terraform output

# Get a specific output (machine-readable)
terraform output -json vpc_id
terraform output -raw vpc_id   # plain string, no quotes
```

---

## Local values

Locals are named expressions used to avoid repetition. They are not exposed outside the module.

```hcl
# locals.tf

locals {
  # Naming convention
  name_prefix = "${var.project}-${var.environment}"
  common_name = "${local.name_prefix}-${var.region}"

  # Computed value used multiple times
  azs = slice(data.aws_availability_zones.available.names, 0, var.az_count)

  # Merge base tags with extra tags
  common_tags = merge(var.tags, {
    Environment = var.environment
    Project     = var.project
    ManagedBy   = "terraform"
  })

  # Conditional
  instance_type = var.environment == "prod" ? "t3.large" : "t3.micro"

  # CIDR calculation
  vpc_cidr      = "10.0.0.0/16"
  public_cidrs  = [for i in range(var.az_count) : cidrsubnet(local.vpc_cidr, 8, i)]
  private_cidrs = [for i in range(var.az_count) : cidrsubnet(local.vpc_cidr, 8, i + 10)]
}

resource "aws_vpc" "main" {
  cidr_block = local.vpc_cidr
  tags       = merge(local.common_tags, { Name = "${local.name_prefix}-vpc" })
}

resource "aws_subnet" "public" {
  count             = var.az_count
  cidr_block        = local.public_cidrs[count.index]
  availability_zone = local.azs[count.index]
  tags              = merge(local.common_tags, { Name = "${local.name_prefix}-public-${count.index + 1}" })
}
```

---

## Built-in functions

### String functions

```hcl
locals {
  # format — printf-style
  bucket_name = format("%s-%s-%s", var.project, var.environment, var.region)

  # join / split
  az_string = join(", ", var.availability_zones)   # "us-west-2a, us-west-2b"
  parts     = split("-", "us-west-2a")              # ["us", "west", "2a"]

  # replace, lower, upper, trimspace
  slug = replace(lower(trimspace(var.name)), " ", "-")

  # substr, length
  short_name = substr(var.name, 0, 10)
}
```

### Numeric functions

```hcl
locals {
  max_size  = max(var.min_capacity, 2)        # at least 2
  min_size  = min(var.min_capacity, 10)       # at most 10
  rounded   = ceil(var.desired_count / 2.0)  # round up
}
```

### Collection functions

```hcl
locals {
  # flatten nested lists
  all_cidrs = flatten([
    local.public_cidrs,
    local.private_cidrs,
  ])

  # distinct — remove duplicates
  unique_regions = distinct(var.regions)

  # merge maps
  all_tags = merge(var.base_tags, var.extra_tags)

  # zipmap — create map from two lists
  subnet_map = zipmap(local.azs, aws_subnet.public[*].id)
  # {"us-west-2a": "subnet-abc", "us-west-2b": "subnet-def"}

  # lookup — safe map access with default
  env_config = lookup(var.env_configs, var.environment, {})

  # keys / values / toset / tolist
  tag_keys   = keys(var.tags)
  tag_values = values(var.tags)
  az_set     = toset(var.availability_zones)
}
```

### Encoding / hashing

```hcl
locals {
  config_json    = jsonencode({ db = var.db_host, port = 5432 })
  config_decoded = jsondecode(var.config_json)
  config_b64     = base64encode("secret-value")

  # file hash for forcing resource replacement when config changes
  user_data_hash = filemd5("${path.module}/scripts/init.sh")
}
```

### Path functions

```hcl
locals {
  script_content = file("${path.module}/scripts/init.sh")
  template_rendered = templatefile("${path.module}/templates/config.tpl", {
    db_host = var.db_host
    db_port = var.db_port
  })
}
```

---

## Expressions

### Conditional expression

```hcl
resource "aws_instance" "web" {
  instance_type = var.environment == "prod" ? "t3.large" : "t3.micro"
  monitoring    = var.environment == "prod" ? true : false
}
```

### For expressions

```hcl
locals {
  # List transformation
  upper_names = [for name in var.names : upper(name)]

  # Map transformation
  instance_ids = { for i, s in aws_instance.web : i => s.id }

  # Filter
  prod_instances = [for i in aws_instance.web : i if i.tags["Env"] == "prod"]

  # Nested for
  all_combinations = [
    for az in local.azs :
    for cidr in local.cidrs :
    "${az}-${cidr}"
  ]
}
```

### Splat expressions

```hcl
# [*] — works on list of objects
output "instance_ids" {
  value = aws_instance.web[*].id   # same as [for i in aws_instance.web : i.id]
}
```

---

## Interview questions

**Q: What is the difference between a local value and a variable?**
Variables are the external API — values passed in from outside the module (CLI, .tfvars, parent module). Locals are internal named expressions — computed values to avoid repetition. You can't override a local from outside; you override a variable. Locals reference variables, other locals, and resource attributes. Rule of thumb: if the value can or should differ between environments, it's a variable; if it's a derived/computed value internal to the module, it's a local.

**Q: How do you pass sensitive values safely in Terraform?**
Mark the variable as `sensitive = true` — Terraform hides it in plan/apply output and logs. Pass the value via `TF_VAR_` environment variable (not in `.tfvars` files committed to git), or read from a secrets manager using a data source: `data "aws_secretsmanager_secret_version"`. The value ends up in state (encrypted at rest via S3 KMS). Never hardcode secrets in `.tf` files.

**Q: What is the variable precedence order?**
Default → terraform.tfvars → *.auto.tfvars (alphabetical) → -var-file flag → -var flag → TF_VAR_ env vars. The -var flag is highest precedence, so CI can always override with explicit flags.

**Q: What are `for` expressions used for?**
Transforming and filtering collections. `[for x in list : transform(x)]` produces a new list, `{for k, v in map : k => transform(v)}` produces a new map. Add `if condition` to filter. Used heavily with `for_each` to build dynamic resources: `for_each = { for subnet in var.subnets : subnet.name => subnet }`.

---

## My notes
<!-- Write your observations after running the examples -->
