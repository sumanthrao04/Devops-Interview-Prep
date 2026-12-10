**Project Name:** Automated Highly Available 3-Tier Web Application on AWS

This is the single easiest AWS DevOps project to draw on a whiteboard, explain end-to-end, and defend in interviews. Every component has a clear, logical purpose, and it hits the exact keywords recruiters filter for.

---

## 1. The Architecture Diagram (Easy to Explain Top-to-Bottom)

```text
                        [ End Users ]
                              │
                              ▼
                     [ Amazon Route 53 ]  (DNS)
                              │
                              ▼
               ┌────── Amazon VPC (Multi-AZ) ──────┐
               │                                   │
               │   [ Public Subnets (AZ-1, AZ-2) ] │
               │     ├── Application Load Balancer │
               │     └── NAT Gateway               │
               │               │                   │
               │               ▼                   │
               │   [ Private App Subnets ]         │
               │     └── EC2 Auto Scaling Group    │◄── [ Jenkins CI/CD ]
               │         (Spring Boot App)         │    (Builds & deploys code)
               │               │                   │
               │               ▼                   │
               │   [ Private DB Subnets ]          │
               │     └── Amazon RDS (PostgreSQL)   │
               │         (Primary + Standby AZ)    │
               └───────────────────────────────────┘
                               │
        ┌──────────────────────┼──────────────────────┐
        ▼                      ▼                      ▼
  [ Amazon S3 ]       [ CloudWatch ]          [ IAM & Terraform ]
 (Static files &      (Logs, Metrics          (Least-privilege access
  TF Remote State)     & Alarms)               & Automated Infra)

```

---

## 2. Why Each Component Is Needed & Its Usefulness

If an interviewer asks *"Why did you use X?"*, use these exact one-line answers:

| Component | Why It Is Needed | Usefulness / Business Value |
| --- | --- | --- |
| **Amazon VPC (Public & Private Subnets)** | Separates internet-facing resources from internal servers and databases. | Prevents hackers from directly reaching your app servers or database from the internet. |
| **Application Load Balancer (ALB)** | Sits in the public subnet and distributes user traffic across multiple EC2 servers. | Prevents any single server from crashing under load and runs health checks to skip unhealthy servers. |
| **EC2 + Auto Scaling Group (ASG)** | Runs the Java/Spring Boot application across 2 Availability Zones (AZs). | Automatically adds servers during traffic spikes and replaces crashed servers with zero manual work. |
| **NAT Gateway** | Gives private EC2 servers outbound internet access without exposing them inbound. | Lets private servers safely download OS patches and dependencies while staying hidden from public traffic. |
| **Amazon RDS (Multi-AZ)** | Managed PostgreSQL database in isolated private subnets. | Handles automated backups, patching, and automatic failover to a standby database if one AZ goes down. |
| **Amazon S3** | Stores static assets, build artifacts, and Terraform state files. | Cheap, durable storage that keeps servers stateless and enables team collaboration on Terraform. |
| **IAM Roles & Security Groups** | Controls who/what can talk to which AWS resource. | Eliminates hardcoded passwords/keys and enforces strict port-level firewall rules (e.g., only EC2 can talk to RDS). |
| **Terraform (IaC)** | Creates the entire VPC, ALB, EC2, and RDS setup using code. | Makes infrastructure repeatable across Dev/QA/Prod in minutes and eliminates manual console errors. |
| **Jenkins (CI/CD)** | Automates building, testing, and deploying code changes. | Removes manual deployments and speeds up release cycles safely. |
| **Amazon CloudWatch** | Collects EC2/ALB metrics, application logs, and triggers alerts. | Alerts the team before users notice high CPU, memory issues, or 5xx errors. |

---

## 3. How to Explain It in 45 Seconds (Interview Script)

> "In this project, I built a fault-tolerant 3-tier web application on AWS using **Terraform** and **Jenkins**. All infrastructure lives inside a custom **VPC** split into public and private subnets across two Availability Zones. Incoming user traffic hits **Route 53** and an **Application Load Balancer** in the public subnet, which forwards requests to **Spring Boot** servers running inside an **EC2 Auto Scaling Group** in private subnets. The backend connects to a Multi-AZ **Amazon RDS** database in an isolated subnet, secured via **Security Groups** and **IAM Roles**. **Jenkins** automates code deployments, **Terraform** with an **S3 remote backend** manages the infrastructure, and **CloudWatch** handles logging and alerting."

---

## 4. Resume Keywords & Ready-to-Paste Bullets

### Add to your `TECHNICAL SKILLS` section (right above Azure):

* **AWS:** VPC, EC2, Auto Scaling, Application Load Balancer (ALB), RDS (PostgreSQL), S3, Route 53, NAT Gateway, IAM, Security Groups, CloudWatch
* **IaC & Automation:** Terraform (Modules, Remote State, S3/DynamoDB Locking), Jenkins CI/CD

### Add as a `CLOUD & DEVOPS PROJECTS` section (before Certifications):

**Automated Highly Available 3-Tier Web Application on AWS**

*Tech Stack: AWS (VPC, EC2, ALB, Auto Scaling, RDS, S3, Route 53, IAM, CloudWatch), Terraform, Jenkins, Java/Spring Boot*

* Provisioned a Multi-AZ **Amazon VPC** (public/private subnets, Internet Gateway, NAT Gateway, Route Tables, and Security Groups) using modular **Terraform** with remote state stored in **Amazon S3**.
* Deployed a **Java/Spring Boot** application on **Amazon EC2** instances in private subnets behind an **Application Load Balancer (ALB)** and **Auto Scaling Group (ASG)** to ensure high availability and automatic failover.
* Configured a Multi-AZ **Amazon RDS (PostgreSQL)** database in isolated private subnets with automated backups, restricting database access strictly to the application tier **Security Group**.
* Automated application build and deployment workflows using **Jenkins** CI/CD pipelines integrated with **IAM Roles** following least-privilege security practices.
* Configured **Amazon CloudWatch** dashboards, centralized log groups, and alarms to monitor CPU utilization, target health, and ALB 5xx error rates for proactive incident response.




## 1. End-to-End Implementation Steps (How You Provisioned Everything)

When an interviewer asks *"Walk me through how you built this from scratch,"* break it into **6 sequential phases**:

1. **Bootstrap Remote State & IAM:**
* Create a versioned, encrypted **Amazon S3** bucket to store the Terraform remote state (`terraform.tfstate`).
* Create an **IAM Role** with least-privilege permissions for Terraform/Jenkins to provision AWS resources (avoiding hardcoded access keys).


2. **Write Modular Terraform Code (Infrastructure as Code):**
* Structure the Git repository into reusable modules: `modules/vpc`, `modules/alb`, `modules/asg-ec2`, `modules/rds`, and `modules/monitoring`, with environment-specific `.tfvars` files (`dev.tfvars`, `prod.tfvars`).
* Define the VPC (`10.0.0.0/16`) across two Availability Zones (`us-east-1a`, `us-east-1b`), 6 subnets (2 Public, 2 Private App, 2 Private DB), an Internet Gateway (IGW), 2 NAT Gateways (one per AZ for high availability), and Route Tables.
* Define 3 chained **Security Groups** (ALB SG → App EC2 SG → RDS DB SG).
* Define the **Application Load Balancer (ALB)** with an HTTPS (443) listener using an **ACM** SSL certificate, a **Launch Template** + **Auto Scaling Group (ASG)** for EC2, and a **Multi-AZ RDS PostgreSQL** instance.


3. **Provision Infrastructure via Terraform CI/CD (Jenkins):**
* Push the Terraform code to GitHub → triggers a Jenkins pipeline (`terraform fmt` → `terraform validate` → `terraform plan`).
* Review the `plan` output in Jenkins → give **manual approval** → Jenkins runs `terraform apply` to build the entire AWS environment.


4. **Configure DNS & SSL:**
* Create an **A (Alias) Record** in **Amazon Route 53** pointing your domain (e.g., `app.example.com`) to the ALB DNS name, secured with TLS via **AWS Certificate Manager (ACM)**.


5. **Deploy the Java/Spring Boot App via Jenkins CI/CD:**
* Developers push application code → Jenkins runs `mvn clean package`, runs unit tests, uploads the versioned JAR artifact to **Amazon S3** (or bakes a new AMI), and triggers an **ASG Instance Refresh** (rolling deployment) so EC2 instances pull the new JAR and restart cleanly without downtime.


6. **Configure Observability (CloudWatch):**
* Install the **CloudWatch Agent** via EC2 User Data to ship Spring Boot application logs and memory/disk metrics to CloudWatch.
* Set up CloudWatch Alarms (e.g., CPU > 70% triggers ASG scale-out; ALB 5xx errors > 5 sends an SNS alert).





---

## 2. How Users Access the Application (Request & Response Flow)

Trace the traffic **top-to-bottom** along the diagram:

1. **DNS Resolution:** A user opens `[https://app.example.com](https://app.example.com)` in their browser. **Amazon Route 53** resolves the domain to the **Application Load Balancer (ALB)** in the Public Subnets.
2. **TLS Termination & Routing:** Traffic arrives at the ALB on **HTTPS (Port 443)**. The ALB terminates SSL/TLS and checks its **Target Group** health checks to pick a healthy EC2 instance across `us-east-1a` (`10.0.10.0/24`) or `us-east-1b` (`10.0.20.0/24`).
3. **Application Processing:** The ALB forwards the request over the private network (e.g., Port `8080`) to the **Spring Boot** app running on the private **EC2** instance.
4. **Database Query:** The Spring Boot app reads/writes SQL data over Port `5432` to the **Amazon RDS (PostgreSQL) Primary** instance in the Private DB Subnet (`10.0.100.0/24`). RDS synchronously replicates every write to the **Standby** instance in `us-east-1b` (`10.0.200.0/24`).
5. **Outbound Updates (Separate Path):** When private EC2 instances need OS patches or packages from the internet, traffic routes out through the **NAT Gateway** in their respective Public Subnet—never allowing inbound internet connections to the EC2s.
6. **Response:** The EC2 instance returns the response to the ALB, which sends it back to the user over HTTPS.



---

## 3. How to Test This Architecture

Interviewers love when you explain *how you verified* that your architecture actually works before go-live:

* **Functional & Endpoint Testing:** Hit the Route 53 domain via browser, `curl`, or **Postman** to verify HTTPS (Port 443), valid SSL certificate, HTTP-to-HTTPS redirect, and API CRUD operations writing to RDS.
* **Security & Isolation Testing:** Verify that private EC2 instances and RDS have **no public IPs** and cannot be reached directly from the internet. Confirm from an EC2 instance that `nc -zv <rds-endpoint> 5432` succeeds, while any unauthorized port is blocked by Security Groups.
* **Auto Scaling (Load) Testing:** Run a load test (using **JMeter** or `stress` tool on an EC2 instance) to push CPU above 70%. Watch **CloudWatch Alarms** trigger the **Auto Scaling Group** to automatically launch a new EC2 instance and register it as healthy in the ALB Target Group.
* **High Availability / Failover Testing:**
* *App Tier:* Manually terminate one EC2 instance in AZ-1 and confirm zero user downtime while traffic routes to AZ-2 and ASG automatically launches a replacement.
* *DB Tier:* Trigger an **RDS Reboot with Failover** in the AWS console. Verify that RDS promotes the Standby in AZ-2 to Primary automatically within ~60 seconds and the Spring Boot app reconnects via the same RDS endpoint.


* **CI/CD & Rollback Testing:** Push a minor code change to GitHub, verify Jenkins deploys it via ASG rolling update with zero failed requests, then test rolling back to the previous S3 artifact version.

---

## 4. High-Impact Keywords to Use While Speaking

Weave these exact terms naturally into your answers:

* **Networking & AWS Core:** *Multi-AZ fault tolerance, CIDR block (`10.0.0.0/16`), Public vs. Private Subnets, Route Tables, Internet Gateway (IGW), NAT Gateway, Layer 7 Application Load Balancer (ALB), Target Groups, Health Checks, Launch Template, Auto Scaling Policy, Synchronous Replication, Automatic Failover, Least Privilege.*
* **Terraform & IaC:** *Declarative IaC, Reusable Modules, Remote Backend (S3), State Locking (`use_lockfile = true` / DynamoDB), Drift Detection, Immutable Infrastructure, `.tfvars`, Workspaces, `terraform plan` / `apply`, Lifecycle Rules.*
* **CI/CD & Operations:** *Jenkins Declarative Pipeline, Manual Approval Gate, Zero-Downtime Rolling Deployment, ASG Instance Refresh, CloudWatch Alarms, Log Groups, Golden Signals (Latency, Errors, Saturation).*

---

## 5. Maximum Possible Interview Questions & How to Answer Them

### A. VPC & Networking Questions

**1. Why did you place EC2 and RDS in Private Subnets instead of Public Subnets?**

> **Answer:** For defense-in-depth security. Only the ALB and NAT Gateways need public IPs. Putting EC2 and RDS in private subnets prevents direct internet exposure, drastically reducing the attack surface.

**2. If EC2 is in a Private Subnet, how does it download OS patches or talk to AWS services?**

> **Answer:** The private subnet's Route Table sends `0.0.0.0/0` outbound traffic to the **NAT Gateway** in the Public Subnet, which forwards it to the Internet Gateway. NAT Gateways only allow outbound-initiated connections and block unsolicited inbound traffic. *(Bonus point: For S3 traffic, we can also use an S3 Gateway VPC Endpoint to keep traffic inside AWS and save NAT Gateway data transfer costs.)*

**3. Why do you have two NAT Gateways (one in each AZ) instead of just one?**

> **Answer:** A NAT Gateway is an AZ-level resource. If we only put one in `us-east-1a` and that AZ goes down, private EC2 instances in `us-east-1b` would lose outbound internet access. Putting one NAT Gateway in each AZ removes that single point of failure.

**4. How do your Security Groups secure the 3 tiers?**

> **Answer:** We chain Security Groups instead of hardcoding IP addresses:
> * **ALB SG:** Allows inbound `443` (HTTPS) from `0.0.0.0/0`.
> * **App EC2 SG:** Allows inbound `8080` *only* from the **ALB SG**.
> * **RDS DB SG:** Allows inbound `5432` *only* from the **App EC2 SG**.
> 
> 

---

### B. Compute, Load Balancing & Auto Scaling Questions

**5. How does the ALB know whether an EC2 instance is healthy?**

> **Answer:** The ALB Target Group sends periodic HTTP health checks (e.g., to Spring Boot's `/actuator/health` endpoint every 30 seconds). If an instance fails consecutive checks, the ALB stops sending traffic to it, and the Auto Scaling Group terminates and replaces it automatically.

**6. What happens if traffic suddenly spikes by 5x?**

> **Answer:** We use a **Target Tracking Scaling Policy** (e.g., maintain average CPU at 60–70%). When CloudWatch detects CPU crossing the threshold, the ASG launches new EC2 instances from the Launch Template across both AZs, registers them with the ALB, and scales back in once traffic drops to save costs.

**7. If you need to troubleshoot an EC2 instance in a private subnet, how do you log in without a public IP?**

> **Answer:** Instead of opening SSH Port 22 or maintaining a Bastion Host, I attach an **IAM Role** with the `AmazonSSMManagedInstanceCore` policy to the EC2 instances and connect securely using **AWS Systems Manager (SSM) Session Manager**.

---

### C. Database (RDS) Questions

**8. How does RDS Multi-AZ failover work? Do you have to change the database IP in Spring Boot?**

> **Answer:** No. RDS uses synchronous replication from the Primary in AZ-1 to the Standby in AZ-2. If the Primary fails, AWS automatically promotes the Standby and updates the **RDS DNS endpoint** behind the scenes. Spring Boot simply reconnects to the same DNS endpoint within ~60 seconds.

**9. What is the difference between RDS Multi-AZ and a Read Replica?**

> **Answer:** **Multi-AZ** is for **High Availability / Disaster Recovery** using synchronous replication—you cannot send read queries to the standby. **Read Replicas** use asynchronous replication to scale **read performance**.

**10. Where do you store the RDS database password?**

> **Answer:** Never hardcoded in `application.properties` or Git. We store it in **AWS Secrets Manager** (or SSM Parameter Store as a SecureString) and let the EC2 instance retrieve it at startup using its **IAM Instance Profile Role**.

---

### D. Terraform & Terraform CI/CD Questions

**11. How do you manage Terraform state across a team so two engineers don't corrupt it?**

> **Answer:** We store `terraform.tfstate` remotely in an encrypted, versioned **Amazon S3** bucket and enable **state locking**—using Terraform's native S3 locking (`use_lockfile = true`, which replaced the older deprecated DynamoDB table locking approach). If one pipeline is running `apply`, any concurrent run is automatically blocked until the lock releases.

**12. How do you run Terraform in a CI/CD pipeline (Jenkins)?**

> **Answer:** We follow a GitOps-style approval flow:
> 1. Developer opens a Pull Request with Terraform changes → Jenkins runs `terraform fmt -check`, `terraform validate`, and `terraform plan` (posting the plan output for peer review).
> 2. Once merged to `main`, Jenkins generates a saved plan (`terraform plan -out=tfplan`), pauses at a **Manual Approval stage**, and only runs `terraform apply tfplan` after a senior engineer approves it.
> 
> 

**13. How do you handle multiple environments (Dev, QA, Prod) in Terraform?**

> **Answer:** We write reusable **Terraform modules** (VPC, ALB, ASG, RDS) once and call them from separate environment folders (or workspaces) with distinct `.tfvars` files and separate S3 state keys (e.g., `dev/terraform.tfstate`, `prod/terraform.tfstate`) so a mistake in Dev can never impact Prod.

**14. What is Terraform drift, and how do you handle it?**

> **Answer:** Drift happens when someone manually changes a resource in the AWS Console (e.g., edits a Security Group rule). We detect it by running scheduled `terraform plan` jobs in Jenkins; then we either revert the manual change via `terraform apply` or update the Terraform code to match if the change was intentional.

**15. What happens if someone accidentally deletes the S3 state file?**

> **Answer:** Because **S3 Versioning** is enabled on the state bucket, we can restore the previous version of `terraform.tfstate` immediately.

---

### E. Jenkins Application CI/CD & Troubleshooting Questions

**16. How does Jenkins deploy a new Spring Boot version to private EC2 instances without downtime?**

> **Answer:** Jenkins builds the JAR with Maven, runs tests, and uploads the artifact to S3 (or builds a new AMI with Packer). Then Jenkins triggers an **ASG Instance Refresh** with a minimum healthy percentage (e.g., 50% or 100%), which spins up new instances with the updated code, waits for ALB health checks to pass, and gracefully drains and terminates the old instances.

**17. Users report a `502 Bad Gateway` or `503 Service Unavailable` error from the ALB. How do you troubleshoot?**

> **Answer:**
> * **Check ALB Target Group health:** If all targets are unhealthy, check the Spring Boot `/actuator/health` endpoint and verify the app is listening on the expected port (`8080`).
> * **Check Security Groups:** Confirm the App EC2 SG allows traffic from the ALB SG on port `8080`.
> * **Check CloudWatch Logs:** Inspect Spring Boot logs for startup crashes, database connection timeouts, or OutOfMemory errors.
> 
> 

**18. How do you authenticate Jenkins to AWS securely?**

> **Answer:** If Jenkins runs on AWS, we attach an **IAM Role** directly to the Jenkins EC2 instance (or use OIDC/short-lived STS tokens) with least-privilege policies—never static IAM Access Keys stored in plain text.

---

Think of this architecture like a **secure bank with two separate buildings** (Availability Zones). Customers only enter the lobby (Public Subnets), bank tellers work behind glass (Private App Subnets), and the vault sits in the basement (Private DB Subnets). If one building loses power, the second building keeps the bank open.

---

## 1. VPC, Availability Zones & Subnets (How They Are Created)

* **Availability Zones (AZs) are NOT created by you:** AWS already built them. Inside a Region (e.g., `us-east-1`), `us-east-1a` and `us-east-1b` are physically separate data centers with independent power and cooling. You simply **select** them when creating subnets.
* **VPC (`10.0.0.0/16`):** You create **one** Virtual Private Cloud—your own private isolated network inside AWS with 65,536 private IP addresses. A VPC automatically spans all AZs in that Region.
* **6 Subnets (Carving the VPC):** You split the VPC IP range into 6 smaller blocks—3 in `us-east-1a` and 3 in `us-east-1b`—so every tier has a backup in a second data center:
* **2 Public Subnets** (`10.0.1.0/24`, `10.0.2.0/24`): Hold only internet-facing components (**ALB** and **NAT Gateways**).
* **2 Private App Subnets** (`10.0.10.0/24`, `10.0.20.0/24`): Hold your **EC2 (Spring Boot)** servers. No public IPs.
* **2 Private DB Subnets** (`10.0.100.0/24`, `10.0.200.0/24`): Hold **RDS PostgreSQL** (Primary in AZ-1, Standby in AZ-2). Completely isolated from the internet.



---

## 2. How Traffic Flows: IGW, Route Tables, ALB & NAT Gateway

A subnet does not become "Public" or "Private" by its name—it becomes Public or Private based on its **Route Table** (the GPS rules that tell traffic where to go).

### Path A: Inbound User Traffic (Through the ALB)

When a real user visits `[https://app.example.com](https://app.example.com)`:

```text
[ End User ]
     │  HTTPS (Port 443)
     ▼
[ Route 53 (DNS) ] ──► resolves to ALB
     │
     ▼
[ Internet Gateway (IGW) ]  (The main front door of the VPC)
     │
     ▼
[ Application Load Balancer (ALB) ]  (Lives in Public Subnets)
  • Uses ACM SSL Certificate to decrypt HTTPS (Port 443)
  • Checks Target Group health checks (/actuator/health)
     │
     ├──────────────────────────────┐
     ▼  HTTP (Port 8080)            ▼  HTTP (Port 8080)
[ EC2 in Private App AZ-1 ]    [ EC2 in Private App AZ-2 ]
     │  SQL (Port 5432)             │  SQL (Port 5432)
     └──────────────┬───────────────┘
                    ▼
       [ RDS Primary (AZ-1) ] ══(sync replication)══► [ RDS Standby (AZ-2) ]

```

* **How the ALB is configured:**
1. **Scheme:** Internet-facing, attached to both **Public Subnets**.
2. **Listener:** Listens on **HTTPS (Port 443)** using a free SSL/TLS certificate from **AWS Certificate Manager (ACM)** (and redirects HTTP Port 80 → 443).
3. **Target Group:** Points to your private EC2 instances on Port `8080` and continuously pings a health-check URL (e.g., `/actuator/health`).



---

### Path B: Outbound Server Traffic (Through the NAT Gateway)

Because your EC2 servers sit in **Private Subnets** with no public IP, they cannot reach the internet on their own to run `yum update`, download Java packages, or call external third-party APIs. That is why you configure a **NAT Gateway**:

```text
[ EC2 in Private App Subnet (AZ-1) ]  (e.g., needs an OS patch)
     │
     ▼
[ Private Route Table (AZ-1) ]  (Rule: 0.0.0.0/0 ──► NAT Gateway 1)
     │
     ▼
[ NAT Gateway 1 ]  (Lives in Public Subnet AZ-1 with a public Elastic IP)
     │  Replaces EC2's private IP with its Elastic IP
     ▼
[ Internet Gateway (IGW) ]
     │
     ▼
[ Public Internet ]  (Response returns to NAT GW ──► back to EC2)

```

* **Why a NAT Gateway is safe:** It is **one-way**. If a hacker on the internet tries to initiate a connection to the NAT Gateway's Elastic IP to reach your EC2 server, the NAT Gateway drops it immediately.
* **Why 2 NAT Gateways (one per AZ):** If you only put one NAT Gateway in AZ-1 and AZ-1 goes down, your healthy EC2 servers in AZ-2 lose outbound internet access. Having one NAT Gateway in each AZ keeps both AZs completely independent.

### Quick Comparison: ALB vs. NAT Gateway

| Feature | Application Load Balancer (ALB) | NAT Gateway |
| --- | --- | --- |
| **Primary Direction** | **Inbound** (Internet → Private EC2) | **Outbound** (Private EC2 → Internet) |
| **Where It Lives** | Public Subnets (spans both AZs) | Public Subnets (1 per AZ) |
| **Why You Need It** | Distributes user web traffic, handles HTTPS/SSL, skips crashed servers | Lets private servers download patches/updates without exposing them publicly |

---

## 3. Chained Security Groups, Launch Template + ASG & Multi-AZ RDS

### 3 Chained Security Groups (Virtual Firewalls)

Instead of allowing IP addresses (which constantly change when Auto Scaling adds/removes EC2 servers), you **chain Security Group IDs** together:

```text
Internet (0.0.0.0/0) ──[Port 443]──► [ ALB SG ] ──[Port 8080]──► [ App EC2 SG ] ──[Port 5432]──► [ RDS DB SG ]

```

1. **ALB SG:** Allows inbound **Port 443** from anywhere (`0.0.0.0/0`).
2. **App EC2 SG:** Allows inbound **Port 8080** *only* if the traffic comes from **ALB SG**.
3. **RDS DB SG:** Allows inbound **Port 5432** *only* if the traffic comes from **App EC2 SG**.

### Launch Template + Auto Scaling Group (ASG)

* **Launch Template:** The "blueprint" for your Spring Boot servers—specifies the Amazon Linux AMI, instance type (e.g., `t3.medium`), App EC2 Security Group, IAM Role, and a startup script (User Data) to launch the Java app.
* **Auto Scaling Group (ASG):** The "manager" that uses the Launch Template across both Private App Subnets (`min: 2, desired: 2, max: 6`). If one EC2 server crashes, the ASG launches a replacement automatically. If CPU spikes above 70%, it adds more servers and registers them with the ALB Target Group.

### Multi-AZ RDS PostgreSQL

* You create a **DB Subnet Group** containing both Private DB Subnets and enable **Multi-AZ**.
* AWS provisions a **Primary** database in AZ-1 and a **Standby** copy in AZ-2 with synchronous replication. If AZ-1 fails, AWS automatically switches the database DNS endpoint to the Standby in ~60 seconds—no code or IP change needed in Spring Boot.

---

