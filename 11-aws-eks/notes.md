# 11 - AWS EKS

EKS cluster, managed node groups, IRSA, Karpenter, and cluster add-ons.

---

## EKS Cluster

```hcl
module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "~> 20.0"

  cluster_name    = "${var.environment}-eks"
  cluster_version = "1.29"

  vpc_id                   = module.vpc.vpc_id
  subnet_ids               = module.vpc.private_subnets
  control_plane_subnet_ids = module.vpc.private_subnets

  cluster_endpoint_public_access       = true
  cluster_endpoint_private_access      = true
  cluster_endpoint_public_access_cidrs = var.allowed_cidr_blocks

  cluster_addons = {
    coredns = {
      most_recent = true
    }
    kube-proxy = {
      most_recent = true
    }
    vpc-cni = {
      most_recent    = true
      before_compute = true   # must be installed before nodes join
      configuration_values = jsonencode({
        env = {
          ENABLE_PREFIX_DELEGATION = "true"   # more IPs per node
          WARM_PREFIX_TARGET       = "1"
        }
      })
    }
    aws-ebs-csi-driver = {
      most_recent              = true
      service_account_role_arn = module.ebs_csi_irsa.iam_role_arn
    }
  }

  eks_managed_node_groups = {
    system = {
      name           = "system"
      instance_types = ["m5.large"]
      min_size       = 2
      max_size       = 4
      desired_size   = 2

      labels = {
        role = "system"
      }

      taints = [{
        key    = "CriticalAddonsOnly"
        value  = "true"
        effect = "NO_SCHEDULE"
      }]
    }

    app = {
      name           = "app"
      instance_types = ["m5.xlarge", "m5.2xlarge"]
      capacity_type  = "SPOT"
      min_size       = 2
      max_size       = 20
      desired_size   = 3

      block_device_mappings = {
        xvda = {
          device_name = "/dev/xvda"
          ebs = {
            volume_size           = 50
            volume_type           = "gp3"
            encrypted             = true
            kms_key_id            = module.ebs_kms.key_arn
            delete_on_termination = true
          }
        }
      }
    }
  }

  access_entries = {
    admin = {
      kubernetes_groups = []
      principal_arn     = "arn:aws:iam::${data.aws_caller_identity.current.account_id}:role/AdminRole"

      policy_associations = {
        cluster_admin = {
          policy_arn = "arn:aws:eks::aws:cluster-access-policy/AmazonEKSClusterAdminPolicy"
          access_scope = {
            type = "cluster"
          }
        }
      }
    }
  }
}
```

---

## IRSA — IAM Roles for Service Accounts

IRSA lets pods assume IAM roles without instance-level credentials.

```hcl
# Get the OIDC issuer from the cluster
data "aws_eks_cluster" "main" {
  name = module.eks.cluster_name
}

# Create OIDC provider
resource "aws_iam_openid_connect_provider" "eks" {
  client_id_list  = ["sts.amazonaws.com"]
  thumbprint_list = [data.tls_certificate.eks.certificates[0].sha1_fingerprint]
  url             = data.aws_eks_cluster.main.identity[0].oidc[0].issuer
}

# IAM role for a specific ServiceAccount
module "app_irsa" {
  source  = "terraform-aws-modules/iam/aws//modules/iam-role-for-service-accounts-eks"
  version = "~> 5.0"

  role_name = "app-role"

  oidc_providers = {
    main = {
      provider_arn               = aws_iam_openid_connect_provider.eks.arn
      namespace_service_accounts = ["default:app-service-account"]
    }
  }

  role_policy_arns = {
    s3 = aws_iam_policy.app_s3.arn
  }
}

# Kubernetes ServiceAccount that the pod uses
resource "kubernetes_service_account" "app" {
  metadata {
    name      = "app-service-account"
    namespace = "default"
    annotations = {
      "eks.amazonaws.com/role-arn" = module.app_irsa.iam_role_arn
    }
  }
}
```

```yaml
# Pod spec uses the ServiceAccount
spec:
  serviceAccountName: app-service-account
  containers:
    - name: app
      image: my-app:latest
      # Pod automatically gets AWS credentials via projected token
      # No access keys needed
```

---

## EBS CSI Driver IRSA

```hcl
module "ebs_csi_irsa" {
  source  = "terraform-aws-modules/iam/aws//modules/iam-role-for-service-accounts-eks"
  version = "~> 5.0"

  role_name             = "ebs-csi-driver"
  attach_ebs_csi_policy = true

  oidc_providers = {
    main = {
      provider_arn               = aws_iam_openid_connect_provider.eks.arn
      namespace_service_accounts = ["kube-system:ebs-csi-controller-sa"]
    }
  }
}
```

---

## Karpenter

Karpenter is the AWS-native node autoscaler — provisions the cheapest nodes that fit pending pods instantly (no ASG delays).

```hcl
module "karpenter" {
  source  = "terraform-aws-modules/eks/aws//modules/karpenter"
  version = "~> 20.0"

  cluster_name           = module.eks.cluster_name
  irsa_oidc_provider_arn = aws_iam_openid_connect_provider.eks.arn

  enable_pod_identity             = true
  create_pod_identity_association = true

  node_iam_role_additional_policies = {
    AmazonSSMManagedInstanceCore = "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"
  }
}

# Karpenter EC2NodeClass — define node OS/networking
resource "kubectl_manifest" "karpenter_node_class" {
  yaml_body = <<-YAML
    apiVersion: karpenter.k8s.aws/v1beta1
    kind: EC2NodeClass
    metadata:
      name: default
    spec:
      amiFamily: AL2
      role: "${module.karpenter.node_iam_role_name}"
      subnetSelectorTerms:
        - tags:
            karpenter.sh/discovery: "${module.eks.cluster_name}"
      securityGroupSelectorTerms:
        - tags:
            karpenter.sh/discovery: "${module.eks.cluster_name}"
      blockDeviceMappings:
        - deviceName: /dev/xvda
          ebs:
            volumeSize: 50Gi
            volumeType: gp3
            encrypted: true
  YAML
}

# Karpenter NodePool — define provisioning constraints
resource "kubectl_manifest" "karpenter_node_pool" {
  yaml_body = <<-YAML
    apiVersion: karpenter.sh/v1beta1
    kind: NodePool
    metadata:
      name: default
    spec:
      template:
        spec:
          nodeClassRef:
            apiVersion: karpenter.k8s.aws/v1beta1
            kind: EC2NodeClass
            name: default
          requirements:
            - key: kubernetes.io/arch
              operator: In
              values: ["amd64"]
            - key: karpenter.sh/capacity-type
              operator: In
              values: ["spot", "on-demand"]
            - key: karpenter.k8s.aws/instance-category
              operator: In
              values: ["c", "m", "r"]
            - key: karpenter.k8s.aws/instance-generation
              operator: Gt
              values: ["2"]
      limits:
        cpu: 200
        memory: 400Gi
      disruption:
        consolidationPolicy: WhenUnderutilized
        expireAfter: 720h   # replace nodes every 30 days
  YAML
}
```

---

## Helm releases with Terraform

```hcl
provider "helm" {
  kubernetes {
    host                   = module.eks.cluster_endpoint
    cluster_ca_certificate = base64decode(module.eks.cluster_certificate_authority_data)
    token                  = data.aws_eks_cluster_auth.main.token
  }
}

resource "helm_release" "karpenter" {
  namespace        = "kube-system"
  name             = "karpenter"
  repository       = "oci://public.ecr.aws/karpenter"
  chart            = "karpenter"
  version          = "v0.33.1"
  create_namespace = true

  set {
    name  = "settings.clusterName"
    value = module.eks.cluster_name
  }

  set {
    name  = "settings.interruptionQueue"
    value = module.karpenter.queue_name
  }

  set {
    name  = "serviceAccount.annotations.eks\\.amazonaws\\.com/role-arn"
    value = module.karpenter.iam_role_arn
  }
}

resource "helm_release" "cluster_autoscaler" {
  name       = "cluster-autoscaler"
  repository = "https://kubernetes.github.io/autoscaler"
  chart      = "cluster-autoscaler"
  namespace  = "kube-system"
  version    = "9.29.0"

  set {
    name  = "autoDiscovery.clusterName"
    value = module.eks.cluster_name
  }

  set {
    name  = "awsRegion"
    value = var.region
  }

  set {
    name  = "rbac.serviceAccount.annotations.eks\\.amazonaws\\.com/role-arn"
    value = module.cluster_autoscaler_irsa.iam_role_arn
  }
}
```

---

## Interview questions

**Q: What is IRSA and why is it better than instance IAM roles?**

IRSA (IAM Roles for Service Accounts) lets individual Kubernetes pods assume specific IAM roles, scoped to a single ServiceAccount. Instance-level roles give every pod on a node the same AWS permissions — if one pod is compromised, all its permissions are available. IRSA uses OIDC federation: EKS mints a projected token for each pod, AWS STS validates it against the OIDC provider, and returns temporary credentials for the specific role. Least-privilege per pod. Works for cross-account too.

**Q: What is the difference between Karpenter and Cluster Autoscaler?**

Cluster Autoscaler: scales existing ASG node groups up/down. Each group has a fixed instance type. Scale-up takes 2-3 minutes (ASG launch + node join). Must pre-configure multiple ASGs for mixed instance types. Karpenter: provisions individual EC2 instances directly (no ASG), selects the cheapest fitting instance type from a pool, and provisions in ~30-60 seconds. Consolidates underutilized nodes proactively. Karpenter is generally faster, cheaper, and more flexible — it's the recommended approach for new EKS deployments.

**Q: How does the EKS cluster access model work in Terraform?**

EKS 1.29+ uses access entries instead of the legacy `aws-auth` ConfigMap. An access entry maps an IAM principal (role or user ARN) to Kubernetes permissions via an access policy (AmazonEKSClusterAdminPolicy, AmazonEKSViewPolicy, etc.) or a Kubernetes group. Terraform's `aws_eks_access_entry` + `aws_eks_access_policy_association` resources manage this. The cluster creator automatically gets admin — don't manage that entry via Terraform or you'll lose access if the role changes.

---

## My notes
<!-- Write your observations after running the examples -->
