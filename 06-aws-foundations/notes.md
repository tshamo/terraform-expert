# 06 - AWS Foundations

VPC, subnets, routing, security groups, and IAM — the foundation of every AWS workload.

---

## Full VPC architecture

```
Internet
    │
    ▼
[Internet Gateway]
    │
┌───┴───────────────────────────────────┐
│  VPC: 10.0.0.0/16                     │
│                                        │
│  ┌────────────────┐  ┌──────────────┐ │
│  │ Public Subnet  │  │ Public Subnet│ │
│  │ 10.0.1.0/24    │  │ 10.0.2.0/24  │ │
│  │ us-west-2a     │  │ us-west-2b   │ │
│  │                │  │              │ │
│  │  [NAT GW]      │  │  [NAT GW]    │ │
│  └────────────────┘  └──────────────┘ │
│         │                   │         │
│  ┌──────┴─────────┐  ┌──────┴───────┐ │
│  │ Private Subnet │  │ Private Subnet│ │
│  │ 10.0.11.0/24   │  │ 10.0.12.0/24  │ │
│  │ us-west-2a     │  │ us-west-2b    │ │
│  └────────────────┘  └──────────────┘ │
└────────────────────────────────────────┘
```

---

## Complete VPC with Terraform

```hcl
# Data sources
data "aws_availability_zones" "available" {
  state = "available"
}

locals {
  azs             = slice(data.aws_availability_zones.available.names, 0, 3)
  vpc_cidr        = "10.0.0.0/16"
  public_cidrs    = [for i in range(3) : cidrsubnet(local.vpc_cidr, 8, i)]
  private_cidrs   = [for i in range(3) : cidrsubnet(local.vpc_cidr, 8, i + 10)]
}

resource "aws_vpc" "main" {
  cidr_block           = local.vpc_cidr
  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = { Name = "main" }
}

resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id
  tags   = { Name = "main-igw" }
}

resource "aws_subnet" "public" {
  count                   = 3
  vpc_id                  = aws_vpc.main.id
  cidr_block              = local.public_cidrs[count.index]
  availability_zone       = local.azs[count.index]
  map_public_ip_on_launch = true
  tags                    = { Name = "public-${count.index + 1}", Tier = "public" }
}

resource "aws_subnet" "private" {
  count             = 3
  vpc_id            = aws_vpc.main.id
  cidr_block        = local.private_cidrs[count.index]
  availability_zone = local.azs[count.index]
  tags              = { Name = "private-${count.index + 1}", Tier = "private" }
}

resource "aws_eip" "nat" {
  count  = 3
  domain = "vpc"
}

resource "aws_nat_gateway" "main" {
  count         = 3
  allocation_id = aws_eip.nat[count.index].id
  subnet_id     = aws_subnet.public[count.index].id
  depends_on    = [aws_internet_gateway.main]
  tags          = { Name = "nat-${count.index + 1}" }
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.main.id
  }
  tags = { Name = "public-rt" }
}

resource "aws_route_table" "private" {
  count  = 3
  vpc_id = aws_vpc.main.id
  route {
    cidr_block     = "0.0.0.0/0"
    nat_gateway_id = aws_nat_gateway.main[count.index].id
  }
  tags = { Name = "private-rt-${count.index + 1}" }
}

resource "aws_route_table_association" "public" {
  count          = 3
  subnet_id      = aws_subnet.public[count.index].id
  route_table_id = aws_route_table.public.id
}

resource "aws_route_table_association" "private" {
  count          = 3
  subnet_id      = aws_subnet.private[count.index].id
  route_table_id = aws_route_table.private[count.index].id
}
```

---

## Security Groups

Security groups are stateful — return traffic is automatically allowed.

```hcl
# ALB security group — accepts HTTPS from internet
resource "aws_security_group" "alb" {
  name        = "alb-sg"
  description = "Load balancer ingress"
  vpc_id      = aws_vpc.main.id

  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = { Name = "alb-sg" }
}

# Application security group — accepts traffic only from ALB
resource "aws_security_group" "app" {
  name        = "app-sg"
  description = "Application layer"
  vpc_id      = aws_vpc.main.id

  ingress {
    from_port                = 8080
    to_port                  = 8080
    protocol                 = "tcp"
    security_groups          = [aws_security_group.alb.id]  # source SG reference
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

# RDS security group — accepts only from app layer
resource "aws_security_group" "rds" {
  name   = "rds-sg"
  vpc_id = aws_vpc.main.id

  ingress {
    from_port       = 5432
    to_port         = 5432
    protocol        = "tcp"
    security_groups = [aws_security_group.app.id]
  }
}
```

---

## IAM with Terraform

```hcl
# IAM Role for EC2 (instance profile)
resource "aws_iam_role" "app" {
  name = "app-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "ec2.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy" "app_s3" {
  name = "app-s3-access"
  role = aws_iam_role.app.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect   = "Allow"
        Action   = ["s3:GetObject", "s3:PutObject", "s3:DeleteObject"]
        Resource = "${aws_s3_bucket.app.arn}/*"
      },
      {
        Effect   = "Allow"
        Action   = ["s3:ListBucket"]
        Resource = aws_s3_bucket.app.arn
      }
    ]
  })
}

# Attach managed policy
resource "aws_iam_role_policy_attachment" "ssm" {
  role       = aws_iam_role.app.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"
}

resource "aws_iam_instance_profile" "app" {
  name = "app-profile"
  role = aws_iam_role.app.name
}

# Use in EC2
resource "aws_instance" "app" {
  ami                  = data.aws_ami.amazon_linux.id
  instance_type        = "t3.medium"
  subnet_id            = aws_subnet.private[0].id
  iam_instance_profile = aws_iam_instance_profile.app.name
  vpc_security_group_ids = [aws_security_group.app.id]
}
```

### IAM for cross-account access

```hcl
# In the target account — allow another account to assume this role
resource "aws_iam_role" "cross_account" {
  name = "CrossAccountRole"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { AWS = "arn:aws:iam::${var.source_account_id}:root" }
      Action    = "sts:AssumeRole"
      Condition = {
        StringEquals = {
          "aws:PrincipalTag/Role" = "terraform"
        }
      }
    }]
  })
}
```

---

## VPC Endpoints (private AWS service access)

```hcl
# S3 gateway endpoint — free, no data transfer charges
resource "aws_vpc_endpoint" "s3" {
  vpc_id            = aws_vpc.main.id
  service_name      = "com.amazonaws.us-west-2.s3"
  vpc_endpoint_type = "Gateway"
  route_table_ids   = aws_route_table.private[*].id

  tags = { Name = "s3-endpoint" }
}

# Interface endpoint for SSM (enables Session Manager without bastion)
resource "aws_vpc_endpoint" "ssm" {
  vpc_id              = aws_vpc.main.id
  service_name        = "com.amazonaws.us-west-2.ssm"
  vpc_endpoint_type   = "Interface"
  subnet_ids          = aws_subnet.private[*].id
  security_group_ids  = [aws_security_group.vpce.id]
  private_dns_enabled = true
}

resource "aws_vpc_endpoint" "ssmmessages" {
  vpc_id              = aws_vpc.main.id
  service_name        = "com.amazonaws.us-west-2.ssmmessages"
  vpc_endpoint_type   = "Interface"
  subnet_ids          = aws_subnet.private[*].id
  security_group_ids  = [aws_security_group.vpce.id]
  private_dns_enabled = true
}
```

---

## Interview questions

**Q: Why use NAT Gateway in every AZ instead of a single shared one?**

A single NAT Gateway is a single point of failure — if its AZ goes down, all private subnet traffic loses internet access. With one per AZ, each AZ's private subnets route through their local NAT Gateway, providing HA and also reducing cross-AZ data transfer costs (which AWS charges for). In non-production environments, a single NAT Gateway is fine to reduce cost.

**Q: What is the difference between a security group and a network ACL?**

Security groups are stateful, operate at the instance/ENI level, and only have allow rules. Return traffic is automatically permitted. NACLs are stateless, operate at the subnet level, and support both allow and deny rules. Return traffic must be explicitly allowed on ephemeral ports. Security groups are the primary defense; NACLs add a subnet-level safety net (e.g., blocking known malicious IPs, enforcing no-traffic between subnets).

**Q: What is the least-privilege principle in IAM and how do you implement it in Terraform?**

Give each role/user only the permissions it actually needs — not `*:*`. In Terraform: write inline policies with specific actions and resources rather than attaching `AdministratorAccess`. Use resource ARNs instead of `*`. For S3: separate `s3:ListBucket` (bucket ARN) from `s3:GetObject/PutObject` (object ARN `/*`). Use IAM Access Analyzer to detect unused permissions after initial deployment.

---

## My notes
<!-- Write your observations after running the examples -->
