Links

Here is your **6-Step YouTube Study & Screenshot Playlist** mapped directly to the exact workflow we built. Watch them in order and pause on the highlighted screens to grab screenshots for your interview notes.

---

## Step 1: Terraform Foundation, Modules & S3 Remote State Locking

* **Project Structure & Multi-Env Modules (6 mins):** [How to Organize Terraform Files: Project Structure Best Practices | Spacelift](http://www.youtube.com/watch?v=PVLbr72G8pc)
* *What to screenshot:* The `modules/` vs. `environments/ (dev, staging, prod)` folder layout and `.tfvars` separation.


* **CI/CD Plan/Apply + S3 State Locking (12 mins):** [Terraform CI/CD pipeline: plan on pull request, apply on merge, S3 state with locking | Prepare-sh](http://www.youtube.com/watch?v=lYVcsr5XnFU)
* *What to screenshot:* `backend.tf` (S3 + DynamoDB / `use_lockfile`), PR `terraform plan` output, and merge-to-main `apply`.


* **AWS Console Demo of S3 + DynamoDB Locking (15 mins):** [Terraform Remote State Backend using S3 and DynamoDB | Cloud Champ](http://www.youtube.com/watch?v=o04xfWEouKM)

---

## Step 2: Multi-AZ AWS VPC, Public/Private Subnets & NAT Gateways

* **VPC, Public/Private Subnets, IGW, NAT & Route Tables (35 mins):** [AWS how to setup VPC, Public, Private Subnet, NAT, Internet Gateway, Route Table? | Rahul Wagh](http://www.youtube.com/watch?v=43tIX7901Gs)
* *What to screenshot:* The VPC Resource Map in AWS Console showing Public Subnets → IGW and Private Subnets → NAT Gateway.


* **Terraform VPC & Private Subnets Code (14 mins):** [AWS VPC and Private Subnets with Terraform | Pablo's Spot](http://www.youtube.com/watch?v=D84lRmWYqzU)
* *What to screenshot:* The Terraform subnet and route table configuration blocks.



---

## Step 3: Amazon EKS Cluster, Managed Node Groups & OIDC/IRSA

* **Create EKS Cluster & Managed Node Groups via Terraform (19 mins):** [Create AWS EKS Cluster using Terraform: AWS EKS Kubernetes Tutorial - Part 2 | Anton Putra](http://www.youtube.com/watch?v=uiuoNToeMFE)
* *What to screenshot:* The Terraform EKS cluster + Managed Node Group code and the EKS Cluster view in AWS Console.


* **Managed Node Groups Console Walkthrough (6 mins):** [AWS EKS Managed Node Groups Tutorial | DevOps4Solutions](http://www.youtube.com/watch?v=N4np9l1ILGs)
* *What to screenshot:* Node IAM Role setup, Private Subnet selection, and `kubectl get nodes` verification.



---

## Step 4: EKS Add-ons (ALB Controller, NGINX Ingress & AWS Secrets Manager)

* **Complete Hop-by-Hop Interview Walkthrough (13 mins — MUST WATCH):** [URL to EKS Pod: Every Hop Explained (AWS + Kubernetes Interview Question) | Tech with Ajit](http://www.youtube.com/watch?v=9nfTYgBN9u4)
* *Why watch this:* Covers Route 53 → CloudFront/WAF → ALB (`target-type: ip` vs `instance`) → AWS Load Balancer Controller → VPC CNI → CoreDNS → Pod Identity/IRSA, plus how to prevent 502s during rollouts and a 30-second interview script.


* **NGINX Ingress Controller on EKS (15 mins):** [Nginx Ingress Controller Tutorial (Cert-Manager & TLS) | Anton Putra](http://www.youtube.com/watch?v=xwiRjimKW9c)
* **EKS + AWS Secrets Manager Integration (7 mins):** [EKS + AWS Secrets Manager Tutorial (Env & Files) | Anton Putra](http://www.youtube.com/watch?v=ppJZ4m4t0bI)
* *What to screenshot:* How secrets from AWS Secrets Manager are synced and mounted into EKS pods without hardcoding passwords.



---

## Step 5: Supporting Services (ECR, Multi-AZ RDS & Chained Security Groups)

* **Chained Security Groups Simply Explained (8 mins):** [AWS Security Groups Simply Explained: A Step-by-Step Tutorial for Beginners | Tiny Technical Tutorials](http://www.youtube.com/watch?v=uYDT2SsHImQ)
* *What to screenshot:* Inbound/Outbound Security Group rules referencing another Security Group ID instead of IP addresses.


* **Amazon RDS PostgreSQL Setup & Connectivity (7 mins):** [How to Create a PostgreSQL Database on AWS RDS | ProgrammingKnowledge](http://www.youtube.com/watch?v=YxMibQv7w8o)
* **Amazon ECR Walkthrough (9 mins):** [How to work with AWS ECR | Easy DevOps](http://www.youtube.com/watch?v=idgENV-DEC4)
* **End-to-End VPC + ALB + RDS in Terraform (16 mins):** [End-to-End Infrastructure Provisioning with VPC, EC2, ALB, and RDS with Terraform | Nauman Munir](http://www.youtube.com/watch?v=7BbcS_EwH84)

---

## Step 6: CI/CD + Helm Charts + ArgoCD Multi-Environment GitOps

* **Using Helm Charts with ArgoCD (30 mins — Best for Interview Concepts):** [Using Helm Charts with Argo CD | Production-Ready Setup Tutorial | Cloud With VarJosh](http://www.youtube.com/watch?v=yyQgK1DeOkA)
* *What to screenshot:* How ArgoCD renders Helm charts with separate `values` files per environment and manages sync/rollbacks via Git.


* **Multi-Environment GitOps (`dev`, `staging`, `prod`) + ApplicationSets (32 mins):** [Kustomize + Helm + Argo CD: The Complete Guide to Multi-Environment GitOps Deployments | ServiceFoundry](http://www.youtube.com/watch?v=bx-Q_m7b1MI)
* *What to screenshot:* The multi-env GitOps repo layout and ArgoCD `ApplicationSet` dashboard.


* **ArgoCD UI, CLI & Architecture (41 mins — Skim Chapters for UI Screenshots):** [Install Argo CD with Helm | Web UI, CLI & Architecture Explained | TechOps Tutorials](http://www.youtube.com/watch?v=8Umn4ZEiiao)

---

## Bonus: One Full End-to-End Project Video (Steps 2–6 Combined)

If you want to see **Terraform + Private EKS + NAT Gateway + Bastion + IRSA + ALB Controller + ArgoCD + Prometheus/Grafana** built all together in a single real-world deployment:

* [How to Deploy Production-Ready Amazon EKS Using Terraform, ArgoCD, Prometheus, Grafana & ALB | Harish N Shetty](http://www.youtube.com/watch?v=9sTzMx86vwE) (2h 15m — use the chapters to skim and grab real AWS Console + ArgoCD screenshots).

---

**Fastest Watch Order If You're Short on Time (Under 90 Minutes Total):**

1. **Tech with Ajit (13m)** — *URL to EKS Pod* (covers the exact Round 2 traffic flow & 502s).
2. **Prepare-sh (12m)** — *Terraform CI/CD & S3 Locking*.
3. **Anton Putra (19m + 7m)** — *EKS via Terraform* + *AWS Secrets Manager*.
4. **Cloud With VarJosh (30m)** — *Helm + ArgoCD Production Setup*.

Once you skim through these and grab your screenshots, let me know if you want to run a quick **Round 2 mock interview** to practice speaking through this architecture!