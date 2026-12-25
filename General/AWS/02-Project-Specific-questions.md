# AWS Project-Focused DevOps Interview Guide (Q1–Q100 & S1–S100)

A complete, production-ready AWS interview reference covering **100 Core Concept Questions (Q1–Q100)** and **100 Real-World Scenario Questions (S1–S100)** tailored to React SPA + S3 + CloudFront (OAC/WAF), Amazon EKS + Shared External ALB (`ip` mode) + Spring Boot, Multi-AZ VPC, Encrypted Multi-AZ RDS PostgreSQL, EC2 ASG + Jenkins CI/CD, and Modular Terraform (`use_lockfile = true`).

## Table of Contents

### Part 1: Core Concepts (Q1–Q100)
- [1. React SPA, Private S3, CloudFront, OAC, AWS WAF & Route 53 (Q1–Q20)](#1-react-spa-private-s3-cloudfront-oac-aws-waf--route-53-q1q20)
- [2. Amazon EKS, Shared External ALB, ALB Controller (`ip` mode) & Spring Boot (Q21–Q42)](#2-amazon-eks-shared-external-alb-alb-controller-ip-mode--spring-boot-q21q42)
- [3. VPC Networking, Subnets, IGW, NAT GW & Chained Security Groups (Q43–Q60)](#3-vpc-networking-subnets-igw-nat-gw--chained-security-groups-q43q60)
- [4. Encrypted Multi-AZ RDS PostgreSQL (Q61–Q72)](#4-encrypted-multi-az-rds-postgresql-q61q72)
- [5. EC2, Auto Scaling Group (ASG), ALB & High Availability (Q73–Q84)](#5-ec2-auto-scaling-group-asg-alb--high-availability-q73q84)
- [6. Modular Terraform, S3 Remote State, Jenkins CI/CD, IAM & CloudWatch (Q85–Q100)](#6-modular-terraform-s3-remote-state-jenkins-cicd-iam--cloudwatch-q85q100)

### Part 2: Scenario-Based Questions (S1–S100)
- [1. React SPA, S3, CloudFront, OAC, WAF & Route 53 Scenarios (S1–S18)](#1-react-spa-s3-cloudfront-oac-waf--route-53-scenarios-s1s18)
- [2. EKS, Shared External ALB, ALB Controller (`ip` mode) & Spring Boot Scenarios (S19–S40)](#2-eks-shared-external-alb-alb-controller-ip-mode--spring-boot-scenarios-s19s40)
- [3. VPC, NAT Gateway, Routing & Security Group Scenarios (S41–S56)](#3-vpc-nat-gateway-routing--security-group-scenarios-s41s56)
- [4. Multi-AZ RDS PostgreSQL Scenarios (S57–S70)](#4-multi-az-rds-postgresql-scenarios-s57s70)
- [5. EC2, ASG, ALB & Jenkins Deployment Scenarios (S71–S84)](#5-ec2-asg-alb--jenkins-deployment-scenarios-s71s84)
- [6. Terraform Remote State, Modules, IAM & CloudWatch Scenarios (S85–S100)](#6-terraform-remote-state-modules-iam--cloudwatch-scenarios-s85s100)
- [One Golden Tip Before Walking Into the Interview](#one-golden-tip-before-walking-into-the-interview)

---

# Part 1: Core Concepts (Q1–Q100)

## 1. React SPA, Private S3, CloudFront, OAC, AWS WAF & Route 53 (Q1–Q20)

1. **Why host a React SPA on private S3 + CloudFront instead of S3 Static Website Hosting?**
   - S3 Website Hosting requires public bucket access, serves HTTP only (no native HTTPS/ACM), lacks global edge caching, and cannot attach AWS WAF directly. CloudFront + private S3 gives HTTPS, WAF, lower egress cost, global caching, and private bucket security.

2. **What is Origin Access Control (OAC) and why use it over legacy OAI?**
   - OAC authenticates CloudFront requests to private S3 using SigV4 (and SigV4A for Multi-Region Access Points) with short-term rotated credentials, mitigates confused deputy risk, supports SSE-KMS encrypted objects, all HTTP methods (`GET`–`DELETE`), and all AWS regions including opt-in regions. OAI is legacy and lacks SSE-KMS and newer region support.

3. **What exact S3 bucket policy elements lock the bucket strictly to your CloudFront distribution?**
   - Allow `s3:GetObject` for principal `cloudfront.amazonaws.com` on `arn:aws:s3:::bucket/*`, conditioned with `StringEquals` on `aws:SourceArn` matching your specific CloudFront distribution ARN—plus S3 Block Public Access enabled on all 4 settings.

4. **What are the three OAC signing behaviors?**
   - **Sign requests** (recommended—CloudFront drops any client `Authorization` header and signs with its own credentials), **Do not sign requests**, and **Do not override authorization header** (passes allow-listed client signatures through).

5. **Which AWS region must your ACM certificate be in for CloudFront, and why?**
   - `us-east-1` (N. Virginia), regardless of where your S3 bucket or EKS cluster runs. CloudFront is a global edge control-plane service tied to `us-east-1` for ACM certificates.

6. **What is the minimum recommended TLS policy on CloudFront?**
   - At least `TLSv1.2_2021` or `TLSv1.2_2025` (or TLSv1.3 policy `3_2025` if all clients support TLS 1.3), paired with **SNI-only** (free vs Dedicated IP's `$600/month`) and `redirect-to-https` viewer protocol policy.

7. **Which AWS region must an AWS WAF Web ACL be created in for CloudFront vs ALB?**
   - `CLOUDFRONT` scope Web ACLs are created in `us-east-1`; `REGIONAL` scope Web ACLs for your ALB are created in the same region as the ALB.

8. **What WAF capacity limit (WCUs) applies to Web ACLs right now?**
   - Each AWS WAF Web ACL includes up to **2,500 WCUs** at no extra charge (expanded from 1,500 under AWS WAF's updated pricing model).

9. **Which managed AWS WAF rules do you typically attach to a public SPA + API?**
   - `AWSManagedRulesCommonRuleSet` (OWASP Core), `AWSManagedRulesKnownBadInputsRuleSet`, `AWSManagedRulesAmazonIpReputationList`, plus a Rate-Based Rule for brute-force/flood control and targeted Bot Control if needed.

10. **How does React client-side routing (`/dashboard`, `/orders/42`) work behind CloudFront + private S3?**
    - S3 looks for a literal key `/dashboard` and returns `403 AccessDenied` (or `404`). Fix it with a **CloudFront Function** on `viewer-request` rewriting extensionless paths to `/index.html`, or custom error responses mapping `403`/`404` to `/index.html` with HTTP `200`.

11. **Why is a CloudFront Function preferred over global Custom Error Responses for SPA routing?**
    - Global Custom Error Responses apply to all behaviors on the distribution (potentially masking real API `404`/`403` JSON responses if backend shares the domain). CloudFront Functions execute at edge locations scoped strictly to the SPA behavior.

12. **What is the difference between CloudFront Functions and Lambda@Edge?**
    - **CloudFront Functions** run lightweight JavaScript at edge locations (sub-ms, viewer request/response only, no filesystem, recently supporting `cf.fetch()`/`cf.beacon()` outbound calls as of Nov 2026). **Lambda@Edge** runs at regional edge caches with Node/Python, longer execution time, body access, and origin request/response triggers.

13. **How do you cache React hashed JS/CSS bundles vs `index.html`?**
    - Set long TTL + `Cache-Control: public, max-age=31536000, immutable` on content-hashed assets (`/static/js/main.abc123.js`), and `no-cache` / short TTL on `index.html` so users pick up new releases promptly without invalidating the whole bucket.

14. **When do you run CloudFront Invalidations, and what is the cost caveat?**
    - Invalidate `/index.html` (not `/*` on every build if assets are hashed) after deployments. First ~1,000 invalidation paths per month are free; wildcard `/*` counts as one path but flushes your entire cache and causes origin load spikes.

15. **What does the browser-to-S3 request flow look like for your React SPA?**
    - Local/OS DNS cache → recursive resolver → Root/TLD → Route 53 Authoritative NS → Alias A record to CloudFront → Edge TLS termination (`us-east-1` ACM cert) → AWS WAF inspection → CloudFront cache check → on miss, OAC SigV4-signed `GET` to private S3 → `200 OK` cached & returned.

16. **Why use a Route 53 Alias record instead of a CNAME for your CloudFront distribution or ALB?**
    - DNS RFCs forbid CNAME at the zone apex (`example.com`). Route 53 Alias records work at the apex, dynamically track CloudFront/ALB IP changes, integrate with target health evaluation, and typically incur no extra DNS query charge for AWS targets.

17. **What are CloudFront Cache Policies vs Origin Request Policies?**
    - **Cache Policy** controls which headers, cookies, and query strings form the cache key (and TTLs). **Origin Request Policy** controls what extra data gets forwarded to the origin without fragmenting the cache key.

18. **How do you handle CORS when React is served from `www.example.com` and API runs on `api.example.com`?**
    - Configure Spring Boot (or API gateway/response headers policy) to return `Access-Control-Allow-Origin: https://www.example.com`, allowed methods/headers, and handle `OPTIONS` preflight requests—or avoid CORS altogether via single-domain routing (`/api/*` behavior in CloudFront pointing to the ALB origin).

19. **What is Origin Shield in CloudFront and when would you enable it?**
    - An optional centralized caching layer between regional edge caches and your origin that reduces duplicate cache-miss fan-out to S3 or your ALB—useful for high-traffic or origin-sensitive workloads.

20. **How do you encrypt objects inside S3 when CloudFront uses OAC with SSE-KMS?**
    - Use a **KMS Customer Managed Key (CMK)** (not AWS Managed `aws/s3`) and add a key policy statement granting `cloudfront.amazonaws.com` `kms:Decrypt`, `kms:Encrypt`, and `kms:GenerateDataKey*` conditioned on `aws:SourceArn` matching the CloudFront distribution.

---

## 2. Amazon EKS, Shared External ALB, ALB Controller (`ip` mode) & Spring Boot (Q21–Q42)

21. **What are the current supported Kubernetes versions on Amazon EKS (as of late 2026)?**
    - Kubernetes **1.37** is the latest release on EKS (Oct 2026); **1.37, 1.36, and 1.35** are in standard support (14 months per release), while **1.34, 1.33, and 1.32** sit in extended support.

22. **What does the AWS Load Balancer Controller (LBC) do in EKS?**
    - It reconciles Kubernetes `Ingress` resources into ALBs, `Service` resources into NLBs, and Gateway API `Gateway` resources into ALBs/NLBs (latest major release line is `v3.8.0` as of Dec 2026).

23. **How does `alb.ingress.kubernetes.io/target-type: ip` differ from `instance` mode?**
    - In `instance` mode, ALB forwards to worker node `NodePort` (extra `kube-proxy`/iptables hop across nodes). In `ip` mode, ALB registers pod ENI IPs directly as targets (requires Amazon VPC CNI on EC2 or Fargate), lowering hop latency and keeping health checks pod-accurate.

24. **What CIDR blocks does an ALB target group allow when `target-type: ip` is configured?**
    - Subnets inside the target group's VPC, or RFC 1918 (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) and RFC 6598 (`100.64.0.0/10`) ranges.

25. **How do you share one External ALB across multiple microservices and namespaces?**
    - Assign the same `alb.ingress.kubernetes.io/group.name` annotation across multiple Ingress manifests (plus `group.order` for rule evaluation ordering). Without `group.name`, each Ingress provisions a separate billable ALB.

26. **Which exact subnet tags does AWS Load Balancer Controller need to auto-discover subnets?**
    - Public subnets for internet-facing ALBs require `kubernetes.io/role/elb = "1"`, and private subnets for internal ALBs require `kubernetes.io/role/internal-elb = "1"` (plus cluster discovery tags if sharing subnets across clusters).

27. **What does the `TargetGroupBinding` CRD do?**
    - It binds an existing AWS Target Group (created via Terraform, for example) directly to a Kubernetes Service's pod IPs/endpoints so Terraform can own the ALB lifecycle while LBC manages pod registrations.

28. **Explain the difference between a Kubernetes Service `selector` and a Pod `nodeSelector`.**
    - `Service.spec.selector` matches **Pod labels** to populate EndpointSlices (which pods receive traffic). `Pod.spec.nodeSelector` matches **Node labels** to constrain which worker node the scheduler places the Pod onto.

29. **What is the role of `EndpointSlice` in EKS traffic routing?**
    - When a Pod passes its `readinessProbe`, Kubernetes adds its VPC CNI Pod IP to the Service's `EndpointSlice`. LBC watches EndpointSlices and registers/deregisters those exact IPs in the ALB Target Group.

30. **Walk through the backend request flow for `https://api.example.com/orders/checkout` hitting EKS.**
    - Route 53 Alias → External ALB (ACM TLS termination + WAF) → Listener Rule matches `/orders/*` → Target Group (`target-type: ip`) → direct HTTP to Spring Boot Pod ENI IP in private subnet (bypassing NodePort) → pod queries Multi-AZ RDS PostgreSQL.

31. **What core EKS add-ons run alongside your microservices?**
    - Typically Amazon VPC CNI (assigns real VPC IPs to pods), CoreDNS (cluster DNS), `kube-proxy`, AWS Load Balancer Controller, Metrics Server (for HPA), EBS CSI Driver, and External Secrets Operator (syncing Secrets Manager into K8s Secrets).

32. **How does Amazon VPC CNI Prefix Delegation work, and what is the smallest usable subnet?**
    - Instead of assigning individual secondary IPs, it allocates `/28` IPv4 prefixes (16 contiguous IPs aligned on 16-address boundaries) to each ENI slot, greatly increasing max pods per node. The smallest subnet that holds a usable `/28` block clear of AWS-reserved addresses is a `/26`.

33. **How do IRSA and EKS Pod Identity differ for granting AWS IAM permissions to Spring Boot pods?**
    - IRSA uses a per-cluster OIDC provider URL and ServiceAccount annotation. **EKS Pod Identity** uses a node-level agent DaemonSet and a universal trust principal (`pods.eks.amazonaws.com`), removing per-cluster OIDC thumbprint management and letting you reuse IAM roles cleanly across clusters.

34. **What are EKS Access Entries vs the legacy `aws-auth` ConfigMap?**
    - Access Entries manage Kubernetes API authentication/authorization natively via AWS IAM APIs (`eks:CreateAccessEntry` + EKS Access Policies) rather than editing the brittle `aws-auth` ConfigMap inside `kube-system`.

35. **Explain `startupProbe`, `readinessProbe`, and `livenessProbe` for a Spring Boot microservice.**
    - `startupProbe` delays other probes during slow JVM/Spring startup; `readinessProbe` gates whether the Pod IP stays in Service EndpointSlices/ALB targets (can check DB/downstream); `livenessProbe` restarts a deadlocked JVM (should check only local process health, not DB!).

36. **What is `requests` vs `limits` and Kubernetes QoS classes?**
    - `requests` guarantees resources for scheduling; `limits` enforces runtime caps (CPU throttles; memory triggers OOMKill). Equal requests and limits for all containers = **Guaranteed**; partial/unequal = **Burstable**; none set = **BestEffort** (evicted first under pressure).

37. **How should JVM heap memory be configured inside Spring Boot containers on EKS?**
    - Use `-XX:MaxRAMPercentage=70.0` (or ~75%) instead of hardcoded `-Xmx` so headroom remains inside the container cgroup limit for Metaspace, thread stacks, GC, and direct ByteBuffers.

38. **What is the difference between `Deployment`, `StatefulSet`, `DaemonSet`, and `Job`?**
    - `Deployment` manages stateless replicated pods (Spring Boot APIs); `StatefulSet` provides stable network IDs and per-pod PVCs (brokers/DBs); `DaemonSet` runs one pod per node (Fluent Bit, VPC CNI, node exporters); `Job` runs batch tasks to completion.

39. **How do you size a shared ALB Target Group's `deregistration_delay` and `slow_start`?**
    - Lower `deregistration_delay.timeout_seconds` from the 300s default down to ~15–30s (matching your max HTTP request duration + `preStop` sleep) so rolling updates complete fast without dropping requests. Enable `slow_start.duration_seconds` (~30–60s) so cold Spring Boot pods ramp traffic linearly while warming JVM JIT/DB pools.

40. **How does ALB handle graceful pod shutdown with Spring Boot?**
    - On rollout/scale-in, Kubernetes calls the `preStop` hook (e.g., `sleep 10–15`) while concurrently removing the Pod IP from EndpointSlices and ALB Target Group deregistration, then sends `SIGTERM` to Spring Boot (`server.shutdown=graceful`) so in-flight requests drain before `SIGKILL`.

41. **What ALB routing algorithms exist?**
    - `round_robin` (default), `least_outstanding_requests` (better when request latencies vary significantly), and `weighted_random`.

42. **Why choose `kubernetes.io/ingress.class` vs `spec.ingressClassName`?**
    - `spec.ingressClassName: alb` is the modern Kubernetes `networking/v1` field referencing an `IngressClass` object; the older annotation `kubernetes.io/ingress.class` is deprecated.

---

## 3. VPC Networking, Subnets, IGW, NAT GW & Chained Security Groups (Q43–Q60)

43. **How do you explain a CIDR block like `10.0.0.0/16` and subnetting across 2 or 3 AZs?**
    - `10.0.0.0/16` gives 65,536 total IPv4 addresses (first 16 bits fixed as network). Splitting into `/20` (4,096 IPs) or `/24` (256 IPs) across AZs separates public subnets (ALB, NAT GW), private app subnets (EKS nodes/EC2 ASG), and isolated data subnets (RDS).

44. **How many IP addresses does AWS reserve inside every subnet?**
    - **5 IP addresses** per subnet: network address (`.0`), VPC router (`.1`), AWS DNS (`.2`), future use (`.3`), and broadcast (`.255`). So a `/24` (256 IPs) has 251 usable IPs.

45. **What makes a subnet "public" versus "private" versus "isolated"?**
    - **Public:** Route table sends `0.0.0.0/0` to an Internet Gateway (IGW) (and instances typically have public IPs). **Private:** Route table sends `0.0.0.0/0` to a NAT Gateway (outbound only). **Isolated:** No `0.0.0.0/0` route to IGW or NAT GW (local VPC route only—used for RDS).

46. **Why deploy one NAT Gateway per Availability Zone instead of one shared NAT Gateway?**
    - A single NAT Gateway is a single-AZ failure point and incurs cross-AZ data transfer fees for pods/EC2s in other AZs. One NAT GW per AZ gives AZ independence and eliminates cross-AZ egress charges to the NAT.

47. **What is the role of an Internet Gateway (IGW) in your Multi-AZ VPC?**
    - A horizontally scaled, redundant VPC component providing 1:1 NAT between private and public IPv4 addresses and enabling inbound/outbound traffic for public subnet resources (like external ALBs and NAT Gateways).

48. **What are "chained Security Groups" and why are they better than CIDR rules?**
    - Instead of whitelisting `10.0.1.0/24` inside inbound rules, you reference the source Security Group ID: `ALB-SG` allows `443` from `0.0.0.0/0` → `App-SG` allows `8080` only from `ALB-SG` → `RDS-SG` allows `5432` only from `App-SG`. If ASG/EKS launches new hosts in new subnets, access stays locked tightly without editing CIDRs.

49. **Explain stateful Security Groups vs stateless Network ACLs (NACLs).**
    - **Security Groups** act at the ENI level, allow rules only (no Deny), and are stateful (return traffic permitted automatically). **NACLs** act at the subnet boundary, evaluate Allow + Deny rules in ascending numerical order, and are stateless (must explicitly permit ephemeral return ports `1024–65535`).

50. **What is the "implicit router" (local route) in every VPC route table?**
    - Every route table automatically contains a local route matching the VPC CIDR (e.g., `10.0.0.0/16 → local`), which cannot be deleted and lets subnets within the same VPC communicate internally.

51. **Why add an S3 Gateway VPC Endpoint inside private app subnets?**
    - It adds a free route-table prefix-list route to S3 so private EC2/EKS traffic (reading artifacts, backups, ECR image layer blobs stored on S3) stays on the AWS private backbone and bypasses paid NAT Gateway processing fees.

52. **What is the difference between Gateway Endpoints and Interface Endpoints (PrivateLink)?**
    - **Gateway Endpoints** (only S3 and DynamoDB) use route-table prefix lists and are free. **Interface Endpoints** deploy ENIs with private IPs inside your subnets (hourly + per-GB charges) for services like `ecr.api`, `ecr.dkr`, `secretsmanager`, `ssm`, and `logs`.

53. **Why put EC2/EKS nodes in private subnets if the ALB is already in public subnets?**
    - Removes direct internet-reachable IPs and port scanning surface from compute nodes; only the managed ALB (and optional WAF) faces the internet, reducing blast radius and enforcing centralized TLS termination/filtering.

54. **What are VPC Flow Logs and what traffic do they capture vs exclude?**
    - They record ENI-level IP metadata (source/dest IP, port, protocol, bytes, `ACCEPT`/`REJECT`) sent to CloudWatch Logs or S3. They exclude DNS (`169.254.169.253`), IMDS (`169.254.169.254`), DHCP, and ARP traffic.

55. **What is `enable_dns_hostnames` and `enable_dns_support` on a VPC?**
    - Both generally need to be `true` for Private Hosted Zones, VPC Interface Endpoints private DNS, EKS internal DNS resolution, and RDS private DNS endpoints to resolve cleanly inside the VPC.

56. **How does an ALB span multiple AZs, and how many free IPs does AWS advise per ALB public subnet?**
    - An ALB deploys one or more load balancer nodes per enabled AZ (minimum 2 AZs required). AWS recommends at least `/27` subnets with at least **8 free IP addresses** per subnet for ALB scaling.

57. **Why do you typically avoid opening port `22` (SSH) in App-SG even from a bastion host?**
    - Use **AWS Systems Manager (SSM) Session Manager** via IAM Instance Profile + outbound `443` (or SSM VPC endpoints). No bastion EC2 to patch, no open SSH ports, and every session command is logged in CloudTrail/CloudWatch/S3.

58. **What is the Egress Security Group rule risk if you leave `0.0.0.0/0` open on RDS-SG?**
    - Database instances rarely need outbound internet access. Tightening RDS-SG egress (or leaving it with no outbound internet path in isolated subnets) reduces data exfiltration blast radius if compromised.

59. **Can an EC2 instance have a public IP assigned inside a private subnet?**
    - Technically AWS lets you assign one, but it won't receive internet traffic because the subnet route table lacks a route to an Internet Gateway.

60. **What does `target_group` Cross-Zone Load Balancing do on ALB?**
    - Enabled by default on ALB with no inter-AZ data transfer surcharge (unlike NLB, where cross-zone is off by default and incurs inter-AZ fees), distributing incoming traffic evenly across healthy targets across all enabled AZs.

---

## 4. Encrypted Multi-AZ RDS PostgreSQL (Q61–Q72)

61. **How does RDS Multi-AZ Instance differ from an RDS Multi-AZ DB Cluster?**
    - **Multi-AZ Instance** has 1 primary + 1 synchronous standby (standby cannot serve reads; failover ~60–120s). **Multi-AZ DB Cluster** has 1 writer + 2 readable standbys with semi-synchronous NVMe replication (typically under 35s failover + horizontal read scaling!).

62. **Can an application read from the standby in a standard RDS Multi-AZ Instance deployment?**
    - No—in a standard Multi-AZ instance deployment, the standby sits idle strictly for HA failover and automatic maintenance. Use a Read Replica (async) or Multi-AZ DB Cluster for read scaling.

63. **What happens step by step during an RDS Multi-AZ failover?**
    - AWS detects failure, promotes the synchronous standby to primary, flips the RDS DNS CNAME record to point to the new primary IP (keeping the same endpoint string!), and rebuilds a replacement standby in the old AZ.

64. **How do you encrypt an existing unencrypted RDS PostgreSQL instance at rest?**
    - You cannot flip encryption on directly or change the KMS key of an encrypted DB in place. Create a manual snapshot → copy the snapshot with encryption enabled (choosing your KMS CMK) → restore a new RDS instance from the encrypted copy.

65. **What does RDS encryption at rest actually encrypt?**
    - Underlying storage volumes, automated backups, manual snapshots, and read replicas created from that primary. *(Note: encryption in transit requires enforcing `rds.force_ssl = 1` in the Parameter Group!)*

66. **Why use a DB Subnet Group spanning at least two AZs?**
    - RDS requires a DB Subnet Group covering at least 2 Availability Zones so it knows which isolated private subnets it may place the primary and standby ENIs inside.

67. **Compare `gp2` vs `gp3` storage for RDS PostgreSQL.**
    - `gp3` separates storage size from IOPS (baseline 3,000 IOPS) and throughput (baseline 125 MB/s) at roughly ~20% lower cost than `gp2`, avoiding `gp2` `BurstBalance` credit starvation on small databases.

68. **Can you shrink allocated RDS PostgreSQL storage after scaling up?**
    - No—RDS storage can only scale up (with a 6-hour cooldown between storage modifications). To downsize, dump/restore (`pg_dump`) or migrate via AWS DMS into a smaller new instance.

69. **What is the difference between Automated Backups and Manual Snapshots in RDS?**
    - Automated backups enable Point-in-Time Recovery (PITR) up to 35 days and are deleted when the DB is terminated (unless retained). Manual snapshots persist until explicitly deleted and keep accruing storage cost.

70. **Why place RDS Proxy in front of RDS PostgreSQL for microservices or Lambdas?**
    - It pools and multiplexes thousands of short-lived/spiky connections onto a smaller warm DB backend pool, supports IAM DB auth, pins TLS, and speeds failover recovery by preserving client TCP connections while switching backends.

71. **How do you rotate PostgreSQL credentials with zero downtime?**
    - Store credentials in AWS Secrets Manager (or use Terraform `manage_master_user_password = true`) with automatic Lambda rotation using alternating users or staging labels (`AWSPENDING` / `AWSCURRENT` / `AWSPREVIOUS`) while Spring Boot HikariCP refreshes cleanly.

72. **Which RDS PostgreSQL CloudWatch metrics do you monitor most closely?**
    - `CPUUtilization`, `FreeableMemory`, `FreeStorageSpace`, `DatabaseConnections`, `ReadIOPS` / `WriteIOPS`, `ReadLatency` / `WriteLatency`, and `SwapUsage`.

---

## 5. EC2, Auto Scaling Group (ASG), ALB & High Availability (Q73–Q84)

73. **Why use Launch Templates instead of Launch Configurations in ASG?**
    - Launch Configurations are legacy/deprecated and immutable. Launch Templates support versioning, mixed instance types/Spot + On-Demand, IMDSv2 enforcement, `gp3` EBS encryption, attribute-based instance selection, and zero-downtime Instance Refresh.

74. **What are Min, Desired, and Max capacity in an Auto Scaling Group?**
    - **Min** is the floor (e.g., 2, one per AZ for HA); **Desired** is the active target count (adjusted dynamically by scaling policies); **Max** is the hard ceiling protecting budgets/RDS connections.

75. **Compare Target Tracking, Step, Scheduled, and Predictive Scaling policies.**
    - **Target Tracking** holds a target metric (e.g., 60% CPU or ALB requests/target)—preferred default. **Step Scaling** reacts in discrete increments across alarm thresholds. **Scheduled** uses cron times for predictable daily traffic. **Predictive** uses ML on 14+ days of history to pre-scale ahead of cyclical peaks.

76. **Why change ASG Health Check type from EC2 to ELB?**
    - EC2 checks only hypervisor status—if Spring Boot crashes inside a running Linux VM, ASG won't replace it. Setting health check type to **ELB** replaces instances that fail ALB HTTP health checks (e.g., `/actuator/health/readiness`).

77. **What is the Health Check Grace Period in an ASG?**
    - The buffer window (e.g., 180–300s) after an instance launches during which ASG waits for `user_data` installation and JVM startup before checking ELB health—preventing premature termination loops.

78. **How does ASG Instance Refresh roll out new AMIs/app versions cleanly?**
    - Point ASG to a new Launch Template version and start Instance Refresh setting Minimum/Maximum healthy percentage (e.g., `100%`/`200%` to launch new before terminating old), optional Checkpoints (pause at 50%), Bake time, Skip matching, and Auto rollback on health failures.

79. **What is an ASG Warm Pool?**
    - Pre-initialized instances kept in a Stopped, Running, or Hibernated state attached to the ASG so sudden scale-outs skip slow boot/User Data dependency downloads.

80. **What do ASG Termination Policies decide during scale-in?**
    - Default policy picks the AZ with the most instances (rebalancing across AZs first), then terminates the instance with the oldest Launch Template/configuration, then closest to the next billing hour (or random).

81. **Why use Golden AMIs (Packer / EC2 Image Builder) instead of heavy `user_data` scripts?**
    - Heavy `user_data` downloading packages/JDK/JARs at boot slows scale-outs by minutes and fails if external yum/apt/Maven mirrors blip. Baking immutable Golden AMIs cuts boot time to ~20–30 seconds and guarantees reproducible patching.

82. **What is IMDSv2 and why enforce it on your EC2 Launch Template?**
    - Instance Metadata Service v2 (`HttpTokens: required`) mandates a session token obtained via HTTP `PUT` before querying `169.254.169.254` (plain `curl GET` returns `401`), mitigating SSRF IAM credential theft.

83. **How do ASG Lifecycle Hooks help during scale-in or scale-out?**
    - They pause instances in `Pending:Wait` (prep/warm-up) or `Terminating:Wait` (log shipping/draining active connections) up to 1 hour, firing EventBridge/SSM/Lambda before calling `CompleteLifecycleAction`.

84. **How does ALB handle EC2 auto-recovery across AZs when one AZ goes down?**
    - ALB stops routing to unhealthy targets in the failed AZ (respecting target group `dns_failover` healthy thresholds) and sends 100% of traffic to healthy instances in the remaining AZ(s), while ASG attempts rebalancing into healthy AZs.

---

## 6. Modular Terraform, S3 Remote State, Jenkins CI/CD, IAM & CloudWatch (Q85–Q100)

85. **Why structure Terraform into reusable modules rather than one flat `main.tf`?**
    - Modules (`modules/vpc`, `modules/eks`, `modules/rds`, `modules/asg`) encapsulate standards (encryption, tagging, Multi-AZ), keep DRY code across dev/staging/prod, isolate blast radius, and speed up reviews/plans.

86. **What changed in modern Terraform S3 remote state locking (`use_lockfile`)?**
    - In current Terraform (`1.11+`), the S3 backend supports native lockfile locking via `use_lockfile = true`, creating a `.tflock` file in S3 via conditional writes. DynamoDB-based locking is deprecated and scheduled for removal in a future minor release.

87. **Which S3 IAM actions does `use_lockfile = true` require?**
    - `s3:GetObject`, `s3:PutObject`, and `s3:DeleteObject` on the `*.tflock` object path (note `s3:DeleteObject` is not required on the state file itself!). Always enable S3 Versioning and SSE encryption on the state bucket.

88. **Why should you never commit `terraform.tfstate` to Git?**
    - State files store sensitive attributes (DB strings, tokens, resource IDs) in plaintext—even variables marked `sensitive = true` end up written into `terraform.tfstate`! Git also lacks concurrent state locking.

89. **Explain `terraform init`, `plan`, `apply`, `refresh`, `validate`, and `fmt`.**
    - `fmt` formats HCL; `validate` checks syntax/schema locally; `init` pulls providers/modules & binds remote backend; `plan` compares desired code vs remote state/live infra (refreshing state); `apply` executes the exact planned API calls.

90. **Compare `count` vs `for_each` in Terraform modules.**
    - `count` indexes resources numerically (`[0]`, `[1]`), so deleting index `0` causes Terraform to shift and destroy/recreate downstream items! `for_each` indexes by map keys/strings (`["orders-svc"]`), making additions/deletions safe and targeted.

91. **What do Terraform lifecycle rules `prevent_destroy`, `ignore_changes`, and `create_before_destroy` do?**
    - `prevent_destroy` blocks accidental deletion (critical on RDS/S3/KMS); `ignore_changes` prevents fighting external controllers (like ASG `desired_capacity` or Argo CD image tags); `create_before_destroy` builds replacement infra (Launch Template/SG) before destroying the old one for zero downtime.

92. **How do you keep RDS master passwords out of `terraform.tfstate`?**
    - Set `manage_master_user_password = true` on `aws_db_instance`/`aws_rds_cluster` so RDS generates and rotates the secret directly inside Secrets Manager without writing plaintext to state.

93. **How do you handle Terraform state separation across dev, staging, and prod?**
    - Use separate backend keys/folders (`envs/dev/`, `envs/prod/`) or separate AWS accounts per environment rather than relying solely on CLI workspaces—minimizing accidental apply mistakes against Prod.

94. **How should Jenkins running on EC2 authenticate to AWS to execute Terraform or push artifacts?**
    - Attach a least-privilege **EC2 Instance Profile IAM Role** (accessed via IMDSv2) instead of storing long-lived `AWS_ACCESS_KEY_ID`/`SECRET_ACCESS_KEY` inside Jenkins Credentials. (For external SaaS CI like GitHub Actions, use OIDC instead.)

95. **What does a typical Jenkins CI/CD pipeline stage flow look like for your EC2/ASG Spring Boot project?**
    - Git webhook trigger → Maven build + unit tests → SonarQube/Trivy scan → package JAR / upload versioned artifact to S3 (or bake Golden AMI via Packer) → `terraform fmt/validate/plan` → manual approval gate (Prod) → `terraform apply` / ASG Instance Refresh → post-deploy smoke test + Slack notification.

96. **What is the IAM privilege escalation trap with `iam:PassRole`?**
    - If Jenkins or a user has broad `iam:PassRole (*)` plus `ec2:RunInstances`, they can launch an EC2 attaching an `AdministratorAccess` role and steal admin creds from IMDS! Always restrict `iam:PassRole` to specific approved role ARNs.

97. **What does CloudWatch Agent collect that default EC2 metrics miss?**
    - Default hypervisor metrics monitor CPU, network, and disk I/O—not OS memory (`mem_used_percent`), disk space (`disk_used_percent`), or application logs. Install the CloudWatch Agent via Golden AMI / SSM.

98. **Which CloudWatch Alarms do you attach to your ALB + ASG + RDS stack?**
    - **ALB:** `HTTPCode_Target_5XX_Count`, `UnHealthyHostCount`, `TargetResponseTime` (p95/p99). **ASG/EC2:** `CPUUtilization`, `mem_used_percent`, `disk_used_percent`, `StatusCheckFailed`. **RDS:** `FreeStorageSpace`, `FreeableMemory`, `DatabaseConnections`, `Read/WriteLatency`.

99. **How do you reduce CloudWatch Logs spend on Java Spring Boot apps?**
    - Set explicit log group retention periods (e.g., 14–30 days hot, archive older logs to S3), suppress repetitive `/actuator/health 200 OK` logs in Fluent Bit/agent, and route infrequently queried log groups to CloudWatch Logs Infrequent Access.

100. **What are Terraform `data` sources vs `resource` blocks, and give an example from your project?**
     - `resource` creates and manages lifecycle (e.g., `aws_vpc`, `aws_db_instance`). `data` reads existing attributes managed outside the stack (e.g., `data.aws_ami.ubuntu_latest`, `data.aws_availability_zones.available`, or `data.aws_subnets` tagged for EKS).

---

# Part 2: 100 Most Asked Scenario-Based Questions on Your Projects (S1–S100)

## 1. React SPA, S3, CloudFront, OAC, WAF & Route 53 Scenarios (S1–S18)

1. **You blocked public access on S3 and configured CloudFront OAC, yet users get `403 AccessDenied` on every page. How do you debug?**
   - Check: (1) S3 bucket policy matches the exact CloudFront distribution ARN (`aws:SourceArn`), (2) object exists (`DefaultRootObject = index.html`), (3) if objects use SSE-KMS, confirm the KMS CMK policy allows `cloudfront.amazonaws.com` `kms:Decrypt`, and (4) verify OAC signing is set to **Sign requests**.

2. **A user navigates directly to `https://www.example.com/orders/123` and hits browser refresh—getting 403/404 XML `AccessDenied`. Why does clicking inside the app work, while refreshing breaks?**
   - In-app clicks are routed client-side by React Router; refreshing sends a literal `GET /orders/123` to S3 where no file exists. Add a CloudFront Function rewriting extensionless paths to `/index.html` while keeping `/api/*` behaviors untouched.

3. **You deployed a fresh React build to S3, yet users still see the old UI for hours. Root cause and permanent fix?**
   - CloudFront cached `index.html` with a long TTL. Fix immediately with a CloudFront invalidation on `/index.html`. Permanently configure CI (`aws s3 sync`) to upload `index.html` with `Cache-Control: no-cache` and hashed assets with `max-age=31536000, immutable`.

4. **Your CloudFront Terraform deploy fails complaining the ACM certificate ARN is invalid even though it shows `ISSUED` in the console. Why?**
   - The certificate was requested in your workload region (e.g., `ap-south-1` or `us-east-2`) instead of `us-east-1`. Add an aliased Terraform AWS provider for `us-east-1` strictly for CloudFront ACM certs and WAF Web ACLs.

5. **Your React SPA makes a `POST` API call to `api.example.com` and the browser console shows a CORS error, while Postman succeeds with `200 OK`. Why?**
   - Browsers enforce Same-Origin Policy + preflight `OPTIONS` requests; Postman ignores CORS. Fix Spring Boot CORS config (`@CrossOrigin` / `CorsConfigurationSource`) to allow your exact CloudFront origin + headers/methods, or serve `/api/*` via a second origin behavior on the same CloudFront domain.

6. **A bot starts sending 2,000 req/min to `/api/login` through CloudFront. How do you block it without affecting legitimate users?**
   - Add an AWS WAF Rate-Based Rule scoped strictly to URI path `/api/login` (e.g., threshold 100 req/5min per IP returning `429`), plus AWS Managed Bot Control rule groups. Note: test in **Count** mode first to avoid false positives!

7. **After enabling `AWSManagedRulesCommonRuleSet`, legitimate file-upload API requests suddenly fail with `403 Forbidden`. Fix?**
   - Likely hitting `SizeRestrictions_BODY` (>8 KB inspected body) or `CrossSiteScripting_BODY` rules inside the managed rule group. Check WAF sampled requests/logs to find the exact triggering rule label, override only that sub-rule to Count or scope an exclusion to the upload path.

8. **An automated security audit discovers someone can bypass CloudFront and hit your External ALB directly via its public `amazonaws.com` DNS name, dodging AWS WAF. How do you lock it down?**
   - Add a secret custom HTTP header (e.g., `X-Origin-Verify`) injected by CloudFront and verified by an ALB listener rule (return `403` if missing), and restrict the ALB Security Group ingress strictly to the AWS-managed CloudFront origin-facing prefix list (`com.amazonaws.global.cloudfront.origin-facing`).

9. **You accidentally deleted the `_acm-validation` CNAME in Route 53, and 60 days later users see expired SSL warnings on CloudFront. Fix?**
   - Recreate the DNS validation CNAME immediately from ACM so renewal resumes (or request a replacement cert). Prevent recurrence by managing validation records in Terraform with protection and setting CloudWatch alarms on `DaysToExpiry < 30`.

10. **A teammate configured a CloudFront Custom Error Response mapping `403 → /index.html (200 OK)`, and now unauthenticated `/api/users` calls return React HTML instead of JSON 403. Why?**
    - Global Custom Error Responses apply to every origin on that distribution, catching backend ALB 403/404 responses! Remove the global mapping and handle SPA fallback via a CloudFront Function attached strictly to the S3 default behavior.

11. **You want to switch a live React app from legacy S3 Website Hosting (public) to private S3 + OAC with zero downtime. Sequence?**
    - Create CloudFront + OAC alongside existing public access (confirm OAC bucket policy statement works) → test via `.cloudfront.net` → cut Route 53 Alias over → monitor `200 OK` traffic & `403` errors → remove public bucket policy and enable all 4 S3 Block Public Access flags.

12. **A CI build accidentally overwrote S3 assets with an older bundle and dropped production CSS chunks referenced by cached users' browsers. Fix?**
    - Enable S3 Versioning on the SPA bucket to restore previous chunks immediately. In CI, deploy versioned JS/CSS assets without `--delete` immediately (retain prior release chunks for 24–48h via Lifecycle rule), then upload the new `index.html` last!

13. **Your Route 53 hosted zone fails to validate an ACM certificate after 48 hours stuck in `Pending Validation`. Troubleshooting?**
    - Verify registrar NS records match the Route 53 public hosted zone NS records (`dig NS example.com`), check for duplicate trailing domain names (`_abc.example.com.example.com`), and confirm DNS propagation externally.

14. **CloudFront cache hit ratio dropped from 92% to 15% overnight after a developer changed the Cache Policy. Culprit?**
    - They forwarded a high-cardinality header/cookie/query string (like `Authorization`, `User-Agent`, timestamp `?t=`, or session cookies) inside the **Cache Policy** instead of the **Origin Request Policy**—fragmenting the cache key per user!

15. **Your security team requires zero plain HTTP requests touching your app or S3. Checklist?**
    - Set CloudFront Viewer Protocol Policy to `redirect-to-https` (or `https-only`), add HSTS response headers via a CloudFront Response Headers Policy, attach an S3 bucket policy explicit Deny where `aws:SecureTransport == false`, and redirect port `80 → 443` on the ALB.

16. **A company wants to serve private S3 documents (invoices) only to logged-in users via CloudFront—not via shared public links. Design?**
    - Switch from plain OAC-only gating to **CloudFront Signed URLs** or **Signed Cookies**: Spring Boot verifies user JWT, mints a short-lived signed URL (5–15 min expiry) using a CloudFront Key Group private key (stored in Secrets Manager), and CloudFront validates signature at the edge before OAC fetches S3.

17. **During a Terraform run creating CloudFront + OAC + S3 Bucket Policy, you hit a cycle error or CloudFront takes 12 minutes to apply. How do you handle it?**
    - CloudFront global propagation normally takes 5–15 minutes—that's expected. Break circular references by keeping `aws_s3_bucket_policy` as a standalone resource referencing `aws_cloudfront_distribution.this.arn` (not inline inside `aws_s3_bucket`).

18. **An attacker floods your static assets expecting huge S3 egress charges. Does CloudFront protect you?**
    - Edge cache hits serve straight from CloudFront POPs (and origin transfer S3 → CloudFront is free under AWS pricing), preventing origin overwhelm; pair AWS WAF rate limiting + AWS Shield Standard/Advanced for DDoS scaling cost protection.

---

## 2. EKS, Shared External ALB, ALB Controller (`ip` mode) & Spring Boot Scenarios (S19–S40)

19. **You create an Ingress in EKS for a Spring Boot microservice, and `ADDRESS` stays empty forever (`<pending>`). Debug checklist?**
    - Inspect `kubectl describe ingress <name>` events and `kubectl logs -n kube-system -l app.kubernetes.io/name=aws-load-balancer-controller`. Top causes: missing `kubernetes.io/role/elb = "1"` tags on public subnets, missing IAM/Pod Identity permissions on LBC, typo in `ingressClassName: alb`, or missing `--cluster-name` arg on LBC.

20. **Your shared External ALB was created fine, yet hitting `api.example.com/orders` returns `503 Service Unavailable`. Systematic debugging?**
    - Verify Target Group health in EC2 console → check if Pod IPs are registered (if 0 targets, check Service `selector` matching Pod labels & EndpointSlices!) → if unhealthy, verify healthcheck path annotation (`/actuator/health/readiness`), container port, and whether `App-SG` allows inbound port `8080` from `ALB-SG`.

21. **Two microservices share one External ALB (`group.name: shared-api`), and suddenly Microservice B's Ingress gets overwritten or routed to Microservice A. Why?**
    - Conflicting listener path rules or missing `alb.ingress.kubernetes.io/group.order`! When one team defines wildcard `/` at higher priority (lower order number), it steals `/orders/*`. Assign explicit unique `group.order` values per service and avoid overlapping path patterns.

22. **You scale an EKS deployment rapidly during peak traffic, and new Spring Boot pods sit `Pending` with `InsufficientCidrBlocks` in VPC CNI logs—even though the VPC console shows 400 free IPs! Root cause?**
    - **Subnet IP fragmentation under Prefix Delegation!** Prefix delegation requires contiguous `/28` (16-IP) blocks aligned on 16-address boundaries; mixed workloads (ALB ENIs, RDS, Lambda, old pods) scattered single IPs across `/28` blocks. Fix by removing orphaned ENIs, using a dedicated pod subnet via custom networking, or reserving CIDR prefix space.

23. **Your Spring Boot microservice passes `target-type: instance` fine, but switching to `target-type: ip` causes Target Group health checks to fail with `Request timed out`. Why?**
    - In `ip` mode, traffic goes straight from the ALB ENI to the Pod ENI (vpc-cni secondary IP). If node/pod Security Groups only allowed NodePort (`30000–32767`) instead of the container port (`8080`) from `ALB-SG`, packets drop silently! Update `App-SG` inbound rule to permit `8080` from `ALB-SG`.

24. **During a rolling update on Spring Boot behind ALB `ip` mode, users see brief spikes of HTTP `502` errors for ~10 seconds per pod swap. Why?**
    - Pod received `SIGTERM` and closed port `8080` before ALB finished removing the Pod IP from the Target Group. Add a `lifecycle.preStop` hook (`sleep 15`), enable Spring Boot `server.shutdown=graceful`, set `terminationGracePeriodSeconds: 45`, and confirm Target Group `deregistration_delay` aligns properly.

25. **Every time RDS PostgreSQL blinks for 5 seconds, ALL 12 replicas of your Order Spring Boot service crash-loop simultaneously! Culprit?**
    - `livenessProbe` hits `/actuator/health` which checks DB connectivity! Move DB checks strictly to `readinessProbe` (temporarily drops pod from ALB traffic without restarting) and keep `livenessProbe` targeting `/actuator/health/liveness` (local JVM health only).

26. **A Spring Boot pod on EKS enters `OOMKilled` (Exit Code 137) during a traffic burst even though `-Xmx1024m` sits inside a `1536Mi` memory limit. Fix?**
    - JVM Metaspace, thread stacks, GC structures, and native Netty/direct buffers pushed RSS past `1536Mi` cgroup limit. Switch to `-XX:MaxRAMPercentage=70.0`, raise pod limit based on actual peak memory in Metrics Server/Prometheus, and avoid tight memory limits.

27. **A newly deployed Spring Boot pod gets stuck in `CrashLoopBackOff` with no clear output in `kubectl logs`. How do you find the real error?**
    - Run `kubectl logs <pod> --previous` (fetches logs from the crashed container), `kubectl describe pod <pod>` (check Exit Code, Last State, failing probes/mounts), and check ExternalSecret sync status (`kubectl get externalsecret`) if DB password env vars failed to inject.

28. **You delete an EKS microservice Ingress and Terraform tries destroying the VPC, hanging for 30 minutes. Root cause?**
    - The AWS Load Balancer Controller created the ALB and managed Security Groups outside Terraform's state; finalizers or lingering ENIs block subnet/IGW deletion. Delete Kubernetes Ingress/Service manifests first and verify ALBs are deleted before running `terraform destroy`.

29. **You run a rolling deployment of Spring Boot with `alb.ingress.kubernetes.io/group.name`, and suddenly TLS certificates fail when adding a new domain `billing.example.com`. Fix?**
    - Add the new ACM cert ARN to `alb.ingress.kubernetes.io/certificate-arn` (comma-separated) or rely on LBC SNI auto-certificate discovery matching ACM hostnames automatically. Note ALB supports up to 25 SNI certs per listener by default.

30. **One microservice on EKS is slow because its pods randomly sit on nodes in AZ-A while calling an RDS writer running in AZ-B, paying latency and cross-AZ charges. Fix?**
    - Notice ALB Cross-Zone balances traffic evenly, while pods talking to a single-AZ RDS writer cross AZs whenever pods land outside the writer's AZ. Use Topology Spread Constraints (`topology.kubernetes.io/zone`) for HA distribution (for write-heavy apps, evaluate Read Replicas/Multi-AZ DB Cluster or weigh AZ-affinity vs AZ-outage risk).

31. **Your pods intermittently see 5-second DNS lookup delays when calling internal Kubernetes Services or RDS endpoint hostnames. Diagnosis?**
    - Classic Linux `ndots:5` query amplification + UDP conntrack race condition in Linux kernels. Fix by deploying **NodeLocal DNSCache**, lowering `ndots` (`ndots:2` in pod `dnsConfig`), and checking CoreDNS CPU scaling.

32. **An ALB health check hits `/actuator/health/readiness` and keeps marking healthy Spring Boot pods as unhealthy (`Health checks failed with these codes: [401]`). Culprit?**
    - Spring Security intercepts `/actuator/health/**` requiring JWT auth! Permit `/actuator/health/readiness` and `/actuator/health/liveness` without auth in your `SecurityFilterChain`, or use an isolated Actuator management port matching `alb.ingress.kubernetes.io/healthcheck-port`.

33. **Your team wants to run two Spring Boot apps on the same EKS cluster, where App A handles payments and MUST talk to RDS, while App B handles public banners and must NOT touch RDS. How do you restrict at network level?**
    - Enable **Security Groups for Pods** (trunk ENI per node assigning dedicated SG to App A's pods) or deploy Kubernetes **NetworkPolicies** (blocking egress to RDS CIDR from App B pods) + separate EKS Pod Identity IAM roles.

34. **A Spring Boot pod uses HikariCP + Kubernetes HPA scaling from 3 to 40 pods during a surge—and immediately crashes RDS PostgreSQL with `too many connections`. Fix?**
    - 40 pods × 20 max pool size = 800 connections! Immediately lower `spring.datasource.hikari.maximum-pool-size` (e.g., 5–10), cap HPA `maxReplicas`, and deploy **Amazon RDS Proxy** to pool connections centrally.

35. **An upgrade of EKS from 1.34 to 1.35 leaves pods unable to provision new ALBs or throwing deprecated API errors. Pre-upgrade check?**
    - Always audit `eks-addon` / AWS Load Balancer Controller version compatibility (check GitHub release notes—e.g., `v3.8.0` CRD steps if coming from older versions), scan manifests with `kubent`/`pluto` for deprecated APIs, upgrade control plane → add-ons → managed node groups one minor version at a time (staying in standard support 1.35–1.37 as of late 2026).

36. **A developer executes `kubectl get pods` locally and gets `error: You must be logged in to the server (Unauthorized)`. Quick triage?**
    - Check `aws sts get-caller-identity` (confirm right AWS account/IAM role), run `aws eks update-kubeconfig --name <cluster> --region <reg>`, and confirm your IAM ARN has an **EKS Access Entry** (or `aws-auth` ConfigMap mapping on legacy clusters).

37. **Your External Secrets Operator fails to sync the RDS password from Secrets Manager into a Kubernetes Secret. Troubleshooting?**
    - Verify Pod Identity / IRSA trust policy on the ESO ServiceAccount, confirm IAM policy grants `secretsmanager:GetSecretValue` strictly on the exact Secret ARN, check `ClusterSecretStore` status (`kubectl describe clustersecretstore`), and ensure VPC private subnets have Secrets Manager access (NAT GW or Interface Endpoint).

38. **A Spring Boot pod needs to handle large file uploads (50 MB) through External ALB, and the request fails quickly with `413` or resets. Checks?**
    - Check Spring Boot `spring.servlet.multipart.max-file-size` / `max-request-size`, NGINX/proxy caps if present, ALB idle timeout (default 60s), and AWS WAF `SizeRestrictions_BODY` rule! Even better: generate **S3 Presigned PUT URLs** in Spring Boot so browsers upload 50 MB directly to S3, bypassing EKS and ALB memory completely.

39. **Why might AWS Load Balancer Controller fail to create or update an ALB after upgrading controller version?**
    - LBC upgrades sometimes introduce new required IAM permissions (for example, `v3.7.0` added `ec2:ValidateSecurityGroupQuotasForInterface`) or updated CRD schemas. Always diff the release notes' IAM policy JSON and apply vended CRDs before bumping controller images.

40. **Your EKS worker nodes sit in private subnets, and `docker pull` from ECR fails with `ImagePullBackOff`. Root causes?**
    - Verify node IAM role includes `AmazonEC2ContainerRegistryReadOnly`, subnets have either NAT GW or `ecr.api` + `ecr.dkr` Interface Endpoints + S3 Gateway Endpoint (for image layers), and verify image architecture matches node CPU (`amd64` vs `arm64` Graviton!).

---

## 3. VPC, NAT Gateway, Routing & Security Group Scenarios (S41–S56)

41. **Your private EC2/EKS app can query RDS (`5432`), yet `curl https://api.stripe.com` times out completely. Checklist?**
    - Confirm private subnet route table points `0.0.0.0/0 → NAT Gateway`, the NAT Gateway lives inside a public subnet whose route table points `0.0.0.0/0 → IGW`, outbound SG allows `443`, and NACL allows outbound `443` + inbound ephemeral ports (`1024–65535`).

42. **An engineer accidentally deployed the NAT Gateway inside a private subnet via Terraform. What happens?**
    - Outbound traffic from private instances hits the NAT Gateway and dead-ends because the NAT's own subnet lacks a `0.0.0.0/0 → IGW` route. Recreate the NAT GW inside a public subnet and update private route tables.

43. **You hit `ErrorPortAllocation` spikes on your NAT Gateway during a flash sale while private Spring Boot apps call an external webhook. Fix?**
    - Each NAT Gateway IP supports ~55,000 concurrent connections per destination IP:port. Attach secondary Elastic IPs (up to 8 total per NAT GW), add per-AZ NAT Gateways, enable HTTP Keep-Alive connection reuse in Spring Boot `RestClient`/`WebClient`, and add S3/ECR VPC Endpoints to offload AWS calls.

44. **Your AWS bill shows $1,400/month in NAT Gateway Data Processing charges even though external API traffic is tiny. Culprit?**
    - Private EC2/EKS nodes are pulling gigabytes of container images from ECR, uploading logs to CloudWatch, or copying backups to S3 through the NAT Gateway. Attach free S3/DynamoDB Gateway Endpoints and evaluate Interface Endpoints for high-volume AWS services.

45. **A developer adds an explicit Deny rule inside RDS-SG to block a rogue IP, yet Terraform fails validation. Why?**
    - Security Groups are allow-only. To explicitly block a CIDR/IP at the network level, use a Network ACL (NACL) Deny rule (evaluated lowest rule number first) or WAF for HTTP traffic.

46. **You configure chained SGs (`ALB-SG → App-SG → RDS-SG`), and suddenly an engineer asks why RDS is refusing connections from an EC2 created via a different module. Fix?**
    - The new EC2 wasn't attached to `App-SG`! Chained SGs check membership in the referenced SG ID, not the subnet CIDR. Attach `App-SG` (or add an explicitly documented SG-ID rule on `RDS-SG` for approved consumers like jump/migration tasks).

47. **Someone modified the public subnet NACL to allow only `80` and `443` inbound and `80`/`443` outbound—and instantly broke the entire web app! Why?**
    - NACLs are stateless! Blocking outbound/inbound ephemeral return ports (`1024–65535`) dropped every TCP response packet returning from the backend or external APIs.

48. **A teammate deployed Terraform with `10.0.1.0/28` for EKS worker nodes and `terraform apply` succeeded, then scaling nodes fails with insufficient IPs. Math check?**
    - A `/28` holds 16 total IPs minus 5 AWS-reserved IPs = **11 usable IPs**! You cannot run ALB nodes, EKS worker nodes, AND pod secondary IPs in `/28`. Size subnets properly (e.g., `/20` or `/22` for EKS pod subnets; minimum `/26` even for a single prefix delegation block).

49. **An ALB health check fails after a network tweak even though EC2 responds to `curl localhost:8080/actuator/health` via SSM. Debug?**
    - Check: (1) Is Spring Boot bound to `127.0.0.1` instead of `0.0.0.0`? (2) Does `App-SG` allow inbound `8080` from `ALB-SG`? (3) Does `ALB-SG` allow outbound `8080` to `App-SG`? (4) Check private/public subnet NACLs.

50. **An architect asks you to prove whether `EC2-App` can hit `RDS:5432` without SSHing or installing `tcpdump`. Tool?**
    - **AWS VPC Reachability Analyzer**—run a path test from the EC2 ENI to the RDS ENI on TCP `5432` and read the exact blocking SG/NACL/route rule ID in seconds.

51. **A company wants zero internet egress from the isolated RDS subnet while still letting a DBA occasionally run `psql` queries. Design?**
    - Keep RDS strictly in isolated subnets (no IGW/NAT). Grant DBA **SSM Session Manager port forwarding** (`AWS-StartPortForwardingSessionToRemoteHost`) through an ephemeral/hardened private EC2 admin instance attached to an approved SG referencing `RDS-SG`, logging all sessions via IAM + CloudTrail.

52. **One Availability Zone (`ap-south-1a`) suffers a full power outage in your 2-AZ VPC architecture. What happens to your NAT GW and ALBs?**
    - Because each AZ has its own NAT GW and ALB node, `ap-south-1b` continues processing requests seamlessly—provided your remaining AZ holds enough spare EC2/EKS capacity (N+1 headroom!) to absorb 100% of traffic without waiting for slow autoscaling.

53. **You attach a private EC2 instance to an S3 Gateway Endpoint, yet `aws s3 cp` to your artifact bucket throws `403 AccessDenied`. Why?**
    - Check the **VPC Endpoint Policy** (separate from IAM Role and S3 Bucket Policy!). Endpoint policies act as a restrictive guardrail—if it allows only `bucket-A`, accessing `bucket-B` fails even with `AdministratorAccess` on the EC2 role.

54. **Your VPC Flow Logs show `REJECT` on port `5432` between `10.0.10.25` and `10.0.30.14`, and both SGs look right. Next check?**
    - Check the Network ACL on both subnets (Flow Logs record both SG and NACL rejects), verify subnet associations (maybe subnet isn't attached to the custom route table!), and remember to inspect `REJECT` direction (request vs return ephemeral port!).

55. **You need to peer your EKS VPC (`10.0.0.0/16`) with a legacy reporting VPC (`10.0.0.0/16`). Why does VPC Peering fail and how do you solve it?**
    - VPC Peering strictly forbids overlapping CIDRs. Expose only the reporting API/DB behind an NLB + **AWS PrivateLink Endpoint Service** (consumed via an Interface Endpoint IP inside your VPC), or use **VPC Lattice** for HTTP/gRPC.

56. **You configure public subnets in Terraform with `map_public_ip_on_launch = true` and security scanners flag it as risky. Fix?**
    - Turn `map_public_ip_on_launch = false` on public subnets—only managed ALBs and NAT Gateways (which get AWS-assigned/Elastic IPs automatically) belong in public subnets anyway; compute instances sit in private subnets.

---

## 4. Multi-AZ RDS PostgreSQL Scenarios (S57–S70)

57. **Your RDS PostgreSQL instance was originally created unencrypted in dev/prod, and compliance now mandates KMS CMK encryption at rest. Exact migration steps?**
    - RDS cannot encrypt in place. Quiesce writes briefly (or use DMS CDC for near-zero downtime) → take manual snapshot → copy snapshot with KMS CMK encryption enabled → restore new encrypted DB instance → verify → swap endpoint (Route 53 CNAME / Secrets Manager) → decommission unencrypted DB.

58. **An AZ outage triggers Multi-AZ RDS failover (~60–90s), yet your Spring Boot pods keep throwing `PSQLException: Connection refused` for 10 minutes afterward. Why?**
    - **JVM DNS caching / stale connection pool sockets!** Old pooled connections hang onto the dead AZ IP, and default JVM DNS TTL caches indefinitely when a security manager is set or too high. Set JVM `networkaddress.cache.ttl=10`, tune HikariCP `maxLifetime` / `connectionTimeout`, or deploy **Amazon RDS Proxy**.

59. **Your database hits `FreeStorageSpace = 0` (disk-full) at midnight and enters `storage-full` state blocking writes. Emergency fix + guardrail?**
    - Immediately call `modify-db-instance` to increase allocated storage (at least 10% headroom, e.g., 100→150 GB). Long-term, enable Storage Autoscaling with a sane `max_allocated_storage` cap, attach CloudWatch alarms at `< 20%` free storage, and monitor PostgreSQL table/WAL bloat (`pg_stat_user_tables`).

60. **An engineer accidentally deleted `max_allocated_storage` limits and a runaway ETL job bloated RDS PostgreSQL from 200 GB to 3 TB. Can you shrink it back?**
    - No—AWS RDS allocated storage cannot be shrunk in place. Clean bad rows, provision a new 250 GB RDS instance, migrate via AWS DMS (Full Load + CDC) or `pg_dump`/`pg_restore`, verify checksums, and swap endpoints during a brief maintenance window.

61. **A developer accidentally dropped a critical table in production RDS PostgreSQL at 2:15 PM. Recovery plan?**
    - Use **RDS Point-in-Time Recovery (PITR)** restoring a new DB instance to 2:14 PM (RDS Multi-AZ backups support PITR up to 35 days). Extract only the dropped table (`pg_dump -t orders` → restore into live prod DB) instead of blindly overwriting 20 minutes of live new transactions across other tables!

62. **Your team turned on RDS `gp2` at 100 GB, and nightly report queries crawl with huge `ReadLatency` spikes. Culprit?**
    - `BurstBalance` exhaustion! A 100 GB `gp2` disk bursts to 3,000 IOPS only while credits last, then throttles to 300 IOPS baseline. Switch online (zero downtime) to **`gp3`** (flat 3,000 baseline IOPS + 125 MB/s throughput, typically ~20% cheaper).

63. **Security auditors fail your RDS PostgreSQL because connections allow unencrypted plaintext TCP on port `5432`. Fix?**
    - Modify a custom RDS Parameter Group setting `rds.force_ssl = 1` (dynamic or reboot check per version), attach it to the DB, and configure Spring Boot JDBC URLs with `sslmode=verify-full` + AWS RDS CA bundle certificate.

64. **Your RDS PostgreSQL CPU pegs at 99% during peak traffic, and query logs show heavy read-only reporting queries starving checkout writes. Fix?**
    - Add an **RDS Read Replica** (or switch to Multi-AZ DB Cluster with 2 readable standbys), route reporting/BI traffic strictly to the read endpoint, analyze slow queries with RDS Performance Insights / `pg_stat_statements`, and add missing composite indexes.

65. **You need to test whether Multi-AZ RDS failover actually works without breaking customer traffic. How?**
    - During a scheduled maintenance/GameDay window in staging (or off-peak prod), trigger **Reboot with Failover** via RDS console/CLI (or an AWS FIS experiment), time actual end-to-end app recovery, verify HikariCP/DNS reconnection, and document observed RTO.

66. **Your Jenkins/Terraform pipeline attempts to modify the RDS `engine_version` or `availability_zone` and fails or proposes replacing the database! Action?**
    - Check `terraform plan` carefully—changes like DB identifier, KMS key, or snapshot source trigger `must be replaced` (data loss!). Enable `deletion_protection = true` on RDS, `prevent_destroy = true` in Terraform, and use **Blue/Green Deployments for RDS** for major PostgreSQL upgrades with `<1 minute` cutover downtime.

67. **A staging RDS PostgreSQL instance runs idle 70% of the week and costs $400/month. Options?**
    - Schedule automated stop/start via EventBridge + Lambda (note: AWS auto-restarts stopped RDS instances after 7 days!) or migrate staging to **Aurora Serverless v2 with Auto-Pause (0 ACU)** (note ~15s cold resume timeout).

68. **After upgrading Spring Boot dependencies, your DB password stopped working because a scheduled rotation ran in Secrets Manager. Root cause?**
    - The app loaded `SPRING_DATASOURCE_PASSWORD` once at startup as a static env var rather than re-fetching from Secrets Manager on auth failures (or via Secrets Manager JDBC wrapper / ExternalSecrets + rolling reload). Wire credential refresh into the datasource driver or restart cleanly via Reloader.

69. **Your database snapshot bill grows silently month after month even after deleting old test environments. Why?**
    - Terraform set `skip_final_snapshot = false`, leaving orphaned manual/final snapshots behind forever (unlike automated backups, manual snapshots never expire automatically!). Audit and prune stale snapshots, and consider AWS Backup lifecycle rules moving older snapshots to cold storage.

70. **Two different microservices hit the same RDS PostgreSQL instance, and an aggressive migration script locks the `orders` table for 2 minutes, taking down Checkout. Guardrails?**
    - Set `statement_timeout` and `lock_timeout` on the DB user/role, separate DB users with least privilege (app user vs migration user vs read-only analytics user), and follow **Expand-and-Contract** schema migrations (`CREATE INDEX CONCURRENTLY`).

---

## 5. EC2, ASG, ALB & Jenkins Deployment Scenarios (S71–S84)

71. **You deploy a new Spring Boot JAR via Jenkins + ASG Instance Refresh, and the refresh hangs at 50% then rolls back. Debug?**
    - Inspect ASG Activity History for the exact failure message (`Failed to reach InService` / ELB unhealthy), SSH/SSM into a freshly failed instance (temporarily disable rollback/attach lifecycle hook if needed), read `/var/log/cloud-init-output.log` for `user_data` errors, and read Spring Boot startup logs for missing env vars/DB auth errors.

72. **During a traffic surge, ASG scales from 2 → 8 instances, yet users still hit `504` timeouts for 4 minutes while new EC2s finish booting. Fix?**
    - Slow `user_data` downloading JDK/packages at launch! Bake a **Golden AMI** with Packer/EC2 Image Builder containing JDK + hardened OS + CloudWatch Agent + base app config, add **Warm Pools** or **Predictive Scaling** for predictable peaks, and tune scaling policy warmup.

73. **Your Jenkins EC2 instance running `terraform apply` stops working immediately after enabling IMDSv2 (`HttpTokens: required`) on its Launch Template. Why?**
    - Older scripts/`curl` calls using plain `GET http://169.254.169.254/...` now return `401 Unauthorized`, or an outdated AWS CLI/Terraform provider/Docker build container hits the hop limit! Upgrade Terraform/AWS SDK, update scripts to fetch the `PUT` token header, and set `HttpPutResponseHopLimit = 2` if Docker containers on EC2 need IMDS access.

74. **An ASG scales in overnight and terminates an EC2 instance while it is halfway through processing a 20-second checkout request and flushing local audit logs. Fix?**
    - Align ALB `deregistration_delay` (>20s) + Spring Boot graceful shutdown, add an **ASG Termination Lifecycle Hook (`Terminating:Wait`)** to push any residual local logs to S3 via SSM/Lambda before termination, and ideally stream logs continuously via CloudWatch Agent so nothing critical lives only on ephemeral disk.

75. **You notice one EC2 instance inside your 4-node ASG runs at 95% CPU while the other three sit at 15%. Why?**
    - Check if **ALB Sticky Sessions** (`lb_cookie` / `app_cookie`) pinned heavy NAT/corporate clients onto one instance, verify if `round_robin` needs changing to `least_outstanding_requests` for variable-latency endpoints, or inspect JVM GC thrashing on that specific host.

76. **An EC2 instance crashes with `No space left on device`, yet CloudWatch EC2 CPU stays at 10% and no alarm fired! Root cause and fix?**
    - Default hypervisor metrics omit disk and memory usage! Install **CloudWatch Agent** via your Golden AMI to report `disk_used_percent` and `mem_used_percent` with alarms at `> 80%`. Also verify `df -i` for inode exhaustion and configure `logrotate` for Spring Boot logs!

77. **A developer deploys a broken JAR through Jenkins, breaking Production immediately—and Instance Refresh already finished replacing all old instances. Fastest rollback?**
    - Keep versioned Launch Templates (`v1`, `v2`, `v3`) storing immutable AMI/S3 JAR references! Trigger an immediate Instance Refresh pointing back to `v(N-1)`, then automate future safety with Instance Refresh **Checkpoints (50%) + Bake Time + CloudWatch rollback alarms**.

78. **Your Jenkins EC2 server sits inside a private subnet with zero public IP. How does GitHub fire a webhook to trigger pipelines on PR/push?**
    - Don't expose the Jenkins UI publicly! Route webhooks through **API Gateway → Lambda/SQS → Jenkins** (or a hardened ALB + WAF restricting ingress strictly to GitHub's official webhook IP ranges + HMAC secret verification), or switch to GitHub Actions / self-hosted outbound polling runners.

79. **Two Jenkins builds ran concurrently on the same branch: Build #1 pushed JAR `app-1.0.jar` to S3, Build #2 overwrote it mid-boot, leaving AZ-A running different code than AZ-B. Fix?**
    - Use immutable