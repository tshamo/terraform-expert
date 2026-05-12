# 14 - CI/CD and Automation

GitHub Actions, Atlantis, Terraform Cloud, and drift detection.

---

## GitHub Actions workflow

```yaml
# .github/workflows/terraform.yml
name: Terraform

on:
  push:
    branches: [main]
    paths: ["infra/**"]
  pull_request:
    branches: [main]
    paths: ["infra/**"]

permissions:
  id-token: write        # for OIDC auth to AWS
  contents: read
  pull-requests: write   # for PR comments

env:
  TF_VERSION: "1.6.6"
  AWS_REGION: "us-west-2"
  WORKING_DIR: "infra/environments/prod"

jobs:
  plan:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ${{ env.WORKING_DIR }}

    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS credentials (OIDC)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::${{ vars.AWS_ACCOUNT_ID }}:role/GitHubActionsRole
          aws-region: ${{ env.AWS_REGION }}

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: ${{ env.TF_VERSION }}

      - name: Terraform fmt check
        run: terraform fmt -check -recursive

      - name: Terraform init
        run: terraform init -backend-config="key=${{ env.WORKING_DIR }}/terraform.tfstate"

      - name: Terraform validate
        run: terraform validate

      - name: Run tfsec
        uses: aquasecurity/tfsec-action@v1.0.0
        with:
          working_directory: ${{ env.WORKING_DIR }}

      - name: Run checkov
        uses: bridgecrewio/checkov-action@master
        with:
          directory: ${{ env.WORKING_DIR }}
          skip_check: "CKV_AWS_144"

      - name: Terraform plan
        id: plan
        run: |
          terraform plan -out=tfplan -detailed-exitcode \
            -var-file=prod.tfvars 2>&1 | tee plan-output.txt
          echo "exitcode=$?" >> $GITHUB_OUTPUT
        continue-on-error: true

      - name: Post plan to PR
        uses: actions/github-script@v7
        if: github.event_name == 'pull_request'
        with:
          script: |
            const fs = require('fs');
            const plan = fs.readFileSync('${{ env.WORKING_DIR }}/plan-output.txt', 'utf8');
            const maxLength = 65000;
            const truncated = plan.length > maxLength
              ? plan.substring(0, maxLength) + '\n... truncated'
              : plan;
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: `## Terraform Plan\n\`\`\`\n${truncated}\n\`\`\``
            });

      - name: Upload plan
        uses: actions/upload-artifact@v4
        with:
          name: tfplan
          path: ${{ env.WORKING_DIR }}/tfplan
          retention-days: 7

      - name: Fail if plan errored
        if: steps.plan.outputs.exitcode == '1'
        run: exit 1

  apply:
    runs-on: ubuntu-latest
    needs: plan
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    environment: prod   # requires manual approval
    defaults:
      run:
        working-directory: ${{ env.WORKING_DIR }}

    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS credentials (OIDC)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::${{ vars.AWS_ACCOUNT_ID }}:role/GitHubActionsRole
          aws-region: ${{ env.AWS_REGION }}

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: ${{ env.TF_VERSION }}

      - name: Terraform init
        run: terraform init -backend-config="key=${{ env.WORKING_DIR }}/terraform.tfstate"

      - name: Download plan
        uses: actions/download-artifact@v4
        with:
          name: tfplan
          path: ${{ env.WORKING_DIR }}

      - name: Terraform apply
        run: terraform apply -auto-approve tfplan
```

---

## AWS OIDC for GitHub Actions (no long-lived keys)

```hcl
# IAM role for GitHub Actions
data "aws_iam_policy_document" "github_actions_assume" {
  statement {
    effect  = "Allow"
    actions = ["sts:AssumeRoleWithWebIdentity"]

    principals {
      type        = "Federated"
      identifiers = [aws_iam_openid_connect_provider.github.arn]
    }

    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:aud"
      values   = ["sts.amazonaws.com"]
    }

    condition {
      test     = "StringLike"
      variable = "token.actions.githubusercontent.com:sub"
      values   = ["repo:my-org/my-repo:*"]
    }
  }
}

resource "aws_iam_openid_connect_provider" "github" {
  url             = "https://token.actions.githubusercontent.com"
  client_id_list  = ["sts.amazonaws.com"]
  thumbprint_list = ["6938fd4d98bab03faadb97b34396831e3780aea1"]
}

resource "aws_iam_role" "github_actions" {
  name               = "GitHubActionsRole"
  assume_role_policy = data.aws_iam_policy_document.github_actions_assume.json
}

resource "aws_iam_role_policy_attachment" "github_actions_terraform" {
  role       = aws_iam_role.github_actions.name
  policy_arn = aws_iam_policy.terraform_permissions.arn
}
```

---

## Atlantis

Atlantis is a self-hosted GitOps tool for Terraform — runs `plan` on PRs and `apply` on merge approval comments.

```yaml
# atlantis.yaml
version: 3
automerge: false
delete_source_branch_on_merge: false

projects:
  - name: prod-vpc
    dir: infra/environments/prod/vpc
    workspace: default
    terraform_version: v1.6.6
    autoplan:
      when_modified: ["**/*.tf", "**/*.tfvars"]
      enabled: true
    apply_requirements:
      - approved
      - mergeable

  - name: prod-eks
    dir: infra/environments/prod/eks
    workspace: default
    depends_on: ["prod-vpc"]
    apply_requirements:
      - approved

# In PR comments:
# atlantis plan -p prod-vpc        — trigger plan
# atlantis apply -p prod-vpc       — apply after approval
# atlantis plan -- -var-file=override.tfvars  — pass extra flags
```

```hcl
# Atlantis server config (server-side)
repos:
  - id: "github.com/my-org/infra"
    allow_custom_workflows: false
    allowed_overrides: ["workflow"]
    apply_requirements: ["approved", "mergeable"]

workflows:
  default:
    plan:
      steps:
        - env:
            name: TF_VAR_github_token
            command: "echo ${GITHUB_TOKEN}"
        - init
        - plan:
            extra_args: ["-var-file=common.tfvars"]
    apply:
      steps:
        - apply
```

---

## Drift detection

```yaml
# .github/workflows/drift-detection.yml
name: Drift Detection

on:
  schedule:
    - cron: "0 6 * * *"   # 6 AM UTC daily

jobs:
  drift:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        environment: [prod, staging]

    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::${{ vars[format('{0}_AWS_ACCOUNT_ID', matrix.environment)] }}:role/TerraformReadOnly
          aws-region: us-west-2

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: 1.6.6

      - name: Init
        run: terraform init
        working-directory: infra/environments/${{ matrix.environment }}

      - name: Plan (detect drift)
        id: plan
        run: |
          terraform plan -detailed-exitcode -refresh=true 2>&1 | tee /tmp/plan.txt
          echo "exitcode=$?" >> $GITHUB_OUTPUT
        working-directory: infra/environments/${{ matrix.environment }}
        continue-on-error: true

      - name: Alert on drift
        if: steps.plan.outputs.exitcode == '2'
        uses: slackapi/slack-github-action@v1
        with:
          payload: |
            {
              "text": "⚠️ Terraform drift detected in *${{ matrix.environment }}*!\nRun: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
            }
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
```

---

## Terraform Cloud

```hcl
# terraform.tf
terraform {
  cloud {
    organization = "my-company"

    workspaces {
      name = "prod-vpc"
    }
  }
}
```

```bash
# Login
terraform login

# Migrate local state to TF Cloud
terraform init -migrate-state

# Set workspace variables
# In TF Cloud UI or via API
```

```python
# Terraform Cloud API — create run programmatically
import requests

headers = {
    "Authorization": f"Bearer {TFC_TOKEN}",
    "Content-Type": "application/vnd.api+json",
}

# Trigger a plan
requests.post(
    "https://app.terraform.io/api/v2/runs",
    headers=headers,
    json={
        "data": {
            "type": "runs",
            "attributes": {
                "is-destroy": False,
                "message": "Triggered by CI",
            },
            "relationships": {
                "workspace": {
                    "data": {"type": "workspaces", "id": workspace_id}
                }
            },
        }
    }
)
```

---

## Interview questions

**Q: How do you prevent engineers from running `terraform apply` locally on production?**

Use remote backends (Terraform Cloud or Atlantis) as the only apply path. The state backend credentials are not distributed to individual engineers — only CI/CD roles have `s3:GetObject/PutObject` and `dynamodb:PutItem` on the state resources. Engineers can run `terraform plan` locally with read-only AWS credentials (no write permissions), but `apply` fails at the API call level. Atlantis enforces PR approval before apply. TF Cloud requires workspace-level permissions.

**Q: What is the difference between Atlantis and Terraform Cloud?**

Atlantis: self-hosted, open source, runs in your own infrastructure (Kubernetes, EC2). Full control over execution environment. Free. Integrates with GitHub/GitLab/Bitbucket via webhooks. Terraform Cloud / HCP Terraform: SaaS, managed by HashiCorp. Built-in SSO, audit logging, cost estimation, Sentinel policies, private module registry. Free tier available, paid for scale. Choose Atlantis for control and cost; choose TF Cloud for managed operations and built-in governance.

**Q: How do you handle secrets in GitHub Actions for Terraform?**

Best approach: use OIDC to assume an AWS IAM role — no secret stored in GitHub at all. The GitHub Actions OIDC provider issues a JWT, AWS STS validates it and returns temporary credentials. For non-AWS secrets (database passwords, API keys), use GitHub Actions encrypted secrets stored in the repo/org, injected as env vars at runtime. Never store them in .tfvars files in the repo. For very sensitive secrets, pull from AWS Secrets Manager inside the workflow using the OIDC role.

---

## My notes
<!-- Write your observations after running the examples -->
