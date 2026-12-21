### 1. Kubernetes, AKS & EKS (12–25)

**12. How do Horizontal Pod Autoscaler (HPA), Vertical Pod Autoscaler (VPA), and Cluster Autoscaler work together?**
**HPA** scales pod replicas based on CPU/memory/custom metrics; **VPA** adjusts pod resource requests/limits (avoid running VPA and HPA on the same CPU/memory metric); **Cluster Autoscaler** adds/removes worker nodes when pods are `Pending` due to insufficient capacity.

**13. What are Taints, Tolerations, Node Affinity, and Pod Anti-Affinity? Give a real-world use case.**
**Taints** repel pods from nodes unless they have matching **Tolerations**; **Node Affinity** attracts pods to specific nodes; **Pod Anti-Affinity** spreads replicas across nodes/AZs for **High Availability** (e.g., dedicating **GPU nodes** via taints and spreading **frontend pods** across AZs via anti-affinity).

**14. Explain Pod Disruption Budgets (PDB) and why they matter during cluster upgrades.**
Defines `minAvailable` or `maxUnavailable` pods during **voluntary disruptions** (like node drains during **cluster upgrades**), preventing downtime by blocking eviction if the threshold would be breached.

**15. How do ConfigMaps and Secrets work? How do you handle secret rotation and external secret managers (Azure Key Vault / AWS Secrets Manager)?**
**ConfigMaps** store non-sensitive config; **Secrets** store Base64-encoded sensitive data (encrypted at rest via **KMS**). For rotation and security, integrate **Azure Key Vault / AWS Secrets Manager** using the **Secrets Store CSI Driver** or **External Secrets Operator (ESO)** with **auto-rotation** enabled.

**16. Explain Kubernetes RBAC: Role vs. ClusterRole, and RoleBinding vs. ClusterRoleBinding.**
**Role** grants namespace-scoped permissions; **ClusterRole** grants cluster-wide permissions. **RoleBinding** binds a Role/ClusterRole to a user/ServiceAccount within one namespace; **ClusterRoleBinding** binds a ClusterRole across the entire cluster.

**17. What are NetworkPolicies in Kubernetes, and how do you implement default-deny?**
Act as a **pod-level firewall** (L3/L4) enforced by the **CNI** (Calico/Cilium). Implement **default-deny** by applying a policy with `podSelector: {}` and empty `ingress`/`egress` rules, then explicitly whitelisting allowed traffic.

**18. On AKS, what is the difference between System Node Pools and User Node Pools?**
**System Node Pools** host critical Kubernetes system pods (`coredns`, `metrics-server`) and require Linux; **User Node Pools** host application workloads, support Linux/Windows, and can scale down to **zero nodes**.

**19. On AKS, compare Azure CNI vs. Kubenet networking.**
**Azure CNI** assigns every pod a real **VNet IP** (fast, direct connectivity, higher IP consumption—mitigated by **Azure CNI Overlay**); **Kubenet** uses **NAT** and **UDRs** (User Defined Routes) to save VNet IPs, limited to 400 nodes.

**20. How does Azure Workload Identity (AKS) or IRSA (EKS) allow pods to access cloud resources without static credentials?**
Eliminates static keys using **OIDC federation**. A Kubernetes **ServiceAccount** is annotated with a Cloud IAM Role/Managed Identity; the pod exchanges its projected **JWT token** for short-lived cloud credentials via **STS / Entra ID**.

**21. How do you perform a zero-downtime Kubernetes cluster upgrade on AKS or EKS?**
Ensure **multi-replica deployments**, **PDBs**, and **readiness probes** are set. Upgrade the **Control Plane** first, then perform a **rolling node pool upgrade** (surge upgrade / cordon & drain) one node at a time.

**22. Explain `kubectl drain`, `kubectl cordon`, and `kubectl uncordon`.**
`cordon` marks a node **unschedulable** for new pods; `drain` cordons the node and **gracefully evicts** existing pods (respecting PDBs); `uncordon` marks the node **schedulable** again.

**23. What happens internally during a graceful pod termination (`SIGTERM`, `preStop` hook, `terminationGracePeriodSeconds`, `SIGKILL`)?**
Pod is marked `Terminating` and removed from **Service Endpoints** → **`preStop` hook** runs → **`SIGTERM`** sent to container → waits up to **`terminationGracePeriodSeconds`** (default 30s) → if still running, **`SIGKILL`** forcefully terminates it.

**24. How do PersistentVolumes (PV), PersistentVolumeClaims (PVC), and StorageClasses work for stateful apps?**
**StorageClass** defines storage tiers (e.g., AWS `gp3`, Azure `managed-csi`) for **dynamic provisioning**; **PVC** is a developer's request for storage; **PV** is the actual provisioned storage volume bound to the PVC.

**25. A Service is up, pods are `Running`, but requests return `503` or time out. How do you debug the networking path?**
Check **Service Endpoints** (`kubectl get ep`) for label selector mismatches → verify **targetPort vs. containerPort** → check **Readiness Probes** → inspect **NetworkPolicies** and **Ingress controller logs** → test pod IP directly via `curl`.

---

### 2. Helm Charts & ArgoCD / GitOps (26–40)

**26. What problem does Helm solve compared to managing raw Kubernetes YAML manifests?**
Acts as the **Kubernetes package manager**, solving YAML duplication via **Go templating**, **versioned releases**, **dependency management**, and **one-command rollbacks**.

**27. Explain the directory structure of a Helm chart (`Chart.yaml`, `values.yaml`, `templates/`, `charts/`).**
`Chart.yaml` (metadata/version), `values.yaml` (default config), `templates/` (parameterized K8s YAML), and `charts/` (subcharts/dependencies).

**28. How do you deploy the same Helm chart across Dev, QA, and Prod with different configurations?**
Keep one immutable chart and override per environment using separate files: `helm upgrade --install app ./chart -f values-prod.yaml --set image.tag=1.2.3`.

**29. What is the difference between `helm install`, `helm upgrade`, and `helm upgrade --install`?**
`install` creates a new release (fails if it exists); `upgrade` updates an existing release; **`upgrade --install`** is **idempotent**—ideal for CI/CD pipelines.

**30. How do you roll back a failed Helm release, and how do you check release history?**
Check revisions with `helm history <release>` and revert to a previous known-good state using `helm rollback <release> <revision>`.

**31. What are Helm hooks (e.g., `pre-install`, `post-upgrade`) and when would you use them?**
Lifecycle hooks (`pre-install`, `post-upgrade`, `pre-delete`) run Kubernetes **Jobs** at specific release stages—commonly used for **database schema migrations** or **backup jobs**.

**32. How do you debug or dry-run a Helm chart before applying it to a cluster (`helm template`, `helm lint`, `--dry-run --debug`)?**
Use **`helm lint`** for syntax/best-practice checks, **`helm template`** to render YAML locally without a cluster, and **`helm install --dry-run --debug`** to validate against the K8s API server.

**33. Explain the core principles of GitOps and how it differs from traditional push-based CI/CD.**
GitOps uses **Git as the single source of truth**, declarative configs, and a **pull-based agent** inside the cluster that continuously reconciles state—eliminating the need to expose cluster credentials to external CI tools.

**34. How does ArgoCD work? Explain its main components (API Server, Repo Server, Application Controller).**
**API Server** (UI/CLI/RBAC), **Repo Server** (clones Git and renders Helm/Kustomize manifests), and **Application Controller** (continuously compares **live cluster state vs. Git desired state** and syncs).

**35. In ArgoCD, what does `OutOfSync` mean, and how do you handle configuration drift?**
Means the **live Kubernetes state** differs from **Git**. Remediate by triggering a **Sync** (or enabling **Self-Heal**) to overwrite manual changes with Git's state.

**36. What is the difference between Auto-Sync, Self-Heal, and Prune in ArgoCD?**
**Auto-Sync** automatically deploys new Git commits; **Self-Heal** automatically reverts manual `kubectl` cluster changes; **Prune** deletes Kubernetes resources that were removed from Git.

**37. How do you manage 20+ microservices in ArgoCD (e.g., App of Apps pattern or ApplicationSets)?**
Use the **App of Apps** pattern (one root Application deploying child Applications) or **ApplicationSets** (dynamically generating Applications from Git directories, clusters, or PRs).

**38. How does ArgoCD integrate with Helm charts or Kustomize?**
ArgoCD natively detects `Chart.yaml` or `kustomization.yaml` in the Repo Server, runs `helm template` or `kustomize build` internally, and applies the rendered manifests.

**39. How do you handle secrets safely in a GitOps workflow (Sealed Secrets, External Secrets Operator, SOPS)?**
Never commit plaintext secrets. Use **External Secrets Operator (ESO)** (fetches from Key Vault/Secrets Manager), **Bitnami Sealed Secrets** (asymmetric encryption safe for Git), or **Mozilla SOPS** (KMS-encrypted YAML).

**40. What happens if someone manually runs `kubectl edit` on a deployment managed by ArgoCD?**
ArgoCD immediately marks the app **`OutOfSync`**. If **Self-Heal** is enabled, ArgoCD automatically reverts the manual edit back to the Git state within seconds.

---

### 3. Docker & Containerization (41–50)

**41. What is the difference between a Docker image, a container, and a virtual machine?**
**Image** is an immutable read-only template; **Container** is a running instance sharing the **host OS kernel** (lightweight, fast); **VM** virtualizes hardware with a full **Guest OS** via a hypervisor.

**42. Explain `CMD` vs. `ENTRYPOINT`, and `COPY` vs. `ADD` in a Dockerfile.**
**`ENTRYPOINT`** defines the fixed executable; **`CMD`** provides default arguments (easily overridden at runtime). **`COPY`** only copies local files (preferred); **`ADD`** also extracts `.tar` archives and fetches remote URLs.

**43. How do multi-stage Docker builds work, and why are they important for Java/Spring Boot or Node.js apps?**
Use a heavy **builder stage** (Maven/JDK/Node) to compile the artifact, then `COPY --from=builder` into a minimal **runtime stage** (JRE-alpine/distroless)—slashing image size by **70–90%** and reducing attack surface.

**44. How do you optimize a Dockerfile to reduce image size and speed up build caching?**
Order instructions from **least-changed to most-changed** for **layer caching** (copy `pom.xml`/`package.json` and install dependencies before copying source code), use **`.dockerignore`**, chain `RUN` commands, and use slim base images.

**45. How do you secure Docker containers (non-root user, distroless/alpine base images, image scanning with Trivy)?**
Run as a **non-root `USER**`, use **distroless/Alpine** images, mount a **read-only root filesystem**, drop Linux capabilities, and scan images in CI with **Trivy** or **Snyk**.

**46. Explain Docker networking modes: `bridge`, `host`, `none`, and `overlay`.**
**`bridge`** (default isolated container network), **`host`** (shares host network stack, no port mapping), **`none`** (no networking), and **`overlay`** (multi-host networking for Docker Swarm).

**47. What is the difference between Docker Volumes, Bind Mounts, and `tmpfs`?**
**Volumes** are managed by Docker (best for persistent prod data); **Bind Mounts** map a specific host path (best for local dev); **`tmpfs`** stores data in **host RAM** (ephemeral, great for secrets/cache).

**48. How do you troubleshoot a container that exits immediately after starting?**
Check `docker logs <id>` and `docker inspect` for the **exit code** (e.g., `137` OOMKilled, `1` app error). Often caused by the **PID 1 foreground process** finishing or a missing env var.

**49. Why should Docker images be immutable across Dev, QA, and Prod?**
**Build once, deploy everywhere**—promoting the exact same image digest (SHA) from Dev → QA → Prod and injecting environment-specific config via **env vars/ConfigMaps** eliminates "works on my machine" drift.

**50. How do container cgroups and namespaces provide isolation on Linux?**
**Namespaces** provide **isolation** (PID, Network, Mount, UTS, IPC, User) so containers only see their own resources; **cgroups (Control Groups)** enforce **resource limits** (CPU, memory, disk I/O).

---

### 4. Terraform & Infrastructure as Code (51–70)

**51. Explain the Terraform workflow: `init`, `validate`, `plan`, `apply`, and `destroy`.**
**`init`** (downloads providers/backend), **`validate`** (syntax check), **`plan`** (dry-run execution diff), **`apply`** (provisions/updates resources), **`destroy`** (tears down infrastructure).

**52. What is the Terraform state file (`terraform.tfstate`), and why should it never be committed to Git?**
Maps real-world cloud resources to your HCL config. Never commit to Git because it stores **plaintext secrets/passwords** and causes **concurrency conflicts** across teams.

**53. How do you configure remote state and state locking on AWS (S3) and Azure (Azure Storage Account Blob)?**
On **AWS**, use an **S3 bucket** (versioned, encrypted) with **S3 native locking** (`use_lockfile = true`) or **DynamoDB**. On **Azure**, use an **Azure Storage Account Blob Container**, which provides **native blob lease locking**.

**54. What happens if a Terraform apply fails halfway through? How do you recover?**
Terraform saves partially created resources to the state file. Fix the root cause (e.g., IAM permission or quota) and re-run **`terraform apply`**—Terraform is **idempotent** and will only create the remaining resources.

**55. How do you resolve a stuck Terraform state lock (`terraform force-unlock`) safely?**
Verify no other CI/CD pipeline or engineer is actively running `apply`, then run **`terraform force-unlock <LOCK_ID>`** to release the stale lock.

**56. Explain Terraform Modules and how you structure a repo for Dev, QA, and Prod environments.**
**Modules** encapsulate reusable infra (VPC, AKS, RDS). Structure repos with a shared `modules/` directory and isolated environment folders (`envs/dev`, `envs/qa`, `envs/prod`), each with its own **remote state file**.

**57. Compare Terraform Workspaces vs. separate environment directories/state files—which do you prefer and why?**
Prefer **separate environment directories/state files** for Dev/QA/Prod because it provides **strict blast-radius isolation**, independent provider/module versioning, and separate IAM/RBAC controls.

**58. What is the difference between `count` and `for_each` in Terraform? Why is `for_each` safer for lists of resources?**
`count` indexes resources by **integer (`[0]`, `[1]`)**—removing an item from the middle forces Terraform to destroy/recreate subsequent items. **`for_each`** indexes by **unique map keys/strings**, making additions/deletions safe.

**59. Explain Terraform `lifecycle` blocks: `create_before_destroy`, `prevent_destroy`, and `ignore_changes`.**
**`create_before_destroy`** creates the replacement before deleting the old one (zero downtime); **`prevent_destroy`** blocks accidental deletion of critical resources (DBs); **`ignore_changes`** ignores drift on specific attributes (e.g., ASG desired capacity).

**60. Give a real example of where `create_before_destroy` or `ignore_changes` saved you in production.**
Used **`ignore_changes = [desired_capacity]`** on an AWS ASG so Terraform wouldn't reset Auto Scaling changes, and **`create_before_destroy`** on an ACM TLS certificate/Launch Template to avoid downtime.

**61. What is Terraform drift, how do you detect it, and how do you remediate it?**
Occurs when infra is modified manually outside Terraform. Detect it via scheduled **`terraform plan`** in CI/CD; remediate by running **`apply`** (revert manual change) or updating HCL to match.

**62. How do you import an existing manually created cloud resource into Terraform (`terraform import` / `import` block)?**
Write the matching HCL resource block and use a declarative **`import {}` block** (Terraform 1.5+, which can even generate config) or the CLI **`terraform import <address> <cloud_id>`**.

**63. How do you refactor or rename a resource in Terraform without destroying it (`moved` block / `terraform state mv`)?**
Use a declarative **`moved {}` block** in HCL (preferred for GitOps/teams) or **`terraform state mv`** to rename a resource or move it into a module without recreating it.

**64. What is the difference between a `data` source and a `resource` block?**
**`resource`** creates, updates, and manages a cloud object's lifecycle; **`data`** performs a **read-only lookup** of existing infrastructure (e.g., fetching an existing VPC ID or AMI).

**65. Explain `locals`, `variables`, `.tfvars`, and `outputs` in Terraform.**
**`variables`** are inputs; **`.tfvars`** supply environment-specific values; **`locals`** define reusable internal expressions; **`outputs`** expose values (like ALB DNS) to users or other modules.

**66. How do you handle sensitive values (like DB passwords) in Terraform so they aren't leaked in logs or code?**
Mark variables/outputs **`sensitive = true`** (masks CLI logs), fetch secrets dynamically via **Data Sources** (AWS Secrets Manager / Azure Key Vault), and **encrypt remote state** with strict IAM access.

**67. What is `terraform taint` (and its modern replacement `terraform apply -replace`)?**
`taint` is deprecated; use **`terraform apply -replace="<resource_address>"`** to safely force the destruction and recreation of a single degraded resource during a plan/apply.

**68. How do you run Terraform safely inside a CI/CD pipeline (Jenkins / Azure DevOps)?**
Run `fmt`, `validate`, `tfsec`/`Checkov`, and `plan` on **Pull Requests** (posting the plan output as a PR comment); require **manual approval** before running `apply` on merge to `main` using **OIDC/Managed Identity**.

**69. How do you handle Terraform provider and module version pinning?**
Pin Terraform CLI (`required_version`), providers (`~> 5.0`), and Git module sources (`?ref=v1.2.0`), and commit **`.terraform.lock.hcl`** to guarantee deterministic builds.

**70. Compare Terraform vs. CloudFormation / Bicep vs. Ansible—when do you use each?**
**Terraform** = multi-cloud IaC with state management; **CloudFormation/Bicep** = cloud-native IaC (AWS/Azure) with day-0 service support; **Ansible** = **configuration management** (OS patching, software installation inside VMs).

---

### 5. AWS Core, Networking & Services (71–90)

**71. Walk through your 3-tier AWS architecture (VPC, Subnets, IGW, NAT Gateway, ALB, EC2 ASG, Multi-AZ RDS).**
Users hit **Route 53** → **ALB** in **Public Subnets** (with **IGW**) → **EC2 Auto Scaling Group** in **Private App Subnets** (outbound internet via **NAT Gateway**) → **Multi-AZ RDS** in **Private DB Subnets**.

**72. What is the difference between a Public Subnet and a Private Subnet in AWS?**
A **Public Subnet** has a Route Table entry (`0.0.0.0/0`) pointing to an **Internet Gateway (IGW)**; a **Private Subnet** routes outbound internet traffic through a **NAT Gateway** (or has no internet route).

**73. How do you design CIDR blocks across multiple VPCs (e.g., `10.0.0.0/16` vs. `10.1.0.0/16`)? How many IPs does AWS reserve per subnet?**
Use **non-overlapping CIDRs** (`10.0.0.0/16` Prod, `10.1.0.0/16` Dev) to enable VPC Peering/Transit Gateway. AWS reserves **5 IPs per subnet** (`.0` network, `.1` router, `.2` DNS, `.3` future, `.255` broadcast).

**74. Compare Security Groups (stateful) vs. Network ACLs (stateless).**
**Security Groups** are **stateful** (return traffic auto-allowed), allow-only, and attached to **ENIs/instances**. **NACLs** are **stateless** (explicit inbound & outbound rules), support allow/deny, and attach to **Subnets**.

**75. Why do you chain Security Groups (ALB SG → App SG → RDS SG) instead of using IP addresses?**
Referencing **ALB SG → App SG → RDS SG** works dynamically even when **Auto Scaling** changes EC2 private IPs—eliminating brittle IP whitelisting.

**76. Compare NAT Gateway vs. Internet Gateway vs. VPC Endpoints (Gateway & Interface).**
**IGW** provides bidirectional public internet access; **NAT Gateway** provides outbound-only internet for private subnets; **VPC Endpoints** (Gateway for S3/DynamoDB, Interface via **PrivateLink**) keep AWS API traffic **private** and save NAT costs.

**77. Compare ALB (Layer 7), NLB (Layer 4), and CloudFront.**
**ALB** is **Layer 7** (HTTP/HTTPS, path/host routing); **NLB** is **Layer 4** (TCP/UDP, ultra-low latency, static IPs); **CloudFront** is a global **CDN** caching content at **Edge Locations**.

**78. How do you host a React.js frontend securely on S3 + CloudFront using Origin Access Control (OAC)?**
Keep the **S3 bucket completely private** (Block Public Access ON), create a CloudFront **Origin Access Control (OAC)**, and add an S3 bucket policy allowing `s3:GetObject` only from that CloudFront distribution ARN.

**79. After deploying a new React build to S3, users still see the old UI. Why, and how do you fix it in CI/CD?**
Caused by **CloudFront edge caching**. Fix in CI/CD by running a **CloudFront Invalidation** (`/*` or `/index.html`) right after `aws s3 sync`, and using content-hashed JS/CSS filenames.

**80. Explain Amazon ECS (Task Definitions, Services, Clusters) and EC2 vs. Fargate launch types.**
**Task Definition** is the container blueprint; **Service** maintains desired task count behind a load balancer; **Cluster** is the logical grouping. **Fargate** is **serverless** (no node management); **EC2** gives OS-level control and lower cost at steady scale.

**81. Compare Amazon ECS vs. Amazon EKS—when would you choose one over the other?**
Choose **ECS** for AWS-native simplicity, low operational overhead, and fast team onboarding; choose **EKS** for **multi-cloud portability**, rich Kubernetes ecosystem (Helm, ArgoCD, Istio), and complex workloads.

**82. How does RDS Multi-AZ failover work compared to RDS Read Replicas?**
**Multi-AZ** uses **synchronous replication** to a standby in another AZ for **High Availability / automatic failover**; **Read Replicas** use **asynchronous replication** to offload **read-heavy traffic**.

**83. What is Aurora Serverless, and when is it a good fit for microservices?**
Auto-scales database compute capacity (**ACUs**) up or down (even to zero) based on demand—ideal for **intermittent, unpredictable, or Dev/QA microservice workloads**.

**84. Explain Auto Scaling Group (ASG) Launch Templates, Target Tracking policies, and ASG Instance Refresh.**
**Launch Templates** define AMI, instance type, and User Data; **Target Tracking** scales based on a metric (e.g., 60% CPU); **Instance Refresh** performs a **rolling replacement** of EC2 instances when updating AMIs/config.

**85. How do you connect to a private EC2 instance without a bastion host or open SSH port 22 (SSM Session Manager)?**
Use **AWS Systems Manager (SSM) Session Manager**—attach an IAM role with `AmazonSSMManagedInstanceCore` to the EC2 instance (with SSM Agent + VPC endpoints/NAT). No port 22, no bastion host, full **CloudTrail/S3 audit logging**.

**86. Explain VPC Peering vs. AWS Transit Gateway.**
**VPC Peering** is a 1-to-1, **non-transitive** connection (fine for 2–3 VPCs); **Transit Gateway** is a regional **hub-and-spoke router** that simplifies connecting dozens of VPCs and on-prem VPN/Direct Connect.

**87. Explain Route 53 routing policies (Simple, Weighted, Latency, Failover, Geolocation) and Alias vs. CNAME records.**
Policies: **Simple, Weighted** (canary), **Latency**, **Failover** (active-passive DR), **Geolocation**. **Alias** records are free, work at the **zone apex** (`example.com`), and auto-track AWS resource IPs (ALB/CloudFront); **CNAME** cannot be used at the apex.

**88. Explain IAM Users, Groups, Roles, and Policies—how does cross-account IAM Role assumption (`sts:AssumeRole`) work?**
**Roles** issue **temporary STS credentials** (preferred over static IAM User keys). For cross-account access, Account B creates a Role with a **Trust Policy** allowing Account A, and Account A calls **`sts:AssumeRole`**.

**89. How do you secure data at rest and in transit on AWS (KMS, ACM, S3 bucket policies)?**
**At rest**: **AWS KMS** (SSE-KMS) for S3, EBS, RDS, and Secrets Manager. **In transit**: **TLS 1.2/1.3** using **ACM** certificates on ALB/CloudFront and enforcing `aws:SecureTransport` in S3 bucket policies.

**90. Users report `502 Bad Gateway` or `504 Gateway Timeout` from an AWS ALB. How do you troubleshoot?**
**`502 Bad Gateway`** = target returned malformed response or closed connection early (check app logs, keep-alive timeout greater than ALB idle timeout). **`504 Gateway Timeout`** = backend didn't respond within ALB **idle timeout** (check slow DB queries, Security Groups, or overloaded targets).

---

### 6. Microsoft Azure & Azure DevOps (91–105)

**91. Map core AWS services to Azure equivalents.**
VPC → **VNet**, SG → **NSG**, IAM → **Microsoft Entra ID + Azure RBAC**, S3 → **Blob Storage**, Secrets Manager → **Key Vault**, EKS → **AKS**, CloudWatch → **Azure Monitor**.

**92. Explain Azure Resource Groups, Subscriptions, and Management Groups.**
**Management Groups** (org-wide governance/policies) → **Subscriptions** (billing/quota boundary) → **Resource Groups** (logical lifecycle container for resources).

**93. How do Azure VNets, Subnets, NSGs, and Application Security Groups (ASGs) work?**
**VNet** is your private network; **NSGs** filter traffic at Subnet/NIC level; **ASGs (Application Security Groups)** let you group VMs logically (e.g., `WebTier`, `DBTier`) to write clean NSG rules without hardcoding IPs.

**94. Explain Azure Private Endpoints vs. Service Endpoints.**
**Service Endpoints** keep traffic on the Azure backbone but still hit the PaaS **public IP**; **Private Endpoints (Private Link)** assign a **private VNet IP** to the PaaS service (allowing on-prem access and full public-access disablement).

**95. How do you manage secrets in Azure Key Vault and integrate them with AKS or Azure Pipelines?**
Store secrets/certs in Key Vault; integrate with **AKS** via **Workload Identity + Secrets Store CSI Driver**, and with **Azure Pipelines** by linking a **Variable Group** to Key Vault.

**96. Explain Azure RBAC vs. Azure Policy—give an example of each.**
**RBAC** controls **who can do what** (e.g., granting `Contributor` role to a DevOps engineer); **Azure Policy** enforces **resource compliance/guardrails** (e.g., denying VM creation outside `Central India` or requiring `Env` tags).

**97. What are Managed Identities (System-Assigned vs. User-Assigned) in Azure?**
Eliminates credentials in code via Entra ID. **System-Assigned** is tied 1:1 to a single resource's lifecycle; **User-Assigned** is standalone and can be shared across multiple resources (e.g., multiple VMs/AKS pools).

**98. Explain Azure DevOps core components: Repos, Pipelines, Boards, Artifacts, and Test Plans.**
**Repos** (Git), **Pipelines** (CI/CD), **Boards** (Agile/Scrum tracking), **Artifacts** (NuGet/Maven/npm feeds), and **Test Plans** (manual/exploratory QA).

**99. Explain the structure of a multi-stage `azure-pipelines.yml` (Stages, Jobs, Steps, Tasks).**
Hierarchy: **Pipeline → Stages** (Build, Dev, Prod) → **Jobs** (run on an agent) → **Steps** (sequential **Tasks** or **Scripts**).

**100. What is the difference between Microsoft-hosted and Self-hosted Agent Pools in Azure DevOps?**
**Microsoft-Hosted** are fresh, ephemeral VMs managed by Microsoft (zero maintenance, no private VNet access); **Self-Hosted** run on your own VMs/AKS (access private networks, custom tools, faster caching).

**101. How do Service Connections and Variable Groups work in Azure DevOps?**
**Service Connections** securely authenticate pipelines to external clouds (Azure via **Workload Identity Federation**, AWS, Docker); **Variable Groups** share config/Key Vault secrets across multiple pipelines.

**102. How do you implement Approvals and Checks (manual gates) before deploying to Production in Azure DevOps Environments?**
Define an **Environment** (e.g., `Prod`) in Azure DevOps, attach **Manual Approvals**, **Branch Control**, or **Business Hours** checks, and reference `environment: Prod` inside a **`deployment` job**.

**103. How do you share reusable pipeline logic across multiple repos in Azure DevOps (YAML Templates)?**
Store reusable build/deploy stages or steps in a central Git repo and reference them via `resources: repositories` and `template:`—enforcing **DRY** standards across microservices.

**104. How do you attach Azure Container Registry (ACR) to AKS securely?**
Run `az aks update -n <aks> -g <rg> --attach-acr <acr>` (or assign the **`AcrPull`** RBAC role to the AKS **kubelet Managed Identity**)—no `imagePullSecrets` needed.

**105. How do you monitor and optimize cloud costs in Azure (Cost Management, Budgets, Advisor, Tagging)?**
Use **Azure Cost Management + Budgets/Alerts**, **Azure Advisor** (rightsizing idle VMs), **Reserved Instances / Savings Plans**, **auto-shutdown** for non-prod, and mandatory **CostCenter tags** via Azure Policy.

---

### 7. CI/CD Pipelines (Jenkins, CodePipeline, Git) (106–120)

**106. Explain the difference between Declarative and Scripted Jenkinsfiles.**
**Declarative** uses a structured `pipeline { stages { ... } }` block with built-in syntax validation (industry standard); **Scripted** uses raw **Groovy** (`node {}`) for complex, custom logic.

**107. How do you structure a Jenkins pipeline for a Java/Spring Boot or Node.js microservice?**
**Checkout** → **Build & Unit Test** (Maven/npm) → **SAST / Quality Gate** (SonarQube) → **Docker Build & Trivy Scan** → **Push to ECR/ACR** → **Deploy** (Helm/ArgoCD GitOps update).

**108. What are Jenkins Shared Libraries, and why do teams use them?**
Centralize common Groovy pipeline logic in a versioned Git repo (`@Library('my-lib')`) so 50+ microservices don't duplicate the same Jenkinsfile code.

**109. How do you scale Jenkins builds (Controller/Agent architecture, dynamic Kubernetes/Docker agents)?**
Use a **Controller/Agent** architecture (never run builds on the Controller) with **dynamic Kubernetes/Docker agents** that spin up per build and terminate immediately after, saving compute costs.

**110. How do you manage credentials securely in Jenkins (Credentials Binding, IAM Roles, Vault)?**
Use the **Credentials Binding Plugin** (`withCredentials`) to mask secrets in logs, or better, use **IAM Roles / Managed Identities** and **HashiCorp Vault** for dynamic secrets.

**111. Explain AWS CodePipeline, CodeBuild, and CodeDeploy—how do they work together?**
**CodePipeline** orchestrates the workflow stages; **CodeBuild** compiles code, runs tests, and builds Docker images (via `buildspec.yml`); **CodeDeploy** automates rolling/Blue-Green deployments to EC2, ECS, or Lambda.

**112. Compare Rolling, Blue/Green, and Canary deployment strategies.**
**Rolling** replaces instances gradually (low cost, slower rollback); **Blue/Green** runs two identical environments and switches traffic instantly (instant rollback, 2x cost); **Canary** routes 5–10% traffic to the new version first to validate metrics.

**113. How do you implement automated rollbacks if post-deployment health checks fail?**
Run post-deploy **smoke tests** and monitor **error rates/latency** (CloudWatch/Prometheus/Argo Rollouts); if thresholds breach, automatically trigger `helm rollback`, `kubectl rollout undo`, or CodeDeploy auto-rollback.

**114. Explain GitFlow vs. Trunk-Based Development.**
**GitFlow** uses long-lived `develop`/`release` branches (suits scheduled releases); **Trunk-Based** uses short-lived feature branches merged daily to `main` behind **feature flags** (best for rapid CI/CD).

**115. What is the difference between `git merge`, `git rebase`, and `git cherry-pick`?**
**`merge`** preserves full branch history with a merge commit; **`rebase`** replays commits onto a new base for a **linear history** (never rebase shared `main`); **`cherry-pick`** copies one specific commit to another branch.

**116. What is the difference between `git reset` (`--soft`, `--mixed`, `--hard`) and `git revert`?**
**`reset`** rewrites local history (`--soft` keeps staged, `--mixed` keeps working dir, `--hard` discards all); **`revert`** creates a **new inverse commit**—the only safe way to undo changes on a shared branch.

**117. You accidentally committed a secret/password to a Git repo. What steps do you take to fix it?**
**Step 1:** Immediately **revoke and rotate** the exposed credential (assume it's compromised). **Step 2:** Scrub Git history using **`git filter-repo`** or **BFG Repo-Cleaner** and force-push. **Step 3:** Add **pre-commit secret scanning** (`gitleaks`/`trufflehog`).

**118. How do you handle merge conflicts and enforce branch protection rules (PR reviews, status checks)?**
Resolve conflicts locally via `git pull --rebase` or `merge`, test, and push. Enforce **Branch Protection** requiring **PR reviews**, passing **CI status checks**, and blocking direct pushes to `main`.

**119. A Jenkins pipeline suddenly fails during the build or deploy stage right before a release. Walk through how you debug it.**
Inspect **Console Output** for the exact failing stage → check **recent commits/dependency changes** → verify **agent disk space/Docker daemon** → check **expired tokens/credentials** → reproduce locally in the same build container.

**120. How do you decide whether a fix belongs in the Docker image, the Kubernetes manifest/Helm chart, or the CI/CD pipeline?**
**Docker image** = app code, runtime, OS libraries; **K8s/Helm manifest** = env vars, replicas, probes, resources, ingress; **CI/CD pipeline** = build steps, image tagging, security scans, deployment orchestration.

---

### 8. Monitoring, Logging & Observability (121–130)

**121. Explain the three pillars of observability: Metrics, Logs, and Traces.**
**Metrics** (numeric time-series—*what* is wrong), **Logs** (timestamped event records—*why* it happened), and **Traces** (end-to-end distributed request flow—*where* latency occurred).

**122. What are the Four Golden Signals of monitoring?**
**Latency** (response time), **Traffic** (requests/sec), **Errors** (5xx/failed requests), and **Saturation** (how full CPU/memory/I/O queues are).

**123. Explain the ELK / EFK stack and how logs flow from pods to Kibana.**
**Fluentd/Fluent Bit** (or Logstash) collects, parses, and ships pod logs → **Elasticsearch** indexes and stores them → **Kibana** provides search, visualizations, and dashboards.

**124. How do you collect logs from Kubernetes pods (DaemonSet log shipper vs. sidecar)?**
**DaemonSet** (Fluent Bit/Filebeat) runs one lightweight agent per node reading `/var/log/containers` (standard, low overhead); **Sidecar** is used only when an app writes to custom file paths instead of `stdout`/`stderr`.

**125. How do Prometheus and Grafana work together?**
**Prometheus** uses a **pull-based** model to scrape `/metrics` endpoints, stores time-series data, evaluates **PromQL** rules, and fires alerts via **Alertmanager**; **Grafana** visualizes Prometheus data in dashboards.

**126. Compare AWS CloudWatch with Azure Monitor / Application Insights.**
Both provide unified metrics, logs, and alerts. **CloudWatch Container Insights** monitors EKS/ECS; **Azure Monitor + Log Analytics (KQL) + Application Insights** provides deep APM and AKS monitoring.

**127. How did you use Dynatrace and Splunk in production for anomaly detection and root-cause analysis?**
**Dynatrace** (OneAgent + **Davis AI**) automatically maps service topology and pinpoints **root-cause anomalies** in Java/Spring Boot microservices; **Splunk** aggregates massive logs for **SPL** querying, security audits, and dashboards.

**128. How do you prevent alert fatigue while ensuring critical production outages are caught immediately?**
Alert on **symptoms** (user-facing SLO/error rate), not causes (brief CPU spikes); tune **thresholds and `for` durations**; group/deduplicate alerts in **Alertmanager**; and attach **runbooks** to every P1 alert.

**129. What is the difference between SLI, SLO, and SLA?**
**SLI** = the actual metric (e.g., 99.95% success rate); **SLO** = internal target (e.g., 99.9% monthly); **SLA** = external legal contract with customers with financial penalties if breached.

**130. Application latency suddenly spikes in production, but CPU and memory look normal. Where do you look next?**
Check **downstream dependencies** (slow DB queries, connection pool exhaustion, third-party API timeouts), **DNS resolution delays**, **network packet loss**, **disk I/O wait**, or **Java GC pauses** using distributed traces.

---

### 9. Linux, Networking, Ansible & Scripting (131–140)

**131. A Linux server has 100% disk usage, or says "No space left on device" even though `df -h` shows free space. How do you debug?**
Find large dirs with `du -sh /* | sort -hr`. If `df -h` shows free space, check **inode exhaustion** (`df -i`) or **deleted-but-open files** still held by a process (`lsof +L1` → restart the holding service).

**132. How do you troubleshoot high CPU or memory usage on a Linux server?**
Use **`top`/`htop**` or `ps aux --sort=-%cpu` to find offending PIDs; **`free -m`** for memory/swap; **`vmstat`** for context switches; **`iostat -xz`** for disk I/O bottlenecks.

**133. How do you check which process is listening on a specific port?**
Run **`ss -tulnp`** (modern replacement for `netstat -tulnp`) or **`lsof -i :8080`** to see the exact PID and process bound to a port.

**134. Explain the difference between TCP and UDP, and walk through the TCP 3-way handshake.**
**TCP** is connection-oriented and reliable (HTTP, DB); **UDP** is connectionless and fast (DNS, streaming). **3-Way Handshake:** Client sends **`SYN`** → Server replies **`SYN-ACK`** → Client sends **`ACK`**.

**135. Explain what happens step-by-step when you type `[https://app.example.com](https://app.example.com)` in a browser.**
**DNS lookup** resolves IP → **TCP 3-way handshake** (port 443) → **TLS handshake** (cert validation + session key exchange) → **HTTP GET** request sent → Server returns HTML/JSON response.

**136. How do you troubleshoot DNS or connectivity issues from a Linux box?**
**`dig`/`nslookup**` for DNS resolution; **`nc -zv <host> <port>`** to test TCP port reachability (firewalls/SGs); **`curl -vk`** for HTTP/TLS headers; **`traceroute`/`mtr**` for network hops.

**137. Explain `systemd`, file permissions (`chmod`, `chown`), and `cron` jobs.**
**`systemctl status/restart <svc>`** manages daemons; **`journalctl -u <svc> -f`** tails logs; **`chmod`** (rwx permissions) & **`chown`** (ownership); **`cron`** (`crontab -e`) schedules recurring jobs.

**138. How does Ansible work? What is idempotency?**
**Agentless** automation over **SSH** using **Inventory** (hosts), **Playbooks** (YAML), **Roles** (reusable structure), **Handlers** (restart on change), and **Ansible Vault** (encrypted secrets). **Idempotency** means running a playbook 10 times yields the exact same state without side effects.

**139. Write or explain a Bash script to check if a service/URL is healthy, restart it if down, and clean up logs older than 7 days.**
Use `curl -sf http://localhost:8080/health || systemctl restart myapp` for health recovery, and `find /var/log/myapp -name "*.log" -mtime +7 -delete` to prune logs older than 7 days.

**140. How have you used Python (e.g., `boto3`, `requests`, `json`) to automate cloud or DevOps operational tasks?**
Use **`boto3`** / Azure SDK to automate **unused EBS/snapshot cleanup**, tag compliance, and AMI rotation; use **`requests`** and **`json`** to query Jira/Slack/Prometheus APIs for automated incident notifications.

---

### 10. Security, IAM, DR/HA & Real-Time Scenarios (141–150)

**141. What is DevSecOps / Shift-Left Security? Where do you integrate SAST, DAST, SCA, IaC scanning, and container scanning?**
Embed security early in CI/CD: **SAST** (SonarQube/Semgrep) & **SCA** (Snyk/Dependabot) on PRs → **IaC scanning** (**Checkov/tfsec**) before `terraform plan` → **Container scanning** (**Trivy**) before registry push → **DAST** (OWASP ZAP) in QA.

**142. How do you enforce Least Privilege across AWS IAM, Azure RBAC, and Kubernetes RBAC?**
Grant **role-based, scoped permissions** (no `*` wildcards), use **short-lived credentials** (OIDC/Workload Identity/IRSA), enable **IAM Access Analyzer / Entra PIM** (Just-In-Time access), and audit quarterly.

**143. Explain RTO (Recovery Time Objective) vs. RPO (Recovery Point Objective).**
**RTO (Recovery Time Objective)** = maximum acceptable **downtime**; **RPO (Recovery Point Objective)** = maximum acceptable **data loss** (time since last backup/replication).

**144. Compare Disaster Recovery strategies: Backup & Restore, Pilot Light, Warm Standby, and Multi-Site Active-Active.**
**Backup & Restore** (cheapest, hours RTO/RPO) → **Pilot Light** (core DB replicated, compute off) → **Warm Standby** (scaled-down active copy) → **Multi-Site Active-Active** (near-zero RTO/RPO, highest cost).

**145. How do you design and test a High Availability & Disaster Recovery plan for a critical production app?**
Deploy across **Multi-AZs** with **Auto Scaling**, automated cross-region DB backups/replicas, and **Route 53/Traffic Manager** failover. Validate via scheduled **GameDays / chaos drills** to prove RTO/RPO targets.

**146. Walk through a zero-downtime migration you executed (e.g., PCF to OpenShift with F5 canary routing).**
Stand up the target platform (**OpenShift/AKS**) in parallel, replicate/sync data, validate via synthetic tests, and shift production traffic incrementally (**10% → 25% → 50% → 100%**) using **F5/ALB canary routing** while monitoring Golden Signals.

**147. Scenario: A developer says "my app works locally in Docker, but fails in AKS/OpenShift." How do you investigate?**
Check **non-root UID/securityContext** restrictions (especially OpenShift's random UID), **missing ConfigMaps/Secrets**, **CPU/Memory limits (OOMKilled)**, **Liveness/Readiness probe paths**, and **NetworkPolicies/egress**.

**148. Scenario: Production traffic is about to increase 10x for a major event tomorrow. What checklist do you run?**
Verify **HPA/Cluster Autoscaler max limits** & **cloud vCPU quotas**, pre-warm **ALB/CloudFront**, check **DB connection pools & read replicas**, run a **load test**, freeze non-critical deployments, and put **on-call + dashboards** on standby.

**149. Scenario: Your cloud bill jumped 40% this month unexpectedly. How do you find the root cause and optimize costs?**
Open **AWS Cost Explorer / Azure Cost Management**, group by **Service, Region, and Tag** to isolate the spike—common culprits: **NAT Gateway data transfer**, **unattached EBS/disks**, **infinite retry loops/logging spikes**, or **autoscaler runaway**.

**150. Scenario: A critical production outage happens at 2 AM. Walk through your incident response lifecycle from alert to post-mortem (RCA).**
**Acknowledge** alert → **Assess blast radius & Mitigate first** (rollback/failover/scale up to restore service) → **Communicate** status updates → **Investigate root cause** via logs/metrics/traces → **Blameless Post-Mortem (RCA)** with tracked preventive action items.

---

### 11. 50 Main Azure DevOps Interview Questions (151–200)

**151. What is Azure DevOps?**
Microsoft's end-to-end DevOps platform combining **Boards, Repos, Pipelines, Test Plans, and Artifacts** for planning, building, and deploying software.

**152. What is the difference between Azure DevOps Services and Azure DevOps Server?**
**Services** is SaaS (cloud-hosted, auto-updated, Entra ID integrated); **Server** is self-hosted on-premises for strict data-residency compliance.

**153. Compare Classic UI pipelines vs. YAML pipelines in Azure DevOps.**
**YAML** is **Pipeline-as-Code**—versioned in Git, reviewable via PRs, and supports multi-stage CI/CD (recommended); **Classic** is GUI-based and legacy.

**154. How do CI triggers (`trigger:`) work in Azure Pipelines?**
Controls which **branches or paths** automatically start a pipeline on commit (use `paths: include:` in monorepos to avoid unnecessary builds).

**155. How do Pull Request validation triggers (`pr:`) work?**
Runs build/test/security checks automatically on **Pull Requests** before code can merge into `main`.

**156. How do scheduled triggers (`schedules:`) work in Azure Pipelines?**
Uses **cron syntax** (UTC) to run nightly builds, security scans, or Terraform drift detection (`always: true` runs even without code changes).

**157. What are Pipeline Resource Triggers?**
Chains pipelines together—e.g., triggering a **CD deployment pipeline** automatically when an upstream **CI pipeline** completes.

**158. What is the difference between a standard `job` and a `deployment` job?**
Standard **`job`** runs build/test tasks; **`deployment` job** targets an **Azure DevOps Environment**, tracks deployment history, and supports **rolling/canary strategies** and **approval gates**.

**159. What deployment strategies are supported in YAML `deployment` jobs?**
Supports **`runOnce`** (standard), **`rolling`** (batches of VMs), and **`canary`** (incremental traffic shift with `preDeploy`/`deploy`/`routeTraffic` lifecycle hooks).

**160. What is the difference between an Agent Pool and an Agent Queue?**
An **Agent Pool** is organization-scoped (holds the actual VMs/agents); an **Agent Queue** links that pool to a specific **Project**.

**161. What are `demands` in Azure Pipelines Agent Pools?**
Specify capabilities required on a self-hosted agent (e.g., `demands: - java`, `docker`) so the job only runs on compatible machines.

**162. How does Pipeline Caching (`Cache@2`) speed up builds?**
Caches Maven (`.m2`), npm, or pip dependencies between runs using a lockfile hash key—cutting build times by **50%+**.

**163. What is the difference between Build Artifacts and Pipeline Artifacts?**
**Pipeline Artifacts** (`PublishPipelineArtifact@1`) are faster, deduplicated, and the modern standard for passing build outputs between stages.

**164. What are Azure Artifacts and Upstream Sources?**
Hosts private **NuGet, Maven, npm, Python** feeds; **Upstream Sources** cache public packages (npmjs/PyPI) privately for security and reliability.

**165. How does Workload Identity Federation work in Azure DevOps Service Connections?**
Uses **OIDC** to connect Azure Pipelines to Azure (or AWS) **without storing client secrets** that expire—eliminating secret rotation outages.

**166. What is the difference between Runtime Parameters and Variables in Azure Pipelines?**
**Parameters** (`parameters:`) are typed, evaluated at **compile time**, and allow dynamic template expansion/loops; **Variables** (`variables:`) are strings evaluated at **runtime**.

**167. How do you pass variables across Jobs or Stages in Azure Pipelines?**
Set an output variable using `echo "##vso[task.setvariable variable=myVar;isOutput=true]value"` and reference it downstream via **`dependencies`** or **`stageDependencies`**.

**168. How do `condition:` expressions control stage or job execution?**
Control stage/job execution—e.g., `succeeded()`, `failed()`, `always()`, or `and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))`.

**169. What is a Matrix Strategy in Azure Pipelines?**
Runs the same job in parallel across multiple configurations (e.g., Python 3.10, 3.11, 3.12 or Linux/Windows) using `strategy: matrix:`.

**170. How do Parallelism and Paid Parallel Jobs work?**
Controls how many jobs execute simultaneously; **Microsoft-hosted** and **self-hosted** pools have separate parallel job quotas.

**171. What are Environments in Azure DevOps?**
Logical deployment targets (`Dev`, `QA`, `Prod`) that group K8s namespaces/VMs, provide **traceability** (which commit/work item is live), and enforce **Approvals & Checks**.

**172. What is the Exclusive Lock check in Azure DevOps Environments?**
Prevents two pipeline runs from deploying to the same **Environment** (e.g., `Prod`) simultaneously, avoiding race conditions.

**173. What is the Branch Control check?**
Restricts an **Environment** or **Service Connection** so only pipelines running from **`refs/heads/main`** or `refs/tags/*` can deploy to Production.

**174. How does the Invoke REST API / Azure Function check work?**
Automated **pre-deployment gate** that queries an external system (e.g., ServiceNow change ticket approval or Dynatrace health) before proceeding.

**175. What are the types of YAML Templates in Azure Pipelines?**
**Stage, Job, Step, and Variable templates** for reuse; **`extends` templates** enforce mandatory security/compliance steps that dev teams cannot bypass.

**176. What is the Required Template check?**
Configured on a **Prod Service Connection** to guarantee that a pipeline can only deploy if it **`extends`** an approved central security template.

**177. How do you secure secrets in Azure Pipelines?**
Mark variables as **Secret** (masked in logs), link **Azure Key Vault** via Variable Groups, and never echo secrets into scripts or artifacts.

**178. What is the variable precedence order in Azure Pipelines?**
Queue-time overrides → Job-level → Stage-level → Pipeline-level → Variable Groups.

**179. What Branch Policies do you enforce in Azure Repos?**
Enforce **minimum reviewers**, **linked work items**, **comment resolution**, **build validation**, and **merge type** (e.g., Squash merge) on `main`.

**180. Why use Squash Merge instead of a standard Merge Commit?**
**Squash Merge** condenses all feature branch commits into **one clean commit** on `main`—making history readable and rollbacks trivial.

**181. Why are Azure Repos Branch Policies better than local Git Hooks?**
Policies are **server-side** and cannot be bypassed (`--no-verify`), making them essential for enterprise governance.

**182. Explain the Azure Boards Work Item hierarchy and Git traceability.**
**Epic → Feature → User Story / PBI → Task / Bug**, linked directly to Git commits and PRs via `#<WorkItemID>` for end-to-end **traceability**.

**183. How do you integrate SonarQube into an Azure Pipeline?**
Use `SonarQubePrepare` → Build/Test → `SonarQubeAnalyze` → `SonarQubePublish` (breaks the build if the **Quality Gate** fails).

**184. How do you build and push a Docker image to ACR in Azure Pipelines?**
Use `Docker@2` task with `command: buildAndPush`, tagging with `$(Build.BuildId)` (immutable) and referencing an **ACR Service Connection**.

**185. How do you deploy to AKS from Azure Pipelines?**
Use `HelmDeploy@0` or `KubernetesManifest@1` tasks with an **AKS Environment / Service Connection**, or update a GitOps repo for **ArgoCD**.

**186. How do you run Terraform inside Azure Pipelines?**
Use the `TerraformTaskV4` extension (or CLI) with an **Azure Storage Account backend**, running `plan` on PRs and `apply` after a **Prod Environment approval gate**.

**187. What are Container Jobs (`container:`) in Azure Pipelines?**
Runs pipeline steps inside a specific **Docker image** (e.g., `ubuntu:22.04` or a custom tools image) so every build has identical dependencies.

**188. What are Service Containers (`services:`) in Azure Pipelines?**
Spins up sidecar containers (e.g., **PostgreSQL, Redis**) during a job for fast **integration testing** in CI.

**189. How do you run auto-scaling Self-Hosted Agents on AKS using KEDA?**
Deploy Azure Pipelines agents as **Kubernetes pods** scaled dynamically from **0 to N** using **KEDA** (`azure-pipelines` scaler)—combining private VNet access with zero idle cost.

**190. How do you maintain and secure Self-Hosted Agent Pools?**
Keep self-hosted agents patched, enable **auto-update**, clean `_work` directories regularly to prevent disk-full failures, and isolate Prod vs. Non-Prod agent pools.

**191. How do Retention Policies work in Azure Pipelines?**
Automatically purge old pipeline runs, logs, and artifacts after X days (e.g., 30 days) while **retaining releases** deployed to Production for audit compliance.

**192. How do you manage RBAC and Security Groups in Azure DevOps?**
Manage access via **Project Administrators, Contributors, Readers**, and custom groups mapped to **Microsoft Entra ID security groups**.

**193. Why should you prefer Managed Identities over Personal Access Tokens (PATs)?**
**PATs** are user-tied and expire (security risk); always prefer **Managed Identities / Workload Identity Federation** for automation.

**194. What is Microsoft Defender for DevOps / GitHub Advanced Security (GHAS) for Azure DevOps?**
Scans Azure Repos for **leaked secrets** (with push protection), **vulnerable dependencies (SCA)**, and **CodeQL SAST** findings.

**195. How is the Azure DevOps CLI (`az devops`) used?**
Automates org management—creating repos, branch policies, pipelines, and variable groups via scripts or Terraform (`azuredevops` provider).

**196. How do you debug a failing Azure Pipeline?**
Enable **`System.Debug = true`** for verbose logs, inspect the exact failing task, check **agent pool connectivity/disk space**, and verify **Service Connection permissions**.

**197. How do you handle Monorepos in Azure Pipelines?**
Use **`paths: include:`** in `trigger:` and `pr:` so only the modified microservice's pipeline runs on a commit.

**198. How do you perform Blue/Green or Canary deployments on Azure App Service?**
Deploy to a **Deployment Slot** (e.g., `staging`), run smoke tests, then execute **`AzureAppServiceManage` Slot Swap** for zero-downtime cutover.

**199. How does Audit Logging work in Azure DevOps?**
Streams org-level events (permission changes, pipeline edits, PAT creation) to **Azure Monitor / Splunk / Sentinel** for SOC compliance.

**200. Compare Azure DevOps vs. GitHub Actions.**
**Azure DevOps** excels at enterprise **Boards, Artifacts, multi-stage approvals, and tight Azure integration**; **GitHub Actions** excels at **open-source ecosystem, marketplace actions, and native GitHub security**.