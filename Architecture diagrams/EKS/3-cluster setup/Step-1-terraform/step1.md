In Round 2, interviewers are not checking if you memorized the AWS Console—they are checking if you know **which tool owns which piece** (Terraform vs. AWS vs. Kubernetes YAML vs. Helm/ArgoCD). If you try to learn everything at once, it feels overwhelming. Instead, learn it in the exact order an engineer builds it from day one.

---

## 1. Where to Start: The 6-Step Build Order (From Zero to 3 Clusters)

If you were hired tomorrow to build a 3-cluster setup (**Dev, Staging, Prod**) on AWS EKS from scratch, this is the exact sequence you follow. Notice that you **build 1 cluster using code (Terraform + Helm), then reuse that exact same code** to spin up the other 2 clusters.

### Step 1: Set Up the Foundation (Terraform Remote State)

* **Where you configure it:** AWS S3 (once manually or via a bootstrap script) + Terraform `backend.tf`.
* **What you do:** Create an encrypted, versioned **S3 bucket** to store your Terraform state file (`terraform.tfstate`) with state locking enabled (`use_lockfile = true`).
* **Why:** You will have 3 separate state files (`dev/terraform.tfstate`, `staging/terraform.tfstate`, `prod/terraform.tfstate`) so a change in Dev can never accidentally delete Prod.

### Step 2: Build the Network (VPC & Subnets Across 3 AZs)

* **Where you configure it:** Terraform (`modules/vpc`).
* **What you do:** Create a VPC (`10.0.0.0/16`) with **3 Public Subnets** (for ALB & NAT Gateways), **3 Private App Subnets** (for EKS worker nodes), and **3 Private DB Subnets** (for RDS) across `AZ-a`, `AZ-b`, and `AZ-c`.
* **The #1 EKS Beginner Secret (Interview Favorite):** You **must** add special AWS tags to your subnets in Terraform so EKS knows where to create Load Balancers:
* On Public Subnets: `kubernetes.io/role/elb = 1`
* On Private Subnets: `kubernetes.io/role/internal-elb = 1`


* **Why:** Without those tags, when you deploy an Ingress later, AWS will fail to create the Load Balancer.

### Step 3: Create the EKS Cluster & Worker Nodes

* **Where you configure it:** Terraform (`modules/eks` — most companies use the official `terraform-aws-modules/eks/aws` module).
* **What you do:**
1. Provision the **EKS Control Plane** (AWS manages `etcd` and `kube-apiserver` for you).
2. Enable the **OIDC Provider** on the cluster (this allows **IRSA** — IAM Roles for Service Accounts — so pods can access AWS services without hardcoded access keys).
3. Create **Managed Node Groups** (EC2 instances inside your **Private App Subnets**).


* **Why Private Subnets:** Worker nodes never need public IPs; they pull images and patches outbound through the NAT Gateway.

### Step 4: Install Cluster Add-ons (The "Plumbing")

A fresh EKS cluster is an empty box—it cannot even create an ALB or autoscale pods yet.

* **Where you configure it:** **Helm** (or Terraform `helm_release` / EKS Managed Add-ons).
* **What you install:**
1. **AWS Load Balancer Controller:** Watches your Kubernetes `Ingress` YAML and automatically creates/updates the AWS **ALB** and **Target Groups**.
2. **VPC CNI, CoreDNS, kube-proxy:** Built-in EKS add-ons for pod networking and internal DNS.
3. **Metrics Server:** Required so **HPA (Horizontal Pod Autoscaler)** can read pod CPU/Memory.
4. **External Secrets Operator (or Secrets Store CSI Driver):** Pulls DB passwords from **AWS Secrets Manager** into Kubernetes Secrets automatically.



### Step 5: Create Supporting Services (Database & Image Registry)

* **Where you configure it:** Terraform (`modules/rds`, `modules/ecr`).
* **What you do:**
* Create **Amazon ECR** repositories for your microservice Docker images.
* Create **Amazon RDS (PostgreSQL Multi-AZ)** inside your **Private DB Subnets**, with a Security Group that allows port `5432` **only** from the EKS Worker Node Security Group.



### Step 6: Deploy Microservices Across All 3 Clusters (CI/CD + GitOps)

* **Where you configure it:** **Jenkins / GitHub Actions** (CI) + **Helm Charts + ArgoCD** (CD).
* **How it works:**
1. **CI Pipeline:** Developer pushes code → Jenkins builds JAR & Docker image → pushes tagged image (e.g., `orders:v1.2`) to **ECR**.
2. **Helm Chart:** You write **one** Helm chart (`Deployment`, `Service`, `Ingress`, `HPA`, `PDB`) and keep 3 tiny config files: `values-dev.yaml`, `values-staging.yaml`, and `values-prod.yaml`.
3. **ArgoCD (GitOps):** Watches your Git repo and automatically syncs `values-dev.yaml` to the Dev cluster, `values-staging.yaml` to Staging, and `values-prod.yaml` to Prod.



---

## 2. The "Where / How / Why" Cheat Sheet for Round 2

Whenever an interviewer asks *"How do you configure X, where do you do it, and why?"*, use this exact 3-part formula: **Where → How → Why**.

| Topic | **Where** Do You Configure It? | **How** Do You Configure It? | **Why** This Way? |
| --- | --- | --- | --- |
| **3 Clusters (Dev, Staging, Prod)** | **Terraform** (separate folders or `.tfvars` per env) | Reuse the exact same `eks` and `vpc` Terraform modules with different variables (e.g., smaller EC2s in Dev, Multi-AZ in Prod). | Guarantees identical infrastructure across environments while keeping **blast radius isolated** (Dev can't break Prod). |
| **Traffic Routing (ALB + Ingress)** | **Kubernetes `Ingress` YAML** (inside your Helm chart) | Add `ingressClassName: alb` and annotations like `alb.ingress.kubernetes.io/scheme: internet-facing` and `target-type: ip`. | **1 single ALB** routes `/orders` and `/payments` to different `ClusterIP` services—saves money vs. creating 10 Load Balancers. |
| **Pod-to-AWS Access (No Passwords)** | **Terraform** (IAM Role) + **K8s `ServiceAccount` YAML** | Create an IAM Role trusting EKS OIDC, then add annotation `[eks.amazonaws.com/role-arn](https://eks.amazonaws.com/role-arn)` to the pod's `ServiceAccount` (**IRSA**). | Eliminates hardcoded AWS access keys; gives each microservice **least-privilege** access (e.g., only S3 read). |
| **Zero-Downtime High Availability** | **Kubernetes `Deployment` & `PDB` YAML** | Set `replicas: 3`, add `topologySpreadConstraints` (spread across AZs), configure `readinessProbe` + `startupProbe`, and create a `PodDisruptionBudget` (`minAvailable: 2`). | Survives an entire AWS Availability Zone failure and prevents Kubernetes from draining all pods during cluster upgrades. |
| **Security / Firewalls** | **Terraform** (AWS Security Groups) + **K8s `NetworkPolicy`** | Chain Security Groups: **ALB SG** (`443` from internet) → **EKS Node/Pod SG** (`8080` only from ALB SG) → **RDS SG** (`5432` only from EKS SG). | Defense-in-depth: even if the ALB is hit by bots, no one can directly reach your worker nodes or database. |
| **Secrets (DB Password)** | **AWS Secrets Manager** + **K8s `ExternalSecret` YAML** | Store password in AWS Secrets Manager; External Secrets Operator syncs it into a K8s Secret mounted as an env var in the pod. | Passwords never live in Git, and rotating a password in AWS updates Kubernetes automatically. |

---

## 3. Troubleshooting: Exactly What You Look For (Layer by Layer)

In Round 2, interviewers ask *"A user hits `[https://app.company.com/orders](https://app.company.com/orders)` and gets a 502, 503, or timeout. Where do you look and what are you checking?"*

Walk them down these **4 checkpoints in order**. For each one, state **where you go** and **what exact clue you look for**:

### Checkpoint 1: AWS Load Balancer (ALB) Layer

* **Where you look:** AWS Console → EC2 → **Load Balancers** & **Target Groups** (and ALB Access Logs in S3).
* **What you are looking for:**
1. **Target Health status:** Are targets `Healthy`, `Unhealthy`, or `Unused`?
2. **Health Check path & code:** Is the ALB pinging `/actuator/health` on port `8080` and expecting `200`?
3. **Security Group:** Does the EKS Node/Pod Security Group allow inbound traffic on port `8080` **from the ALB Security Group**? *(A blocked SG causes 504 Gateway Timeout.)*



### Checkpoint 2: Ingress & AWS Load Balancer Controller Layer

* **Where you look:** Terminal (`kubectl`).
* **Commands & what you are looking for:**
* `kubectl describe ingress <name> -n prod` → Look at **Address** (did AWS actually provision an ALB DNS name?) and **Events** (errors like *"failed to find subnets"* mean missing subnet tags from Step 2).
* `kubectl logs -n kube-system deployment/aws-load-balancer-controller` → Look for AWS IAM `AccessDenied` errors or invalid Ingress annotations.



### Checkpoint 3: Kubernetes Service & Endpoints Layer

* **Where you look:** Terminal (`kubectl`).
* **Commands & what you are looking for:**
* `kubectl get endpoints <service-name> -n prod` → **This is the single fastest check in Kubernetes.**
* If Endpoints show **`<none>`**, traffic is hitting a dead end. Only two things cause this:
1. The Service `selector` label does not match the Pod's `labels`.
2. The Pods are failing their `readinessProbe`, so Kubernetes pulled them out of rotation.





### Checkpoint 4: Pod & Application Layer

* **Where you look:** Terminal (`kubectl`) + CloudWatch / Grafana / Dynatrace.
* **Commands & what you are looking for:**
* `kubectl describe pod <pod-name> -n prod` → Look at **Events** (at the bottom) and **Exit Code** (`137` = `OOMKilled` / memory limit too low; `1` = app crash).
* `kubectl logs <pod-name> -n prod --previous` → Look for the actual exception right before the crash (e.g., `Connection refused` to RDS, missing env variable, or Spring Boot port mismatch).
* **Quick isolation test:** Run `kubectl exec` or a temporary curl pod inside the cluster (`curl -v http://<service-name>:80/actuator/health`). If it works *inside* the cluster, the app is fine and the bug is 100% in the **Ingress / ALB / Security Group**.



---

## 4. How to Practice This Without Getting Overwhelmed

Don't try to memorize 50 AWS services. Over the next 2–3 days, do these three things:

1. **Master the 6-Step Build Story:** Practice explaining Steps 1 through 6 out loud in 2 minutes so you never lose track of *where* Terraform ends and *where* Helm/ArgoCD begins.
2. **Memorize the 4 Troubleshooting Checkpoints:** ALB Target Group → Ingress Controller Logs → `kubectl get endpoints` → `kubectl describe pod` & `logs --previous`.
3. **Practice the "Where / How / Why" reflex:** Whenever an interviewer asks a deep question (even on a service you haven't touched much), answer in that exact order: *"We manage that in Terraform/Helm (Where), by configuring X (How), so that we get Y (Why)."*

Would you like to walk through **Step 2 & Step 3** next with a beginner-friendly look at the actual **Terraform code + Ingress YAML** so you can see exactly where those subnet tags, IRSA roles, and ALB annotations are written?