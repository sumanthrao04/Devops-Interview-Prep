## 1. How to Read Step 6 *(2 Clear Halves: CI vs. CD)*

Now that your VPC, EKS clusters, Add-ons, ECR, and RDS are ready (Steps 1–5), **Step 6** is how your team ships code safely every day across **Dev, Staging, and Prod** without ever giving Jenkins direct `kubectl` admin access to your clusters.

### Half 1: CI Pipeline — Build, Scan & Push *(Left Side)*

1. **Developer pushes code** to the **App Git Repo** (Spring Boot / React).
2. **CI Pipeline (Jenkins / GitHub Actions)** triggers automatically:
   - **Maven Build & Unit Tests** → compiles the JAR.
   - **SonarQube** → checks code quality and security smells.
   - **Docker Build & Trivy Scan** → builds an immutable image (`orders:v1.4`) and fails the build if Critical CVEs are found.
3. **Two Outputs *(No `kubectl apply`!)*:**
   - **3a:** Pushes the immutable image `orders:v1.4` to **Amazon ECR**.
   - **3b:** Updates the image tag (`tag: "v1.4"`) inside the **GitOps Config Repo** (`values-dev.yaml`).

### Half 2: CD Pull-Based GitOps — ArgoCD *(Right Side)*

- **Why Pull instead of Push?** In traditional CI/CD, Jenkins holds admin `kubeconfig` credentials to push into Prod (a huge security risk). With **ArgoCD**, the cluster **pulls** its own desired state from Git—Jenkins never touches EKS.
- **One Helm Chart → 3 Environments:** You maintain **one** parameterized Helm chart (`templates/`) and 3 small override files:
  - **Dev EKS Cluster:** `values-dev.yaml` with **Auto-Sync** enabled (deploys immediately on commit).
  - **Staging EKS Cluster:** `values-staging.yaml` with **Auto-Sync** enabled after Dev validation.
  - **Prod EKS Cluster:** `values-prod.yaml` with **PR Approval + Manual Sync** (so nothing hits Production without change approval).
- **3 ArgoCD Superpowers to Mention in Round 2:**
  - **Auto-Sync:** Automatically applies new Git commits to the cluster.
  - **Self-Heal:** If someone manually runs `kubectl edit` in Prod, ArgoCD detects the drift (`OutOfSync`) and reverts it back to Git automatically.
  - **Prune:** If a resource YAML is deleted from Git, ArgoCD automatically cleans it up from the cluster.

---

## 2. Exact Repo & Code Snippets

### A. GitOps Config Repo Structure *(Helm Chart)*

```text
gitops-k8s-configs/
└── charts/
    └── orders-service/
        ├── Chart.yaml                 # Chart name & version
        ├── values.yaml                # Default settings
        ├── values-dev.yaml            # replicas: 1, small CPU/Mem, tag: v1.4
        ├── values-staging.yaml        # replicas: 2, medium CPU/Mem, tag: v1.4
        ├── values-prod.yaml           # replicas: 3, HPA + PDB enabled, tag: v1.3
        └── templates/
            ├── deployment.yaml        # Uses {{ .Values.image.tag }} & probes
            ├── service.yaml           # ClusterIP Service
            ├── ingress.yaml           # ALB Ingress rules
            ├── hpa.yaml               # HorizontalPodAutoscaler
            ├── pdb.yaml               # PodDisruptionBudget (minAvailable: 2)
            └── externalsecret.yaml    # Syncs RDS password from Secrets Manager
```

### B. `values-prod.yaml` *(What Changes Between Dev and Prod)*

```yaml
replicaCount: 3

image:
  repository: [123456789012.dkr.ecr.ap-south-1.amazonaws.com/prod/orders-api](https://123456789012.dkr.ecr.ap-south-1.amazonaws.com/prod/orders-api)
  tag: "v1.4"                          # Updated via PR to promote to Prod

resources:
  requests:
    cpu: "500m"
    memory: "1Gi"
  limits:
    cpu: "1000m"
    memory: "2Gi"

autoscaling:
  enabled: true
  minReplicas: 3
  maxReplicas: 10
  targetCPUUtilizationPercentage: 70
```

### C. ArgoCD `Application` YAML *(Connects GitOps Repo → Prod EKS Cluster)*

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: orders-service-prod
  namespace: argocd
spec:
  project: production
  source:
    repoURL: [https://github.com/company/gitops-k8s-configs.git](https://github.com/company/gitops-k8s-configs.git)
    targetRevision: main
    path: charts/orders-service
    helm:
      valueFiles:
        - values-prod.yaml             # Injects Prod overrides into the Helm chart
  destination:
    server: [https://prod-eks-api.ap-south-1.eks.amazonaws.com](https://prod-eks-api.ap-south-1.eks.amazonaws.com)
    namespace: prod
  syncPolicy:
    # For Prod: omit 'automated' to require Manual Sync, or enable with PR gate
    automated:
      prune: true                      # Deletes removed resources
      selfHeal: true                   # Reverts manual kubectl edits (drift)
```

*(**Bonus for Round 2:** When managing 20+ microservices across 3 clusters, mention that you use ArgoCD **ApplicationSets** or the **App of Apps** pattern instead of writing 60 separate `Application` YAMLs manually.)*

---

## 3. Top 3 Round 2 Troubleshooting Questions on Step 6

| Interviewer's Question | Your Exact Real-World Answer |
| :--- | :--- |
| **"An ArgoCD app is stuck in `OutOfSync` or `Degraded` after a deployment. How do you troubleshoot?"** | Open the ArgoCD UI (or run `argocd app diff <app-name>`) to see the exact field causing drift. If it's `Degraded`, click the failing Pod/Deployment in ArgoCD (or run `kubectl describe pod` / `kubectl logs --previous`) to check for `CrashLoopBackOff`, `OOMKilled`, or a failing `readinessProbe`. If a Helm template syntax error broke rendering, test locally with `helm template . -f values-prod.yaml` and `helm lint`. |
| **"Production just went down after promoting `v1.4`. How do you roll back in a GitOps (ArgoCD) setup?"** | Never run `kubectl rollout undo` manually—if **Self-Heal** is on, ArgoCD will just re-apply the broken `v1.4`! Instead, run **`git revert`** on the commit that changed `values-prod.yaml` from `v1.3` to `v1.4` (or trigger an ArgoCD Rollback to the previous Git revision), so Git and the cluster stay 100% in sync and roll back cleanly in seconds. |
| **"What happens if someone manually runs `kubectl scale deployment orders --replicas=1` in Prod while ArgoCD is managing it?"** | With **Self-Heal** enabled, ArgoCD immediately detects that the live cluster state (1 replica) no longer matches Git (3 replicas), marks it `OutOfSync`, and automatically scales it right back up to 3 replicas. *(Note: if HPA is managing replicas, you configure `ignoreDifferences` on `/spec/replicas` in ArgoCD so ArgoCD doesn't fight HPA!)* |

---

## 4. Spoken 30-Second Round 2 Summary

> "In Step 6, we separate **CI** from **CD** using **Helm** and **ArgoCD**. Our CI pipeline in Jenkins or GitHub Actions builds the Spring Boot app, runs SonarQube and Trivy scans, pushes an immutable tagged image to **Amazon ECR**, and updates the image tag in our **GitOps Config Repo**—it never holds cluster credentials. **ArgoCD** watches that GitOps repo and deploys a single parameterized **Helm chart** across **Dev, Staging, and Prod** using environment-specific `values` files, with **Auto-Sync** in lower environments, **PR approval** for Prod, and **Self-Heal** to eliminate configuration drift."

---

## 5. Your Complete 6-Step Master Story *(Final Cheat Sheet)*

You now have the entire production AWS EKS architecture from scratch to live traffic. Here is the 1-minute mental map tying all 6 steps together:

1. **Step 1 (Foundation):** Reusable Terraform modules + S3 Remote State with encryption, versioning, and locking (`use_lockfile = true`) across 3 isolated state files (`dev`, `staging`, `prod`).
2. **Step 2 (Network):** Multi-AZ VPC across 3 AZs (Public, Private App, Private DB subnets), 1 NAT Gateway per AZ in Prod, and mandatory EKS subnet tags (`kubernetes.io/role/elb = 1`).
3. **Step 3 (EKS Cluster):** Private-only EKS Control Plane, Multi-AZ Managed Node Groups in Private App Subnets, and OIDC + IRSA for pod-level IAM without static keys.
4. **Step 4 (Cluster Add-ons):** Managed add-ons (`VPC CNI`, `CoreDNS`, `kube-proxy`) + Helm add-ons (`AWS Load Balancer Controller`, `Metrics Server`, `External Secrets Operator`).
5. **Step 5 (Supporting Services):** Immutable, scanned Amazon ECR + Multi-AZ RDS PostgreSQL in Private DB Subnets locked down by Chained Security Groups (`ALB SG → EKS SG → RDS SG`).
6. **Step 6 (CI/CD & GitOps):** Jenkins/GitHub Actions pushes immutable images to ECR and updates Git; ArgoCD pulls the Helm chart + environment `values` files into Dev, Staging, and Prod.