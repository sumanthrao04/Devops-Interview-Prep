Here is the deep dive into all **3 stages of Step 1** with the exact code snippets, what to look for in real-world setups, and the best YouTube videos to watch and grab screenshots from.

---

## Stage 1: Code & CI/CD Pipeline (Git Repo + Modules + `.tfvars`)

### Exact Real-World Folder Structure

When an interviewer asks *"How do you organize your Terraform repository for Dev, Staging, and Prod?"*, picture this exact layout:

```text
terraform-eks-infra/
├── modules/                      # Reusable blueprints (written ONCE)
│   ├── vpc/                      # main.tf, variables.tf, outputs.tf
│   ├── eks/                      # main.tf, variables.tf, outputs.tf
│   └── rds/                      # main.tf, variables.tf, outputs.tf
│
├── environments/                 # Isolated environment entry points
│   ├── dev/
│   │   ├── main.tf               # Calls ../../modules/vpc, eks, rds
│   │   ├── backend.tf            # Points to key = "dev/terraform.tfstate"
│   │   └── dev.tfvars            # Small nodes (e.g., t3.medium, desired = 2)
│   ├── staging/
│   │   ├── main.tf
│   │   ├── backend.tf            # Points to key = "staging/terraform.tfstate"
│   │   └── staging.tfvars
│   └── prod/
│       ├── main.tf
│       ├── backend.tf            # Points to key = "prod/terraform.tfstate"
│       └── prod.tfvars           # Large Multi-AZ nodes (e.g., m6i.large, desired = 6)
│
└── .github/workflows/            # Or Jenkinsfile
    └── terraform-deploy.yml      # Runs fmt -> validate -> plan -> approval -> apply

```

### What the CI/CD Pipeline Actually Runs

1. **On Pull Request (PR):** `terraform fmt -check` → `terraform validate` → `terraform plan -var-file="dev.tfvars" -out=tfplan` (posts the plan output on the PR for peer review).
2. **On Merge to `main`:** Pauses at a **Manual Approval Gate** (for Staging/Prod), then runs `terraform apply tfplan`.

### Videos to Watch & Screenshot (Stage 1)

* **Folder Structure & Modules (6 mins — Best for clean screenshots):** [How to Organize Terraform Files: Project Structure Best Practices | Spacelift](http://www.youtube.com/watch?v=PVLbr72G8pc)

https://spacelift.io/blog/terraform-files
https://spacelift.io/blog/terraform-best-practices


* **Dev / Staging / Prod Layout Walkthrough (9 mins):** [Professional Terraform Project Structure Explained in 8 Minutes | Cloud With Zain](http://www.youtube.com/watch?v=zivvAw9HD8w)

---

## Stage 2: AWS S3 Remote Backend & State Locking

### Exact `backend.tf` Code (What You Show in Interviews)

Inside `environments/prod/backend.tf`, you configure Terraform to store its state in S3 instead of on a laptop:

```hcl
terraform {
  backend "s3" {
    bucket       = "company-terraform-state-bucket"
    key          = "prod/terraform.tfstate"   # Changes to dev/ or staging/ per env
    region       = "ap-south-1"
    encrypt      = true                       # KMS encryption at rest
    use_lockfile = true                       # Native S3 state locking (Terraform 1.10+)
    # dynamodb_table = "terraform-state-lock" # Legacy/classic method (still asked in interviews)
  }
}

```

### What You Verify in AWS Console (What to Screenshot)

* **S3 Bucket Properties:** **Bucket Versioning = Enabled** (so you can recover deleted/corrupted state) and **Default Encryption = SSE-KMS**.
* **S3 Bucket Permissions:** **Block all public access = On**.
* **Locking:** Either the `.tflock` file in S3 (`use_lockfile = true`) or the **DynamoDB table** with Partition Key `LockID` (String).

### Videos to Watch & Screenshot (Stage 2)

* **S3 + DynamoDB Locking Console Demo (15 mins — Great for AWS Console screenshots):** [Terraform Remote State Backend using S3 and DynamoDB | Cloud Champ](http://www.youtube.com/watch?v=o04xfWEouKM)


* **Recent S3 Remote Backend Walkthrough (17 mins):** [4/30 - Terraform State file management with AWS S3 | Tech Tutorials with Piyush](http://www.youtube.com/watch?v=YsEdrl9O5os)



---

## Stage 3: Isolated Target AWS Environments (Dev, Staging, Prod)

### How One Pipeline Safely Deploys to 3 Separate AWS Accounts

* **No hardcoded AWS Access Keys:** The CI/CD pipeline (GitHub Actions / Jenkins) uses **OIDC (OpenID Connect)** to assume a specific **IAM Role** in the target AWS account (`Dev-Deploy-Role`, `Staging-Deploy-Role`, or `Prod-Deploy-Role`).
* **Separate State Keys:** Because each environment folder has its own `key` (`dev/terraform.tfstate` vs `prod/terraform.tfstate`), running `apply` in `environments/dev/` can **never** read or modify resources in `prod`.

### Videos to Watch & Screenshot (Stage 3)

* **Fast End-to-End CI/CD + S3 Locking Demo (12 mins — Covers `use_lockfile`, PR Plan, Merge Apply):** [Terraform CI/CD pipeline: plan on pull request, apply on merge, S3 state with locking | Prepare-sh](http://www.youtube.com/watch?v=lYVcsr5XnFU)
* **Full Production CI/CD with OIDC & Manual Approval (48 mins — Skim chapters for screenshots):** [Build a Production-Grade Terraform CI/CD Pipeline with GitHub Actions | DevByRaghav](http://www.youtube.com/watch?v=553liLRXGqY)

Secure Terraform CI/CD with GitHub Actions: AWS OIDC, Plan/Apply Workflows, and Manual Deployment Approvals

https://medium.com/@mary.abass/secure-terraform-ci-cd-with-github-actions-aws-oidc-plan-apply-workflows-and-manual-deployment-fab8fa5cd8d0



---

## Top 3 Round 2 Troubleshooting Questions on Step 1

| Interviewer's Question | Your Exact Real-World Answer |
| --- | --- |
| **"A Jenkins/GitHub Actions job crashed mid-apply and now every new run says `Error acquiring the state lock`. How do you fix it?"** | First, confirm no other pipeline or engineer is actually running `terraform apply`. Then grab the `Lock ID` from the error message and run **`terraform force-unlock <LOCK_ID>`** (or delete the stale lock item in DynamoDB / `.tflock` in S3), then re-run `terraform plan` to verify state consistency. |
| **"Someone manually changed a Security Group in the AWS Console. How do you detect and fix this drift?"** | A scheduled `terraform plan` job detects the **drift** (shows AWS differs from code). If the manual change was unauthorized, we run `terraform apply` to revert AWS back to Git. If the manual change was an emergency fix we want to keep, we update the `.tf` code to match (or use `terraform import` for new resources) so `plan` shows zero changes. |
| **"What if someone accidentally deletes `terraform.tfstate` from S3?"** | Because **S3 Versioning** is enabled on our backend bucket, we simply restore the previous version of `terraform.tfstate` directly from S3 Version History—zero downtime and no need to recreate infrastructure. |

Watch the short **Spacelift (6m)** and **Prepare-sh (12m)** videos first to grab your screenshots. Once you're comfortable with Step 1, let me know and we will move straight into **Step 2 (VPC, 3 AZs, Public/Private Subnets, NAT Gateways & the mandatory EKS subnet tags)** with its visual diagram and code!