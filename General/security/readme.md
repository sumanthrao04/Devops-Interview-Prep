Below are **200 security-focused interview questions** covering **cloud infrastructure, CI/CD pipelines, supply chain, containers/Kubernetes, secrets/cryptography, IaC/runtime DevSecOps, and compliance/incident response**, aligned with established industry standards through **December 2026** (including OWASP Top 10:2025, OWASP Top 10 CI/CD Security Risks, OWASP Kubernetes Top 10 2025, NIST CSF 2.0, PCI DSS v4.0.1, SLSA, and November 2026 CIS Benchmarks). Each entry pairs the **Standard / Concept** with a concrete **Practice / Example**.

---

## 1. Cloud Identity, IAM, Zero Trust & Multi-Account Security (Q1–Q25)

1. **What does the Principle of Least Privilege mean in cloud IAM?**
* **Standard / Concept:** Granting human and workload identities only the minimal API actions, resources, and conditions required to perform their job, reviewed periodically.
* **Practice / Example:** Giving a backup Lambda `s3:PutObject` on one backup bucket prefix rather than `s3:*` across the account.


2. **How do you implement Zero Trust architecture in cloud infrastructure?**
* **Standard / Concept:** Verify explicitly at every hop, enforce least privilege, and assume breach—replacing flat perimeter-trust networks with identity-aware auth, mTLS, segmentation, and continuous monitoring.
* **Practice / Example:** Requiring short-lived OIDC/JWT auth and service-level authorization even on internal east-west VPC traffic.


3. **Why should root accounts be locked away from daily operations?**
* **Standard / Concept:** Cloud root users hold unrestricted billing, account-closure, and IAM authority that bypasses normal guardrails.
* **Practice / Example:** Enforcing phishing-resistant hardware MFA on root, deleting root access keys, and alerting on any root login event.


4. **How do you eliminate long-lived IAM access keys for workforce users?**
* **Standard / Concept:** Federate corporate identities (Entra ID, Okta) via SAML 2.0 / OIDC + SCIM into AWS IAM Identity Center or Azure Entra ID with short-lived session tokens.
* **Practice / Example:** Removing a departing engineer from an Okta/Entra group revokes cloud console and CLI access promptly without hunting static keys.


5. **What is the difference between RBAC and ABAC in cloud IAM?**
* **Standard / Concept:** RBAC binds policies to static roles/groups; ABAC matches principal/session tags against resource tags, scaling better across many teams and microservices.
* **Practice / Example:** One ABAC policy allowing `ec2:StopInstances` only when `aws:ResourceTag/Team == ${aws:PrincipalTag/Team}` across 150 services.


6. **How do AWS SCPs, Permissions Boundaries, and Azure Policy complement IAM/RBAC?**
* **Standard / Concept:** They act as maximum-permission or configuration guardrails; even an account `AdministratorAccess` or subscription `Owner` typically cannot override an explicit SCP `Deny` or Azure Policy `Deny`.
* **Practice / Example:** Blocking `cloudtrail:StopLogging` across all member accounts via an AWS Organizations SCP.


7. **What is the Confused Deputy problem and how do you mitigate it?**
* **Standard / Concept:** An attacker manipulates a trusted intermediary service into accessing another customer's resource; mitigated with `sts:ExternalId`, `aws:SourceArn`, and `aws:SourceAccount` conditions.
* **Practice / Example:** Requiring a unique `ExternalId` before letting a third-party monitoring SaaS assume a cross-account role.


8. **Why replace standing `Owner`/`AdministratorAccess` roles with Just-in-Time (JIT) elevation?**
* **Standard / Concept:** Time-bound privileged access (e.g., Entra PIM or break-glass IAM workflows) shrinks the attack window for compromised credentials and enforces ticketed approvals.
* **Practice / Example:** On-call SREs activate production write roles for 1–2 hours during P1 incidents with alerts routed to Security.


9. **What is the `iam:PassRole` privilege-escalation risk?**
* **Standard / Concept:** Broad `iam:PassRole` (`*`) combined with compute-launch APIs (`ec2:RunInstances`, `lambda:CreateFunction`) lets an identity attach an admin role to a workload and harvest its credentials.
* **Practice / Example:** Scoping `iam:PassRole` strictly to approved role ARN prefixes and requiring `iam:PassedToService` conditions.


10. **How do you defend cloud workload metadata services against SSRF?**
* **Standard / Concept:** Under OWASP Top 10:2025, SSRF is absorbed into **A01: Broken Access Control**. Enforce **IMDSv2** (`HttpTokens: required`, hop limit `1` for standalone EC2) on AWS and require `Metadata: true` headers on Azure IMDS.
* **Practice / Example:** Plain SSRF HTTP `GET` requests fail against IMDSv2 because AWS requires a session token obtained via `PUT`.


11. **What is the difference between Control-Plane and Data-Plane permissions in Azure?**
* **Standard / Concept:** Management-plane `Actions` manage resources (creating a Storage Account or Key Vault); `DataActions` read/write payloads inside them (blobs, secrets, keys).
* **Practice / Example:** Assigning `Storage Blob Data Contributor` separately from `Contributor` when Terraform authenticates via Entra ID.


12. **How should break-glass emergency accounts be secured?**
* **Standard / Concept:** Keep minimal cloud-only emergency accounts excluded from standard IdP outages, protected by offline hardware MFA, split custody, and high-priority login alerts.
* **Practice / Example:** Testing break-glass login credentials quarterly without tying them to automated offboarding scripts.


13. **How do you isolate cloud accounts/subscriptions to limit blast radius?**
* **Standard / Concept:** Split Platform/Security accounts (Log Archive, Security Tooling, Shared State/Network) from Workload accounts separated by environment (`Dev`, `Staging`, `Prod`) and team domain.
* **Practice / Example:** Keeping CloudTrail S3 archives inside an isolated Log Archive account outside developer write reach.


14. **How does IAM Access Analyzer / Entra Permissions Management support least privilege?**
* **Standard / Concept:** Continuously flags externally shared resources, unused roles/permissions, and overly broad policies using automated reasoning and activity logs.
* **Practice / Example:** Trimming a staging IAM role from `s3:*` down to the exact API calls logged over 30 days in CloudTrail.


15. **What is session revocation after suspected cloud credential compromise?**
* **Standard / Concept:** Deactivating a key stops *new* token issuance, while existing temporary STS/JWT sessions stay valid until expiry unless explicitly denied via `aws:TokenIssueTime < now` or Entra refresh-token revocation.
* **Practice / Example:** Attaching an inline timestamp-deny policy during credential-leak response alongside key deactivation.


16. **How do you distinguish Service Principals, Managed Identities, and IAM Roles?**
* **Standard / Concept:** IAM Roles and Managed Identities issue short-lived auto-rotated tokens with no static password to store; legacy Service Principals often rely on client secrets unless upgraded to OIDC Workload Identity Federation.
* **Practice / Example:** Preferring Azure User-Assigned Managed Identities over 12-month App Registration client secrets.


17. **What are **PCI DSS v4.0.1** access-review and MFA baselines for cloud/CDE environments?**
* **Standard / Concept:** Since March 31, 2025, future-dated requirements including **8.4.2** (MFA for all non-console CDE access, not just admins), **8.3.6** (minimum 12-char passwords with letters and numbers where supported), and **7.2.4** (access reviews at least every 6 months) are mandatory.
* **Practice / Example:** Requiring phishing-resistant MFA on Bastion/VPN/SSO access to production cardholder accounts and automating semi-annual IAM audits.


18. **How do you secure cross-tenant or third-party vendor SaaS access?**
* **Standard / Concept:** Require scoped read-only roles, unique `ExternalId`/conditional access, explicit IP/tenant restrictions, expiry dates, and dedicated audit trails.
* **Practice / Example:** Restricting a vendor diagnostic role to expire after a 14-day engagement via scheduled review tickets.


19. **Why enforce Conditional Access / context-aware IAM policies?**
* **Standard / Concept:** Evaluates device compliance, risk score, IP/ASN, and MFA strength dynamically rather than relying solely on username/password.
* **Practice / Example:** Blocking production portal sign-ins from unmanaged personal devices or high-risk anomalous locations.


20. **How do you detect privilege escalation across Azure custom roles or AWS IAM?**
* **Standard / Concept:** Alert on dangerous write actions (`iam:PutRolePolicy`, `iam:AttachRolePolicy`, `iam:UpdateAssumeRolePolicy`, `Microsoft.Authorization/roleAssignments/write`) and audit effective inherited permissions.
* **Practice / Example:** Streaming CloudTrail/Activity Logs into SIEM rules that page on unexpected `roleAssignments/write` outside IaC pipelines.


21. **What security value do **Resource Locks** (Azure) and **Organizations Deny SCPs** (AWS) add for IAM?**
* **Standard / Concept:** Protect critical assets (VNets, Log Vaults, Production DBs) even against compromised high-privilege admin credentials until explicitly unlocked via controlled workflow.
* **Practice / Example:** Applying `CanNotDelete` locks to Hub Private DNS Zones and `Deny` SCPs on disabling GuardDuty.


22. **How should separation of duties work between developers, platform engineers, and security auditors?**
* **Standard / Concept:** Developers write code and inspect telemetry; CI/CD deploys approved artifacts; platform/security govern guardrails; auditors get read-only access with limited ability to alter logs or pipelines.
* **Practice / Example:** Ensuring the engineer who writes production Terraform cannot single-handedly approve and merge their own PR.


23. **How do you protect API tokens and CLI credentials on developer laptops?**
* **Standard / Concept:** Prefer SSO login flows (`aws sso login`, `az login`) storing short-lived cached tokens, enforce full-disk encryption, EDR, and prohibit plaintext `.aws/credentials` static keys.
* **Practice / Example:** Setting short session timeouts (e.g., 4–8 hours) requiring fresh MFA daily.


24. **What is **Identity Threat Detection and Response (ITDR)** in cloud security?**
* **Standard / Concept:** Detecting suspicious identity behavior—token replay, impossible travel, dormant role wake-up, anomalous STS chaining—and automating containment.
* **Practice / Example:** GuardDuty IAM findings or Entra ID Protection flagging compromised session tokens from Tor exit nodes.


25. **What is the updated focus of **CIS AWS Foundations Benchmark v7.1.0** (Nov 2026)?**
* **Standard / Concept:** The November 2026 v7.1.0 release expanded AWS Organizations and IAM coverage, enhanced access/credential guidance, and introduced a section covering AWS Bedrock security and governance.
* **Practice / Example:** Aligning automated CSPM/Config conformance packs against v7.1.0 rather than stale older baselines.



---

## 2. Cloud Network, Edge, WAF, DNS & Data Security (Q26–Q50)

26. **How do you design Defense-in-Depth network segmentation for a 3-tier cloud app?**
* **Standard / Concept:** Separate public edge subnets (ALB/App Gateway, NAT GW), private compute subnets (no public IPs), and isolated data subnets (DB/cache with no direct internet route), chaining firewall rules by identity/SG ID rather than broad CIDRs.
* **Practice / Example:** `ALB-SG → App-SG (8080) → DB-SG (5432)` using Security Group references on AWS or ASGs inside NSGs on Azure.


27. **Why block all public access on object storage by default?**
* **Standard / Concept:** Misconfigured bucket/container ACLs remain a leading source of **A02: Security Misconfiguration** (ranked 2nd in OWASP Top 10:2025).
* **Practice / Example:** Enabling AWS S3 Block Public Access at Organization scope and Azure `allowBlobPublicAccess: false` via Azure Policy.


28. **How do CloudFront OAC and Azure Front Door Private Link prevent origin bypass?**
* **Standard / Concept:** Keep origins private (no direct internet path) and enforce signed origin headers/service tags (`aws:SourceArn` for S3 OAC; Private Link or `AzureFrontDoor.Backend` + `X-Azure-FDID` for App Service/App Gateway).
* **Practice / Example:** Rejecting direct requests hitting the raw ALB DNS name if they lack a rotating `X-Origin-Verify` secret header.


29. **What distinguishes L3/L4 DDoS protection from L7 WAF controls?**
* **Standard / Concept:** L3/L4 services (AWS Shield, Azure DDoS Protection) absorb volumetric SYN/UDP floods; L7 WAF inspects HTTP/HTTPS payloads for SQLi, XSS, bot traffic, and rate abuse.
* **Practice / Example:** Note PCI DSS v4.0.1 requirement **6.4.2** mandates automated technical attack-prevention controls such as a WAF for public-facing web apps.


30. **How do you tune WAF rules safely without breaking legitimate API users?**
* **Standard / Concept:** Roll out new rules in `Count` / `Detection` mode first, inspect sampled blocked logs for false positives (like rich-text/JSON uploads), and add narrowly scoped exclusions rather than disabling entire rule groups.
* **Practice / Example:** Applying a rate-based rule strictly on `/api/login` while excluding benign oversized multipart uploads from one body-size sub-rule.


31. **What are VPC Endpoints / PrivateLink / Azure Private Endpoints security advantages?**
* **Standard / Concept:** Keep traffic to cloud PaaS APIs strictly on the private cloud backbone, avoid traversing public IPs/NAT Gateways, and attach **Endpoint Policies** capping allowed target ARNs/resources.
* **Practice / Example:** Attaching an S3 Gateway Endpoint Policy allowing writes only to corporate buckets to hinder data exfiltration.


32. **Why pair stateful Security Groups/NSGs with stateless NACLs or Firewall Admin Rules?**
* **Standard / Concept:** SGs/NSGs allow fine-grained instance/NIC rules; subnet NACLs allow explicit IP `Deny` rules (AWS), and Azure Virtual Network Manager Security Admin Rules enforce org-wide blocks evaluated ahead of team NSGs.
* **Practice / Example:** Dropping known abusive scanner IPs at subnet NACL / WAF while keeping standard workload rules in chained SGs.


33. **How do you filter outbound (egress) traffic to prevent C2 callbacks and data theft?**
* **Standard / Concept:** Route private subnet egress through an inspecting firewall/proxy (AWS Network Firewall, Azure Firewall, Envoy/Squid) applying FQDN/SNI domain allowlists instead of permitting `0.0.0.0/0` unrestricted egress.
* **Practice / Example:** Allowing payment workers outbound `443` access only to `api.stripe.com` and approved cloud endpoints.


34. **What is the asymmetric routing risk with centralized firewalls?**
* **Standard / Concept:** If request packets pass through Firewall A and return packets pass through Firewall B, stateful inspection drops packets lacking the SYN handshake.
* **Practice / Example:** Enabling AWS Transit Gateway Appliance Mode or symmetric UDRs on both spokes behind Azure Firewall.


35. **How do you secure hybrid DNS resolution (on-prem ↔ cloud)?**
* **Standard / Concept:** Isolate private zones (`privatelink.*`, `*.internal`) using Route 53 Resolver Endpoints or Azure DNS Private Resolver, restrict DNS query logs for anomaly hunting, and lock down zone records against dangling CNAMEs.
* **Practice / Example:** Alerting on DGA-like suspicious domains or spikes in `NXDOMAIN` DNS queries in Route 53 Resolver logs.


36. **What is a dangling DNS / subdomain takeover vulnerability?**
* **Standard / Concept:** A DNS CNAME/A record points to a deleted cloud resource (Elastic IP, App Service, S3 bucket, LB), allowing an attacker to claim that name/IP and host phishing content under your domain.
* **Practice / Example:** Using IaC/external-dns lifecycle cleanup and scanning DNS zones regularly for orphaned records.


37. **Why disable legacy SSH (`22`) and RDP (`3389`) exposure to the internet?**
* **Standard / Concept:** Open management ports invite brute-force, credential stuffing, and zero-day daemon exploits.
* **Practice / Example:** Replacing jump-box SSH/RDP with AWS SSM Session Manager or Azure Bastion (with Session Recording on Premium) requiring IAM/Entra auth.


38. **How do you encrypt data in transit consistently across cloud edges and backends?**
* **Standard / Concept:** Mandate TLS 1.2+ (prefer TLS 1.3 where supported, and hybrid post-quantum key exchange like `X25519MLKEM768` where available), enforce HSTS headers, redirect plain HTTP, and verify certificates end-to-end (`sslmode=verify-full` on databases).
* **Practice / Example:** Setting `rds.force_ssl = 1` on PostgreSQL and disabling TLS 1.0/1.1 across Storage, Key Vault, and Redis.


39. **How do you protect against TLS inspection breakage and certificate expiry?**
* **Standard / Concept:** Automate certificate issuance/renewal (ACM, cert-manager, Key Vault), protect validation CNAMEs in IaC, monitor `DaysToExpiry`, and mount corporate inspection CAs explicitly into JVM/app truststores.
* **Practice / Example:** Importing an Azure Firewall Premium CA into Spring Boot's truststore so outbound HTTPS calls avoid `PKIX` errors.


40. **Why is **data classification** and automated **PII discovery** vital for cloud storage?**
* **Standard / Concept:** You cannot protect sensitive datasets you don't know exist; tools like AWS Macie and Microsoft Purview automatically flag unmasked credit cards, national IDs, or API keys dropped into buckets.
* **Practice / Example:** Running scheduled discovery jobs on raw upload lakes to alert when unmasked customer documents land in non-restricted tiers.


41. **How do WORM (Write-Once-Read-Many) backups defend against ransomware?**
* **Standard / Concept:** Immutable policies (S3 Object Lock Compliance Mode, AWS Backup Vault Lock, Azure Immutable Blob Storage, Backup MUA Resource Guard) stop even compromised admin accounts from deleting backups early.
* **Practice / Example:** Replicating encrypted backups cross-account into an isolated vault with Compliance Mode retention.


42. **What are **PCI DSS v4.0.1** client-side payment-page script controls (`6.4.3` & `11.6.1`)?**
* **Standard / Concept:** Mandatory since March 31, 2025: **6.4.3** requires authorizing, inventorying, and verifying integrity of scripts loaded on payment pages (SRI/CSP); **11.6.1** mandates change- and tamper-detection on HTTP headers and payment-page contents at least weekly (or per targeted risk analysis).
* **Practice / Example:** Applying strict Content-Security-Policy headers, Subresource Integrity hashes, and automated synthetic checks on checkout pages.


43. **How do you configure secure CORS policies on web APIs?**
* **Standard / Concept:** Specify exact trusted origins (`[https://app.company.com](https://app.company.com)`), allowed methods, and headers—avoid combining wildcard `*` with `Access-Control-Allow-Credentials: true` or reflecting arbitrary `Origin` headers.
* **Practice / Example:** Validating SPA origins explicitly in Spring Security or API Gateway instead of reflecting incoming origins blindly.


44. **What HTTP security headers belong on public CloudFront / Front Door / Ingress responses?**
* **Standard / Concept:** `Strict-Transport-Security` (HSTS), `Content-Security-Policy` (CSP), `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `X-Frame-Options` / `frame-ancestors`, and `Permissions-Policy`.
* **Practice / Example:** Injecting them centrally via a CloudFront Response Headers Policy or Envoy/Gateway API filter.


45. **How do you restrict database exposure inside multi-tier cloud architectures?**
* **Standard / Concept:** Place DBs in isolated subnets with public access disabled, enforce TLS + IAM/Entra auth where feasible, segregate app/migration/read-only DB users, and route ad-hoc DBA access through audited SSM port-forwarding or private jump hosts.
* **Practice / Example:** Disallowing developers from connecting directly to Prod RDS from home Wi-Fi or shared public DB endpoints.


46. **What is **Virtual Network Encryption** and when use MACsec / IPsec over dedicated links?**
* **Standard / Concept:** Dedicated fiber circuits (AWS Direct Connect, Azure ExpressRoute) are generally *not* encrypted by default; regulated workloads add **MACsec** (Layer 2) or IPsec tunnels over the circuit, plus intra-VNet encryption where mandated.
* **Practice / Example:** Running MACsec on 10 Gbps Direct Connect circuits connecting bank data centers to cloud VPCs.


47. **How do **AWS VPC Lattice** / **Cloud Service Perimeters** simplify microservice auth?**
* **Standard / Concept:** Move authorization from brittle IP allowlists to identity-aware L7 policies (IAM/SigV4 auth across VPCs/accounts) and logical perimeter boundaries (Azure Network Security Perimeter).
* **Practice / Example:** Granting an EKS orders service access strictly to `POST /charge` on a billing service across accounts without flat CIDR peering.


48. **What security risk arises from exposing internal dashboards (Grafana, Prometheus, Jenkins, Argo CD, Kibana)?**
* **Standard / Concept:** Exposed admin tools often reveal topology, logs, secrets metadata, or grant command execution if misconfigured.
* **Practice / Example:** Hosting internal UIs behind VPN/Zero-Trust proxy + SSO/MFA rather than exposing port `8080`/`9090` on public Load Balancers.


49. **How do you secure GraphQL and REST APIs against abuse beyond authentication?**
* **Standard / Concept:** Apply schema validation, payload size limits, rate limiting/quotas, object-level authorization checks (BOLA/IDOR), and GraphQL depth/complexity caps.
* **Practice / Example:** Checking user ownership of `order_id` inside backend logic so JWT-authenticated User A cannot fetch User B's orders.


50. **How do **VNet/VPC Flow Logs** and **packet mirroring** aid network forensics?**
* **Standard / Concept:** Flow logs capture metadata (IP, port, protocol, byte counts, ACCEPT/REJECT) for breach scoping and lateral-movement hunting; traffic mirroring captures deep payloads during active investigations.
* **Practice / Example:** Streaming flow logs into Parquet-formatted Security Lake or Basic/Auxiliary Log Analytics tiers for cost-effective forensics.



---

## 3. CI/CD Security & OWASP Top 10 CI/CD Risks (Q51–Q75)

51. **What are the **OWASP Top 10 CI/CD Security Risks** (`CICD-SEC-1` to `CICD-SEC-10`)?**
* **Standard / Concept:** `1` Insufficient Flow Control Mechanisms, `2` Inadequate IAM, `3` Dependency Chain Abuse, `4` Poisoned Pipeline Execution (PPE), `5` Insufficient PBAC, `6` Insufficient Credential Hygiene, `7` Insecure System Configuration, `8` Ungoverned Usage of Third-Party Services, `9` Improper Artifact Integrity Validation, `10` Insufficient Logging and Visibility.
* **Practice / Example:** Using this 10-point checklist to audit GitHub Actions, Jenkins, and Azure DevOps pipelines systematically.


52. **What is **Poisoned Pipeline Execution (PPE)** (`CICD-SEC-4`) and how does it happen?**
* **Standard / Concept:** An attacker injects malicious commands into pipeline config files (`Jenkinsfile`, `.github/workflows/*.yml`) or build scripts (`Makefile`, `pom.xml`, `npm test`) executed by a CI runner holding secrets.
* **Practice / Example:** Splitting untrusted PR checks (no Prod creds, isolated runner) from trusted merge-to-`main` release pipelines.


53. **Explain the difference between **Direct PPE**, **Indirect PPE**, and **Public PPE**.**
* **Standard / Concept:** Direct modifies the CI YAML directly on a PR; Indirect leaves CI YAML untouched and poisons `pom.xml`/`package.json`/test files invoked by the YAML; Public targets public repos executing fork PRs on privileged runners.
* **Practice / Example:** Protecting `.github/workflows` alone misses Indirect PPE if PR test scripts run on secret-bearing nodes.


54. **Why is GitHub Actions `pull_request_target` a classic CI/CD breach vector?**
* **Standard / Concept:** It executes in base-branch context with repository secrets and write-scoped `GITHUB_TOKEN`; checking out and executing untrusted fork PR code exposes secrets immediately.
* **Practice / Example:** Use `pull_request` for builds/tests, or decouple privileged PR commenting into `workflow_run`—and note `actions/checkout` v6.1.0+ safer `allow-unsafe-pr-checkout` safeguards.


55. **How do you prevent **script injection** in CI/CD YAML pipelines?**
* **Standard / Concept:** Interpolating untrusted inputs (`PR title`, branch name, commit message) directly inside `run:` shell commands enables arbitrary command execution.
* **Practice / Example:** Mapping untrusted context fields into `env:` variables and quoting `"$VAR"` in Bash—and in Jenkins Groovy, using single-quoted `sh '...'` rather than double-quoted interpolation.


56. **How do **Insufficient Flow Control Mechanisms** (`CICD-SEC-1`) affect SCM security?**
* **Standard / Concept:** Missing branch protection, auto-merge abuses, unreviewed pushes to `main`, or missing commit signing allow unvetted code straight to production.
* **Practice / Example:** Requiring PR reviews, `CODEOWNERS` sign-off on pipeline/IaC paths, signed commits, status checks, and blocking force-pushes on `main`.


57. **Why pin third-party CI actions, plugins, and orbs to **immutable commit SHAs**?**
* **Standard / Concept:** Addresses `CICD-SEC-8` (ungoverned third-party services) and supply-chain risks—mutable tags (`@v3`) can be silently repointed if an upstream maintainer account is hijacked.
* **Practice / Example:** Pinning `actions/checkout@<40-char-sha> # v6.x` and keeping pins fresh via automated Dependabot/Renovate PRs.


58. **How do you harden **`GITHUB_TOKEN`** and pipeline bot identities?**
* **Standard / Concept:** Set default token scope to read-only and grant minimal per-job permissions (`contents: read`, `id-token: write`, `pull-requests: write`) rather than broad repo write scopes.
* **Practice / Example:** Restricting `packages: write` strictly to the container-publish job rather than test jobs.


59. **Why switch CI/CD cloud authentication to **OIDC Workload Identity Federation**?**
* **Standard / Concept:** Removes long-lived static cloud access keys and expiring Service Principal secrets (`CICD-SEC-6`) by exchanging short-lived signed JWTs scoped to exact repo/branch/environment claims.
* **Practice / Example:** Trusting `repo:org/app:environment:production` in AWS IAM or migrating Azure DevOps WIF connections onto the Microsoft Entra issuer.


60. **What is **Insufficient PBAC** (`CICD-SEC-5`) on CI/CD runners?**
* **Standard / Concept:** Allowing arbitrary jobs inside a runner to reach unrelated internal DBs, other repos' artifacts, or Prod cloud APIs because the runner holds overly broad network/IAM access.
* **Practice / Example:** Isolating Dev/PR runner pools from Production deploy runner pools using separate network subnets and IAM roles.


61. **Why use **single-use ephemeral CI runners** instead of persistent VMs?**
* **Standard / Concept:** Persistent runners retain leftover workspaces, cached credentials, `/tmp` files, and tampered tools between runs, enabling cross-build poisoning.
* **Practice / Example:** Using ARC scale sets (GitHub), Kubernetes ephemeral Pod agents (Jenkins), or Azure Managed DevOps Pools destroyed after each job.


62. **What is the risk of mounting `/var/run/docker.sock` inside CI build containers?**
* **Standard / Concept:** Grants effective root control over the host node and access to neighboring build containers/node secrets; avoid `--privileged` flags inside pipeline containers too.
* **Practice / Example:** Replacing DooD with rootless **BuildKit**, **Kaniko**, or isolated VM-based build services (CodeBuild).


63. **How do you prevent **Jenkins Controller** compromises?**
* **Standard / Concept:** Keep Controller executors at `0`, enforce SSO + folder-scoped RBAC, disable anonymous read, protect `master.key`/`secrets/`, restrict Script Console to admins, and avoid unmaintained plugins (such as deprecated Blue Ocean).
* **Practice / Example:** Avoiding broad "In-process Script Approval" signatures that bypass Jenkins Groovy sandboxing.


64. **How do you enforce **mandatory security gates** so app squads cannot delete scans from YAML?**
* **Standard / Concept:** In Azure DevOps, wrap CI/CD in **`extends` YAML Templates** guarded by Environment **Required Template Checks**; in GitHub, use org **Required Workflows** / Rulesets + `CODEOWNERS` on `.github/workflows/**`.
* **Practice / Example:** Blocking production deploys automatically if a service removes Trivy, SAST, or SonarQube checks.


65. **How do you handle **secrets inside CI/CD tools** (`CICD-SEC-6`) securely?**
* **Standard / Concept:** Minimize secrets stored directly inside CI variable stores (where maintainers or poisoned jobs can read them); prefer pulling short-lived secrets dynamically from a dedicated Secrets Manager/Vault, auditing access, and rotating regularly.
* **Practice / Example:** Avoiding printing base64/URL-encoded variants of secrets that evade log-masking filters (`***`).


66. **Why should **build pipelines** NOT hold production **cluster-admin kubeconfigs**?**
* **Standard / Concept:** Violates least privilege and expands breach blast radius (`CICD-SEC-2` / `CICD-SEC-5`); a compromised CI plugin gets immediate full control of production Kubernetes.
* **Practice / Example:** Adopting **pull-based GitOps (Argo CD / Flux)** where CI only pushes/signs an image and opens a Git tag update.


67. **How do you enforce **artifact promotion** rather than rebuilding per environment?**
* **Standard / Concept:** Build **once**, sign the immutable digest (`sha256:...`), store in a protected registry, and promote the identical tested artifact through `Dev → QA → Staging → Prod`.
* **Practice / Example:** Preventing untested floating dependency updates from slipping into Prod during a separate rebuild.


68. **Why store **CI pipeline configurations** carefully or require review before merging?**
* **Standard / Concept:** OWASP CI/CD guidance recommends reviewing any pipeline file change prior to merge—or storing sensitive release pipelines outside the app repository where feasible.
* **Practice / Example:** Placing regulated Prod deploy pipelines in a dedicated locked `release-infra` repo triggered via `resources.pipelines` or signed artifacts.


69. **How do you lock down **CI/CD webhook** endpoints?**
* **Standard / Concept:** Validate cryptographic HMAC signatures (`X-Hub-Signature-256`), enforce TLS 1.2+, allowlist SCM IP ranges, and avoid exposing internal CI UIs directly to the public internet.
* **Practice / Example:** Routing GitHub webhooks through API Gateway + WAF/HMAC verification into private Jenkins controllers.


70. **How do you prevent **out-of-order or concurrent** production deployments?**
* **Standard / Concept:** Enforce pipeline concurrency locks (`concurrency: cancel-in-progress: false`, Jenkins `lock`/`milestone`, Azure DevOps Exclusive Locks) and branch restrictions (`main` only) before Prod stages.
* **Practice / Example:** Using `lockBehavior: sequential` for Terraform/DB migration deploys so no queued migration is silently skipped.


71. **What belongs in **CI/CD security audit logging** (`CICD-SEC-10`)?**
* **Standard / Concept:** Track who approved/triggered deploys, modified workflow/branch rules, read secrets, altered RBAC, installed plugins, or bypassed checks—shipped immutably to SIEM.
* **Practice / Example:** Streaming GitHub Enterprise audit logs, Jenkins audit logs, and Azure DevOps audit streams into Splunk or Sentinel.


72. **How do you secure **CI/CD artifact caches** (`actions/cache`, `Cache@2`, Maven mirrors) against cache poisoning?**
* **Standard / Concept:** Isolate caches by branch/trust boundary (feature branches must not poison default `main` release caches!), use read-only cache restores on untrusted PRs, and verify lockfile integrity.
* **Practice / Example:** Never letting a fork PR write into a cache key read by `main` release builds.


73. **Why gate **manual production approvals** on distinct approvers (two-person rule)?**
* **Standard / Concept:** Prevents a single compromised developer account or rushed typo from shipping unreviewed code or destructive Terraform directly to Production.
* **Practice / Example:** Configuring GitHub/Azure DevOps Environments with required reviewers excluding the PR author (self-approval blocked).


74. **How do **SCM organization hardening** settings reduce pipeline risk?**
* **Standard / Concept:** Disable auto-merge where unvetted, restrict private-repo forking, restrict switching repo visibility to public, revoke unused personal access tokens (PATs), and enforce MFA/SSO.
* **Practice / Example:** Setting org-level maximum TTLs on GitHub fine-grained PATs and Azure DevOps tokens.


75. **How do you prevent **saved Terraform `tfplan` artifacts** from leaking secrets?**
* **Standard / Concept:** Binary/JSON plan files embed variable values and state attributes; encrypt storage, restrict download access strictly to the deploy job, expire within 1 day, and post only sanitized summaries to PR comments.
* **Practice / Example:** Deleting uploaded `tfplan` artifacts automatically in a `post`/`always` cleanup step after `apply`.



---

## 4. Software Supply Chain, SBOM, Signing & SLSA (Q76–Q100)

76. **Why did **OWASP Top 10:2025** add **A03: Software Supply Chain Failures**?**
* **Standard / Concept:** Expands 2021's "Vulnerable and Outdated Components" to cover compromises across third-party dependencies, build systems, CI/CD pipelines, and distribution channels.
* **Practice / Example:** Securing not only Maven/npm CVEs, but also GitHub Actions, container base images, registries, and build runners end-to-end.


77. **Explain the **SLSA** (Supply-chain Levels for Software Artifacts) framework levels.**
* **Standard / Concept:** **Level 0:** no provenance; **Level 1:** scripted build generates unsigned provenance metadata (digest, source commit, dependencies); **Level 2:** hosted build service automatically generates and **signs** provenance; **Level 3:** isolated, ephemeral builds where signing secrets stay inaccessible to user build steps.
* **Practice / Example:** Targeting SLSA Level 2 for typical production apps and Level 3 for high-risk or regulated software.


78. **What is **Software Provenance** vs an **SBOM**?**
* **Standard / Concept:** An **SBOM** (Software Bill of Materials) lists *what ingredients* are inside an artifact (libraries, OS packages, licenses, versions). **Provenance** attests *where and how* the artifact was built (repo URL, commit SHA, builder ID, build inputs).
* **Practice / Example:** You generally want both: SBOM to hunt affected CVEs fast, provenance to verify the build itself wasn't tampered with.


79. **Compare **CycloneDX** and **SPDX** SBOM formats.**
* **Standard / Concept:** Both are industry-standard machine-readable SBOM formats (JSON/XML); **SPDX** (ISO standard) excels at license/IP compliance tracking, while **CycloneDX** is widely favored for AppSec, VEX vulnerability context, and service/ML dependency graphs.
* **Practice / Example:** Generating CycloneDX SBOMs via **Syft** or **Trivy** in CI and attaching them as OCI referrers alongside container digests.


80. **What is **VEX (Vulnerability Exploitability eXchange)** and how does it cut CVE noise?**
* **Standard / Concept:** Companion metadata stating whether a known CVE present inside an SBOM is actually *affected/exploitable* or *not affected* (e.g., vulnerable code path unreachable or OS package unused).
* **Practice / Example:** Suppressing non-reachable base-image findings in triage while escalating actively exploitable runtime libraries.


81. **How does **Sigstore** keyless signing (**Cosign**, **Fulcio**, **Rekor**) work?**
* **Standard / Concept:** **Fulcio** issues short-lived signing certificates bound to CI's OIDC identity; **Cosign** signs container digests/attestations with ephemeral keys (no long-lived private key to rotate!); **Rekor** records signing events immutably in a transparency log.
* **Practice / Example:** Signing ECR/ACR image digests in GitHub Actions and verifying issuer + workflow identity during Kubernetes admission.


82. **What changed in **Sigstore Cosign v3.1.x** (through `v3.1.7`, Dec 2026)?**
* **Standard / Concept:** Signing now defaults to the newer Sigstore **bundle format** (with `--new-bundle-format=false` opt-out for legacy compatibility), `v3.1.7` adds **ECDSA P-384** key support, and verification supports `--rekor-threshold` and `--timestamp-threshold` flags ahead of planned v4 deprecation cleanups.
* **Practice / Example:** Migrating admission verifiers and CI pipelines to support bundle-format signatures before Cosign v4 removes deprecated formats.


83. **Why sign **container image digests (`@sha256:...`)** rather than tags (`:prod`)?**
* **Standard / Concept:** Tags are mutable pointers that can be overwritten in registries; SHA-256 digests cryptographically bind the signature to the exact immutable layer manifest.
* **Practice / Example:** Enabling ECR/ACR **tag immutability** and deploying pinned digests in GitOps manifests.


84. **What is **Dependency Confusion** and how do you stop it?**
* **Standard / Concept:** An attacker registers a public npm/PyPI/Maven package sharing the exact name of your private internal package with a higher version number, tricking package managers into pulling the malicious public copy (`CICD-SEC-3`).
* **Practice / Example:** Using **scoped namespaces** (`@company/auth-lib`), configuring private registry **upstream pinning / Artifactory / Azure Artifacts**, and locking exact hashes in lockfiles.


85. **Explain **Typosquatting** and **Slopsquatting** in modern package security.**
* **Standard / Concept:** Typosquatting mimics misspelled popular libraries (`reqeusts` vs `requests`); slopsquatting registers plausible hallucinated package names generated by AI coding assistants.
* **Practice / Example:** Requiring human review + automated package-age/reputation checks before adding any newly introduced dependency.


86. **Why does **provenance alone** not stop every supply-chain attack?**
* **Standard / Concept:** Provenance proves *how* a package was built from source, not that the source or install scripts are benign—some malicious open-source campaigns (e.g., Shai-Hulud waves) shipped packages carrying valid provenance.
* **Practice / Example:** Pairing provenance/SLSA checks with SCA, behavioral install-time analysis, lockfile pinning, and runtime egress restrictions.


87. **How do **deterministic / reproducible builds** support supply-chain integrity?**
* **Standard / Concept:** Ensuring identical source inputs produce bit-for-bit identical output digests lets independent verifiers detect injected backdoors inside build servers.
* **Practice / Example:** Pinning base image digests, compiler versions, timestamps (`SOURCE_DATE_EPOCH`), and dependency lockfiles.


88. **Why lock **base container images** by digest (`FROM image@sha256:...`)?**
* **Standard / Concept:** Floating tags like `eclipse-temurin:21-jre-alpine` change underneath builds silently, breaking reproducibility or introducing unexpected regressions/compromises.
* **Practice / Example:** Letting Renovate/Dependabot open automated PRs bumping base-image digests with passing Trivy + test checks.


89. **How do **minimal / distroless / Wolfi / Chainguard** base images cut attack surface?**
* **Standard / Concept:** Strip shells (`/bin/sh`), `curl`, package managers (`apt`/`apk`), and unnecessary OS utilities—shrinking both CVE counts and post-exploit living-off-the-land tooling.
* **Practice / Example:** Using a multi-stage Maven build copying the Spring Boot JAR into a distroless/minimal JRE image.


90. **Why run a private **pull-through cache / artifact proxy** for Docker Hub, Maven, and npm?**
* **Standard / Concept:** Controls upstream availability, enforces CVE/malware scanning and allowlists on external dependencies, prevents `429` rate limits, and retains forensic history if an upstream package is yanked.
* **Practice / Example:** Proxying Docker Hub through AWS ECR Pull-Through Cache and Maven Central through Nexus/Azure Artifacts.


91. **How do you defend against **compromised CI/CD build plugins or lifecycle scripts** (`postinstall`)?**
* **Standard / Concept:** `npm install` or Gradle/Maven plugins execute arbitrary code at build time; disable unneeded scripts (`--ignore-scripts` where feasible), sandbox build network egress, and review plugin version bumps.
* **Practice / Example:** Blocking outbound access to unknown public IPs during CI compilation steps using an egress proxy.


92. **What is the role of **artifact signing** vs **vulnerability scanning**?**
* **Standard / Concept:** Scanning checks for *known* CVEs/misconfigs; signing verifies *authenticity and integrity* (came from trusted CI without tampering). Neither replaces the other.
* **Practice / Example:** Rejecting both unsigned images *and* signed images containing unpatched actively exploited Critical CVEs.


93. **How do **Git commit signing** (SSH/GPG/Sigstore Gitsign) harden source integrity?**
* **Standard / Concept:** Proves commits genuinely came from verified developer identities rather than forged Git `user.email` metadata.
* **Practice / Example:** Requiring **Verified** signed commits on protected `main` and release branches in GitHub/GitLab Rulesets.


94. **What is **binary authorization / admission-time attestation verification**?**
* **Standard / Concept:** Enforcing policies right before deployment (e.g., Kyverno, Ratify, OPA, GCP Binary Authorization) checking that every container carries valid signatures, passing CVE attestations, and SBOMs.
* **Practice / Example:** Blocking any manually pushed registry image lacking CI's Cosign attestation before Pods schedule.


95. **How do you manage **open-source license compliance** in CI/CD?**
* **Standard / Concept:** Strong copyleft licenses (AGPL/GPL) embedded inside proprietary products can create legal exposure; automate checks from SPDX/CycloneDX SBOMs against an approved allowlist.
* **Practice / Example:** Flagging unapproved GPL dependencies in PR reviews before merging into commercial Spring Boot/React services.


96. **What is a **hermetic build** (SLSA relevance)?**
* **Standard / Concept:** A build with all dependencies declared and fetched upfront—performing no unlogged network fetches during actual compilation—preventing silent runtime substitution.
* **Practice / Example:** Pre-populating Maven offline repositories (`mvn -o package`) inside isolated CI build steps.


97. **How do you respond rapidly to a **Log4Shell-style zero-day CVE** across 200 microservices?**
* **Standard / Concept:** Query centralized **SBOM inventory** (Inspector, Dependency-Track, Azure Defender, Trivy index) to locate affected images/functions in minutes, deploy temporary WAF virtual patches, trigger base/dependency rebuilds, and track remediation SLAs.
* **Practice / Example:** Without searchable SBOMs, locating transitive JAR versions across dozens of repos takes days instead of minutes.


98. **What is **OCI Referrers** and why attach SBOMs/signatures inside the container registry?**
* **Standard / Concept:** Links signatures, SBOMs, scan reports, and SLSA provenance directly to the target container digest inside the same ECR/ACR/GHCR registry—simplifying promotion, retention, and garbage collection.
* **Practice / Example:** Replicating an image geo-redundantly copies its security attestations alongside it cleanly.


99. **What is **two-person review on dependency updates** and why check Renovate/Dependabot PRs?**
* **Standard / Concept:** Auto-merging every major dependency bump blindly pulls freshly hijacked or malicious releases within minutes of compromise.
* **Practice / Example:** Introducing a brief **cooldown / release-age window** (e.g., 3–7 days for non-security patches) in Renovate before auto-proposing bumps.


100. **How do **NIST CSF 2.0** and **OWASP Top 10:2025** frame **Supply Chain Risk Management (C-SCRM)**?**
* **Standard / Concept:** NIST CSF 2.0 elevated Governance and Supply Chain Risk Management under the central **`Govern`** function, aligning with OWASP **A03: Software Supply Chain Failures** to treat vendor, OSS, and CI/CD hygiene as board-tracked outcomes.
* **Practice / Example:** Reporting quarterly SLSA maturity, signed-artifact %, and critical-CVE MTTR rather than only raw scan ticket counts.



---

## 5. Container, Image & Kubernetes Security (Q101–Q125)

101. **List the key **OWASP Kubernetes Top 10 (2025)** risk categories (`K01–K09`).**
* **Standard / Concept:** `K01` Insecure Workload Configurations, `K02` Overly Permissive Authorization Configurations, `K03` Secrets Management Failures, `K04` Lack of Cluster-Level Policy Enforcement, `K05` Missing Network Segmentation Controls, `K06` Overly Exposed Kubernetes Components, `K07` Misconfigured and Vulnerable Cluster Components, `K08` Cluster to Cloud Lateral Movement, `K09` Broken Authentication Mechanisms.
* **Practice / Example:** Using K01–K09 alongside CIS Kubernetes Benchmark v2.1.0 (which covers Kubernetes 1.36 and 1.37) to structure cluster audits.


102. **What belongs in a hardened Kubernetes `securityContext` (`K01`)?**
* **Standard / Concept:** `runAsNonRoot: true`, explicit high UID, `allowPrivilegeEscalation: false`, `privileged: false`, `readOnlyRootFilesystem: true`, `capabilities: { drop: ["ALL"] }`, and `seccompProfile: { type: RuntimeDefault }`.
* **Practice / Example:** Mounting an `emptyDir` at `/tmp` so Spring Boot stays writable without opening the root filesystem.


103. **Why avoid `privileged: true` and host namespace sharing (`hostNetwork`, `hostPID`, `hostIPC`)?**
* **Standard / Concept:** Grants near-node-root visibility and device/kernel access, turning container bugs into full worker-node breakouts.
* **Practice / Example:** Restricting privileged/host mounts strictly to audited system DaemonSets via Pod Security Admission `restricted` profile.


104. **How do **Linux User Namespaces** (`hostUsers: false`) mitigate container escapes?**
* **Standard / Concept:** Maps container UID `0` onto an unprivileged high host UID range inside the Linux kernel (requires supporting runtime/kernel), reducing breakout impact for legacy apps needing root inside the container.
* **Practice / Example:** Setting `hostUsers: false` on eligible workloads on Kubernetes nodes running `containerd 2.x`.


105. **Why disable `automountServiceAccountToken` on Pods that don't call `kube-apiserver`?**
* **Standard / Concept:** Mounted default tokens expose cluster API credentials inside every container, aiding post-exploit recon (`K01`/`K09`).
* **Practice / Example:** Setting `automountServiceAccountToken: false` on the Pod or ServiceAccount template for standard web APIs.


106. **How do **Pod Security Admission (PSA)** levels (`privileged`, `baseline`, `restricted`) work?**
* **Standard / Concept:** Built-in admission control replacing PSPs via namespace labels (`enforce`, `audit`, `warn`).
* **Practice / Example:** Running `warn=restricted` and `audit=restricted` first to catch incompatible charts before flipping `enforce=restricted`.


107. **Why are `seccomp`, `AppArmor`, and `SELinux` layered together?**
* **Standard / Concept:** `seccomp` limits allowed Linux syscalls (Kubernetes defaults to `Unconfined` unless explicitly set to `RuntimeDefault`!); `AppArmor` restricts program paths/caps; `SELinux` enforces mandatory access labels (RHEL/OpenShift).
* **Practice / Example:** Blocking risky syscalls like `ptrace` or `mount` with `RuntimeDefault` seccomp even inside non-root containers.


108. **How do you prevent **Cluster-to-Cloud Lateral Movement** (`K08`)?**
* **Standard / Concept:** Block pod access to node IMDS (`169.254.169.254`, e.g., IMDSv2 hop limit `1` on EC2), assign least-privilege **EKS Pod Identity / IRSA** or **Azure Entra Workload ID** per ServiceAccount, and isolate node IAM roles strictly to pulls/telemetry.
* **Practice / Example:** Preventing a breached frontend pod from stealing node-level `ec2:*` or `acr:*` permissions.


109. **How do you harden **Kubernetes RBAC** against escalation (`K02`)?**
* **Standard / Concept:** Avoid wildcard verbs/resources, bind reusable `ClusterRole` templates via namespaced `RoleBinding`s, restrict `escalate`/`bind`/`impersonate`, and withhold `get secrets` and `create pods/exec` from standard developer Prod roles.
* **Practice / Example:** Allowing devs `get/list/watch` on `pods`/`logs`/`events` only, paired with audited JIT elevation during P1s.


110. **How do you secure **`kube-apiserver` and `kubelet`** exposure (`K06`)?**
* **Standard / Concept:** Use private API endpoints (or tight authorized IP ranges), disable anonymous auth (`--anonymous-auth=false` / no anonymous RBAC bindings), disable insecure read-only kubelet port `10255`, and enable `NodeRestriction` + `Node,RBAC` authorizers.
* **Practice / Example:** Running CI/CD from VNet/VPC-joined private runners rather than exposing the Kubernetes API to `0.0.0.0/0`.


111. **What is the Kubernetes **Network Segmentation** (`K05`) strategy?**
* **Standard / Concept:** Apply Default-Deny Ingress + Egress `NetworkPolicy` per namespace (explicitly allowing CoreDNS port `53`), verify your CNI *enforces* policies (Cilium, Calico, VPC CNI NP Agent, Azure NPM), and add Cilium L7/FQDN or Service Mesh mTLS where needed.
* **Practice / Example:** Stopping a breached marketing widget pod from connecting horizontally to the payments database namespace.


112. **How do **Service Mesh mTLS** (Istio classic / Ambient Mesh / Linkerd) improve pod security?**
* **Standard / Concept:** Encrypts east-west pod traffic with short-lived SPIFFE/X.509 workload identities bound to ServiceAccounts, enforcing L7 HTTP path/method authorization (`AuthorizationPolicy`).
* **Practice / Example:** Allowing `orders-sa` to call `POST /reserve` on `inventory-svc` while blocking `DELETE` or calls from other identities.


113. **Why is **encrypting `etcd` at rest** essential beyond base64 `Secrets`?**
* **Standard / Concept:** Base64 is encoding, not encryption; raw `etcd` snapshots or compromised disk backups expose plaintext Secrets unless **`EncryptionConfiguration` KMS v2** envelope encryption is active (`K03`).
* **Practice / Example:** Rewriting existing Secrets after enabling KMS encryption so legacy entries re-encrypt too.


114. **Compare **External Secrets Operator (ESO)** vs **Secrets Store CSI Driver** security trade-offs.**
* **Standard / Concept:** ESO syncs Vault/Secrets Manager/Key Vault into native K8s `Secret` objects (easy DX, touches KMS-encrypted `etcd`). CSI Driver mounts secrets into `tmpfs` memory directly (keeps secrets out of `etcd` when syncing is disabled).
* **Practice / Example:** Choosing CSI `tmpfs` mounts for strict zero-`etcd` financial compliance rules.


115. **How do **resource requests & limits** prevent container DoS (`K01`)?**
* **Standard / Concept:** Kubernetes sets no CPU/memory limits by default—one runaway container can trigger OOM/CPU starvation across co-located workloads. Apply `LimitRange` defaults and `ResourceQuota` caps per namespace.
* **Practice / Example:** Blocking `BestEffort` unbounded batch jobs from evicting critical API pods during memory spikes.


116. **How do **gVisor** and **Kata Containers** harden multi-tenant workloads?**
* **Standard / Concept:** Standard containers share the host Linux kernel; gVisor intercepts syscalls via a user-space kernel, while Kata isolates each Pod inside a lightweight microVM kernel.
* **Practice / Example:** Running untrusted user-submitted code or AI sandboxes inside Kata/gVisor `RuntimeClass` pods.


117. **What are **Kubernetes Audit Logging** best practices (and secret trap)?**
* **Standard / Concept:** Log `Metadata` broadly, `Request` on mutations, `None` for noisy health polls, and **avoid `RequestResponse` on `Secrets`** (logs plaintext credentials into SIEM!).
* **Practice / Example:** Alerting SIEM on `create ClusterRoleBinding`, `pods/exec`, or `secret` list spikes in Production.


118. **How do **hardened OS baselines** (Azure Linux 3.0, Bottlerocket, Flatcar, Talos) reduce node risk?**
* **Standard / Concept:** Immutable/minimal API-driven OS images strip SSH, shells, and extra packages, shrink CVE counts, and boot fast with verified disk images.
* **Practice / Example:** Running AWS Bottlerocket on EKS or `AzureLinux3` on AKS instead of bloated general-purpose VMs.


119. **Why audit **Helm charts** and **Kubernetes Operators** before installing them?**
* **Standard / Concept:** Third-party charts/Operators frequently request cluster-admin RBAC, privileged containers, or broad webhook controls (`K02`/`K07`).
* **Practice / Example:** Rendering `helm template` in CI through Trivy/Checkov/Kubescape and pinning reviewed chart versions inside private OCI registries.


120. **How do **OpenShift Security Context Constraints (SCC)** compare with vanilla K8s PSA?**
* **Standard / Concept:** OpenShift enforces `restricted-v2` by default, running containers with random high UIDs in group `0` plus SELinux labels—hardening apps out of the box compared to opt-in vanilla K8s PSA.
* **Practice / Example:** Adjusting Dockerfile permissions (`chgrp -R 0 && chmod -R g=u`) rather than weakening SCC to `anyuid`.


121. **How do you monitor **cluster component vulnerabilities** (`K07`) continuously?**
* **Standard / Concept:** Track Kubernetes minor EOL dates, run `kube-bench` against **CIS Kubernetes / EKS / AKS / OpenShift Benchmarks** (`v2.1.0` / `v2.0.0`, updated late 2026), and run continuous registry/node CVE scanners.
* **Practice / Example:** Planning upgrades off retired community `ingress-nginx` (EOL Mar 2026) and EOL K8s minors promptly.


122. **Why must **mutating/validating webhooks** exclude `kube-system` or move to CEL policies?**
* **Standard / Concept:** A failed webhook configured with `failurePolicy: Fail` covering `kube-system` can block CoreDNS or recovery agents from starting; native CEL `Validating`/`MutatingAdmissionPolicy` runs inside API server with no network hop.
* **Practice / Example:** Using native CEL for baseline org rules and Kyverno HA (`>=2` replicas + `kube-system` excluded) for complex image/mutation rules.


123. **How do **Node Image Cleaner** / Eraser tools boost cluster hygiene?**
* **Standard / Concept:** Prune stale unreferenced container images sitting on worker node disks—reducing both `DiskPressure` outages and outdated CVE exposure detected by host scanners.
* **Practice / Example:** Enabling AKS Image Cleaner or periodic containerd GC tuning across EKS nodes.


124. **How do **multi-cluster isolation** and **vCluster** compare for tenant security?**
* **Standard / Concept:** Namespaces offer soft isolation (shared control plane/kernel); `vCluster` isolates API servers/CRDs/RBAC cleanly for trusted internal teams; untrusted/regulated external tenants generally warrant dedicated physical clusters or microVMs.
* **Practice / Example:** Separating PCI-DSS Cardholder Data Environment (CDE) workloads into dedicated clusters and accounts.


125. **Why pin **OIDC key limits, canonical CIDRs, and admission configs** ahead of K8s upgrades?**
* **Standard / Concept:** Newer Kubernetes releases tighten validation (e.g., rejecting non-canonical CIDRs with leading zeros or oversized RSA keys) to prevent parser-mismatch bypasses (`K07`/`K09`).
* **Practice / Example:** Testing all manifests via `--dry-run=server` in staging clusters before upgrading production control planes.



---

## 6. Secrets Management, Cryptography & Key Governance (Q126–Q150)

126. **What are the core rules of **Secrets Management** in DevSecOps?**
* **Standard / Concept:** Never store plaintext secrets in Git, Dockerfiles, container layers, Helm values, or CI logs; centralize inside a dedicated secret vault, scope least-privilege read access, encrypt at rest/in transit, rotate automatically, and audit every read.
* **Practice / Example:** Pairing Secrets Manager / Key Vault / HashiCorp Vault with workload identity auth rather than `.env` files.


127. **Compare **AWS Secrets Manager**, **SSM Parameter Store**, **Azure Key Vault**, and **HashiCorp Vault**.**
* **Standard / Concept:** Parameter Store fits low-cost configs/SecureStrings; Secrets Manager adds built-in DB rotation & replication; Azure Key Vault unifies keys/secrets/certs with Azure RBAC; Vault adds dynamic short-lived DB/cloud/PKI credentials across multi-cloud/on-prem.
* **Practice / Example:** Using Vault Database Secrets Engine to generate unique 1-hour PostgreSQL credentials per app instance.


128. **How do **dynamic short-lived secrets** beat static rotated passwords?**
* **Standard / Concept:** Static passwords remain valid between rotations and get shared across replicas; dynamic secrets issue unique credentials per lease/workload that auto-expire and revoke cleanly.
* **Practice / Example:** STS tokens, Entra Workload ID tokens, and Vault dynamic DB roles.


129. **How do you implement **zero-downtime secret rotation** for production databases?**
* **Standard / Concept:** Use dual-user / alternating-user rotation (or staging labels `AWSPENDING` → `AWSCURRENT` → `AWSPREVIOUS`) paired with graceful app connection-pool refresh (`HikariCP` / SDK refetch).
* **Practice / Example:** Keeping old credentials valid until active pools drain and rotate cleanly onto the new user.


130. **Why is **Envelope Encryption** used for large payloads and cloud disks?**
* **Standard / Concept:** Data Encryption Keys (DEKs) encrypt large data locally fast; Key Encryption Keys (KEKs) inside KMS/HSM encrypt only the tiny DEK (avoiding KMS payload caps like AWS's 4 KB limit and centralizing revocation).
* **Practice / Example:** Encrypting 50 GB database backups or EBS volumes using KMS-generated DEKs.


131. **Compare **Customer-Managed Keys (CMKs)** vs **Platform-Managed Keys** vs **Dedicated HSMs**.**
* **Standard / Concept:** Platform keys need zero ops yet limit cross-account sharing/custom policies; CMKs add custom key policies, cross-account access, audit trails, and kill-switch disablement; Dedicated HSMs (CloudHSM, Key Vault Managed HSM) give single-tenant sole custody.
* **Practice / Example:** Sharing encrypted golden AMIs cross-account requires CMKs, not default `aws/ebs` keys.


132. **What is **key rotation** vs **re-encryption**?**
* **Standard / Concept:** Automatic CMK backing-material rotation encrypts *new* DEKs/data while preserving old key versions to decrypt historic ciphertext; full re-encryption rewrites stored objects/volumes explicitly under the new key version.
* **Practice / Example:** Planning scheduled re-encryption only when mandated by compliance or key-compromise events.


133. **How do you keep **secrets out of `terraform.tfstate`**?**
* **Standard / Concept:** Remember `sensitive = true` masks CLI output *only*—state stores regular attributes in plaintext. Use cloud-managed rotation (`manage_master_user_password = true` on AWS RDS) or **`ephemeral` resources + write-only `_wo` attributes** (Terraform 1.11+).
* **Practice / Example:** Switching DB passwords from `password = var.pw` to `password_wo` + `password_wo_version` alongside SSE-KMS backend encryption.


134. **How do you prevent **secrets leaking inside Docker images**?**
* **Standard / Concept:** Passing secrets via `ENV`, `ARG`, or `COPY .env` bakes them permanently into image layers even if deleted in a later `RUN rm` step!
* **Practice / Example:** Using BuildKit **`--mount=type=secret`** transiently during builds and injecting runtime secrets purely from vaults.


135. **What is **secret scanning with Push Protection** (shift-left)?**
* **Standard / Concept:** Inspecting diffs pre-commit (`gitleaks`, `trufflehog`) and server-side on `git push` (GitHub Secret Scanning Push Protection, GHAzDO) to reject leaked tokens *before* they land in shared repos.
* **Practice / Example:** Stopping an accidental AWS key or SAS token commit on the developer's laptop before rotation becomes mandatory.


136. **If a secret *is* committed to Git, why isn't deleting it in a new commit enough?**
* **Standard / Concept:** Old Git commits, PR diffs, forks, reflogs, and CI logs still hold the original credential permanently.
* **Practice / Example:** Rotate/revoke the exposed credential *first* (assume compromised!), then scrub history (`git filter-repo`) and audit access logs.


137. **How do you handle **crypto-agility** and **post-quantum cryptography (PQC)** readiness in 2026?**
* **Standard / Concept:** Inventory where TLS, JWTs, KMS, and signing keys use RSA/ECC algorithms so upgrades to hybrid PQC schemes (e.g., TLS 1.3 `X25519MLKEM768` noted in OWASP CI/CD guidance) or stronger curves (`ECDSA P-384` in Cosign v3.1.7) happen via config instead of code rewrites.
* **Practice / Example:** Abstracting signing algorithms behind KMS/Sigstore rather than hardcoding RSA-2048 everywhere.


138. **What distinguishes **hashing**, **keyed hashing (HMAC)**, **encryption**, and **encoding**?**
* **Standard / Concept:** Encoding (base64) provides zero security; hashing (SHA-256) is one-way; HMAC adds a secret key preventing tampering/rainbow lookups (note PCI DSS v4.0.1 **3.5.1.1** requires keyed cryptographic hashes with key management when rendering PAN unreadable!); encryption (AES-GCM) is reversible with keys.
* **Practice / Example:** Storing passwords with slow adaptive hashes (Argon2id/bcrypt) rather than raw SHA-256 or reversible encryption.


139. **Why avoid **MD5, SHA-1, ECB mode, and hardcoded IVs/salts**?**
* **Standard / Concept:** MD5/SHA-1 suffer collision attacks; AES-ECB reveals plaintext block patterns; reused IVs break AES-GCM/CTR confidentiality completely.
* **Practice / Example:** Standardizing on **AES-256-GCM** (authenticated encryption) and random unique nonces/IVs generated via CSPRNG.


140. **How do **Key Vault Soft Delete / Purge Protection** and **KMS deletion wait windows** protect availability?**
* **Standard / Concept:** Deleting a master key destroys all data encrypted under it permanently; waiting periods (7–30 days on AWS KMS; 90-day default Soft Delete + Purge Protection on Azure Key Vault) catch accidental or malicious destruction.
* **Practice / Example:** Enforcing Purge Protection across all Prod Key Vaults via Azure Policy.


141. **What is the **cryptographic failure** risk of unencrypted local swap, core dumps, and temp files (`OWASP A04`)?**
* **Standard / Concept:** Memory dumps, heap snapshots, and debug logs written to disk can expose plaintext tokens, PANs, and keys even when databases use encryption at rest.
* **Practice / Example:** Disabling public HTTP exposure of Spring Boot `/actuator/heapdump` and `/actuator/env` endpoints!


142. **How do **JWT signing & validation** mistakes break cloud/API security?**
* **Standard / Concept:** Accepting `alg: none`, confusing HS256/RS256 keys, omitting `iss`/`aud`/`exp` checks, or setting overly long token lifetimes turns stolen JWTs into durable impersonation keys.
* **Practice / Example:** Validating short-lived RS256/ES256 access tokens (e.g., 5–15 min) via JWKS at Gateway/APIM + backend defense-in-depth.


143. **How do you prevent **Helm release history** from storing plaintext secrets?**
* **Standard / Concept:** Passing `--set dbPassword=secret` persists sensitive literals inside `sh.helm.release.v1.*` Kubernetes Secrets in `etcd`!
* **Practice / Example:** Passing only `existingSecret: orders-db-secret` managed externally by ESO/CSI Driver.


144. **What is the **Key Vault API `2026-02-01` & RBAC transition** security practice?**
* **Standard / Concept:** Adopting Azure RBAC over legacy Vault Access Policies allows granular per-secret/key scoping rather than broad whole-vault permissions.
* **Practice / Example:** Scoping Microservice A strictly to `secrets/orders-*` rather than the whole shared vault.


145. **How do you protect **private SSH keys, TLS private keys, and code-signing keys**?**
* **Standard / Concept:** Favor ephemeral/keyless certs (Sigstore Fulcio, SSM Session Manager, SSH CA short-lived certs) over long-lived static key files passed around Slack or CI.
* **Practice / Example:** Rotating any unavoidable signing keys in KMS/HSM so raw private bytes never leave hardware boundaries.


146. **What is **split-knowledge / dual-control** key management?**
* **Standard / Concept:** No single administrator can decrypt sensitive backups or unwrap root HSM keys unilaterally (e.g., Shamir secret sharing on Vault unseal keys or multi-user approval on Key Vault/Backup).
* **Practice / Example:** Using cloud KMS auto-unseal for Vault plus break-glass dual-custody recovery procedures.


147. **How do you handle **secret rotation inside long-running Java/Spring Boot** pods?**
* **Standard / Concept:** Apps reading secrets only at boot break after rotation until restarted; use Secrets Manager/Key Vault SDK caches with refresh-on-`401/AuthError`, Spring Cloud listeners, or Reloader-triggered rolling updates.
* **Practice / Example:** Avoiding `subPath` mounts so Kubernetes CSI/Secret file updates propagate cleanly into running containers.


148. **What is **TLS Client Auth (mTLS)** vs API Keys for partner B2B webhooks?**
* **Standard / Concept:** Static API keys get copied into logs/headers; mTLS verifies possession of a client certificate private key during the TLS handshake itself.
* **Practice / Example:** Pairing mTLS client certificates (short-lived rotation) with HMAC payload verification for banking APIs.


149. **Why is **entropy / PRNG seeding** critical inside cloned VMs or Lambda SnapStart?**
* **Standard / Concept:** Snapshotted Firecracker microVMs or cloned containers can replay identical random sequences if PRNGs initialize before snapshot creation—breaking UUID/nonce uniqueness.
* **Practice / Example:** Re-seeding RNGs and re-establishing TLS/DB connections inside post-restore hooks (e.g., CRaC `afterRestore`).


150. **How do you monitor **unauthorized secret reads** in production?**
* **Standard / Concept:** Enable data-plane audit logs (CloudTrail Data Events / Key Vault `AuditEvent` / Vault audit device) and alert on bulk `GetSecretValue` sweeps, off-hours spikes, or unfamiliar caller IPs/roles.
* **Practice / Example:** Catching a breached container enumerating every secret across the vault before exfiltration completes.



---

## 7. IaC Security, Shift-Left Scanning, Policy-as-Code & Runtime Detection (Q151–Q175)

151. **What are the distinct layers of **DevSecOps shift-left scanning** in a CI pipeline?**
* **Standard / Concept:** **Pre-commit/Secrets** (`gitleaks`), **SAST** (CodeQL, Semgrep, SonarQube), **SCA** (Dependabot, Snyk, Trivy fs), **IaC** (Checkov, Trivy config, `tflint`, `cfn-lint`), **Container** (Trivy, Grype, Inspector), and **DAST** (OWASP ZAP against staging).
* **Practice / Example:** Remapping SAST rules to **OWASP Top 10:2025** categories (including A03 supply chain and A10 exceptional conditions).


152. **Why is **DAST** still needed when **SAST** passes cleanly?**
* **Standard / Concept:** SAST inspects static source code without running the app; DAST probes live HTTP behavior catching auth bypasses, missing headers, CORS flaws, misconfigured proxies, and runtime injection issues.
* **Practice / Example:** Running authenticated OWASP ZAP baselines nightly against ephemeral staging environments.


153. **Why is **IAST** or **authenticated internal vulnerability scanning** (`PCI DSS 11.3.1.2`) valuable?**
* **Standard / Concept:** Unauthenticated scans miss hidden post-login flaws; PCI DSS v4.0.1 requirement **11.3.1.2** explicitly mandates **authenticated** internal vulnerability scans (mandatory since Mar 31, 2025).
* **Practice / Example:** Running credentialed vulnerability checks on EC2/VMs/databases via SSM, Inspector, Qualys, or Nessus.


154. **How do you prevent **Checkov / Trivy alert fatigue** without disabling security?**
* **Standard / Concept:** Block strictly on `CRITICAL`/`HIGH` exploits and critical misconfigs (public storage, `0.0.0.0/0` SSH, missing encryption); track legacy backlog in `warn`/`audit` mode with time-bound inline skips tied to Jira tickets + CODEOWNERS review.
* **Practice / Example:** Scoping `#checkov:skip=CKV_AWS_XX:SEC-104` to one specific resource instead of skipping the rule repo-wide.


155. **Why run **OPA/Rego** or **Sentinel** against `terraform show -json tfplan` instead of raw HCL alone?**
* **Standard / Concept:** Static HCL scanners miss computed module values, resolved `.tfvars`, and dynamic conditionals; inspecting `plan.json` validates *effective* proposed IAM policies, CIDRs, and encryption flags.
* **Practice / Example:** Rejecting any plan where a resolved IAM document contains `Action: "*"` on `Resource: "*"`.


156. **Compare **preventive** vs **detective** vs **responsive** cloud security controls.**
* **Standard / Concept:** **Preventive** blocks bad actions upfront (SCPs, Azure Policy `Deny`, Checkov, Admission Control); **Detective** spots drift/threats (AWS Config, GuardDuty, Falco, Defender); **Responsive** remediates automatically (EventBridge→Lambda reverting public S3, Logic App revoking sessions).
* **Practice / Example:** Pairing preventive Organization Block Public Access with detective Config drift auto-remediation.


157. **How do you secure **Terraform remote state** backends (`S3` / `Azure Blob`)?**
* **Standard / Concept:** Separate state accounts/subscriptions, SSE-KMS/CMK encryption, versioning/soft delete, native locking (`use_lockfile = true` / Blob leases), Block Public Access, Private Endpoints, and restrict read rights strictly to CI roles + break-glass admins.
* **Practice / Example:** Keeping developers out of `s3:GetObject` on Prod state buckets to prevent reading metadata/plaintext values.


158. **What is the **PR-branch secret exfiltration** risk in Terraform CI?**
* **Standard / Concept:** Arbitrary HCL (`external` data sources, `local-exec`, malicious module URLs) runs code *during `terraform plan`*; running PR plans with Prod credentials exposes tokens immediately.
* **Practice / Example:** Running PR plans with strictly read-only credentials (or isolated runners) and blocking untrusted forked PRs from accessing Prod OIDC roles.


159. **Why do you run **continuous drift detection** even when everything uses IaC?**
* **Standard / Concept:** Emergency console edits, manual CLI scripts, or buggy auto-remediators introduce undocumented shadow drift that breaks security assumptions (`A02: Security Misconfiguration`).
* **Practice / Example:** Staggered nightly `terraform plan -detailed-exitcode` jobs routing exit-code-`2` deltas into Slack/Jira.


160. **What is **CNAPP** (combining CSPM, CWPP, CIEM, KSPM)?**
* **Standard / Concept:** Consolidates posture management (CSPM), runtime workload protection (CWPP), entitlement/IAM minimization (CIEM), and Kubernetes posture (KSPM) into one risk graph (e.g., Defender for Cloud, Wiz, Prisma Cloud, Security Hub).
* **Practice / Example:** Prioritizing one internet-exposed pod carrying an admin IAM role + Critical RCE ahead of 500 isolated low-risk CVEs.


161. **How does **risk-based vulnerability prioritization** (EPSS, CISA KEV, reachability) beat raw CVSS scores?**
* **Standard / Concept:** Raw CVSS ignores whether a flaw is actively exploited in the wild (**CISA KEV**), likely to be exploited (**EPSS**), internet-facing, or reachable in runtime code.
* **Practice / Example:** Patching an exposed CVSS 7.5 KEV flaw today ahead of an unreachable isolated CVSS 9.8 theoretical library issue.


162. **How do **eBPF runtime sensors** (**Falco**, **Tetragon**, Defender for Containers) catch zero-day attacks?**
* **Standard / Concept:** Monitor Linux kernel syscalls live—flagging shells spawned inside Prod API containers, reading `/etc/shadow`, unexpected outbound mining connections, or writing `/etc`—even when static CVE scans are clean.
* **Practice / Example:** Detecting an exploited Spring/Log4j RCE attempting `/bin/sh -i` within milliseconds and optionally killing the pod via Tetragon.


163. **What is **Immutable Infrastructure** and why does it strengthen security?**
* **Standard / Concept:** Rather than patching/editing running servers in place (drift + hidden persistence), replace instances/pods cleanly from hardened Golden AMIs/images built and scanned in CI.
* **Practice / Example:** Baking weekly CIS-hardened Golden AMIs via EC2 Image Builder / Azure Compute Gallery + rolling ASG/VMSS refresh.


164. **What is **OWASP A10:2025 (Mishandling of Exceptional Conditions)** in DevOps/apps?**
* **Standard / Concept:** Newly added 2025 category covering uncaught errors, verbose stack traces exposing internals, race conditions/TOCTOU flaws, and **failing open** instead of failing closed.
* **Practice / Example:** Ensuring an unreachable auth service/WAF/policy webhook **denies access (`fail-closed`)** cleanly without crashing the whole control plane (`kube-system` exclusions!).


165. **What is **Golden Path security** in Platform Engineering?**
* **Standard / Concept:** Making the *secure* way the *easiest* way by embedding hardened defaults (encryption, non-root `securityContext`, private endpoints, OIDC, probes, logging) straight into reusable Terraform modules, Helm library charts, and CI templates.
* **Practice / Example:** Shipping pre-hardened modules reduces exception requests while raising baseline compliance automatically.


166. **How do you handle **false positives** in SAST/SCA/Container scanners?**
* **Standard / Concept:** Triage systematically with AppSec + owners, record documented time-bound suppressions (or VEX statements) with justification, and avoid blanket threshold downgrades.
* **Practice / Example:** Keeping false-positive triage SLA-bound so critical real alerts aren't buried in noise.


167. **What is **Threat Modeling** (e.g., STRIDE) before deploying a new cloud microservice?**
* **Standard / Concept:** Structured pre-build review evaluating **S**poofing, **T**ampering, **R**epudiation, **I**nformation Disclosure, **D**enial of Service, and **E**levation of Privilege across data-flow diagrams.
* **Practice / Example:** Catching an unauthenticated internal SQS consumer or missing KMS scope *in design review* rather than during pentest week.


168. **What is **insecure deserialization & integrity failure** (`OWASP A08`) in CI/CD & Java?**
* **Standard / Concept:** Loading unverified serialized Java objects, untrusted YAML/pickle payloads, unsigned plugins, or unverified downloaded scripts (`curl | bash`).
* **Practice / Example:** Verifying SHA-256 checksums/GPG signatures on every binary downloaded inside Dockerfiles and CI runners.


169. **How do you run **secure fuzzing / chaos security testing** (GameDays)?**
* **Standard / Concept:** Inject realistic security failures (expired TLS cert, disabled WAF rule, stolen test token, zone outage) in staging/controlled windows to verify alerts actually fire and automated mitigations trigger.
* **Practice / Example:** Testing a simulated GuardDuty finding or sentinel playbook end-to-end to confirm paging works at 3 AM.


170. **Why integrate **security champions** and **developer feedback** right inside PRs?**
* **Standard / Concept:** Developers fix issues fastest directly inside their PR diff (inline annotations from Checkov/Semgrep/CodeQL/Trivy) rather than receiving massive PDF scan dumps weeks after release.
* **Practice / Example:** Keeping PR security checks fast (<2–3 minutes) so teams embrace rather than bypass them.


171. **How do you secure **IaC modules** sourced from GitHub or public registries?**
* **Standard / Concept:** Audit source code before adoption, pin immutable release tags or commit SHAs, mirror approved modules internally, and run `terraform test` + Checkov against rendered plans.
* **Practice / Example:** Wrapping public `terraform-aws-modules` inside internal reviewed Golden Path wrapper modules.


172. **What is **CIS Benchmark Level 1 vs Level 2**?**
* **Standard / Concept:** Level 1 provides practical security baselines with minimal operational friction; Level 2 adds stricter defense-in-depth controls suited for high-risk/regulated environments that may require tuning/compatibility testing.
* **Practice / Example:** Applying Level 1 widely across standard accounts and layering Level 2 onto PCI/healthcare clusters.


173. **How do you secure **serverless functions** (AWS Lambda / Azure Functions)?**
* **Standard / Concept:** Give each function its own least-privilege execution role, validate event payloads (S3/SQS/HTTP aren't automatically trusted!), pin/scan dependency layers, set concurrency caps (prevent billing/DB DoS), and isolate VPC egress where needed.
* **Practice / Example:** Avoiding one shared wildcard IAM role reused by 25 different microservices' Lambdas.


174. **How do you handle **AI/GenAI / LLM workloads** securely on cloud infra (Bedrock / Azure OpenAI / AKS)?**
* **Standard / Concept:** Route traffic via PrivateLink/Private Endpoints, enforce input/output guardrails (prompt injection, PII redaction), scope IAM strictly to approved model IDs/regions, review prompt-logging privacy rules, and align controls with evolving baselines (e.g., AWS Bedrock section in CIS AWS v7.1.0 and OWASP LLM Top 10).
* **Practice / Example:** Redacting sensitive identifiers before prompts leave corporate VPC boundaries to foundation models.


175. **How do you secure **OpenTelemetry / monitoring collectors & APM agents**?**
* **Standard / Concept:** Scrub PII/passwords/bearer tokens from logs, URLs, headers, and span attributes *before* exporting to Splunk/Dynatrace/CloudWatch/Log Analytics, encrypt telemetry pipelines (TLS), and restrict read RBAC on log platforms.
* **Practice / Example:** Stripping `Authorization` and `Cookie` headers inside OpenTelemetry collector processor rules.



---

## 8. Compliance Frameworks, Incident Response, Audits & DevSecOps Scenarios (Q176–Q200)

176. **Explain the 6 core functions of **NIST CSF 2.0** (and what changed from v1.1).**
* **Standard / Concept:** Added **`Govern`** at the center alongside **`Identify`**, **`Protect`**, **`Detect`**, **`Respond`**, and **`Recover`** across 22 categories and 106 subcategories—shifting focus toward board accountability, supply-chain risk, and measurable outcomes (plus **NIST SP 800-61r3** incident-response profile, Apr 2025, and **CISA CPG 2.0**, Dec 2025).
* **Practice / Example:** Mapping cloud controls explicitly into Current vs Target Profiles for executive risk reviews.


177. **What are **PCI DSS v4.0.1** operational DevSecOps controls beyond MFA and WAF?**
* **Standard / Concept:** Automated audit-log reviews (**10.4.1.1**), bespoke/third-party software inventory (**6.3.2**), targeted risk analyses for flexible frequencies (**12.3.1**), semi-annual CDE scope confirmation for service providers (**12.5.2.1**), and incident procedures when PAN appears unexpectedly (**12.10.7**).
* **Practice / Example:** Automating log anomaly detection in SIEM rather than relying on manual weekly PDF log skims.


178. **Compare **SOC 2 Type I** vs **Type II**, and **ISO 27001** in DevOps audits.**
* **Standard / Concept:** SOC 2 Type I tests control *design* at a point in time; Type II tests *operating effectiveness* over a period (typically 6–12 months). ISO 27001 certifies an ongoing Information Security Management System (ISMS).
* **Practice / Example:** Collecting automated CI/CD evidence (PR approvals, Checkov gates, patch logs, access reviews) directly from Git/SIEM instead of manual screenshots.


179. **How do **data residency, GDPR, and regional privacy laws** shape cloud architecture?**
* **Standard / Concept:** Enforce region-locked storage/compute/backups via SCPs/Azure Policy (`allowedLocations`), avoid unintended cross-region log/SIEM export, support right-to-erasure workflows, and classify PII explicitly.
* **Practice / Example:** Keeping EU customer records, backups, and AI invocation logs strictly inside EU regions.


180. **What distinguishes **OWASP A09:2025 (Security Logging and Alerting Failures)** from v2021?**
* **Standard / Concept:** Renamed from "Monitoring" to **"Alerting"** to emphasize actionable detection, correlation, and timely response—not just hoarding unread raw logs.
* **Practice / Example:** Routing high-confidence SIEM alerts (e.g., compromised key, mass S3 listing) directly to PagerDuty/SOAR playbooks with verified runbooks.


181. **Walk through the **Cloud Incident Response Lifecycle** (Detect → Contain → Eradicate → Recover → Post-Incident).**
* **Standard / Concept:** Preserve forensic evidence first where possible (snapshots, CloudTrail/Flow Logs, memory), contain blast radius fast (isolate SG, deactivate keys, revoke sessions, cordon node), eradicate root cause, recover from verified clean immutable backups/IaC, and run blameless lessons-learned reviews.
* **Practice / Example:** Quarantining a breached EC2 with a zero-egress forensics SG rather than immediately terminating it and losing RAM evidence.


182. **Scenario: A developer pushes an AWS IAM Access Key (or Azure SAS token) to a public GitHub repo at 3 PM. Exact playbook?**
* **Standard / Concept:** (1) Revoke/deactivate immediately (AWS: mark inactive + inline timestamp `Deny`; Azure ad-hoc SAS: rotate Account Key or delete Stored Access Policy), (2) audit CloudTrail/`StorageBlobLogs` for blast radius, (3) rotate secondary exposed secrets, (4) clean Git history, (5) migrate workflow to OIDC / User Delegation SAS + push protection.
* **Practice / Example:** Deactivating first instead of immediately deleting simplifies forensic correlation in logs.


183. **Scenario: An unpatched **RCE vulnerability** breaks out inside one live Kubernetes Pod on EKS/AKS. Containment?**
* **Standard / Concept:** Cordon node / isolate Pod via Deny-All `NetworkPolicy`, capture Falco/logs/forensics, rotate *all* Secrets and cloud tokens mounted inside that Pod (and on the compromised host if breakout suspected!), terminate & rebuild node from clean Golden AMI, patch image + deploy via GitOps, and block recurrence via admission/SAST rules.
* **Practice / Example:** Never trust a worker node once a privileged breakout is suspected—replace the VM cleanly.


184. **Scenario: Ransomware hits cloud storage and an attacker attempts deleting backups using compromised admin rights. What saves you?**
* **Standard / Concept:** Cross-account/tenant isolated **immutable WORM backups** (S3 Object Lock Compliance Mode, AWS Backup Vault Lock, Azure Immutable Blob + Backup MUA Resource Guard) plus offline break-glass credentials.
* **Practice / Example:** Rebuilding cleanly into an isolated recovery account while keeping compromised accounts frozen for forensics.


185. **Scenario: A **critical zero-day CVE** hits OpenSSL/Log4j across 100 containers at 10 AM. First-hour triage?**
* **Standard / Concept:** Query centralized **SBOM inventory** to pinpoint every affected runtime image/Lambda/function, deploy immediate WAF virtual patches where exploitable externally, prioritize internet-facing + high-privilege workloads first, rebuild/re-sign patched images, and roll out cleanly.
* **Practice / Example:** Focusing first on internet-exposed services cuts real risk far faster than patching internal offline dev jobs in parallel.


186. **Scenario: Security finds a **publicly readable S3 bucket / Blob container** storing customer PDFs. Response & prevention?**
* **Standard / Concept:** Revert public access immediately, audit S3 server access / CloudTrail Data Events / `StorageBlobLogs` to confirm whether external IPs read files (triggering breach notification assessment if PII exposed!), then enable org-level Block Public Access + automated EventBridge/Policy remediation.
* **Practice / Example:** Checking data-plane access logs objectively informs legal breach-notification obligations.


187. **Scenario: A **compromised third-party GitHub Action** or npm package steals secrets during a nightly build! Response?**
* **Standard / Concept:** Freeze CI deploys, identify every run that executed the compromised SHA/version via workflow audit logs, **rotate every secret** exposed to those jobs/environments, audit artifact digests built during the window (quarantine/rebuild cleanly from verified commit!), and enforce SHA pinning + cooldown policies.
* **Practice / Example:** Check SLSA provenance logs to scope exactly which downstream images were affected.


188. **Scenario: A developer asks to disable Checkov, WAF, or `runAsNonRoot` in Production to hit a Friday launch deadline. How do you respond?**
* **Standard / Concept:** Evaluate actual exploitability and blast radius (not blanket yes/no); offer a fast safe workaround (e.g., `emptyDir` at `/tmp` for read-only FS, narrow single-rule WAF exclusion, or time-bound documented exception signed by Security Lead with compensating controls + strict remediation SLA).
* **Practice / Example:** Never silently disable entire security gates globally to unblock one service.


189. **Scenario: An audit finds **zero MFA** on an internal CI/Jenkins portal exposed on a corporate subnet and stale ex-contractor accounts active 6 months later!**
* **Standard / Concept:** Immediately disable stale accounts, migrate portal login to corporate **SSO + MFA + SCIM** auto-deprovisioning, restrict network access behind VPN/Zero-Trust proxy, and schedule quarterly access reviews.
* **Practice / Example:** Eliminating local Jenkins user databases cuts zombie-account exposure permanently.


190. **Scenario: Production **Prometheus/Splunk** accidentally ingested plaintext `Authorization: Bearer` tokens and credit card numbers inside HTTP request logs! Containment?**
* **Standard / Concept:** Immediately deploy collector redaction/drop filters, purge affected log indices/retention windows (and rotate exposed live tokens!), apply PCI DSS **12.10.7** unexpected-PAN handling procedures, and fix app structured logging with automated CI regex tests.
* **Practice / Example:** Alerting on PAN/JWT patterns inside log ingestion pipelines catches leaks quickly.


191. **Scenario: A security scanner reports **20,000 findings** across 10 cloud accounts and leadership asks where to start on Monday morning.**
* **Standard / Concept:** Triage by **risk intersection**: (1) internet-exposed + actively exploited (CISA KEV) / critical misconfig (public data, open admin port, leaked key), (2) overly broad IAM/K8s escalation paths (`K02`/`K08`), (3) missing backups/logging (`A09`), (4) bulk patching/hygiene via Golden AMIs & automated PRs.
* **Practice / Example:** Grouping findings by owning team + attack path cuts noise sharply compared to chasing raw CVSS counts.


192. **Scenario: You inherit a flat legacy cloud account with **100 microservices**, shared admin keys, no VPC flow logs, and no CI security checks. 30-60-90 day DevSecOps plan?**
* **Standard / Concept:** **Days 1–30 (Visibility & Quick Wins):** root MFA, key sweep, GuardDuty/Defender/CloudTrail/Flow Logs, public storage/port closures, backup immutability verification. **Days 31–60 (Identity & CI Gates):** SSO/OIDC migration, remove static CI keys, secrets manager rollout, push protection, SCA/IaC/container scanning in warn→block. **Days 61–90 (Hardening & Scale):** account segmentation, Golden Path modules, Cosign signing + admission control, runtime eBPF (Falco), GameDays.
* **Practice / Example:** Prioritizing *visibility and containment* before invasive network/IAM rewrites prevents self-inflicted outages.


193. **Scenario: How do you **measure DevSecOps effectiveness** for a VP/CISO without vanity metrics?**
* **Standard / Concept:** Track outcome metrics: % workloads on secretless OIDC/Workload ID, % Prod artifacts signed with SLSA provenance, MTTR for Critical KEV vulnerabilities, % automated policy compliance (CIS/CSP), mean time to detect/contain leaked keys, and PR security-gate bypass rate.
* **Practice / Example:** Aligning metrics directly to **NIST CSF 2.0 `Govern`** oversight outcomes.


194. **Scenario: A **Kubernetes Operator** requests `ClusterRole` `*/*` in Prod during a Helm install—would you approve it?**
* **Standard / Concept:** Challenge and scope it down first: inspect exact APIs/CRDs the Operator reconciles, verify namespace-scoped install mode where offered, audit upstream publisher trust & CVEs, check webhook failure policies (`kube-system` excluded!), and reject unnecessary wildcard permissions.
* **Practice / Example:** Many Operators offer namespace-scoped modes avoiding cluster-wide Secret read rights.


195. **Scenario: Two clouds (AWS + Azure) share a microservice flow—how do you connect them without long-lived static API keys?**
* **Standard / Concept:** Use OIDC / Workload Identity Federation between clouds (e.g., AWS IAM OIDC trusting Entra ID tokens, or STS `AssumeRoleWithWebIdentity` from Azure Managed Identity), private interconnect/TLS 1.3, and scoped fine-grained endpoints.
* **Practice / Example:** Rotating zero static cross-cloud keys even when hybrid workflows span AWS EKS and Azure AKS.


196. **Scenario: An automated **CloudFormation / Terraform** pipeline gets bypassed by an admin clicking manually in the console to "fix a P1 fast." Next morning's reconciliation?**
* **Standard / Concept:** Verify the change via ticket + security review, confirm it didn't weaken encryption/network controls, then either codify it via fast PR (bringing Git/state back in sync) or roll it back cleanly via IaC—and review why CI wasn't fast enough for emergency changes.
* **Practice / Example:** Turning slow approval friction into streamlined break-glass PR paths discourages shadow edits.


197. **Scenario: How do you design **zero-trust CI/CD** for an air-gapped regulated financial network?**
* **Standard / Concept:** Private self-hosted Git/CI runners with zero direct internet, internal mirrored artifact/provider/container registries with offline CVE feeds, hardware/internal PKI or private Sigstore/KMS signing, immutable audit logging, and hardware-enforced ingress transfer gates for approved upstream bundles.
* **Practice / Example:** Importing vetted upstream container/Terraform mirrors strictly through a scanned quarantine pipeline.


198. **Scenario: A **WAF/Rate-Limiter** experiences a sudden outage—should it **fail open** or **fail closed**?**
* **Standard / Concept:** Context-driven risk trade-off (`OWASP A10:2025`!): authentication, authorization, payment verification, and secret gates typically **fail closed** (deny unauthorized entry); non-critical logging or certain availability-sensitive WAF components may be evaluated explicitly by business risk if backend protections remain active.
* **Practice / Example:** Documenting explicit fail-open vs fail-closed design decisions during threat modeling.


199. **Scenario: An internal **pentest** shows an attacker can pivot from a low-trust **dev AWS account** to **Production**! How is that usually possible?**
* **Standard / Concept:** Shared CI/CD runner or cross-account IAM trust granting Dev pipelines Prod role assumption, shared peering/TGW without route segmentation, reused credentials/SSH keys, or shared S3/ECR write access where Dev pushes unverified `:prod` images.
* **Practice / Example:** Enforcing strict account/runner/registry/network separation between Non-Prod and Prod environments.


200. **Whiteboard Finale: Walk through securing a modern Spring Boot + React + PostgreSQL microservice end-to-end from `git commit` to Production runtime.**
* **Standard / Concept:** Sketch 6 connected gates: (1) **Code/SCM:** MFA/SSO, signed commits, branch protection, `CODEOWNERS`, push-protection secret scanning; (2) **CI Build:** ephemeral OIDC-authenticated runner (no static keys, no `docker.sock`), unit tests + SAST/SCA + IaC Checkov/Trivy, multi-stage distroless image, SBOM (CycloneDX), **Cosign bundle signing** on digest + SLSA provenance; (3) **Registry & Delivery:** private immutable ECR/ACR, pull-based **Argo CD** GitOps (no Prod kubeconfig in CI!), required approvals; (4) **Cluster/Runtime:** private EKS/AKS, Pod Security `restricted` + hardened `securityContext` + `automountServiceAccountToken: false`, **Kyverno** signature/CVE admission check, Default-Deny `NetworkPolicy` + mTLS, workload identity + Vault/ESO/CSI secrets; (5) **Edge/Cloud/Data:** CloudFront/Front Door + WAF + TLS 1.2/1.3 + OAC/Private Link, chained SGs/NSGs, NAT egress filtering, encrypted Multi-AZ DB (`force_ssl`, KMS CMK), immutable WORM backups; (6) **Detect/Respond:** CloudTrail/Activity/K8s audit logs (no `RequestResponse` on Secrets!), Falco/GuardDuty/Defender/SIEM actionable alerting aligned to **NIST CSF 2.0 `Govern`**.
* **Practice / Example:** Calling out one honest trade-off (such as security-gate latency and tuning overhead vs reduced breach blast radius) closes a Senior DevSecOps interview strongly.



---

Want me to run a **5-question strict Round 2 DevSecOps mock interview**—mixing OWASP Top 10:2025 / CI/CD PPE, Sigstore Cosign bundle verification, Kubernetes lateral-movement containment, and cloud credential-leak response—and grade each answer out of 10?