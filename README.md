# Terraform Expert Learning Path

From writing your first `.tf` file to designing production multi-account AWS infrastructure. Every module has a `notes.md` with deep explanations and runnable examples.

---

## Progress Tracker

| Module | Status | Topic |
|---|---|---|
| 01 - Core Concepts | [ ] | HCL syntax, resources, plan/apply/destroy lifecycle |
| 02 - Providers and State | [ ] | Provider config, state backends, locking, remote state |
| 03 - Variables, Outputs, Locals | [ ] | Input variables, outputs, locals, expressions, functions |
| 04 - Modules | [ ] | Module structure, registry, versioning, composition |
| 05 - Workspaces and Environments | [ ] | Workspaces, per-env config, directory structures |
| 06 - AWS Foundations | [ ] | VPC, subnets, routing, security groups, IAM |
| 07 - AWS Compute | [ ] | EC2, ASG, Launch Templates, ALB, ECS, Lambda |
| 08 - AWS Networking | [ ] | Multi-VPC, VPC peering, Transit Gateway, Route53, CloudFront |
| 09 - AWS Storage | [ ] | S3, EBS, EFS, RDS, ElastiCache |
| 10 - AWS Security | [ ] | KMS, Secrets Manager, WAF, GuardDuty, SCPs |
| 11 - AWS EKS | [ ] | EKS cluster, node groups, IRSA, Karpenter, add-ons |
| 12 - Advanced Patterns | [ ] | Dynamic blocks, for_each, count, meta-arguments, depends_on |
| 13 - Testing and Validation | [ ] | Terratest, checkov, tfsec, OPA, pre-commit |
| 14 - CI/CD and Automation | [ ] | Atlantis, GitHub Actions, Terraform Cloud, drift detection |
| 15 - Best Practices | [ ] | DRY patterns, Terragrunt, repo structure, team workflows |
| Scenarios | [ ] | Real-world multi-account architecture challenges |

---

## Setup

```bash
# Install Terraform
brew tap hashicorp/tap
brew install hashicorp/tap/terraform

# Install useful tools
brew install tflint          # linter
brew install tfsec           # security scanner
brew install terragrunt      # DRY wrapper
brew install checkov         # policy scanner
pip install pre-commit

# Verify
terraform --version
```

---

## Certification Path

### HashiCorp Certified: Terraform Associate (003)

**The standard Terraform certification. Validates core concepts through modules 01–05 + 12.**

```
Exam format:   57 questions, 60 minutes, multiple choice
Passing score: ~70%
Validity:      2 years
Cost:          $70.50 USD
```

Topics covered:
- Understand IaC concepts
- Terraform purpose and workflow
- State management
- Terraform Cloud and Enterprise features
- Modules and the registry
- Core workflow (init, plan, apply, destroy)
- Variables and outputs

**Study resources:**
- HashiCorp's official study guide (developer.hashicorp.com/terraform/tutorials/certification-003)
- Pluralsight: "Terraform: Getting Started" + "Deep Dive - Terraform"
- Ned Bellavance's unofficial cert guide on Leanpub
- killer.sh simulator (Terraform version)

### HashiCorp Certified: Terraform Authoring and Operations Professional

**Advanced cert — released 2024. Validates production-level usage.**

Covers modules 04–15:
- Complex module design
- Multi-environment strategies
- State management at scale
- CI/CD integration
- Governance and compliance

### Recommended order

```
Terraform Associate (003)
         ↓
Terraform Professional
         ↓
AWS Solutions Architect Associate  (validates the AWS side of modules 06–11)
         ↓
AWS DevOps Professional            (CI/CD, automation, infrastructure as code)
```

---

## Learning Resources

### YouTube

| Channel | What to watch |
|---|---|
| **HashiCorp** | Official tutorials playlist |
| **Ned in the Cloud** | CKA prep, Terraform deep dives |
| **Anton Babenko** | Module design, Terragrunt, best practices |
| **TechWorld with Nana** | Terraform crash course |
| **Cloud with Chris** | AWS + Terraform real-world projects |

### Pluralsight

| Course | Maps to |
|---|---|
| Terraform: Getting Started (Ned Bellavance) | Modules 01–03 |
| Deep Dive - Terraform (Ned Bellavance) | Modules 04–05, 12 |
| Terraform on AWS (Richard Bullington-McGuire) | Modules 06–11 |
| Terraform Testing and Security | Module 13 |
| Terraform CI/CD | Module 14 |

### Books

- **Terraform: Up & Running** (Brikman) — the definitive book, covers 80% of this repo
- **The Terraform Best Practices Guide** (Anton Babenko) — free online
- **Infrastructure as Code** (Kief Morris) — concepts-first, tool-agnostic

---

## Key mental model

```
Terraform is a DECLARATIVE system.
You describe the desired state.
Terraform figures out how to get there.

You do NOT write:
  "Create a VPC, then create a subnet in it, then create an EC2"

You write:
  "I want a VPC. I want a subnet in that VPC. I want an EC2 in that subnet."

Terraform builds the dependency graph and executes in the right order.
```
