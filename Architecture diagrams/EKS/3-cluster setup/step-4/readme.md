## 1. How to Read Step 4 *(Why a Fresh EKS Cluster Needs "Plumbing")*

When Terraform finishes Step 3, your EKS cluster is like an **empty house with no electricity or water**. It cannot create Load Balancers, cannot autoscale pods, and cannot read passwords from AWS Secrets Manager.

In Step 4, you install **two groups of add-ons**:

### Group 1: AWS EKS Managed Add-ons *(Built-in Core Networking)*

You enable these directly inside your Terraform `eks` module, and **AWS handles their patching and upgrades**:

- **VPC CNI:** Assigns a real AWS VPC private IP address to every single pod.
- **CoreDNS:** Internal cluster DNS—when `order-service` calls `http://payment-svc`, CoreDNS resolves `payment-svc` to its ClusterIP.
- **kube-proxy:** Maintains network rules (`iptables`/`IPVS`) on every worker node so Services can route traffic to Pods.

### Group 2: Helm-Installed Platform Add-ons *(Installed via Terraform `helm_release` or ArgoCD)*

- **AWS Load Balancer Controller *(uses IRSA)*:** Watches your Kubernetes Ingress YAML and automatically creates/updates the **AWS ALB** and **Target Groups**.
- **Metrics Server:** Collects live CPU and Memory usage from every pod/node. **Without this, `kubectl top pods` and HPA (Horizontal Pod Autoscaler) will NOT work.**
- **External Secrets Operator (ESO) *(uses IRSA)*:** Connects to **AWS Secrets Manager**, pulls your RDS database password securely, and automatically creates/updates a native **Kubernetes `Secret`** that your Spring Boot pods read as environment variables. *(Zero passwords stored in Git!)*

---

## 2. Exact Code Snippets *(Where & How You Configure Them)*

### A. Managed Add-ons in Terraform (`environments/prod/eks.tf`)

Inside the same `module "eks"` block from Step 3, you add `cluster_addons`:

```hcl
  cluster_addons = {
    coredns    = { most_recent = true }
    kube-proxy = { most_recent = true }
    vpc-cni    = { most_recent = true }
  }
```

### B. Installing Platform Add-ons via Helm *(or Terraform `helm_release`)*

In production, you install these via **Terraform `helm_release`** or **ArgoCD** so all 3 clusters (Dev, Staging, Prod) get the exact same versions:

```hcl
# Example: Installing AWS Load Balancer Controller via Terraform Helm Provider
resource "helm_release" "aws_load_balancer_controller" {
  name       = "aws-load-balancer-controller"
  repository = "[https://aws.github.io/eks-charts](https://aws.github.io/eks-charts)"
  chart      = "aws-load-balancer-controller"
  namespace  = "kube-system"

  set {
    name  = "clusterName"
    value = module.eks.cluster_name
  }
  set {
    name  = "serviceAccount.annotations.eks\\.amazonaws\\.com/role-arn"
    value = aws_iam_role.alb_controller_irsa.arn   # IRSA Role from Step 3
  }
}
```

*(You install `metrics-server` and `external-secrets` using the exact same `helm_release` pattern.)*

### C. Syncing RDS Password from AWS Secrets Manager (`ExternalSecret` YAML)

Instead of committing a Kubernetes `Secret` YAML with a hardcoded password to Git, you commit this safe **`ExternalSecret`** YAML:

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: rds-db-credentials
  namespace: prod
spec:
  refreshInterval: 1h                    # Auto-checks AWS Secrets Manager every hour
  secretStoreRef:
    name: aws-secretsmanager-store       # Uses ESO's IRSA Role
    kind: ClusterSecretStore
  target:
    name: springboot-db-secret           # Creates this K8s Secret automatically!
  data:
    - secretKey: DB_PASSWORD             # Env var key inside Spring Boot pod
      remoteRef:
        key: prod/rds/postgres           # Secret name in AWS Secrets Manager
        property: password
```

---

## 3. Top 3 Round 2 Troubleshooting Questions on Step 4

| Interviewer's Question | Your Exact Real-World Answer |
| :--- | :--- |
| **"You configured an HPA (Horizontal Pod Autoscaler) for Spring Boot, but `kubectl get hpa` shows `<unknown>/70%` and pods aren't scaling. Why?"** | Two exact causes: (1) **Metrics Server** is missing or crashing in `kube-system` (verify with `kubectl get pods -n kube-system` and `kubectl top pods`); or (2) The Spring Boot Deployment YAML is missing **`resources.requests.cpu`**—HPA cannot calculate a percentage if no CPU request is defined. |
| **"Your Spring Boot pod is crashing with `CreateContainerConfigError` because `springboot-db-secret` is missing. How do you debug External Secrets?"** | Run `kubectl describe externalsecret rds-db-credentials -n prod` and check the **Events/Status**. If it says `AccessDenied`, check the **ESO IRSA IAM Role** (`secretsmanager:GetSecretValue` permission). If it says `ResourceNotFound`, verify the exact secret name (`prod/rds/postgres`) and AWS region in AWS Secrets Manager. |
| **"Spring Boot pods cannot talk to another microservice (`order-service` → `payment-svc`) and logs show `UnknownHostException` / DNS timeout. Where do you check?"** | Check **CoreDNS** pods in `kube-system` (`kubectl get pods -n kube-system -l k8s-app=kube-dns` and `kubectl logs`). Also exec into a debug pod and run `nslookup payment-svc.prod.svc.cluster.local` to verify whether CoreDNS is down or a Kubernetes **`NetworkPolicy`** is blocking UDP/TCP port `53`. |

---

## 4. Spoken 30-Second Round 2 Summary

> "Once the EKS cluster is provisioned, we install the core add-ons so it's production-ready. We enable **VPC CNI, CoreDNS, and kube-proxy** as AWS EKS Managed Add-ons in Terraform so AWS handles their lifecycle. Then we install our platform add-ons via **Helm / ArgoCD**: the **AWS Load Balancer Controller** (with IRSA) to provision ALBs from Ingress resources, **Metrics Server** to power HPA autoscaling, and **External Secrets Operator** (with IRSA) to sync database credentials from AWS Secrets Manager into Kubernetes Secrets without ever storing passwords in Git."