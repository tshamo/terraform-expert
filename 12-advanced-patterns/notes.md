# 12 - Advanced Patterns

Dynamic blocks, `for_each`, `count`, meta-arguments, and `moved` blocks.

---

## `count` vs `for_each`

```hcl
# count — use for N identical resources
resource "aws_subnet" "public" {
  count             = 3
  vpc_id            = aws_vpc.main.id
  cidr_block        = cidrsubnet(var.vpc_cidr, 8, count.index)
  availability_zone = local.azs[count.index]
}
# Addressed as: aws_subnet.public[0], aws_subnet.public[1], aws_subnet.public[2]
# Problem: remove index 1 → Terraform destroys [1] and re-creates [2]

# for_each with a map — stable addressing
resource "aws_subnet" "private" {
  for_each = {
    "us-west-2a" = "10.0.11.0/24"
    "us-west-2b" = "10.0.12.0/24"
    "us-west-2c" = "10.0.13.0/24"
  }

  vpc_id            = aws_vpc.main.id
  cidr_block        = each.value
  availability_zone = each.key
}
# Addressed as: aws_subnet.private["us-west-2a"], etc.
# Removing "us-west-2c" only destroys that one — no churn

# for_each with a set
resource "aws_security_group_rule" "allow_ports" {
  for_each = toset(["80", "443", "8080"])

  type              = "ingress"
  from_port         = tonumber(each.key)
  to_port           = tonumber(each.key)
  protocol          = "tcp"
  cidr_blocks       = ["0.0.0.0/0"]
  security_group_id = aws_security_group.web.id
}

# for_each with complex objects
locals {
  s3_buckets = {
    assets = {
      versioning = true
      lifecycle  = true
      public     = false
    }
    logs = {
      versioning = false
      lifecycle  = true
      public     = false
    }
    website = {
      versioning = false
      lifecycle  = false
      public     = true
    }
  }
}

resource "aws_s3_bucket" "buckets" {
  for_each = local.s3_buckets
  bucket   = "${var.project}-${each.key}"
}

resource "aws_s3_bucket_versioning" "buckets" {
  for_each = { for k, v in local.s3_buckets : k => v if v.versioning }
  bucket   = aws_s3_bucket.buckets[each.key].id
  versioning_configuration { status = "Enabled" }
}
```

---

## Dynamic blocks

```hcl
# Without dynamic — repetitive
resource "aws_security_group" "app" {
  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

# With dynamic — generated from variable
variable "ingress_rules" {
  type = list(object({
    port        = number
    cidr_blocks = list(string)
  }))
  default = [
    { port = 80,  cidr_blocks = ["0.0.0.0/0"] },
    { port = 443, cidr_blocks = ["0.0.0.0/0"] },
    { port = 8080, cidr_blocks = ["10.0.0.0/8"] },
  ]
}

resource "aws_security_group" "app" {
  dynamic "ingress" {
    for_each = var.ingress_rules
    content {
      from_port   = ingress.value.port
      to_port     = ingress.value.port
      protocol    = "tcp"
      cidr_blocks = ingress.value.cidr_blocks
    }
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

### Dynamic with nested blocks

```hcl
resource "aws_ecs_task_definition" "app" {
  family = "app"

  dynamic "volume" {
    for_each = var.efs_volumes
    content {
      name = volume.value.name
      efs_volume_configuration {
        file_system_id     = volume.value.fs_id
        transit_encryption = "ENABLED"
      }
    }
  }
}

# ALB listener rules
resource "aws_lb_listener_rule" "routes" {
  for_each     = var.routing_rules
  listener_arn = aws_lb_listener.https.arn
  priority     = each.value.priority

  action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.services[each.key].arn
  }

  dynamic "condition" {
    for_each = each.value.conditions
    content {
      dynamic "path_pattern" {
        for_each = condition.value.type == "path" ? [condition.value] : []
        content {
          values = path_pattern.value.values
        }
      }
      dynamic "host_header" {
        for_each = condition.value.type == "host" ? [condition.value] : []
        content {
          values = host_header.value.values
        }
      }
    }
  }
}
```

---

## `moved` block — refactoring without destroy

```hcl
# Before refactoring (old code)
resource "aws_instance" "web" { ... }

# After refactoring (rename the resource in code)
resource "aws_instance" "app_server" { ... }

# Add a moved block to tell Terraform — no destroy/create
moved {
  from = aws_instance.web
  to   = aws_instance.app_server
}

# Moving into a module
moved {
  from = aws_instance.web
  to   = module.compute.aws_instance.web
}

# Moving from count to for_each
moved {
  from = aws_subnet.private[0]
  to   = aws_subnet.private["us-west-2a"]
}
```

---

## `check` blocks (Terraform 1.5+)

```hcl
# Post-condition assertions — warn without blocking
check "health_check_endpoint" {
  data "http" "health" {
    url = "https://${aws_lb.main.dns_name}/health"
  }

  assert {
    condition     = data.http.health.status_code == 200
    error_message = "Health check endpoint returned ${data.http.health.status_code}"
  }
}

# Preconditions on resources
resource "aws_instance" "web" {
  ami = var.ami

  lifecycle {
    precondition {
      condition     = data.aws_ami.selected.architecture == "x86_64"
      error_message = "AMI must be x86_64, got ${data.aws_ami.selected.architecture}"
    }

    postcondition {
      condition     = self.public_ip != ""
      error_message = "Instance must have a public IP"
    }
  }
}
```

---

## Custom conditions in variables

```hcl
variable "environment" {
  type = string

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "environment must be one of: dev, staging, prod"
  }
}

variable "cidr_block" {
  type = string

  validation {
    condition     = can(cidrhost(var.cidr_block, 0))
    error_message = "Must be a valid CIDR block"
  }
}

variable "retention_days" {
  type    = number
  default = 30

  validation {
    condition     = var.retention_days >= 1 && var.retention_days <= 3650
    error_message = "Retention must be between 1 and 3650 days"
  }
}
```

---

## Complex `for` expressions

```hcl
locals {
  # Flatten list of lists
  all_subnet_ids = flatten([
    module.vpc_us.private_subnet_ids,
    module.vpc_eu.private_subnet_ids,
  ])

  # Transform a list to a map for for_each
  subnet_map = { for subnet in data.aws_subnets.private.ids : subnet => subnet }

  # Group by attribute
  instances_by_type = {
    for instance in data.aws_instances.all.instances :
    instance.instance_type => instance...   # ... creates a list (group by)
  }

  # Conditional for_each — only create for prod
  prod_alarms = var.environment == "prod" ? {
    cpu    = { threshold = 80, period = 300 }
    memory = { threshold = 85, period = 300 }
  } : {}

  # Nested for to create all combinations
  subnet_az_map = {
    for pair in setproduct(var.environments, local.azs) :
    "${pair[0]}-${pair[1]}" => {
      environment = pair[0]
      az          = pair[1]
    }
  }
}
```

---

## Interview questions

**Q: When would you use `count` vs `for_each`?**

`for_each` almost always. `count` creates instances addressed by integer index — removing or reordering items triggers unnecessary destroy/recreate because Terraform renumbers. `for_each` uses stable keys — removing a key only destroys that specific instance. Use `count` only for boolean "create this resource or not" (`count = var.enable_logging ? 1 : 0`) or when you have N truly identical resources with no individual identity. For anything with distinguishable items (subnets, S3 buckets, security group rules), use `for_each`.

**Q: What is a dynamic block and when do you use it?**

Dynamic blocks generate repeated nested block configurations from a collection. Use them when a resource has a variable number of nested blocks — security group ingress rules, ECS task volume mounts, ALB listener conditions. Without `dynamic`, you'd repeat the same block structure N times or use count within the nested block (not possible). The `for_each` in a dynamic block iterates over a list/map, `content` defines the block body, and `<label>.value` accesses the current item.

**Q: How do you rename a resource in Terraform without destroying it?**

Use a `moved` block. Add `moved { from = aws_instance.old_name; to = aws_instance.new_name }` alongside the renamed resource. On the next `terraform plan`, Terraform shows the move instead of a destroy/create. Commit the moved block alongside the rename, leave it for one apply cycle, then it's safe to remove (it's only needed for the transition apply). Works for: renaming resources, moving into/out of modules, and transitioning from `count` to `for_each` addressing.

---

## My notes
<!-- Write your observations after running the examples -->
