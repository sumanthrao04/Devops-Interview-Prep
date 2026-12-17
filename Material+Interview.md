Here are **150 Technical Round 1 interview questions** tailored to your Material+ JD, your interviewer’s hands-on stack (AWS, EKS, ECS, Terraform, Jenkins, Helm, ArgoCD, ELK, Ansible), and your own background (OpenShift, Azure, 3-tier AWS).

---

### 1. Kubernetes, AKS, EKS & OpenShift (1–25)

1. Walk through the Kubernetes control plane and worker node components and how they interact when you run `kubectl apply`.
2. How does your Red Hat OpenShift experience translate to Azure Kubernetes Service (AKS) and Amazon EKS?
3. What is the difference between a Deployment, StatefulSet, DaemonSet, and Job?
4. Explain the difference between ClusterIP, NodePort, LoadBalancer, and Ingress.
5. How does an Ingress Controller (like NGINX, AGIC on AKS, or AWS ALB Ingress Controller) route traffic to pods?
6. Explain `startupProbe`, `readinessProbe`, and `livenessProbe`—when would you use each for a Java/Spring Boot app?
7. A pod is stuck in `CrashLoopBackOff`. Walk through your exact troubleshooting steps.
8. A pod is killed with `OOMKilled` (Exit Code 137). How do you diagnose and fix it, especially for JVM workloads?
9. What causes `ImagePullBackOff` and how do you resolve it on AKS (ACR) or EKS (ECR)?
10. A pod is stuck in `Pending` state. What are the top 5 reasons and how do you check them?
11. Explain CPU and memory `requests` vs. `limits` and Kubernetes QoS classes (Guaranteed, Burstable, BestEffort).
12. How do Horizontal Pod Autoscaler (HPA), Vertical Pod Autoscaler (VPA), and Cluster Autoscaler work together?
13. What are Taints, Tolerations, Node Affinity, and Pod Anti-Affinity? Give a real-world use case.
14. Explain Pod Disruption Budgets (PDB) and why they matter during cluster upgrades.
15. How do ConfigMaps and Secrets work? How do you handle secret rotation and external secret managers (Azure Key Vault / AWS Secrets Manager)?
16. Explain Kubernetes RBAC: Role vs. ClusterRole, and RoleBinding vs. ClusterRoleBinding.
17. What are NetworkPolicies in Kubernetes, and how do you implement default-deny?
18. On **AKS**, what is the difference between **System Node Pools** and **User Node Pools**?
19. On **AKS**, compare **Azure CNI** vs. **Kubenet** networking.
20. How does **Azure Workload Identity** (AKS) or **IRSA** (EKS) allow pods to access cloud resources without static credentials?
21. How do you perform a zero-downtime Kubernetes cluster upgrade on AKS or EKS?
22. Explain `kubectl drain`, `kubectl cordon`, and `kubectl uncordon`.
23. What happens internally during a graceful pod termination (`SIGTERM`, `preStop` hook, `terminationGracePeriodSeconds`, `SIGKILL`)?
24. How do PersistentVolumes (PV), PersistentVolumeClaims (PVC), and StorageClasses work for stateful apps?
25. A Service is up, pods are `Running`, but requests return `503` or time out. How do you debug the networking path?

---

### 2. Helm Charts & ArgoCD / GitOps (26–40)

26. What problem does Helm solve compared to managing raw Kubernetes YAML manifests?
27. Explain the directory structure of a Helm chart (`Chart.yaml`, `values.yaml`, `templates/`, `charts/`).
28. How do you deploy the same Helm chart across Dev, QA, and Prod with different configurations?
29. What is the difference between `helm install`, `helm upgrade`, and `helm upgrade --install`?
30. How do you roll back a failed Helm release, and how do you check release history?
31. What are Helm hooks (e.g., `pre-install`, `post-upgrade`) and when would you use them?
32. How do you debug or dry-run a Helm chart before applying it to a cluster (`helm template`, `helm lint`, `--dry-run --debug`)?
33. Explain the core principles of GitOps and how it differs from traditional push-based CI/CD.
34. How does **ArgoCD** work? Explain its main components (API Server, Repo Server, Application Controller).
35. In ArgoCD, what does `OutOfSync` mean, and how do you handle configuration drift?
36. What is the difference between **Auto-Sync**, **Self-Heal**, and **Prune** in ArgoCD?
37. How do you manage 20+ microservices in ArgoCD (e.g., **App of Apps** pattern or **ApplicationSets**)?
38. How does ArgoCD integrate with Helm charts or Kustomize?
39. How do you handle secrets safely in a GitOps workflow (Sealed Secrets, External Secrets Operator, SOPS)?
40. What happens if someone manually runs `kubectl edit` on a deployment managed by ArgoCD?

---

### 3. Docker & Containerization (41–50)

41. What is the difference between a Docker image, a container, and a virtual machine?
42. Explain `CMD` vs. `ENTRYPOINT`, and `COPY` vs. `ADD` in a Dockerfile.
43. How do multi-stage Docker builds work, and why are they important for Java/Spring Boot or Node.js apps?
44. How do you optimize a Dockerfile to reduce image size and speed up build caching?
45. How do you secure Docker containers (non-root user, distroless/alpine base images, image scanning with Trivy)?
46. Explain Docker networking modes: `bridge`, `host`, `none`, and `overlay`.
47. What is the difference between Docker Volumes, Bind Mounts, and `tmpfs`?
48. How do you troubleshoot a container that exits immediately after starting?
49. Why should Docker images be immutable across Dev, QA, and Prod?
50. How do container cgroups and namespaces provide isolation on Linux?

---

### 4. Terraform & Infrastructure as Code (51–70)

51. Explain the Terraform workflow: `init`, `validate`, `plan`, `apply`, and `destroy`.
52. What is the Terraform state file (`terraform.tfstate`), and why should it never be committed to Git?
53. How do you configure remote state and state locking on AWS (S3) and Azure (Azure Storage Account Blob)?
54. What happens if a Terraform apply fails halfway through? How do you recover?
55. How do you resolve a stuck Terraform state lock (`terraform force-unlock`) safely?
56. Explain Terraform Modules and how you structure a repo for Dev, QA, and Prod environments.
57. Compare Terraform Workspaces vs. separate environment directories/state files—which do you prefer and why?
58. What is the difference between `count` and `for_each` in Terraform? Why is `for_each` safer for lists of resources?
59. Explain Terraform `lifecycle` blocks: `create_before_destroy`, `prevent_destroy`, and `ignore_changes`.
60. Give a real example of where `create_before_destroy` or `ignore_changes` saved you in production.
61. What is Terraform drift, how do you detect it, and how do you remediate it?
62. How do you import an existing manually created cloud resource into Terraform (`terraform import` / `import` block)?
63. How do you refactor or rename a resource in Terraform without destroying it (`moved` block / `terraform state mv`)?
64. What is the difference between a `data` source and a `resource` block?
65. Explain `locals`, `variables`, `.tfvars`, and `outputs` in Terraform.
66. How do you handle sensitive values (like DB passwords) in Terraform so they aren't leaked in logs or code?
67. What is `terraform taint` (and its modern replacement `terraform apply -replace`)?
68. How do you run Terraform safely inside a CI/CD pipeline (Jenkins / Azure DevOps)?
69. How do you handle Terraform provider and module version pinning?
70. Compare Terraform vs. CloudFormation / Bicep vs. Ansible—when do you use each?

---

### 5. AWS Core, Networking & Services (71–90)

71. Walk through your 3-tier AWS architecture (VPC, Subnets, IGW, NAT Gateway, ALB, EC2 ASG, Multi-AZ RDS).
72. What is the difference between a Public Subnet and a Private Subnet in AWS?
73. How do you design CIDR blocks across multiple VPCs (e.g., `10.0.0.0/16` vs. `10.1.0.0/16`)? How many IPs does AWS reserve per subnet?
74. Compare **Security Groups** (stateful) vs. **Network ACLs** (stateless).
75. Why do you chain Security Groups (ALB SG → App SG → RDS SG) instead of using IP addresses?
76. Compare **NAT Gateway** vs. **Internet Gateway** vs. **VPC Endpoints (Gateway & Interface)**.
77. Compare **ALB** (Layer 7), **NLB** (Layer 4), and **CloudFront**.
78. How do you host a React.js frontend securely on S3 + CloudFront using **Origin Access Control (OAC)**?
79. After deploying a new React build to S3, users still see the old UI. Why, and how do you fix it in CI/CD?
80. Explain **Amazon ECS** (Task Definitions, Services, Clusters) and **EC2 vs. Fargate** launch types.
81. Compare **Amazon ECS** vs. **Amazon EKS**—when would you choose one over the other?
82. How does **RDS Multi-AZ** failover work compared to **RDS Read Replicas**?
83. What is **Aurora Serverless**, and when is it a good fit for microservices?
84. Explain **Auto Scaling Group (ASG)** Launch Templates, Target Tracking policies, and **ASG Instance Refresh**.
85. How do you connect to a private EC2 instance without a bastion host or open SSH port 22 (**SSM Session Manager**)?
86. Explain **VPC Peering** vs. **AWS Transit Gateway**.
87. Explain **Route 53** routing policies (Simple, Weighted, Latency, Failover, Geolocation) and Alias vs. CNAME records.
88. Explain **IAM Users, Groups, Roles, and Policies**—how does cross-account IAM Role assumption (`sts:AssumeRole`) work?
89. How do you secure data at rest and in transit on AWS (KMS, ACM, S3 bucket policies)?
90. Users report `502 Bad Gateway` or `504 Gateway Timeout` from an AWS ALB. How do you troubleshoot?

---

### 6. Microsoft Azure & Azure DevOps (91–105)

91. Map core AWS services to Azure equivalents (VPC → VNet, SG → NSG, IAM → Entra ID/RBAC, S3 → Blob Storage, Secrets Manager → Key Vault, EKS → AKS).
92. Explain **Azure Resource Groups**, **Subscriptions**, and **Management Groups**.
93. How do **Azure VNets**, **Subnets**, **NSGs**, and **Application Security Groups (ASGs)** work?
94. Explain **Azure Private Endpoints** vs. **Service Endpoints**.
95. How do you manage secrets in **Azure Key Vault** and integrate them with AKS or Azure Pipelines?
96. Explain **Azure RBAC** vs. **Azure Policy**—give an example of each.
97. What are **Managed Identities** (System-Assigned vs. User-Assigned) in Azure?
98. Explain **Azure DevOps** core components: Repos, Pipelines, Boards, Artifacts, and Test Plans.
99. Explain the structure of a multi-stage `azure-pipelines.yml` (Stages, Jobs, Steps, Tasks).
100. What is the difference between **Microsoft-hosted** and **Self-hosted** Agent Pools in Azure DevOps?
101. How do **Service Connections** and **Variable Groups** work in Azure DevOps?
102. How do you implement **Approvals and Checks** (manual gates) before deploying to Production in Azure DevOps Environments?
103. How do you share reusable pipeline logic across multiple repos in Azure DevOps (**YAML Templates**)?
104. How do you attach **Azure Container Registry (ACR)** to **AKS** securely?
105. How do you monitor and optimize cloud costs in Azure (Cost Management, Budgets, Advisor, Tagging)?

---

### 7. CI/CD Pipelines (Jenkins, CodePipeline, Git) (106–120)

106. Explain the difference between **Declarative** and **Scripted** Jenkinsfiles.
107. How do you structure a Jenkins pipeline for a Java/Spring Boot or Node.js microservice (Build → Test → SonarQube → Docker/Trivy → Deploy)?
108. What are **Jenkins Shared Libraries**, and why do teams use them?
109. How do you scale Jenkins builds (Controller/Agent architecture, dynamic Kubernetes/Docker agents)?
110. How do you manage credentials securely in Jenkins (Credentials Binding, IAM Roles, Vault)?
111. Explain **AWS CodePipeline**, **CodeBuild**, and **CodeDeploy**—how do they work together?
112. Compare **Rolling**, **Blue/Green**, and **Canary** deployment strategies.
113. How do you implement automated rollbacks if post-deployment health checks fail?
114. Explain **GitFlow** vs. **Trunk-Based Development**.
115. What is the difference between `git merge`, `git rebase`, and `git cherry-pick`?
116. What is the difference between `git reset` (`--soft`, `--mixed`, `--hard`) and `git revert`?
117. You accidentally committed a secret/password to a Git repo. What steps do you take to fix it?
118. How do you handle merge conflicts and enforce branch protection rules (PR reviews, status checks)?
119. A Jenkins pipeline suddenly fails during the build or deploy stage right before a release. Walk through how you debug it.
120. How do you decide whether a fix belongs in the **Docker image**, the **Kubernetes manifest/Helm chart**, or the **CI/CD pipeline**?

---

### 8. Monitoring, Logging & Observability (121–130)

121. Explain the three pillars of observability: **Metrics, Logs, and Traces**.
122. What are the **Four Golden Signals** of monitoring (Latency, Traffic, Errors, Saturation)?
123. Explain the **ELK / EFK stack** (Elasticsearch, Logstash/Fluentd, Kibana) and how logs flow from pods to Kibana.
124. How do you collect logs from Kubernetes pods (DaemonSet log shipper like Fluent Bit/Filebeat vs. sidecar)?
125. How do **Prometheus** (pull-based scraping, PromQL, Alertmanager) and **Grafana** work together?
126. Compare **AWS CloudWatch** (Logs, Metrics, Alarms, Container Insights) with **Azure Monitor / Application Insights**.
127. How did you use **Dynatrace** and **Splunk** in production for anomaly detection and root-cause analysis?
128. How do you prevent **alert fatigue** while ensuring critical production outages are caught immediately?
129. What is the difference between **SLI, SLO, and SLA**?
130. Application latency suddenly spikes in production, but CPU and memory look normal. Where do you look next?

---

### 9. Linux, Networking, Ansible & Scripting (131–140)

131. A Linux server has 100% disk usage (`df -h`), or says "No space left on device" even though `df -h` shows free space. How do you debug (`du -sh`, `df -i` inodes, `lsof +L1` deleted open files)?
132. How do you troubleshoot high CPU or memory usage on a Linux server (`top`, `htop`, `ps`, `free -m`, `vmstat`, `iostat`)?
133. How do you check which process is listening on a specific port (`ss -tulnp`, `netstat`, `lsof -i :8080`)?
134. Explain the difference between `TCP` and `UDP`, and walk through the **TCP 3-way handshake**.
135. Explain what happens step-by-step when you type `[https://app.example.com](https://app.example.com)` in a browser (DNS, TCP, TLS handshake, HTTP).
136. How do you troubleshoot DNS or connectivity issues from a Linux box (`dig`, `nslookup`, `curl -v`, `nc -zv`, `traceroute`)?
137. Explain **systemd** (`systemctl status/restart`, `journalctl -u <service>`), file permissions (`chmod`, `chown`), and `cron` jobs.
138. How does **Ansible** work (agentless, SSH, Inventory, Playbooks, Roles, Handlers, Vault)? What is **idempotency**?
139. Write or explain a **Bash** script to check if a service/URL is healthy, restart it if down, and clean up logs older than 7 days.
140. How have you used **Python** (e.g., `boto3`, `requests`, `json`) to automate cloud or DevOps operational tasks?

---

### 10. Security, IAM, DR/HA & Real-Time Scenarios (141–150)

141. What is **DevSecOps / Shift-Left Security**? Where do you integrate SAST, DAST, SCA, IaC scanning (tfsec/Checkov), and container scanning (Trivy)?
142. How do you enforce **Least Privilege** across AWS IAM, Azure RBAC, and Kubernetes RBAC?
143. Explain **RTO (Recovery Time Objective)** vs. **RPO (Recovery Point Objective)**.
144. Compare Disaster Recovery strategies: **Backup & Restore**, **Pilot Light**, **Warm Standby**, and **Multi-Site Active-Active**.
145. How do you design and test a **High Availability & Disaster Recovery** plan for a critical production app?
146. Walk through a **zero-downtime migration** you executed (e.g., PCF to OpenShift with F5 canary routing).
147. **Scenario:** A developer says "my app works locally in Docker, but fails in AKS/OpenShift." How do you investigate?
148. **Scenario:** Production traffic is about to increase 10x for a major event tomorrow. What checklist do you run?
149. **Scenario:** Your cloud bill jumped 40% this month unexpectedly. How do you find the root cause and optimize costs?
150. **Scenario:** A critical production outage happens at 2 AM. Walk through your incident response lifecycle from alert to post-mortem (RCA).
