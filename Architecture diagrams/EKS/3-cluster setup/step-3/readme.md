## 1. How to Read Step 3 (3 Core Parts)

Now that your VPC and Subnets exist (Step 2), you build the **EKS Cluster** inside them.

### Part 1: AWS Managed Control Plane *(Top Left)*

- **What it is:** The Kubernetes brain (`kube-apiserver`, `etcd`, `kube-scheduler`, `kube-controller-manager`).
- **Who manages it:** **AWS** runs it inside an AWS-managed VPC across multiple AZs, handling backups, patching, and high availability for you.
- **Production Best Practice:** Set `cluster_endpoint_private_access = true` and `cluster_endpoint_public_access = false` so the Kubernetes API is never exposed to the public internet (you connect via Corporate VPN or SSM Jump Box).

### Part 2: EKS Managed Node Groups *(Bottom Left)*

- **What it is:** Your actual **EC2 Worker Nodes** running inside your **Private App Subnets** across **AZ-A, AZ-B, and AZ-C**.
- **Why Managed Node Groups (or Karpenter) instead of Self-Managed EC2s?** AWS automatically handles node provisioning, Auto Scaling (`min: 3`, `desired: 6`, `max: 12`), and **graceful rolling AMI upgrades** (`cordon → drain → terminate`) with zero manual work.

### Part 3: OIDC & IRSA — Pod-Level IAM Without Access Keys *(Right Side)*

This is one of the **most asked Round 2 EKS security questions:** *"How does a Spring Boot pod read a secret from AWS Secrets Manager or upload a file to S3 without hardcoding AWS Access Keys?"*

- **The Problem:** If you attach an IAM Role to the **EC2 Worker Node**, *every* pod on that node gets those permissions (violating least privilege).
- **The Solution — IRSA (IAM Roles for Service Accounts):**
  1. **Enable OIDC Provider** on your EKS cluster in Terraform.
  2. **Create a dedicated IAM Role** (e.g., `order-service-role`) with a Trust Policy that trusts your EKS OIDC Provider and allows **only** `system:serviceaccount:prod:order-sa`.
  3. **Annotate the Kubernetes `ServiceAccount`** with that IAM Role ARN (`eks.amazonaws.com/role-arn`).
  4. **At runtime:** When the Order Pod starts, Kubernetes injects a short-lived **OIDC JWT token**. The AWS SDK inside Spring Boot automatically exchanges that token with **AWS STS** for temporary credentials—**zero static keys, and only the Order Pod gets that permission.** *(Note: AWS also offers **EKS Pod Identity**, a newer, simpler alternative to IRSA—mentioning both in an interview is a big plus!)*

---

## 2. Exact Terraform Code (`environments/prod/eks.tf`)

Just like the VPC in Step 2, production teams use the official `terraform-aws-modules/eks/aws` module:

```hcl
module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "~> 20.0"

  cluster_name    = "prod-eks-cluster"
  cluster_version = "1.31"

  # Connect EKS to the VPC & Private App Subnets created in Step 2
  vpc_id     = module.vpc.vpc_id
  subnet_ids = module.vpc.private_subnets

  # Production Security: Private API endpoint only (access via VPN / Jump Box)
  cluster_endpoint_private_access = true
  cluster_endpoint_public_access  = false

  # Enable OIDC Provider — REQUIRED for IRSA!
  enable_irsa = true

  # Managed Worker Nodes spread across all 3 Private App Subnets (AZ-A, B, C)
  eks_managed_node_groups = {
    app_nodes = {
      instance_types = ["m6i.large"]
      min_size       = 3
      desired_size   = 6
      max_size       = 12
    }
  }
}
```

### Connecting the Pod to the IAM Role *(Kubernetes `ServiceAccount` YAML)*

In your microservice's Helm chart, you attach the IAM Role to the pod's `ServiceAccount`:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: order-sa
  namespace: prod
  annotations:
    # Links this Kubernetes ServiceAccount to the AWS IAM Role via IRSA
    [eks.amazonaws.com/role-arn](https://eks.amazonaws.com/role-arn): arn:aws:iam::777788889999:role/order-service-role
```

Then in your `Deployment` YAML, you simply add `serviceAccountName: order-sa` under `spec.template.spec`.

---

## 3. Top 3 Round 2 Troubleshooting Questions on Step 3

| Interviewer's Question | Your Exact Real-World Answer |
| :--- | :--- |
| **"Your Spring Boot pod uses IRSA to read from S3 / Secrets Manager, but it's throwing `AccessDenied`. How do you troubleshoot?"** | Check **3 exact places:** (1) Run `kubectl describe sa order-sa -n prod` to verify the `eks.amazonaws.com/role-arn` annotation has no typo; (2) Check the **IAM Role Trust Policy** in AWS to confirm the OIDC URL and `sub` condition (`system:serviceaccount:prod:order-sa`) match the exact namespace and ServiceAccount name; (3) Check the attached **IAM Permission Policy** to ensure the action (`secretsmanager:GetSecretValue` or `s3:GetObject`) is allowed on that resource ARN. |
| **"You created an EKS Managed Node Group, but `kubectl get nodes` shows `No resources found` (worker nodes failed to join the cluster). Why?"** | The #1 cause in Private Subnets is **no outbound route to the EKS API / AWS services** (missing NAT Gateway or VPC Endpoints). The #2 cause is the **Node IAM Role** missing one of the 3 mandatory AWS managed policies (`AmazonEKSWorkerNodePolicy`, `AmazonEKS_CNI_Policy`, `AmazonEC2ContainerRegistryReadOnly`). Check EC2 system logs or SSM into the node and run `journalctl -u kubelet`. |
| **"A new DevOps engineer runs `kubectl get pods` on the EKS cluster and gets `error: You must be logged in to the server (Unauthorized)`. How do you fix it?"** | Their AWS IAM Role/User is not mapped to Kubernetes RBAC. In modern EKS, I add an **EKS Access Entry** (or in older clusters, update the `aws-auth` ConfigMap in `kube-system`) mapping their IAM Role ARN to the appropriate Kubernetes RBAC policy (e.g., `AmazonEKSViewPolicy` for read-only or `AmazonEKSClusterAdminPolicy` for admins). |

---

## 4. Spoken 30-Second Round 2 Summary

> "In Step 3, we provision the **Amazon EKS Cluster** using the official Terraform EKS module inside our Private App Subnets across 3 Availability Zones. We lock down the **Managed Control Plane** to a private-only endpoint, run **Managed Node Groups** for automatic Multi-AZ scaling and rolling upgrades, and enable the **OIDC Provider** so every microservice uses **IRSA (IAM Roles for Service Accounts)**—giving each pod least-privilege, temporary AWS credentials for Secrets Manager or S3 with zero hardcoded access keys."