# 10 - AWS Security

KMS, Secrets Manager, WAF, GuardDuty, and SCPs.

---

## KMS

```hcl
resource "aws_kms_key" "main" {
  description             = "Main application encryption key"
  deletion_window_in_days = 30
  enable_key_rotation     = true
  multi_region            = false

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid       = "EnableIAMPermissions"
        Effect    = "Allow"
        Principal = { AWS = "arn:aws:iam::${data.aws_caller_identity.current.account_id}:root" }
        Action    = "kms:*"
        Resource  = "*"
      },
      {
        Sid    = "AllowAppRole"
        Effect = "Allow"
        Principal = { AWS = aws_iam_role.app.arn }
        Action = [
          "kms:Decrypt",
          "kms:GenerateDataKey",
          "kms:DescribeKey",
        ]
        Resource = "*"
      },
      {
        Sid    = "DenyDirectEncryptFromInternet"
        Effect = "Deny"
        Principal = { AWS = "*" }
        Action = ["kms:Decrypt", "kms:Encrypt"]
        Resource = "*"
        Condition = {
          BoolIfExists = {
            "aws:SecureTransport" = "false"
          }
        }
      }
    ]
  })
}

resource "aws_kms_alias" "main" {
  name          = "alias/app-main"
  target_key_id = aws_kms_key.main.key_id
}
```

---

## Secrets Manager

```hcl
resource "aws_secretsmanager_secret" "db_password" {
  name                    = "prod/app/db-password"
  description             = "RDS PostgreSQL master password"
  kms_key_id              = aws_kms_key.main.arn
  recovery_window_in_days = 30

  tags = { Environment = "prod" }
}

resource "aws_secretsmanager_secret_version" "db_password" {
  secret_id     = aws_secretsmanager_secret.db_password.id
  secret_string = random_password.db.result

  lifecycle {
    ignore_changes = [secret_string]   # managed by rotation, not Terraform
  }
}

# Automatic rotation with Lambda
resource "aws_secretsmanager_secret_rotation" "db_password" {
  secret_id           = aws_secretsmanager_secret.db_password.id
  rotation_lambda_arn = aws_lambda_function.rotation.arn

  rotation_rules {
    automatically_after_days = 30
  }
}

# Read a secret in another resource
data "aws_secretsmanager_secret_version" "db" {
  secret_id = aws_secretsmanager_secret.db_password.id
}

resource "aws_db_instance" "main" {
  password = data.aws_secretsmanager_secret_version.db.secret_string
  lifecycle { ignore_changes = [password] }
}
```

---

## WAF v2

```hcl
resource "aws_wafv2_web_acl" "main" {
  name  = "main-web-acl"
  scope = "CLOUDFRONT"   # or REGIONAL for ALB/API GW

  default_action {
    allow {}
  }

  # AWS Managed Rules — Common Rule Set
  rule {
    name     = "AWSManagedRulesCommonRuleSet"
    priority = 1

    override_action {
      none {}
    }

    statement {
      managed_rule_group_statement {
        name        = "AWSManagedRulesCommonRuleSet"
        vendor_name = "AWS"

        rule_action_override {
          name = "SizeRestrictions_BODY"
          action_to_use { count {} }   # count instead of block (for monitoring first)
        }
      }
    }

    visibility_config {
      cloudwatch_metrics_enabled = true
      metric_name                = "AWSCommonRuleSet"
      sampled_requests_enabled   = true
    }
  }

  # Rate limiting
  rule {
    name     = "RateLimitPerIP"
    priority = 2

    action {
      block {}
    }

    statement {
      rate_based_statement {
        limit              = 2000   # requests per 5 minutes per IP
        aggregate_key_type = "IP"
      }
    }

    visibility_config {
      cloudwatch_metrics_enabled = true
      metric_name                = "RateLimit"
      sampled_requests_enabled   = true
    }
  }

  # IP blocklist
  rule {
    name     = "BlockBadIPs"
    priority = 0   # highest priority

    action {
      block {}
    }

    statement {
      ip_set_reference_statement {
        arn = aws_wafv2_ip_set.blocklist.arn
      }
    }

    visibility_config {
      cloudwatch_metrics_enabled = true
      metric_name                = "BlockedIPs"
      sampled_requests_enabled   = true
    }
  }

  visibility_config {
    cloudwatch_metrics_enabled = true
    metric_name                = "main-web-acl"
    sampled_requests_enabled   = true
  }
}

resource "aws_wafv2_ip_set" "blocklist" {
  name               = "blocklist"
  scope              = "CLOUDFRONT"
  ip_address_version = "IPV4"
  addresses          = var.blocked_cidrs
}

# WAF logging
resource "aws_wafv2_web_acl_logging_configuration" "main" {
  log_destination_configs = [aws_kinesis_firehose_delivery_stream.waf_logs.arn]
  resource_arn            = aws_wafv2_web_acl.main.arn
}
```

---

## GuardDuty

```hcl
resource "aws_guardduty_detector" "main" {
  enable = true

  datasources {
    s3_logs {
      enable = true
    }
    kubernetes {
      audit_logs {
        enable = true
      }
    }
    malware_protection {
      scan_ec2_instance_with_findings {
        ebs_volumes {
          enable = true
        }
      }
    }
  }
}

# SNS notification for high severity findings
resource "aws_cloudwatch_event_rule" "guardduty_high" {
  name        = "guardduty-high-severity"
  description = "GuardDuty high severity findings"

  event_pattern = jsonencode({
    source      = ["aws.guardduty"]
    detail-type = ["GuardDuty Finding"]
    detail = {
      severity = [{ numeric = [">=", 7.0] }]
    }
  })
}

resource "aws_cloudwatch_event_target" "guardduty_sns" {
  rule      = aws_cloudwatch_event_rule.guardduty_high.name
  target_id = "GuardDutySNS"
  arn       = aws_sns_topic.security_alerts.arn
}
```

---

## Service Control Policies (SCPs)

SCPs are set at the AWS Organizations level — they constrain what even admin users can do in member accounts.

```hcl
resource "aws_organizations_policy" "deny_root_access" {
  name        = "DenyRootAccess"
  description = "Block all root user actions"
  type        = "SERVICE_CONTROL_POLICY"

  content = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Deny"
      Action    = "*"
      Resource  = "*"
      Condition = {
        StringLike = {
          "aws:PrincipalArn" = ["arn:aws:iam::*:root"]
        }
      }
    }]
  })
}

resource "aws_organizations_policy" "deny_region_leave" {
  name    = "DenyRegionRestrictions"
  type    = "SERVICE_CONTROL_POLICY"

  content = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect    = "Deny"
        Action    = ["*"]
        Resource  = "*"
        Condition = {
          StringNotEquals = {
            "aws:RequestedRegion" = ["us-west-2", "us-east-1"]
          }
        }
      },
      {
        Sid    = "AllowGlobalServices"
        Effect = "Allow"
        Action = [
          "iam:*",
          "sts:*",
          "cloudfront:*",
          "route53:*",
          "waf:*",
        ]
        Resource = "*"
      }
    ]
  })
}

resource "aws_organizations_policy_attachment" "deny_region" {
  policy_id = aws_organizations_policy.deny_region_leave.id
  target_id = aws_organizations_organizational_unit.prod.id
}
```

---

## Security Hub

```hcl
resource "aws_securityhub_account" "main" {}

resource "aws_securityhub_standards_subscription" "cis" {
  depends_on    = [aws_securityhub_account.main]
  standards_arn = "arn:aws:securityhub:::ruleset/cis-aws-foundations-benchmark/v/1.4.0"
}

resource "aws_securityhub_standards_subscription" "aws_foundational" {
  depends_on    = [aws_securityhub_account.main]
  standards_arn = "arn:aws:securityhub:us-west-2::standards/aws-foundational-security-best-practices/v/1.0.0"
}
```

---

## Interview questions

**Q: What is the difference between KMS CMK and an AWS managed key?**

AWS managed keys are created and managed by AWS on your behalf for specific services (e.g., `aws/s3`, `aws/rds`). You can't change the key policy, can't rotate manually, can't share across accounts. Customer-managed keys (CMK) you create — you control the key policy, can grant cross-account access, can rotate on a custom schedule, can use for multiple services. CMKs cost $1/month. Use CMKs whenever you need cross-account access, custom rotation, fine-grained access control, or audit of all key usage.

**Q: How do you prevent Terraform from storing secrets in state?**

You can't fully prevent it — if Terraform creates a resource with a secret attribute (RDS password, ElastiCache auth token), the value ends up in state. Mitigations: (1) Use `lifecycle { ignore_changes = [password] }` and set the secret externally after creation via AWS console or CLI. (2) Use `data "aws_secretsmanager_secret_version"` to read secrets from Secrets Manager instead of passing them as variables. (3) Encrypt state at rest (S3 SSE-KMS). (4) Restrict state file access via S3 bucket policy. (5) Mark sensitive variables and outputs.

**Q: What are SCPs and what can't they do?**

SCPs (Service Control Policies) are guardrails set at the AWS Organizations level. They define the maximum permissions any IAM principal in a member account can have — even the account root user. An SCP `Deny` overrides any IAM `Allow`. What SCPs can't do: they don't grant permissions (you still need IAM policies), they don't apply to the management (master) account, they don't affect service-linked roles, and they don't override IAM permission boundaries.

---

## My notes
<!-- Write your observations after running the examples -->
