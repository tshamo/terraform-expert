# 13 - Testing and Validation

Terratest, native Terraform tests, checkov, tfsec, and pre-commit.

---

## Native Terraform Tests (1.6+)

```hcl
# tests/vpc.tftest.hcl

# Setup
variables {
  environment = "test"
  vpc_cidr    = "10.99.0.0/16"
  region      = "us-west-2"
}

# Test: VPC created with correct CIDR
run "vpc_cidr_correct" {
  command = plan

  assert {
    condition     = aws_vpc.main.cidr_block == "10.99.0.0/16"
    error_message = "VPC CIDR does not match expected value"
  }
}

# Test: Correct number of subnets
run "subnet_count" {
  command = plan

  assert {
    condition     = length(aws_subnet.private) == 3
    error_message = "Expected 3 private subnets, got ${length(aws_subnet.private)}"
  }
}

# Test: Public subnets have map_public_ip_on_launch enabled
run "public_subnets_config" {
  command = plan

  assert {
    condition     = alltrue([for s in aws_subnet.public : s.map_public_ip_on_launch])
    error_message = "All public subnets must have map_public_ip_on_launch = true"
  }
}

# Full apply test (integration)
run "apply_and_validate" {
  command = apply

  assert {
    condition     = aws_vpc.main.id != ""
    error_message = "VPC ID should not be empty after apply"
  }
}
```

```bash
terraform test                   # run all .tftest.hcl files
terraform test -filter=tests/vpc.tftest.hcl
```

---

## Terratest (Go)

```go
// test/vpc_test.go
package test

import (
    "testing"
    "github.com/gruntwork-io/terratest/modules/terraform"
    "github.com/gruntwork-io/terratest/modules/aws"
    "github.com/stretchr/testify/assert"
    "github.com/stretchr/testify/require"
)

func TestVPCModule(t *testing.T) {
    t.Parallel()

    awsRegion := "us-west-2"

    terraformOptions := &terraform.Options{
        TerraformDir: "../modules/vpc",
        Vars: map[string]interface{}{
            "environment":     "test",
            "vpc_cidr":        "10.99.0.0/16",
            "region":          awsRegion,
            "az_count":        2,
        },
        EnvVars: map[string]string{
            "AWS_DEFAULT_REGION": awsRegion,
        },
    }

    // Destroy at end of test
    defer terraform.Destroy(t, terraformOptions)

    // Apply
    terraform.InitAndApply(t, terraformOptions)

    // Validate outputs
    vpcID := terraform.Output(t, terraformOptions, "vpc_id")
    assert.NotEmpty(t, vpcID)

    privateSubnetIDs := terraform.OutputList(t, terraformOptions, "private_subnet_ids")
    assert.Equal(t, 2, len(privateSubnetIDs))

    // Validate real AWS state
    vpc := aws.GetVpcById(t, vpcID, awsRegion)
    assert.Equal(t, "10.99.0.0/16", vpc.CidrBlock)
    assert.True(t, aws.IsVpcAvailable(t, vpcID, awsRegion))
}

func TestECSService(t *testing.T) {
    t.Parallel()

    terraformOptions := terraform.WithDefaultRetryableErrors(t, &terraform.Options{
        TerraformDir: "../modules/ecs",
        Vars: map[string]interface{}{
            "environment": "test",
            "image_tag":   "latest",
        },
    })

    defer terraform.Destroy(t, terraformOptions)
    terraform.InitAndApply(t, terraformOptions)

    serviceName := terraform.Output(t, terraformOptions, "service_name")
    clusterName := terraform.Output(t, terraformOptions, "cluster_name")

    // Wait for ECS service to be stable
    aws.WaitForEcsService(t, "us-west-2", clusterName, serviceName, 3, 10)

    // Verify desired count
    service := aws.GetEcsService(t, "us-west-2", clusterName, serviceName)
    require.Equal(t, int64(3), service.DesiredCount)
}
```

---

## checkov — policy-as-code

```bash
# Install
pip install checkov

# Scan a directory
checkov -d .

# Scan specific file
checkov -f main.tf

# Output as JSON (for CI)
checkov -d . -o json --output-file-path ./results

# Skip specific checks
checkov -d . --skip-check CKV_AWS_18,CKV_AWS_21

# Custom check directory
checkov -d . --external-checks-dir ./custom-checks
```

```python
# custom-checks/check_s3_lifecycle.py
from checkov.common.models.enums import CheckResult
from checkov.terraform.checks.resource.base_resource_check import BaseResourceCheck

class S3LifecycleCheck(BaseResourceCheck):
    def __init__(self):
        name = "Ensure S3 bucket has lifecycle configuration"
        id = "CKV_CUSTOM_S3_LIFECYCLE"
        supported_resources = ["aws_s3_bucket"]
        categories = ["GENERAL_SECURITY"]
        super().__init__(name=name, id=id, categories=categories,
                         supported_resources=supported_resources)

    def scan_resource_conf(self, conf):
        bucket_name = conf.get("bucket", ["unknown"])[0]
        # Check if a lifecycle resource exists for this bucket
        # In practice, check the full plan output
        return CheckResult.PASSED

check = S3LifecycleCheck()
```

---

## tfsec

```bash
# Install
brew install tfsec

# Run
tfsec .

# With custom severity threshold
tfsec . --minimum-severity HIGH

# Ignore a finding inline
resource "aws_s3_bucket" "logs" {
  bucket = "logs"
  # tfsec:ignore:aws-s3-enable-bucket-logging
}
```

---

## OPA (Open Policy Agent)

```rego
# policies/terraform/deny_public_s3.rego
package terraform.deny_public_s3

import future.keywords.contains
import future.keywords.if

deny contains msg if {
    r := input.resource_changes[_]
    r.type == "aws_s3_bucket_public_access_block"
    r.change.after.block_public_acls == false
    msg := sprintf("S3 bucket %s must block public ACLs", [r.address])
}

deny contains msg if {
    r := input.resource_changes[_]
    r.type == "aws_s3_bucket"
    not has_public_access_block(r.address)
    msg := sprintf("S3 bucket %s is missing public access block configuration", [r.address])
}

has_public_access_block(bucket_address) if {
    r := input.resource_changes[_]
    r.type == "aws_s3_bucket_public_access_block"
    r.change.after.bucket == bucket_address
}
```

```bash
# Generate plan JSON
terraform plan -out=tfplan
terraform show -json tfplan > plan.json

# Evaluate with OPA
opa eval -d policies/ -i plan.json "data.terraform.deny_public_s3.deny"
```

---

## pre-commit hooks

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/antonbabenko/pre-commit-terraform
    rev: v1.86.0
    hooks:
      - id: terraform_fmt
      - id: terraform_validate
      - id: terraform_docs
        args:
          - --args=--output-file=README.md
          - --args=--output-mode=replace
      - id: terraform_tflint
        args:
          - --args=--only=terraform_deprecated_interpolation
          - --args=--only=terraform_unused_declarations
      - id: terraform_checkov
        args:
          - --args=--skip-check CKV_AWS_144,CKV_AWS_18
      - id: terraform_tfsec

  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.5.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-json
      - id: detect-private-key
      - id: no-commit-to-branch
        args: [--branch, main, --branch, master]
```

```bash
pre-commit install           # install hooks
pre-commit run --all-files   # run on all files manually
pre-commit autoupdate        # update to latest versions
```

---

## tflint

```hcl
# .tflint.hcl
plugin "aws" {
  enabled = true
  version = "0.27.0"
  source  = "github.com/terraform-linters/tflint-ruleset-aws"
}

rule "terraform_unused_declarations" {
  enabled = true
}

rule "terraform_deprecated_interpolation" {
  enabled = true
}

rule "aws_instance_invalid_type" {
  enabled = true
}

rule "aws_instance_previous_type" {
  enabled = true
}
```

---

## Interview questions

**Q: How do you test Terraform modules?**

Three levels: (1) Static analysis — `terraform validate`, `tflint`, `checkov`, `tfsec`. Fast, no AWS calls. Catches syntax errors, deprecated patterns, security misconfigurations. (2) Native Terraform tests (`.tftest.hcl`) — assert on plan output or real apply. Good for module contract testing. (3) Terratest (Go) — full integration tests that apply real infrastructure, validate real AWS state, then destroy. Expensive in time and cost, but the only true end-to-end validation. Run static analysis in every PR, integration tests nightly or on tagged releases.

**Q: What does checkov check for that tfsec misses, or vice versa?**

Both overlap significantly on OWASP-style infrastructure security (S3 public access, unencrypted volumes, security group rules). checkov is broader — it checks Kubernetes manifests, Dockerfiles, CloudFormation, Helm charts, ARM templates, not just Terraform. It also has a large community rule set and supports custom Python checks. tfsec is Terraform-focused but has better inline ignore annotations and is faster. Most teams run both — checkov for breadth, tfsec for Terraform-specific depth.

---

## My notes
<!-- Write your observations after running the examples -->
