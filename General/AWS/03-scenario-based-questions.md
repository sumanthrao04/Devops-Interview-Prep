# AWS DevOps & Cloud Scenario-Based Interview Guide (Q1–Q100)

A production-focused troubleshooting, architecture, and incident-response scenario guide covering **100 real-world AWS scenarios** across Security & IAM, VPC Networking, EKS/ECS/Serverless, Storage & Databases, CI/CD & IaC, and Observability, DR & FinOps.

## Table of Contents

- [1. Security, IAM & Incident Response Scenarios (Q1–Q15)](#1-security-iam--incident-response-scenarios-q1q15)
- [2. VPC, Networking, Hybrid & Traffic Routing Scenarios (Q16–Q32)](#2-vpc-networking-hybrid--traffic-routing-scenarios-q16q32)
- [3. Compute, Auto Scaling, EKS, ECS & Serverless Scenarios (Q33–Q52)](#3-compute-auto-scaling-eks-ecs--serverless-scenarios-q33q52)
- [4. Storage, Databases & Resilience Scenarios (Q53–Q70)](#4-storage-databases--resilience-scenarios-q53q70)
- [5. CI/CD, Terraform / IaC & DevSecOps Scenarios (Q71–Q84)](#5-cicd-terraform--iac--devsecops-scenarios-q71q84)
- [6. Observability, Troubleshooting, DR & FinOps Scenarios (Q85–Q100)](#6-observability-troubleshooting-dr--finops-scenarios-q85q100)
- [Quick Recall Trick for Round 2 Interviews](#quick-recall-trick-for-round-2-interviews)

---

## 1. Security, IAM & Incident Response Scenarios (Q1–Q15)

1. **A CI/CD pipeline in Account A needs to deploy Terraform and containers into Account B without static IAM keys. How do you configure it?**
   - **Approach:** Create an IAM Role in Account B with least-privilege permissions and a trust policy trusting Account A's pipeline role (or OIDC provider directly for GitHub Actions/GitLab), scoped with exact conditions (repo/branch/environment). Have the pipeline call `sts:AssumeRole` for temporary credentials.
   - **Key detail / Gotcha:** For third-party SaaS roles, add `sts:ExternalId` to block the Confused Deputy attack.

2. **An engineer accidentally committed an IAM access key to a public GitHub repo. What is your exact response playbook?**
   - **Approach:** (1) Immediately deactivate the key (`Inactive`), (2) attach an inline Deny policy restricting `aws:TokenIssueTime < now` to kill active temporary sessions, (3) search CloudTrail/Athena (`userIdentity.accessKeyId`) for blast radius, (4) rotate exposed downstream secrets, and (5) migrate the workflow to IAM Identity Center / OIDC.
   - **Key detail / Gotcha:** Never delete the key before inspecting CloudTrail forensics if you need easy correlation—deactivate first, audit, then delete.

3. **A developer with `AdministratorAccess` in a production account tries to disable CloudTrail and gets `AccessDenied`. Why?**
   - **Approach:** Check the AWS Organizations **Service Control Policy (SCP)** attached to the account/OU, an **IAM Permissions Boundary** on the role, or a CloudTrail/S3 Resource Policy with an explicit Deny.
   - **Key detail / Gotcha:** Explicit Deny at any layer (SCP, Boundary, Resource, Identity) overrides even `AdministratorAccess`.

4. **Developers hardcoded RDS passwords inside a microservice Git repository. How do you remediate both short-term and permanently?**
   - **Approach:** Rotate the DB password immediately, scrub it from Git history (`git filter-repo`), move credentials to **AWS Secrets Manager** with automatic rotation enabled, grant the app's IAM role `secretsmanager:GetSecretValue` strictly on that secret ARN, and add pre-commit secret scanning.
   - **Key detail / Gotcha:** Enable zero-downtime alternating-user rotation in Secrets Manager so in-flight HikariCP/DB pool connections don't break mid-rotation.

5. **An EC2 instance has an SSRF vulnerability allowing attackers to probe `http://169.254.169.254/`. How do you prevent IAM role credential theft?**
   - **Approach:** Enforce **IMDSv2** (`HttpTokens = required`) org-wide via SCP/AWS Config and keep `HttpPutResponseHopLimit = 1` on standalone EC2 (`2` only where containerized workloads run on EC2 bridge networking).
   - **Key detail / Gotcha:** Unauthenticated GET requests fail because IMDSv2 requires an HTTP `PUT` session token header that standard SSRF GET vulnerabilities cannot send.

6. **An S3 bucket holding internal PDFs was accidentally made public via the console. How do you block and auto-remediate this in <60 seconds?**
   - **Approach:** Enable **S3 Block Public Access** at the AWS Organization/Account level (preventive). As a detective guardrail, trigger EventBridge on `PutBucketPolicy` / `PutBucketAcl` (or AWS Config rule) → Lambda/SSM Automation runbook reapplying `PublicAccessBlock` and alerting Slack.
   - **Key detail / Gotcha:** Check existing bucket ACLs vs bucket policies—Block Public Access overrides both.

7. **A production Security Group rule allowing HTTPS was deleted overnight, causing an outage. How do you prove who did it?**
   - **Approach:** Query CloudTrail for `RevokeSecurityGroupIngress` (`aws cloudtrail lookup-events`) to inspect principal ARN, timestamp, and source IP. Long-term, alert via EventBridge and track historical diffs via AWS Config.
   - **Key detail / Gotcha:** Console Event History only stores management events for 90 days; older audits require querying an S3-backed Organization Trail via Athena.

8. **A security auditor asks for WORM (immutable) backups that not even a compromised root user can delete. What do you deploy?**
   - **Approach:** Enable S3 Versioning + **S3 Object Lock in Compliance Mode** (or **AWS Backup Vault Lock in Compliance Mode**) inside an isolated Log/Backup Archive account.
   - **Key detail / Gotcha:** Governance Mode can be bypassed with `s3:BypassGovernanceRetention`; only Compliance Mode locks out the root user until the retention date expires.

9. **A central CI/CD account builds encrypted golden AMIs that 20 runtime workload accounts must launch. How do you share them cleanly?**
   - **Approach:** Encrypt EBS snapshots using a **KMS Customer Managed Key (CMK)** (not default `aws/ebs`), share the CMK policy with the AWS Organization ID (`aws:PrincipalOrgID`), and share the AMI ID with those accounts.
   - **Key detail / Gotcha:** AWS Managed Keys (`aws/ebs`) cannot be shared cross-account; launches will silently fail with `InvalidSnapshot` or decryption errors.

10. **A single microservice needs to encrypt 40 GB database dumps before landing in S3, but KMS throws a `ValidationException` saying payload > 4 KB. Fix?**
    - **Approach:** Implement **Envelope Encryption**: call `kms:GenerateDataKey`, encrypt the 40 GB dump locally with the plaintext data key, zero out the plaintext key from memory, and store the encrypted data key alongside the ciphertext in S3.
    - **Key detail / Gotcha:** Direct KMS `Encrypt` API caps payload size at 4 KB.

11. **Your org has 200 microservices and creating one IAM policy per team/project is causing IAM quota bloat. How do you refactor?**
    - **Approach:** Shift to **ABAC (Attribute-Based Access Control)**: tag principals via IAM Identity Center/SSO session tags and match `${aws:PrincipalTag/Team}` against `${aws:ResourceTag/Team}` in a handful of reusable policies.
    - **Key detail / Gotcha:** Enforce `aws:RequestTag` conditions on resource creation so developers cannot spin up untagged resources or spoof another team's tag.

12. **Container images in ECR are clean at build time, yet 2 weeks later a critical OpenSSL CVE drops. How do you catch exposed workloads fast?**
    - **Approach:** Enable **Amazon Inspector** enhanced continuous scanning across ECR, EC2, and Lambda (plus SBOM export in CycloneDX/SPDX format), integrated with Security Hub alerts routing to Slack/Jira.
    - **Key detail / Gotcha:** Inspector flags static CVE exposure, whereas GuardDuty detects active malicious runtime behavior—pair both.

13. **An API endpoint on CloudFront/ALB is getting hammered by credential-stuffing bots sending 500 req/sec from rotating IPs. How do you stop it?**
    - **Approach:** Attach **AWS WAF** with Rate-Based Rules (e.g., block IP `>100 req/5min` on `/login`), AWS Managed Bot Control rule group, and CAPTCHA/Challenge actions on suspicious JA3/JA4 fingerprints.
    - **Key detail / Gotcha:** WAF runs at Layer 7 for HTTP floods/bots; L3/L4 volumetric floods rely on Shield Standard/Advanced.

14. **A developer demands `AdministratorAccess` in Production for "fast P1 debugging." How do you respond securely?**
    - **Approach:** Refuse standing Prod admin access. Provide rich read-only observability + **SSM Session Manager** for audited shell access without SSH, plus a **just-in-time (JIT) break-glass** approval workflow granting time-bound (1–2 hour) elevated access logged to CloudTrail and SIEM.
    - **Key detail / Gotcha:** Ensure JIT sessions page the security channel automatically with ticket ID justification attached.

15. **Your company has a strict mandate to inspect raw logs across 30 AWS accounts in one SIEM without paying massive per-GB ingestion bills for noisy VPC Flow Logs. Design?**
    - **Approach:** Route CloudTrail, VPC Flow Logs, Route 53 DNS logs, and Security Hub findings into **Amazon Security Lake** (auto-normalized Apache Parquet / OCSF schema in S3), querying only active investigation windows via Athena and forwarding high-severity findings to SIEM.
    - **Key detail / Gotcha:** Parquet partitioning slashes both storage footprint and Athena scan costs.

---

## 2. VPC, Networking, Hybrid & Traffic Routing Scenarios (Q16–Q32)

16. **An ALB suddenly starts throwing intermittent HTTP 502 Bad Gateway errors during normal traffic, while app CPU is only 20%. How do you debug?**
    - **Approach:** Check ALB Target Response codes vs TargetGroup health, inspect app server logs, and verify **HTTP keep-alive timeout mismatch**: if backend servers (Node.js/Gunicorn/Tomcat) drop idle TCP connections at 5s while ALB defaults to 60s, ALB sends a request down a half-closed socket → `502`.
    - **Key detail / Gotcha:** Set backend keep-alive timeout slightly higher than ALB's idle timeout (e.g., `65s` vs `60s`).

17. **Requests to a specific API endpoint consistently time out after exactly 60 seconds with HTTP 504 Gateway Timeout. Diagnosis?**
    - **Approach:** The backend failed to respond before the ALB idle timeout (default `60s`), or a Security Group / NACL dropped the return response. Check app DB locks, slow third-party HTTP calls, and NACL ephemeral ports (`1024–65535`).
    - **Key detail / Gotcha:** Raising ALB idle timeout only masks latency—fix slow SQL/calls or move long jobs to async SQS + polling.

18. **Private EC2/EKS instances intermittently fail outbound calls to a partner payment API under peak load, showing `ErrorPortAllocation` in CloudWatch. Root cause and fix?**
    - **Approach:** A single NAT Gateway IP hits its ~55,000 concurrent connections per destination IP:port SNAT limit. Fix immediately by attaching **secondary Elastic IPs** (up to 7 additional = 8 total per NAT GW), deploying 1 NAT GW per AZ, reusing HTTP keep-alive connections, and offloading AWS traffic onto VPC Endpoints.
    - **Key detail / Gotcha:** Also check `IdleTimeoutCount`—NAT Gateway drops idle connections after 350 seconds unless client TCP keep-alives fire under 350s.

19. **You deploy a Centralized Inspection VPC with Palo Alto firewalls behind Transit Gateway, and TCP handshakes randomly fail. Why?**
    - **Approach:** Asymmetric AZ routing: traffic exits AZ-A through Firewall-A, and return traffic re-enters AZ-B through Firewall-B, which drops the packet because it never saw the SYN. Enable **Transit Gateway Appliance Mode** on the inspection VPC attachment.
    - **Key detail / Gotcha:** Also deploy a **Gateway Load Balancer (GWLB)** wrapping the firewall fleet over GENEVE (UDP `6081`) for health checks and horizontal scaling.

20. **Your company acquires another firm, and both VPCs use the overlapping CIDR `10.0.0.0/16`. They need to communicate urgently. How do you bridge them without re-IPing?**
    - **Approach:** VPC Peering and standard TGW routing reject overlapping CIDRs. Expose target services selectively via **AWS PrivateLink** (NLB + Endpoint Service → Interface Endpoint), **Amazon VPC Lattice**, or Private NAT Gateway translation.
    - **Key detail / Gotcha:** PrivateLink exposes specific endpoints/ports (least blast radius) without opening broad L3 subnet routing.

21. **A private EC2 instance can SSH/ping hosts inside the VPC, yet `curl https://google.com` hangs silently. Checklist?**
    - **Approach:** Trace top-down: (1) Private subnet route table has `0.0.0.0/0 -> NAT Gateway`, (2) NAT Gateway itself sits in a public subnet whose route table points `0.0.0.0/0 -> IGW`, (3) outbound SG allows port `443`, (4) NACL allows outbound `443` AND inbound ephemeral ports (`1024–65535`).
    - **Key detail / Gotcha:** Putting a NAT Gateway in a private subnet is one of the most common Terraform subnet-tagging mistakes.

22. **You are running 40 EKS worker nodes pulling huge Docker images and reading S3 data lakes. Your NAT Gateway bill exploded to $6,000/month. Fix?**
    - **Approach:** Provision a free **S3 Gateway VPC Endpoint** (covers S3 buckets and ECR image layer blobs!) plus Interface Endpoints for `ecr.api`, `ecr.dkr`, `logs`, and `sts`—removing the traffic from NAT GW's `$0.045/GB` data processing path.
    - **Key detail / Gotcha:** Check Route Table attachment—creating an S3 Gateway Endpoint without associating it to every private subnet's route table leaves traffic flowing through NAT.

23. **A developer claims they added a Deny rule for a suspicious scanner IP inside an EC2 Security Group, yet the IP isn't blocked. What happened?**
    - **Approach:** Security Groups are allow-only and stateful—they do not support Deny rules. Apply the explicit Deny rule (lowest rule number first, e.g., `#50`) on the **Network ACL (NACL)** attached to the subnet, or block the IP in AWS WAF if HTTP traffic hits ALB/CloudFront.
    - **Key detail / Gotcha:** NACL rule evaluation stops at the first matching number, so place Deny rules above Allow `0.0.0.0/0`.

24. **Small SSH logins work fine over a Site-to-Site VPN, but large `scp` transfers or HTTPS API calls stall indefinitely. Diagnosis?**
    - **Approach:** **MTU / Path MTU Discovery (PMTUD) blackhole.** IPsec encryption overhead drops effective MTU below 1500 bytes (typically ~1380–1420 bytes). Enforce **TCP MSS clamping** (e.g., `1379`) on VPN tunnels and ensure Security Groups/NACLs permit ICMP Type 3 Code 4 ("Fragmentation Needed").
    - **Key detail / Gotcha:** Blocked ICMP causes endpoints to keep sending oversized packets silently dropped along the tunnel.

25. **Your partner fintech demands 2 static IP addresses whitelisted in their firewall to call your global gRPC/UDP trading endpoint with <50ms latency. Which service?**
    - **Approach:** **AWS Global Accelerator**—provides two static Anycast IPs, routes TCP/UDP directly over the AWS private backbone to the nearest healthy regional NLB/ALB, and fails over in sub-second time without DNS TTL caching delays.
    - **Key detail / Gotcha:** CloudFront caches HTTP/HTTPS only; raw TCP/UDP + static Anycast IPs belong to Global Accelerator.

26. **A company wants hybrid DNS so EKS pods can resolve `jira.corp.local` on-prem and corporate laptops can resolve `api.internal.aws`. How do you build it?**
    - **Approach:** Deploy **Route 53 Resolver Inbound Endpoints** (so on-prem DNS forwards `*.internal.aws` queries to Private Hosted Zones) and **Outbound Endpoints + Resolver Rules** (so VPC queries for `*.corp.local` forward over Direct Connect/VPN to Active Directory/on-prem DNS).
    - **Key detail / Gotcha:** Share Outbound Resolver Rules centrally across all accounts via AWS RAM instead of creating endpoints per VPC.

27. **You run 3 AZs behind a Network Load Balancer (NLB), and AZ-A has 1 healthy target while AZ-B has 10. Users hitting AZ-A get hammered with 10x load. Why?**
    - **Approach:** Unlike ALB, NLB **Cross-Zone Load Balancing is disabled by default**. Enable Cross-Zone LB on the NLB target group (note: incurs inter-AZ data transfer charges on NLB), or fix the underlying asymmetric ASG/EKS pod scheduling distribution so AZs stay balanced.
    - **Key detail / Gotcha:** Mentioning the NLB inter-AZ fee catch immediately signals senior real-world experience.

28. **A Direct Connect link between your Mumbai data center and AWS cuts out during fiber maintenance. How should you have architected HA + encryption?**
    - **Approach:** Dual Direct Connect connections across two physically separate DX locations, using **MACsec** (or IPsec VPN over Public VIF) for encryption (DX itself is unencrypted!), plus a Site-to-Site VPN backup prioritized behind DX using BGP AS-Path prepending / Local Preference.
    - **Key detail / Gotcha:** Always use a **Transit VIF** attached to a Direct Connect Gateway + TGW when connecting multiple VPCs.

29. **You need to point root domain `example.com` directly to an Application Load Balancer, and your DNS tool rejects creating a CNAME. Fix?**
    - **Approach:** Create a **Route 53 Alias A record** at the zone apex. Standard DNS RFCs forbid CNAME at the apex; Alias records resolve transparently at the apex, track dynamic ALB IP swaps automatically, and incur zero DNS query charges for AWS targets.
    - **Key detail / Gotcha:** Check that your hosted zone is in the matching domain namespace and alias health evaluation (`Evaluate Target Health`) is enabled for failover.

30. **Two microservices in Account A and Account B need authenticated HTTP/gRPC traffic with traffic splitting and zero sidecars or TGW complexity. What's the modern option?**
    - **Approach:** **Amazon VPC Lattice**—creates a shared Service Network supporting IAM/SigV4 auth policies, weighted routing, TLS termination, and overlapping CIDRs across VPCs/accounts/EKS/Lambda without managing Envoy or TGW route tables.
    - **Key detail / Gotcha:** Keep high-throughput East-West DB traffic off VPC Lattice where direct VPC peering or PrivateLink avoids per-GB L7 proxy fees.

31. **A large EKS cluster keeps running out of private IPv4 addresses inside a `/22` subnet during peak scale-outs. What are your options?**
    - **Approach:** (1) Enable **VPC CNI Prefix Delegation** (`/28` blocks per ENI), (2) add a secondary non-overlapping RFC1918/CGNAT CIDR (`100.64.0.0/16`) using Custom Networking for pods, or (3) migrate new clusters to **IPv6 dual-stack** subnets with Egress-Only IGW + NAT64/DNS64.
    - **Key detail / Gotcha:** Prefix delegation works cleanly on Nitro instances and requires contiguous `/28` free space (fragmented subnets cause allocation failures!).

32. **An engineer wants to inspect why EC2-A cannot reach RDS on port `5432` without SSHing into either machine or sniffing traffic. Which tool?**
    - **Approach:** Run **VPC Reachability Analyzer** from source ENI/instance to destination ENI/port `5432`. It statically evaluates route tables, NACLs, Security Groups, and TGW hops in seconds and names the exact blocking rule ID.
    - **Key detail / Gotcha:** If Reachability Analyzer says "Reachable," the block is inside the OS firewall (`iptables`/`ufw`), app bind address (`127.0.0.1` instead of `0.0.0.0`), or DB `pg_hba.conf`.

---

## 3. Compute, Auto Scaling, EKS, ECS & Serverless Scenarios (Q33–Q52)

33. **An ECS Fargate service keeps launching tasks that immediately transition to `STOPPED`. How do you triage it in 2 minutes?**
    - **Approach:** Run `aws ecs describe-tasks` to inspect `stoppedReason` and container `reason`, plus `aws logs tail`. Common culprits: `CannotPullContainerError` (missing NAT/VPC endpoint or Execution Role permissions), `OutOfMemory` (Exit Code `137`), failing ALB health check path, or ARM64/x86 `exec format error`.
    - **Key detail / Gotcha:** Image pulls and Secrets Manager injection use the **Task Execution Role**—not the application Task Role.

34. **Your Java/Spring Boot pod on EKS repeatedly crashes with `OOMKilled` (Exit Code 137) even though `-Xmx` is set below `resources.limits.memory`. Fix?**
    - **Approach:** Non-heap memory (Metaspace, thread stacks, direct ByteBuffers, native GC overhead) pushed total container RSS over the cgroup limit. Replace hard `-Xmx` with `-XX:MaxRAMPercentage=70.0–75.0`, inspect actual peak RSS in Prometheus/Dynatrace, and right-size container memory limit.
    - **Key detail / Gotcha:** Remember `resources.limits.memory` triggers immediate OOMKill, while CPU limits cause silent throttling—never blindly squeeze memory limits on JVM services.

35. **A downstream RDS blip causes EVERY healthy Spring Boot pod in EKS to restart simultaneously in a cascading outage. Why?**
    - **Approach:** The `livenessProbe` is pointing at `/actuator/health` which checks database connectivity! When DB slows down, Kubernetes thinks every pod is deadlocked and restarts all pods at once, creating a cold-start connection storm. Move DB checks strictly to `readinessProbe`, keeping `livenessProbe` strictly checking local JVM responsiveness.
    - **Key detail / Gotcha:** Pair with a `startupProbe` so slow Spring Boot initialization never gets killed mid-boot.

36. **During a traffic flash sale, 40 new pods go `Pending` on EKS. Cluster Autoscaler takes 4 minutes to respond and fails to mix Graviton + Spot cheaply. Upgrade?**
    - **Approach:** Migrate to **Karpenter** (`karpenter.sh/v1` NodePools) or **EKS Auto Mode**. Both talk directly to EC2 Fleet APIs to spin up exact right-sized heterogeneous instances in ~45–60 seconds, bin-pack tightly, and consolidate idle nodes automatically.
    - **Key detail / Gotcha:** On EKS Auto Mode, remember managed instances are hidden from default EC2 list APIs (since April 2026), so update FinOps inventory scripts to inspect NodePool/Kubernetes metadata.

37. **Your team runs EKS Spot worker nodes for cost savings, and EC2 reclaims a node every few hours causing brief HTTP 502s. How do you make Spot invisible to users?**
    - **Approach:** Use `price-capacity-optimized` allocation across diverse instance families, wire the 2-minute interruption notice (EventBridge → SQS → Karpenter interruption queue, or native handling in EKS Auto Mode) to immediately cordon/drain nodes, set `PodDisruptionBudgets` (`minAvailable`), configure ALB `deregistration_delay` shorter than grace period, and maintain a small On-Demand baseline.
    - **Key detail / Gotcha:** Graceful `SIGTERM` handling inside apps is mandatory so in-flight requests drain instead of resetting connections.

38. **A developer deploys a new EKS pod and sees intermittent 5-second DNS lookup timeouts on Linux containers. Diagnosis and fix?**
    - **Approach:** Classic Linux `ndots:5` query amplification + kernel conntrack UDP SNAT race (parallel A/AAAA queries colliding). Deploy **NodeLocal DNSCache** (switches pod DNS queries to local TCP loopback), lower `ndots:2` in pod `dnsConfig`, or add `single-request-reopen`.
    - **Key detail / Gotcha:** CoreDNS CPU saturation can mimic this—scale CoreDNS replicas and monitor `coredns_dns_request_duration_seconds`.

39. **You run 15 regional EKS clusters and maintaining 15 OIDC issuer URLs inside IAM role trust policies for IRSA is getting messy. Modern alternative?**
    - **Approach:** Adopt **EKS Pod Identity** (`aws-pod-identity-agent` DaemonSet + `pods.eks.amazonaws.com` universal trust policy). Attach the exact same IAM role across any number of clusters purely through API/Terraform `aws_eks_pod_identity_association` without touching OIDC thumbprints.
    - **Key detail / Gotcha:** Verify older app SDK versions (legacy Java v1 / older `boto3`) support the Pod Identity credential endpoint before cutting over.

40. **A Java 21 API running on AWS Lambda experiences 5–6 second cold starts during bursty customer spikes. How do you slash latency under 200ms cheaply?**
    - **Approach:** Enable **AWS Lambda SnapStart** (caches initialized Firecracker microVM snapshots at publish time for near-zero cold-start cost), shift HTTP/DB clients into static init blocks, trim JAR fat dependencies, and test optimal memory size via Lambda Power Tuning.
    - **Key detail / Gotcha:** With SnapStart, watch out for stale uniqueness—re-seed PRNGs, UUIDs, timestamps, and dropped TCP connections inside a CRaC `afterRestore` hook.

41. **An incoming partner webhook suddenly sends 3,000 concurrent requests to Lambda, exhausting RDS PostgreSQL `max_connections` and taking down the main web app. Fix?**
    - **Approach:** Immediate guardrail: set **Lambda Reserved Concurrency** (e.g., `50`) to cap parallel DB hits, or decouple the webhook through API Gateway → SQS → Lambda with controlled concurrency. Long-term fix: place **Amazon RDS Proxy** in front of PostgreSQL to multiplex thousands of Lambda connections smoothly.
    - **Key detail / Gotcha:** Setting Reserved Concurrency = `0` acts as an emergency kill switch, while leaving sufficient account regional pool headroom for other critical Lambdas.

42. **An SQS queue triggers Lambda in batches of 10 messages. One poison-pill malformed JSON causes all 9 valid messages in the batch to retry forever and duplicate DB writes. Fix?**
    - **Approach:** Enable **`ReportBatchItemFailures`** (`FunctionResponseTypes: ["ReportBatchItemFailures"]`) on the SQS Event Source Mapping so Lambda returns only the failing message ID(s) to retry/DLQ, attach a Dead Letter Queue (`maxReceiveCount = 3`), and make consumer processing idempotent.
    - **Key detail / Gotcha:** Also keep Lambda timeout shorter than the SQS Visibility Timeout (best practice: Visibility Timeout ≥ 6x Lambda timeout).

43. **A team wants to build a 3-tier microservices app (Spring Boot API + React + RDS) with a lean 3-person DevOps team and zero desire to manage Kubernetes upgrades. Recommendation?**
    - **Approach:** Choose **ECS Fargate + ALB + CloudFront/S3 + RDS** instead of EKS: zero control-plane fees, native IAM Task Roles, no etcd/CNI/add-on upgrade toil, and serverless task sizing.
    - **Key detail / Gotcha:** Only jump to EKS when you specifically need K8s CRDs/Operators (Argo Rollouts, Istio, complex ecosystem) or multi-cloud portability.

44. **A company wants to move steady 24/7 compute from x86 EC2/ECS to AWS Graviton (ARM64) to cut costs ~25–35%. What breaks first in CI/CD?**
    - **Approach:** Single-arch `amd64` container images fail with `exec format error`! Update pipelines to build multi-arch Docker manifest lists (`docker buildx build --platform linux/amd64,linux/arm64`), audit native OS/C++ dependencies/vendor agents for ARM compatibility, and run canary staging tests first.
    - **Key detail / Gotcha:** Check base images and third-party sidecars (security/APM agents) for ARM64 builds before flipping NodePools.

45. **A 3 GB ML inference container takes 55 seconds to pull and start during ECS Fargate scale-outs. How do you speed it up?**
    - **Approach:** Slim down multi-stage builds first; enable **SOCI (Seekable OCI)** index lazy-loading so containers begin booting with just startup bytes while remaining layers stream lazily in the background; keep base layers warm in an **ECR Pull-Through Cache** inside the same region.
    - **Key detail / Gotcha:** Automate SOCI index generation via EventBridge/CodeBuild on every `docker push` to ECR.

46. **Your Jenkins CI runner container mounts `/var/run/docker.sock` on a shared EC2 host to build images for untrusted PR branches. Why is this critical risk, and what replaces it?**
    - **Approach:** Mounting `docker.sock` effectively hands root access on the underlying host to any PR Dockerfile (trivial container escape). Replace with rootless **BuildKit**, **Kaniko**, or ephemeral **AWS CodeBuild** projects isolated per build.
    - **Key detail / Gotcha:** Never share persistent build agents across prod deploys and untrusted PR branches.

47. **Running `terraform destroy` on an EKS cluster + VPC hangs for 30 minutes and fails deleting the VPC/Subnets. Why?**
    - **Approach:** Kubernetes controllers created out-of-band AWS resources (NLBs/ALBs via `LoadBalancer` Services/Ingress, lingering Security Groups attached to ENIs, EBS PVCs) that Terraform doesn't track in state. Always delete Kubernetes Ingress/Service/PVC manifests first and wait for finalizers to tear down AWS ENIs before destroying Terraform VPC stacks.
    - **Key detail / Gotcha:** Also watch for orphaned `kube-system` or Lambda Hyperplane ENIs blocking subnet deletion.

48. **A nightly batch script on EC2 runs 2 hours/day on a predictable schedule, but a developer left it on `t3.xlarge` 24/7 with no HA. Better design?**
    - **Approach:** Containerize and trigger via **EventBridge Scheduler → ECS Fargate Spot** (pay strictly for the 2 hours, zero idle patching, automatic retry), or move to Step Functions + Lambda if under 15-minute chunked tasks.
    - **Key detail / Gotcha:** Use Step Functions Standard if you need exact-once audit tracking across long retries; Express for high-throughput short event streams.

49. **An Auto Scaling Group scales in during off-peak hours, terminating an EC2 worker mid-job and losing unshipped audit logs on local disk. Fix?**
    - **Approach:** Add an **ASG Termination Lifecycle Hook** (`Terminating:Wait`), sending an EventBridge event to SSM Run Command / Lambda that drains the worker queue and uploads local logs to S3 before invoking `CompleteLifecycleAction`. Better yet, stream logs continuously to CloudWatch/Firehose via Fluent Bit so no local state sits on instances.
    - **Key detail / Gotcha:** Never rely on ephemeral EC2 disk for durable state or logs.

50. **A CI/CD deploy on ECS rolling update takes 7 minutes per release even though the container boots in 20 seconds. Why?**
    - **Approach:** Check Target Group `deregistration_delay` (default is 300 seconds / 5 minutes!) plus task `stopTimeout`. Lower `deregistration_delay` to ~15–30s (matching your longest real HTTP request) and confirm the container handles `SIGTERM` promptly.
    - **Key detail / Gotcha:** Tuning health check `healthy_threshold` (e.g., `2 x 5s` instead of `5 x 30s`) shaves another 2 minutes off rollouts!

51. **A developer tries hitting an internal RDS instance from an AWS Lambda function placed inside a private VPC, and now Lambda times out calling Secrets Manager and S3. Why?**
    - **Approach:** Placing Lambda inside a VPC removes default public AWS API internet egress! Add either an S3 Gateway Endpoint + Secrets Manager Interface Endpoint (preferred, cheaper/private) or place the Lambda in private subnets routing via a NAT Gateway.
    - **Key detail / Gotcha:** Verify Hyperplane ENIs get adequate subnet IPs and the Lambda SG permits outbound `443`.

52. **A GPU inference team on EKS keeps losing P5/G6 instances due to Spot shortages and wasting GPU VRAM running tiny models. Architecture?**
    - **Approach:** Configure Karpenter / EKS Auto Mode NodeClasses with Capacity Block reservation selectors (`capacityReservationSelectorTerms`) for guaranteed GPU slots, enable **NVIDIA MIG (Multi-Instance GPU)** or time-slicing / **Dynamic Resource Allocation (DRA**, added to EKS Auto Mode & Karpenter in late 2026), and use SOCI lazy pulls.
    - **Key detail / Gotcha:** Isolate GPU NodePools with explicit taints (`nvidia.com/gpu:NoSchedule`) so CPU-only pods never accidentally consume expensive GPU nodes.

---

## 4. Storage, Databases & Resilience Scenarios (Q53–Q70)

53. **Your legacy 100 GB RDS `gp2` volume stalls completely every night at 2 AM during reporting queries with massive latency spikes. Why?**
    - **Approach:** `BurstBalance` credit depletion: a 100 GB `gp2` disk bursts to 3,000 IOPS only while credits remain, then crashes to baseline `3 IOPS/GB = 300 IOPS`. Modify the volume online (zero downtime) to **`gp3`**, which guarantees a flat 3,000 baseline IOPS + 125 MB/s throughput regardless of size (~20% cheaper too!).
    - **Key detail / Gotcha:** Confirm RDS `modify-db-instance` cooling window (6 hours between storage modifications).

54. **A DBA accidentally provisioned 5 TB of RDS storage instead of 500 GB. Can you shrink it back in the console?**
    - **Approach:** No—AWS RDS/Aurora allocated storage **cannot be shrunk in place**. Fix by provisioning a new right-sized 500 GB instance and migrating data via **AWS DMS (Full Load + CDC)** or `pg_dump` / `mysqldump` with minimal cutover downtime.
    - **Key detail / Gotcha:** Always disable blind runaway Storage Autoscaling max limits (`max_allocated_storage`) if ETL staging tables occasionally bloat.

55. **A developer accidentally runs `DELETE FROM invoices;` without a `WHERE` clause on production Aurora MySQL. Fastest recovery?**
    - **Approach:** If **Aurora Backtrack** is enabled (up to 72-hour window), rewind the cluster in-place within ~30–60 seconds without changing endpoints or spinning up hardware. Otherwise restore a new cluster via **Point-in-Time Recovery (PITR)** and swap endpoints.
    - **Key detail / Gotcha:** Backtrack pauses connections briefly and isn't supported on Aurora PostgreSQL—PostgreSQL relies on PITR/cloning.

56. **You run a write-heavy Aurora PostgreSQL database where I/O charges now account for 40% of the monthly DB bill. How do you cut cost immediately?**
    - **Approach:** Switch the cluster from Aurora Standard to **Aurora I/O-Optimized** (~30% higher compute/storage rate, zero per-million I/O charges), typically breaking even once I/O exceeds ~25% of total Aurora spend.
    - **Key detail / Gotcha:** You can switch from Standard → I/O-Optimized immediately, but reverting back requires a 30-day cooldown.

57. **Your app needs an active-active multi-Region PostgreSQL database with `RPO = 0` strong consistency and concurrent writes across continents. Aurora Global DB vs Aurora DSQL?**
    - **Approach:** Aurora Global Database is single-writer primary with async replication (`<1s` lag, RPO ~1s, optional write forwarding)—not active-active. Use **Amazon Aurora DSQL** (serverless, PostgreSQL-compatible, active-active multi-Region with strong consistency, 99.999% SLA), accounting for IAM-only auth tokens (15-min expiry), OCC retry handling (`40001`), and transaction limits (e.g., 3,000 rows / 10 MiB cap).
    - **Key detail / Gotcha:** For simple fixed key-value global access without SQL joins, DynamoDB Global Tables (MRSC mode) is usually simpler and cheaper.

58. **Your staging RDS database sits completely idle 18 hours/day and all weekend. How do you minimize waste without breaking Monday morning deploys?**
    - **Approach:** Migrate dev/staging to **Aurora Serverless v2 with Auto-Pause (0 ACU)** (verify no polling health checks prevent pausing!)—or schedule EventBridge/Lambda to stop/start standard RDS instances (remember RDS automatically restarts stopped instances after 7 days!).
    - **Key detail / Gotcha:** Expect ~15s cold-resume latency when waking from 0 ACU, so bump app connection timeout on staging.

59. **A DynamoDB table provisioned for 10,000 WCU suddenly starts throwing `ProvisionedThroughputExceededException`, yet CloudWatch shows total consumed capacity is only 1,200 WCU. Why?**
    - **Approach:** **Hot Partition!** A single partition caps at ~1,000 WCU (or ~3,000 RCU). Keys like `date=2026-12-25` or `status=PENDING` concentrate all writes onto one shard. Fix with high-cardinality composite keys, write sharding (suffix `#0..#9` aggregated async), or inspect exact offending keys using CloudWatch Contributor Insights.
    - **Key detail / Gotcha:** Check DynamoDB On-Demand with a `MaxThroughput` guardrail for spiky unpredictable launch windows.

60. **You enabled DAX in front of DynamoDB Global Tables to speed up reads globally, and users in Frankfurt occasionally see stale balance updates after writes in Virginia. Why?**
    - **Approach:** Global Tables replicate changes directly into DynamoDB tables bypassing ("writing around") DAX, leaving old cached records sitting in Frankfurt's DAX cluster until TTL expires. Remove DAX from strongly consistent cross-region workflows (keep it only for single-region eventual-consistency hot reads).
    - **Key detail / Gotcha:** Strongly consistent reads bypass DAX cache anyway, adding extra hop latency.

61. **A hot Redis/Valkey product-page cache key expires cleanly at 12:00:00, and 15,000 concurrent requests instantly crash RDS. Fix?**
    - **Approach:** **Cache Stampede (Thundering Herd).** Add random TTL jitter (e.g., ±15% on expiration times), use mutex/request coalescing so only 1 thread recomputes the DB query while others wait/serve stale-while-revalidate, or warm hot keys asynchronously before expiry.
    - **Key detail / Gotcha:** For new AWS deployments, evaluate ElastiCache for **Valkey** over Redis OSS for lower licensing-adjusted pricing with full Redis compatibility.

62. **Your S3 storage bill keeps growing by 5 TB/month even after deleting huge uploaded video files and checking bucket size. Hidden culprit?**
    - **Approach:** Two classic leaks: (1) **Incomplete/aborted Multipart Uploads** sitting silently invisible to standard object listings, or (2) **non-current object versions** retained indefinitely after versioning delete markers. Confirm via S3 Storage Lens and fix immediately with a Lifecycle rule (`AbortIncompleteMultipartUpload = 7 days` + expire non-current versions).
    - **Key detail / Gotcha:** Delete markers alone never delete older versions or stop billing!

63. **An app executes 200M PUT/GET requests/month against an SSE-KMS encrypted S3 bucket, creating a shocking $600+ AWS KMS bill. One-toggle fix?**
    - **Approach:** Enable **S3 Bucket Keys** on the bucket. Instead of calling KMS API for every single object read/write, S3 caches a short-lived bucket-level key locally, slashing KMS API request volume and cost by up to 99%.
    - **Key detail / Gotcha:** Check CloudTrail logs before flipping if auditors strictly track per-object KMS key events (CloudTrail KMS data events drop per-object entries with Bucket Keys).

64. **Your ML training pipeline does millions of tiny single-digit-ms checkpoint reads/writes inside one AZ and standard S3 latency is bottlenecking GPU utilization. Upgrade?**
    - **Approach:** Move temporary hot checkpoints to **S3 Express One Zone** (Directory Buckets pinned to the exact same AZ as compute: single-digit ms latency, cheaper request rates, though higher per-GB storage price and single-AZ blast radius). Persist finalized artifacts durably back to S3 Standard.
    - **Key detail / Gotcha:** Never treat single-AZ Express One Zone as sole durable storage for irreplaceable training datasets.

65. **An SRE migrated an existing React SPA hosted in S3 behind CloudFront, blocked all public S3 access, and now sees `403 AccessDenied` on `/dashboard` refreshes. Fixes?**
    - **Approach:** (1) Replace legacy public policies/OAI with **CloudFront Origin Access Control (OAC)** granting `cloudfront.amazonaws.com` read access scoped by `aws:SourceArn` (required for SSE-KMS objects!). (2) Add a CloudFront Function (`viewer-request`) rewriting extensionless SPA routes (`/dashboard` → `/index.html`) to prevent S3 returning 403/404.
    - **Key detail / Gotcha:** Using CloudFront Custom Error Pages globally masks legitimate API 404s if APIs share the distribution—prefer `viewer-request` Functions scoped to the SPA behavior.

66. **Your Jenkins master/controller on EFS keeps freezing every afternoon even though it only stores 10 GB of small config files. Root cause?**
    - **Approach:** EFS **Bursting Throughput** mode ties baseline I/O to stored GB (10 GB = tiny baseline credit rate!), so credits drained completely during builds. Switch EFS immediately to **Elastic Throughput** mode (auto-scales burst throughput with zero storage-size dependency) or Provisioned Throughput.
    - **Key detail / Gotcha:** Avoid placing high-IOPS SQLite/Git workspaces on EFS when local EBS `gp3` works faster.

67. **A compliance team mandates deleting expired OTP sessions from DynamoDB immediately after 5 minutes, yet users can still redeem OTPs 12 hours later. Why?**
    - **Approach:** DynamoDB **TTL** deletes items asynchronously (typically within ~48 hours)—it is strictly a cost-free garbage collector, not a real-time access-control expiry clock! Always evaluate `WHERE expiry_ts > current_unix_time` explicitly inside application logic.
    - **Key detail / Gotcha:** Keep real-time short-lived auth/session checks in Valkey/Redis or filter explicitly on read.

68. **Your company runs a petabyte-scale Apache Iceberg analytics lake on S3 and engineers waste hours running Spark compaction cron jobs. Better AWS option?**
    - **Approach:** Migrate tabular datasets into **Amazon S3 Tables** (purpose-built S3 Table Buckets with automated background compaction, snapshot expiry, and unreferenced file cleanup integrated natively with Athena, Glue, EMR, and Redshift).
    - **Key detail / Gotcha:** Validate IAM/Lake Formation permissions against the dedicated `s3tables` namespace ARN format.

69. **An RDS Multi-AZ Instance fails over during an AZ hardware outage, and your Node.js/Java app keeps throwing connection errors for 10 minutes even though RDS recovered in 90 seconds. Why?**
    - **Approach:** **Stale DNS caching / persistent pooled connections!** RDS failover takes ~60–120s (or ~35s for Multi-AZ DB Cluster) and flips the DNS record, but JVM DNS TTL defaults or stale pool sockets keep pointing at the dead AZ IP. Lower JVM `networkaddress.cache.ttl` (e.g., 5–30s), configure pool validation/retries with exponential backoff, or front RDS with **Amazon RDS Proxy**.
    - **Key detail / Gotcha:** Always use the RDS DNS endpoint name—never hardcode the underlying private IP!

70. **You need to migrate an on-prem 4 TB Oracle DB to Aurora PostgreSQL with <10 minutes cutover downtime. Execution plan?**
    - **Approach:** Run **AWS SCT (Schema Conversion Tool)** to convert schemas/PL-SQL triggers (refactoring incompatibilities), stand up Aurora target, then run **AWS DMS (Full Load + ongoing CDC)** keeping target synced in near real time. Cut over during a brief read-only window once CDC lag hits ~0 seconds, verify row checksums, and swap app endpoints.
    - **Key detail / Gotcha:** Disable target foreign key constraints/secondary indexes during Full Load to speed bulk ingestion 3–5x, re-enabling before CDC cutover.

---

## 5. CI/CD, Terraform / IaC & DevSecOps Scenarios (Q71–Q84)

71. **Two engineers ran `terraform apply` simultaneously from their laptops and corrupted production state. How do you lock it down completely?**
    - **Approach:** Move state to a versioned, SSE-KMS encrypted S3 bucket with **S3 native state locking (`use_lockfile = true`**, GA in Terraform 1.11+; `dynamodb_table` is deprecated!), restore the last clean version via S3 Versioning, and block direct laptop applies—allow apply strictly via protected CI/CD pipelines (OIDC + PR review gates).
    - **Key detail / Gotcha:** Grant `s3:GetObject`, `PutObject`, and `DeleteObject` on the `*.tflock` object path alongside the state file.

72. **A CI pipeline running `terraform apply` crashed hard mid-run, leaving a stuck `.tflock` file blocking all merges. How do you unblock safely?**
    - **Approach:** First confirm zero active CI jobs or CloudTrail mutations are still modifying target resources. Only once verified clear, retrieve the lock ID from the error message and run `terraform force-unlock <LOCK_ID>`, then execute `terraform plan` to inspect convergence.
    - **Key detail / Gotcha:** Running `force-unlock` blindly while an apply is still running guarantees state corruption!

73. **Your single monolithic Terraform repo manages VPC, EKS, RDS, and 25 microservices—now every `terraform plan` takes 18 minutes and one typo risks destroying prod VPC. Refactor?**
    - **Approach:** Split state by blast radius and change cadence: `01-network/`, `02-data/`, `03-eks-cluster/`, `04-app-addons/` (or folder-per-env / Terragrunt). Pass outputs cleanly as read-only via `terraform_remote_state` or SSM Parameters.
    - **Key detail / Gotcha:** Enforce `prevent_destroy = true` on stateful resources (RDS, KMS, S3, VPC) inside `lifecycle {}`.

74. **An SRE widened a Production Security Group rule manually during a 3 AM P1 outage. How do you detect and reconcile it without blindly reverting the fix?**
    - **Approach:** Run a nightly drift-detection job (`terraform plan -detailed-exitcode`) posting Slack alerts on exit code `2`. Review the manual rule with the incident owner—if valid, codify it cleanly via PR (or declarative `import {}` block for new manual resources) instead of overwriting live traffic silently.
    - **Key detail / Gotcha:** Pair with Service Control Policies or break-glass alerts so manual prod console edits always leave an audit ticket.

75. **A Terraform apply creating 12 resources succeeds on 7, then fails on resource #8 (`InvalidParameterValue`). What state is your AWS account in?**
    - **Approach:** Unlike CloudFormation, Terraform does **NOT** roll back automatically. Resources #1–#7 remain live and saved in `terraform.tfstate`; resource #8 may be omitted or tainted. Fix the parameter/IAM issue and re-run `terraform apply` to converge forward.
    - **Key detail / Gotcha:** Contrast this explicitly with CloudFormation's automatic stack rollback on error during interviews.

76. **Someone renamed a `DBSubnetGroup` inside CloudFormation/Terraform and the preview plan shows `Replacement: True` / `must be replaced` on the Production RDS database! Action?**
    - **Approach:** Stop immediately—replacing RDS destroys and recreates the database! Set `DeletionPolicy: Retain` / `Snapshot` (CloudFormation) or `prevent_destroy = true` (Terraform), and revert the logical ID/subnet-group rename or use `moved {}` / Blue-Green migration if a real structural swap is required.
    - **Key detail / Gotcha:** Always review Change Sets / `terraform plan` for `+/-` replacement lines before approving Prod applies.

77. **Your Terraform code creates an RDS instance and you want zero plaintext database passwords sitting inside `terraform.tfstate`. How?**
    - **Approach:** Set `manage_master_user_password = true` on `aws_db_instance`/`aws_rds_cluster` (AWS auto-generates and stores the password directly inside Secrets Manager—never touching state!). For other transient secrets in Terraform 1.10+, use `ephemeral` resources + write-only arguments.
    - **Key detail / Gotcha:** Marking a variable `sensitive = true` only hides CLI output—it still writes plaintext into `terraform.tfstate`!

78. **An EKS Argo CD setup keeps fighting Terraform because Terraform resets the running deployment's image tag/replica count on every infra apply. Fix?**
    - **Approach:** Enforce clean separation: Terraform manages AWS cloud plumbing (VPC, EKS, IAM, RDS, ECR, Argo CD bootstrap); Argo CD owns in-cluster workloads. For any shared attribute (like ASG `desired_capacity` or image tag), add `lifecycle { ignore_changes = [...] }` inside Terraform.
    - **Key detail / Gotcha:** Keep Terraform AWS provider and Helm provider separated across distinct CI pipelines so an AWS IAM blip never blocks app releases.

79. **A Production CodeDeploy Blue/Green ECS deployment fails health checks halfway through shifting traffic. Walk through recovery.**
    - **Approach:** CodeDeploy/CloudWatch alarm auto-triggers rollback keeping 100% traffic on the healthy Blue target group. Inspect deployment lifecycle hook logs (`AfterAllowTestTraffic`), ECS `stoppedReason`, and container logs. Going forward, make `appspec` validation scripts idempotent and tune the bake time + 5xx rollback alarm threshold.
    - **Key detail / Gotcha:** Remember to keep the Blue task set alive during the bake window before enabling termination.

80. **You need to deploy a breaking database column rename inside a zero-downtime Blue/Green app pipeline. How do you avoid crashing the Blue version during cutover or rollback?**
    - **Approach:** Apply **Expand-and-Contract**: (1) **Expand**: add new nullable column while keeping old column (compatible with Blue AND Green), (2) Deploy Green writing to both/new column, (3) Backfill historic rows, (4) **Contract**: drop old column only in a subsequent release after rollback window closes.
    - **Key detail / Gotcha:** Never bundle `DROP COLUMN` in the same pipeline step as the application image cutover!

81. **A developer committed an insecure Terraform module opening port `22` to `0.0.0.0/0` and skipping EBS encryption. How do you block it before it reaches AWS?**
    - **Approach:** Shift left inside CI PR checks using **Checkov / Trivy config / `cfn-lint` + OPA/Rego** policy gates to fail the pull request immediately. Back it up inside AWS using preventive SCPs and detective AWS Config rules.
    - **Key detail / Gotcha:** Add **Cosign / AWS Signer + Kyverno** admission policies on EKS so unsigned or un-scanned container images cannot deploy even if someone bypasses CI.

82. **Your team needs ephemeral preview environments for every open GitHub Pull Request without leaving 50 zombie environments running forever. Architecture?**
    - **Approach:** PR open triggers CI/Argo CD `ApplicationSet` Pull Request Generator to spin up an isolated namespace (or lightweight ECS stack) behind wildcard Route 53 (`pr-123.preview.example.com`) + wildcard ACM cert, sharing one idle Aurora Serverless v2 schema (`pr_123`). PR close/merge triggers automatic teardown.
    - **Key detail / Gotcha:** Attach a TTL sweep cron job cleaning orphaned preview namespaces/DB schemas after 7 days of inactivity.

83. **A CloudFormation Custom Resource Lambda crashes before sending a response signal, hanging `create-stack` / `delete-stack` indefinitely. How long does it stall and how do you fix?**
    - **Approach:** CloudFormation waits up to **1 hour** (timeout) before failing/rolling back! Wrap Lambda handlers in broad `try/except` blocks guaranteed to HTTP `PUT` a `FAILED` status to `ResponseURL` promptly (or use `cfnresponse` helper). For stuck stacks, wait out timeout or invoke manual `signal-resource` / contact cleanup carefully.
    - **Key detail / Gotcha:** Keep `Timeout` on the Custom Resource Lambda tight (e.g., 30–60s) with guaranteed failure signaling inside `finally`.

84. **Developers keep leaving test EC2s, `gp2` disks, and RDS instances running in Sandbox accounts all night and weekends, inflating bills by 50%. Automation?**
    - **Approach:** Mandate `Environment`, `Owner`, and `TTL` tags via AWS Organizations Tag Policies + SCPs, then deploy **Instance Scheduler on AWS** (or Cloud Custodian) stopping non-prod compute/RDS at 8 PM IST and starting at 8 AM IST—plus periodic `aws-nuke` wipes strictly isolated to Sandbox accounts (explicitly denied in Prod!).
    - **Key detail / Gotcha:** Exclude stateful test DBs tagged `AutoStop=false` only with manager exception approval.

---

## 6. Observability, Troubleshooting, DR & FinOps Scenarios (Q85–Q100)

85. **Your AWS bill suddenly jumped 40% overnight with zero new feature deploys. How do you diagnose it in 10 minutes?**
    - **Approach:** Open **Cost Explorer** grouped by `Service → Usage Type → Account/Linked Tag` (compare daily bars, not monthly!). Top suspects: runaway Lambda/Bedrock retry loop, NAT Gateway data spikes, cross-AZ traffic loops, massive CloudWatch Log ingestion, unattached EBS/snapshots, or orphaned load balancers/public IPv4 addresses.
    - **Key detail / Gotcha:** Pair with **AWS Cost Anomaly Detection** ML monitors routing straight to Slack so spikes alert within hours, not end-of-month invoice day.

86. **CloudWatch Logs costs suddenly hit $3,500/month because microservices dump verbose `200 OK /healthz` access logs. How do you slash this 60%+ immediately?**
    - **Approach:** (1) Set explicit retention periods on every log group (never leave `Never expire`), (2) drop noisy health-check lines in Fluent Bit before exporting to CloudWatch, (3) move rarely queried verbose logs to **CloudWatch Logs Infrequent Access (IA)** tier (~50% lower ingestion cost), and (4) archive compliance logs straight to S3 Parquet.
    - **Key detail / Gotcha:** Use **CloudWatch EMF (Embedded Metric Format)** inside Lambdas to emit metrics asynchronously via logs rather than expensive blocking `PutMetricData` calls.

87. **An SRE gets paged at 3 AM every single night for CPU spikes at 85% lasting 30 seconds during nightly backups—zero customer impact. Fix?**
    - **Approach:** Replace raw single-metric alarms with **CloudWatch Composite Alarms** combining user-facing Golden Signals (e.g., page PagerDuty ONLY when `(ALB_5XX_Rate > 2% AND RequestCount > 100/min) AND NOT BackupWindow`), and alert on p95/p99 latency rather than noisy CPU spikes or averages.
    - **Key detail / Gotcha:** Route low-urgency resource trend alerts to Slack/Jira tickets—save pagers strictly for active SLO burn!

88. **An EC2 server crashes silently with `No space left on device`, yet CloudWatch EC2 CPU alarms stayed green all day. Why?**
    - **Approach:** Hypervisor-level CloudWatch metrics cannot see OS memory or disk fullness. Install the **CloudWatch Agent** (or Prometheus `node_exporter`) via SSM/Golden AMI to ship `disk_used_percent` and `mem_used_percent`, and alert at `> 80–85%`.
    - **Key detail / Gotcha:** Check `df -i` too—running out of **inodes** throws the exact same error even when GB space looks free!

89. **An entire AWS Region experiences a major outage, and your automated Active-Passive failover Lambda script fails because it tries calling `ec2:RunInstances` and IAM APIs during recovery. Why?**
    - **Approach:** **Control-plane dependency trap!** During regional outages, control-plane APIs are often degraded while data planes stay healthy. Architect **Static Stability** (pre-warmed capacity across AZs/DR region) and trigger DNS flips via **Route 53 Application Recovery Controller (ARC) Routing Controls** (highly resilient distributed data-plane clusters).
    - **Key detail / Gotcha:** Regularly prove failover works with **AWS Fault Injection Service (FIS)** GameDays instead of trusting untested DR documentation.

90. **Leadership asks for 100% uptime in `ap-south-1` and `ap-southeast-1` with near-zero RPO/RTO, while simultaneously asking to cut the cloud bill by 30%. How do you handle the trade-off?**
    - **Approach:** Present the 4 DR tiers with clear cost/RPO/RTO numbers: Backup & Restore (hours, cheapest), Pilot Light (~tens of mins), Warm Standby (~mins), Multi-Site Active-Active (near-zero, highest cost + complexity). Propose tiering by criticality: Active-Active/Warm Standby only for revenue-critical Checkout/Auth, Pilot Light/Backup for internal analytics/back-office.
    - **Key detail / Gotcha:** Frame DR strictly in terms of **cost of downtime per hour** vs monthly standby infrastructure cost.

91. **Your Kubernetes SQS workers scale cleanly on `NumberOfMessagesVisible`, yet checkout emails still lag by 15 minutes during flash sales. Fix?**
    - **Approach:** Queue depth hides variable processing time! Switch KEDA / CloudWatch autoscaling to track **`ApproximateAgeOfOldestMessage`** (or Backlog Per Task = `Visible / HealthyTasks`), scaling aggressively the instant SLA age crosses threshold (e.g., `> 60 seconds`).
    - **Key detail / Gotcha:** Pair with an SQS Dead Letter Queue (`maxReceiveCount`) so one poison-pill message sitting 15 days doesn't pin autoscaling at max replicas forever!

92. **A microservice platform runs steady 24/7 traffic of 20,000 RPS across API Gateway + Lambda + DynamoDB, and Finance complains monthly bills are 4x higher than estimated. Re-architecture?**
    - **Approach:** Serverless excels at spiky/unpredictable/low-baseline workloads—not massive steady flat 24/7 throughput! Migrate hot steady HTTP ingestion off API Gateway REST → HTTP API (~70% cheaper) or directly onto **ALB/NLB + Graviton ECS Fargate/EKS** backed by **1-Year Compute Savings Plans**, retaining Lambda strictly for async spiky glue jobs.
    - **Key detail / Gotcha:** Never optimize prematurely—benchmark steady RPS break-even using AWS Pricing Calculator before refactoring.

93. **A production rollout hits 10x unexpected viral traffic on launch morning. Which 5 AWS things break FIRST?**
    - **Approach:** (1) Hard **Service Quotas** (EC2 vCPU, Lambda concurrency, NAT GW count, ENIs), (2) RDS `max_connections` / write locks / `gp2` burst limits, (3) NAT Gateway `ErrorPortAllocation` (55k port cap), (4) Cold starts on ASG/EKS lacking Predictive Scaling or ALB pre-warming, (5) Unthrottled downstream SaaS API rate limits.
    - **Key detail / Gotcha:** Run k6/Locust load tests weeks ahead + alarm at 80% of critical Service Quotas + request AWS Support quota raises early!

94. **You hit a live regional outage where microservices hammer a degraded downstream billing service with immediate tight retries, amplifying load 10x into a total collapse. Fix?**
    - **Approach:** Implement **Exponential Backoff with Full Jitter** (AWS SDK Standard/Adaptive retry mode), cap retries strictly (2–3 max), wrap calls in **Circuit Breakers** (fail fast instead of stacking threads), and enable **Load Shedding (`429`)** on API Gateway/ALB to preserve core traffic.
    - **Key detail / Gotcha:** Un-jittered retries cause synchronized retry storms (metastable failure) even after the downstream service recovers.

95. **A FinOps dashboard cannot tell which engineering team owns $40,000/month of shared EKS cluster spend. How do you unlock exact team chargeback?**
    - **Approach:** Enable **Amazon EKS Split Cost Allocation Data** inside AWS **CUR 2.0** (Parquet exports to S3 queried via Athena/QuickSight), paired with OpenCost/Kubecost and enforced `CostCenter`/`Team` namespace labels + Organization-activated Cost Allocation Tags.
    - **Key detail / Gotcha:** Remind interviewers that Cost Allocation Tags do **NOT** appear retroactively in Cost Explorer/CUR until activated inside the Billing Console!

96. **An SSL certificate on a critical customer-facing CloudFront/ALB expires silently overnight even though it was issued via AWS Certificate Manager (ACM). How?**
    - **Approach:** Someone accidentally deleted the `_acm-validation` CNAME DNS record in Route 53 (breaking ACM's automatic 60-day renewal!), or it was an **imported third-party certificate** (ACM never auto-renews imported certs!). Protect validation CNAMEs in Terraform, monitor CloudWatch `DaysToExpiry < 30`, and prefer ACM DNS-validated certs.
    - **Key detail / Gotcha:** Imported certs require automated renewal scripts (e.g., Certbot/ACME Lambda) + explicit expiry alarms.

97. **A health check API endpoint returns `200 OK`, yet customers complain the React frontend loads a blank white screen after a CDN deploy. Tool?**
    - **Approach:** API pings miss broken JS bundles, CORS errors, and auth redirects! Deploy **Amazon CloudWatch Synthetics (Canaries)** running scheduled headless Playwright/Puppeteer scripts every 1–5 minutes simulating real clicks (`login → dashboard → checkout`) and alerting on visual/console JS errors.
    - **Key detail / Gotcha:** Remember Synthetics Canaries bill per run—restrict checks strictly to the top 3–5 revenue-critical user journeys.

98. **You inherit a sprawling, undocumented AWS account with 150 resources and an outgoing architect leaving in 2 weeks. What is your Day 1–30 plan?**
    - **Approach:**
      - **Days 1–3 (Secure & Observe):** Root MFA, IAM access keys sweep, enable CloudTrail/GuardDuty/Security Hub/Config, verify public S3/SGs, check backups & run one test restore.
      - **Days 4–14 (Map & Baseline):** Cost Explorer audit, map live network/DB topology, freeze ad-hoc changes.
      - **Days 15–30 (Codify):** Import critical infra into Terraform/IaC Generator, stand up CI/CD + drift detection + incident runbooks.
    - **Key detail / Gotcha:** Never delete "unused" legacy resources on Day 1—wait for 30 days of CloudTrail/Flow Log/Cost Explorer telemetry first.

99. **An interviewer asks you to migrate an existing on-prem OpenShift/Nginx platform onto Amazon EKS with zero customer-facing downtime during DNS cutover. How?**
    - **Approach:** Build the parallel EKS environment via Terraform + Argo CD (mapping OpenShift Routes → K8s Gateway API / AWS Load Balancer Controller Ingress), wire live DB replication/CDC or shared private DB connectivity, attach **Route 53 Weighted Routing** (`99% old / 1% EKS → 10% → 50% → 100%`) gated on Prometheus/Grafana p99 latency & 5xx parity, keep DNS TTL low (`60s`), and keep the old cluster warm 48h for instant rollback.
    - **Key detail / Gotcha:** Validate sticky sessions/JWT signing keys match across both clusters so users aren't force-logged-out during weighted splits!

100. **Your Kinesis Data Stream drops producer writes with `ProvisionedThroughputExceededException` during morning log spikes across 4 analytics consumers. Fix?**
     - **Approach:** Remember each shard caps at `1 MB/s` (1,000 rec/s) writes and `2 MB/s` shared reads. Switch the stream to **On-Demand Mode** (auto-scales shards seamlessly), randomize partition keys to prevent hot shards, and enable **Enhanced Fan-Out** (dedicated `2 MB/s` HTTP/2 push pipe per consumer) so 4 consumers stop fighting over shared polling limits.
     - **Key detail / Gotcha:** Check producer payload sizing/batching (`PutRecords`) alongside shard scaling.

---

## Quick Recall Trick for Round 2 Interviews

For every scenario above, run this **4-step spoken template** in ~60–90 seconds:

1. **Isolate the blast radius** *(Is it AWS Health, single AZ, single service, or recent deploy?)*
2. **Name the exact telemetry/API first** *(`describe-tasks`, CloudTrail event name, `ErrorPortAllocation`, ALB 502 vs 504, `kubectl describe`).*
3. **Give the immediate mitigation → permanent fix** *(e.g., revert/scale/add EIP first, then Terraform/SCP/automation guardrail).*
4. **State one trade-off** *(cost vs latency, complexity vs ops toil, availability vs consistency).*