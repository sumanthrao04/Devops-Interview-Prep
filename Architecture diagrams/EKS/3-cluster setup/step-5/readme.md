## 1. How to Read Step 5 (3 Core Parts)

Before deploying your Spring Boot microservices, you provision the two supporting services they depend on—**where their Docker images live (ECR)** and **where their persistent data lives (RDS)**—locked down by **Chained Security Groups**.

### Part 1: Amazon ECR *(Private Container Registry — Left)*

- **What it is:** Your AWS equivalent of **Red Hat Quay** or **Azure ACR**, storing versioned Docker images for every microservice (`orders-api:v1.2.0`, `payments-api:v2.0.1`).
- **3 Production Best Practices to Mention in Round 2:**
  1. **Immutable Image Tags (`IMMUTABLE`):** Prevents anyone from overwriting an existing tag like `v1.2.0`—guaranteeing that what passed QA is the exact image deployed to Prod.
  2. **Scan on Push (Vulnerability Scanning):** Automatically scans every pushed image for CVEs (paired with Trivy in CI).
  3. **Lifecycle Policy:** Automatically deletes untagged or old images (e.g., keep only the last 30 images) so storage costs don't grow forever.
- **How EKS pulls images:** Worker nodes use their IAM Role (`AmazonEC2ContainerRegistryReadOnly`)—zero static Docker passwords needed. *(Bonus: Adding ECR & S3 VPC Endpoints keeps image pulls private inside AWS and saves NAT Gateway costs.)*

### Part 2: Multi-AZ Amazon RDS PostgreSQL *(Bottom Right)*

- **Where it lives:** Inside your **Private DB Subnets** (no public IP, no route to the internet).
- **Multi-AZ High Availability:** AWS runs a **Primary DB** in AZ-A and synchronously replicates every write to a **Standby DB** in AZ-B.
- **Automatic Failover (~60 seconds):** If AZ-A fails, AWS promotes the Standby to Primary and updates the **same RDS DNS endpoint** automatically—your Spring Boot pods reconnect without changing any IP address or config.
- **Zero Hardcoded Passwords:** The DB password is generated and stored in **AWS Secrets Manager** and synced into Kubernetes via External Secrets Operator (Step 4).

### Part 3: Chained Security Groups *(Defense-in-Depth — Center)*

Instead of allowing broad IP ranges (like `10.0.0.0/16`) or hardcoding EC2 IPs that change whenever nodes autoscale, you **chain Security Group IDs together**:

- **Tier 1 — ALB SG (`sg-alb`):** Allows inbound `443` (HTTPS) from `0.0.0.0/0` (Internet).
- **Tier 2 — EKS Node/Pod SG (`sg-eks`):** Allows inbound `8080` **only** from `sg-alb`.
- **Tier 3 — RDS DB SG (`sg-rds`):** Allows inbound `5432` **only** from `sg-eks`.

---

## 2. Exact Terraform Code (`environments/prod/ecr.tf` & `rds.tf`)

### A. Amazon ECR Repository (`ecr.tf`)

```hcl
resource "aws_ecr_repository" "orders_api" {
  name                 = "prod/orders-api"
  image_tag_mutability = "IMMUTABLE"   # Prevents overwriting released tags

  image_scanning_configuration {
    scan_on_push = true                # Auto-scans for CVEs on every push
  }

  encryption_configuration {
    encryption_type = "KMS"
  }
}
```

### B. Chained RDS Security Group (`rds.tf`)

Notice how `security_groups` references the **EKS Node Security Group ID**—zero hardcoded IPs:

```hcl
resource "aws_security_group" "rds_sg" {
  name   = "prod-rds-postgres-sg"
  vpc_id = module.vpc.vpc_id

  ingress {
    description     = "Allow PostgreSQL ONLY from EKS Worker Nodes"
    from_port       = 5432
    to_port         = 5432
    protocol        = "tcp"
    security_groups = [module.eks.node_security_group_id] # Chained SG!
  }
}
```

### C. Multi-AZ Amazon RDS PostgreSQL (`rds.tf`)

```hcl
resource "aws_db_instance" "postgres" {
  identifier             = "prod-orders-db"
  engine                 = "postgres"
  engine_version         = "16.3"
  instance_class         = "db.m6i.large"
  allocated_storage      = 100
  storage_encrypted      = true

  multi_az               = true                 # Primary (AZ-A) + Sync Standby (AZ-B)
  publicly_accessible    = false                # Never exposed to internet
  db_subnet_group_name   = module.vpc.database_subnet_group_name
  vpc_security_group_ids = [aws_security_group.rds_sg.id]

  # AWS automatically manages & rotates the master password in Secrets Manager
  manage_master_user_password = true
  backup_retention_period     = 14
  deletion_protection         = true            # Prevents accidental terraform destroy
}
```

---

## 3. Top 3 Round 2 Troubleshooting Questions on Step 5

| Interviewer's Question | Your Exact Real-World Answer |
| :--- | :--- |
| **"Your Spring Boot pods are failing to start with `Connection timed out` to Amazon RDS on port `5432`. How do you troubleshoot?"** | Check **3 exact layers:** (1) Verify the **RDS Security Group** allows inbound TCP `5432` from the **EKS Node Security Group** (or Pod SG if using Security Groups for Pods); (2) Exec into a debug pod and run `nc -zv <rds-endpoint> 5432` to test raw TCP reachability; (3) Verify the RDS **DB Subnet Group** is in the same VPC and no NACL is blocking ephemeral return ports (`1024–65535`). |
| **"Pods are stuck in `ImagePullBackOff` when pulling from Amazon ECR. What are the top causes?"** | Run `kubectl describe pod` and check the HTTP error under Events: `404 / manifest unknown` means a wrong repo name or image tag; `403 Forbidden` means the EKS Node IAM Role is missing `AmazonEC2ContainerRegistryReadOnly` (or a cross-account ECR repo policy is blocking pulls); `i/o timeout` means the private subnet is missing a **NAT Gateway** route or **ECR + S3 VPC Endpoints**. |
| **"How do you test RDS Multi-AZ failover, and what happens to Spring Boot during those 60 seconds?"** | In Staging/DR drills, we trigger **Reboot with Failover** in AWS RDS. RDS promotes the Standby in AZ-B and updates the DNS CNAME within ~60 seconds. Spring Boot's connection pool (HikariCP) drops stale connections and automatically reconnects to the same DNS endpoint—we verify zero data loss and check CloudWatch/Dynatrace for any brief 5xx spike. |

---

## 4. Spoken 30-Second Round 2 Summary

> "In Step 5, we provision our supporting services via Terraform. We store immutable, vulnerability-scanned container images in **Amazon ECR** with lifecycle cleanup policies, and run **Multi-AZ Amazon RDS PostgreSQL** inside isolated Private DB Subnets with synchronous replication, automated backups, and deletion protection. Network access is locked down using **chained Security Groups**—so RDS only accepts port `5432` from the EKS Node Security Group, and EKS only accepts port `8080` from the ALB Security Group—with zero hardcoded IPs or passwords."