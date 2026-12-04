# Azure Cloud and DevOps Interview Questions

**Target level:** Cloud Engineer / DevOps Engineer with about 5 years of experience  
**Question count:** 350 — Azure (200), CI/CD (50), Terraform (50), Kubernetes (50)

Use these as practice prompts. For five-year roles, prepare to explain trade-offs, operational steps, failure handling, security controls, and a real example from your work—not only definitions.

## 1. Azure Cloud — 200 Questions

### Azure fundamentals and architecture

1. What is the difference between an Azure region, availability zone, and region pair?
2. What are management groups, subscriptions, resource groups, and resources, and how do they relate?
3. What happens when you move a resource to another resource group or subscription?
4. How do Azure Resource Manager (ARM) and the Azure Resource Manager control plane work?
5. What is the difference between the control plane and data plane in Azure?
6. What are Azure Resource Providers, and how do you register one?
7. How do Azure tags help with governance, cost allocation, and automation?
8. What is the Azure Well-Architected Framework, and how do its pillars affect a design?
9. How would you choose between a PaaS service, a container platform, and virtual machines?
10. What are Azure availability sets, and when would you use them?
11. What is an availability zone, and what design changes are needed to use one effectively?
12. How do Azure service SLAs work, and how do you calculate a composite SLA?
13. What are Azure quotas and service limits, and how do you handle a capacity constraint?
14. What is the difference between Azure Policy and Azure RBAC?
15. What is the difference between Azure Blueprints and current governance approaches such as Policy and templates?
16. What are resource locks, and what risks do they prevent?
17. How do Azure Resource Manager templates differ from Bicep?
18. What is a deployment stack, and how can it help manage infrastructure lifecycle?
19. What is the Azure Cloud Adoption Framework, and how does it guide a migration?
20. How would you organize subscriptions for multiple teams and environments?

### Identity and access management

21. What is Microsoft Entra ID, formerly Azure Active Directory?
22. How does Azure RBAC evaluate role assignments at different scopes?
23. What is the difference between an Azure role, an Entra role, and a resource policy?
24. What are built-in roles, and when would you create a custom role?
25. What is a managed identity, and how does system-assigned differ from user-assigned?
26. How would an application running in Azure authenticate to Key Vault without a stored password?
27. What are service principals, and how do they differ from managed identities?
28. What are workload identity federation and OIDC, and how can they be used in CI/CD?
29. How do conditional access policies improve identity security?
30. What is Privileged Identity Management (PIM), and how do just-in-time role activations work?
31. How would you implement least privilege for a DevOps team?
32. How do you investigate an unexpected access denied error in Azure?
33. What are access reviews, and how do they help remove stale permissions?
34. What are Entra ID security groups and dynamic groups used for?
35. How do Azure RBAC and Kubernetes RBAC differ in AKS?
36. How do you grant a workload access to a storage account using Entra ID?
37. What is a service principal credential, and how should its secrets or certificates be rotated?
38. What is passwordless authentication, and what are common methods for administrators?
39. How do sign-in logs and audit logs help with identity investigations?
40. How would you separate human access from application access in production?

### Networking

41. What is an Azure Virtual Network (VNet), and what is a subnet?
42. What is VNet peering, and what are its limitations?
43. How does transitive routing work—or not work—between peered VNets?
44. What is an Azure Virtual WAN, and when would you use it?
45. What is a Network Security Group (NSG), and how are its rules evaluated?
46. What is an Application Security Group (ASG), and how can it simplify NSG rules?
47. What is the difference between an NSG and Azure Firewall?
48. How do user-defined routes (UDRs) affect traffic flow?
49. How would you force outbound traffic through a firewall or network virtual appliance?
50. What is Azure NAT Gateway, and how is it different from a public IP on a VM?
51. What is the difference between a public IP, private IP, and service endpoint?
52. What is a Private Endpoint, and how does private DNS resolution work with it?
53. What is a service endpoint, and how is it different from a Private Endpoint?
54. What is Azure Private Link, and which connectivity problem does it solve?
55. How would you troubleshoot a VM that cannot reach a storage account?
56. How do Azure DNS private zones work across peered VNets?
57. How do custom DNS servers affect name resolution in a VNet?
58. What are Azure Load Balancer and Application Gateway, and how do their use cases differ?
59. What is the difference between Application Gateway and Azure Front Door?
60. What is a Web Application Firewall (WAF), and where can it be deployed in Azure?
61. How does Azure Traffic Manager route requests, and how is it different from Front Door?
62. What is a health probe, and how does it affect load balancing?
63. How would you design hub-and-spoke networking for several application teams?
64. What are ExpressRoute and site-to-site VPN, and when would you use each?
65. How do you troubleshoot asymmetric routing in a hub-and-spoke network?
66. How do Network Watcher tools such as Connection Troubleshoot and IP flow verify help?
67. What is an Azure DDoS Protection plan, and when is it needed?
68. How do you design subnet address spaces to avoid future overlap?
69. What are the implications of changing a subnet's address range?
70. How would you securely expose an internal application to external users?

### Compute and application hosting

71. How do Azure Virtual Machines, Virtual Machine Scale Sets, and App Service differ?
72. What is a VM Scale Set, and how does autoscaling work?
73. How do availability sets differ from zones for virtual machines?
74. What is a VM image, and how do you create and maintain a golden image?
75. How do managed disks differ from unmanaged disks?
76. What are the main Azure managed disk performance tiers?
77. How do you resize a VM, and what downtime or compatibility factors should you consider?
78. What is Azure App Service, and when would you choose it over AKS?
79. What is an App Service Plan, and how does it affect cost and scaling?
80. How do deployment slots work in App Service?
81. How would you implement a zero-downtime App Service deployment?
82. What are App Service access restrictions and private endpoints?
83. How do Azure Functions consumption and premium plans differ?
84. What are triggers and bindings in Azure Functions?
85. How would you design an event-driven solution with Functions and Service Bus?
86. What is Azure Container Apps, and how does it differ from AKS?
87. What is Azure Container Instances, and what workloads suit it?
88. What is Azure Batch, and what kind of jobs is it designed for?
89. What is Azure Virtual Desktop, and what are its major components?
90. How do you patch and maintain a fleet of Azure VMs?

### Storage and data services

91. What are the main Azure Storage services and their typical use cases?
92. What is the difference between Blob Storage, Files, Queue Storage, and Table Storage?
93. What are hot, cool, cold, and archive blob access tiers?
94. What are LRS, ZRS, GRS, RA-GRS, GZRS, and RA-GZRS?
95. How do you choose a storage redundancy option for a workload?
96. What is a Shared Access Signature (SAS), and how do you limit its exposure?
97. How does Azure Storage authentication with Entra ID compare with account keys?
98. How would you rotate storage account keys without service disruption?
99. What are blob versioning, soft delete, and point-in-time restore?
100. How do lifecycle management policies reduce storage costs?
101. What are immutable blobs and legal holds used for?
102. How do you securely connect an application to Azure Files?
103. What is Azure Data Lake Storage Gen2, and how does hierarchical namespace help?
104. What are Azure SQL Database, SQL Managed Instance, and SQL Server on a VM?
105. How do SQL failover groups and geo-replication support recovery?
106. What is Azure Cosmos DB, and what do its consistency levels mean?
107. How do partition keys affect Cosmos DB performance and cost?
108. What is Azure Cache for Redis, and what are common cache invalidation challenges?
109. How do you back up and restore an Azure SQL database?
110. What are Azure Service Bus queues and topics, and when do you use each?

### Containers and AKS

111. What is Azure Kubernetes Service (AKS), and what does Azure manage for you?
112. How do AKS system node pools differ from user node pools?
113. How do you upgrade an AKS cluster while keeping workloads available?
114. What is the AKS control plane SLA, and what does it cover?
115. How do you expose an AKS application using a LoadBalancer service or ingress controller?
116. How does Azure CNI differ from kubenet networking?
117. What are Azure CNI Overlay and pod address ranges?
118. How do you give AKS workloads access to Azure resources using workload identity?
119. What are the options for storing and pulling container images in Azure?
120. How do you secure an AKS cluster and its node pools?
121. How do cluster autoscaler and horizontal pod autoscaler differ?
122. How would you troubleshoot a pod in AKS that cannot pull an image from ACR?
123. How do you configure secrets and certificates for AKS workloads?
124. What are AKS network policies, and what do they control?
125. How would you handle persistent storage for stateful workloads in AKS?

### Security, governance, and compliance

126. What is Microsoft Defender for Cloud, and how do security recommendations work?
127. What are Azure security benchmarks, and how can you track compliance?
128. How do Azure Policy initiatives differ from individual policy definitions?
129. How would you enforce required tags and allowed regions across subscriptions?
130. What is a deny effect in Azure Policy, and what can it block?
131. What is Azure Key Vault, and what data can it protect?
132. What are Key Vault access policies versus Azure RBAC permission models?
133. How do Key Vault soft delete and purge protection work?
134. How do you handle Key Vault throttling or transient errors in an application?
135. What are customer-managed keys, and when would you use them?
136. How do you secure secrets in a CI/CD pipeline that deploys to Azure?
137. What is Microsoft Sentinel, and how does it use analytics rules and playbooks?
138. What Azure logs should be enabled for an important production workload?
139. How do you prevent accidental public exposure of storage and databases?
140. What is Azure Bastion, and how does it reduce VM management exposure?
141. How do Azure Firewall threat intelligence and application rules work?
142. What is a private cluster in AKS, and what operational considerations does it introduce?
143. How would you respond to a leaked service principal secret?
144. How do you manage certificates for applications hosted in Azure?
145. How would you audit and reduce standing privileged access?

### Monitoring, operations, and cost

146. What are Azure Monitor, Log Analytics, and Application Insights?
147. What is the difference between metrics, logs, traces, and events?
148. How do you write and run a Kusto Query Language (KQL) query?
149. What are diagnostic settings, and where can they send resource logs?
150. How do Azure Monitor alerts differ for metrics and logs?
151. What are action groups, and how do you avoid noisy alerting?
152. How would you build an end-to-end view of a request across services?
153. How do you troubleshoot high CPU or memory use on an Azure VM?
154. What is Application Insights availability monitoring?
155. How do you set up alerts for Azure service health and planned maintenance?
156. How do you identify which Azure resource is driving a cost increase?
157. What are Azure Cost Management budgets, alerts, and exports?
158. How do reservations and savings plans affect Azure compute costs?
159. How do you reduce costs for nonproduction environments?
160. What is the Azure Advisor, and how do you evaluate its recommendations?
161. What does an Azure resource lock protect, and what does it not protect?
162. How do you automate operational runbooks for recurring Azure tasks?
163. What is Azure Automation, and when might you use it?
164. How do you maintain an inventory of cloud resources and ownership?
165. How would you set SLOs and alert thresholds for a production service?

### Backup, disaster recovery, and migration

166. What is an Azure Recovery Services vault, and what can it protect?
167. What are recovery point objective (RPO) and recovery time objective (RTO)?
168. How do Azure Site Recovery and Azure Backup differ?
169. How would you design disaster recovery for a multi-tier application?
170. What is a planned failover versus an unplanned failover?
171. How often should a disaster recovery plan be tested, and what evidence should be captured?
172. How do you protect Azure Backup recovery points from deletion or ransomware?
173. What are Azure Migrate and its main assessment capabilities?
174. How would you migrate a VM-based application to Azure with minimal downtime?
175. What are common causes of a failed Azure Site Recovery test failover?
176. How do you fail back after a disaster recovery event?
177. How would you recover an accidentally deleted Azure resource?
178. What is the difference between backup, replication, and high availability?
179. How do you validate application consistency after restoring a database?
180. What should a runbook contain for a regional outage?

### Practical and scenario-based Azure questions

181. A VM is running but users cannot connect over SSH or RDP. How do you troubleshoot it?
182. An application can resolve a hostname but cannot connect to the service. What do you check?
183. A deployment succeeds but the app returns HTTP 502. How do you isolate the cause?
184. A private endpoint works from one VNet but not another. What would you investigate?
185. An App Service cannot access Key Vault after a deployment. How do you diagnose it?
186. A storage account is unexpectedly reachable from the public internet. How do you contain and fix it?
187. A database is slow after a release. Which Azure metrics and application signals do you review?
188. A production workload needs regional resiliency. What requirements do you clarify before designing it?
189. Your team receives an unexpected Azure bill increase. How do you investigate and prevent recurrence?
190. A VM Scale Set does not add instances during a traffic spike. What would you check?
191. An AKS workload is restarting repeatedly after a node image upgrade. How do you troubleshoot it?
192. A pipeline can deploy to development but not production. How do you investigate identity and permissions?
193. A user has Contributor but cannot perform a particular action. What could explain this?
194. A production resource must not be deleted by mistake. What layers of protection do you apply?
195. A workload needs outbound internet access but no inbound public exposure. How would you design networking?
196. You need to move a service from a public endpoint to private connectivity. What migration steps do you plan?
197. A region-wide outage occurs. What should your team do in the first hour?
198. You discover an expired certificate is causing outages. How do you restore service and prevent recurrence?
199. A business asks for 99.99% availability. What architecture questions and trade-offs do you discuss?
200. Describe a difficult Azure production incident you handled, your role, the diagnosis, mitigation, and lessons learned.

## 2. CI/CD: GitHub Actions and Azure DevOps — 50 Questions

1. What are the main stages in a CI/CD pipeline, and what should each stage verify?
2. How do continuous integration, continuous delivery, and continuous deployment differ?
3. How do GitHub Actions workflows, jobs, steps, and actions relate?
4. What are GitHub Actions runners, and when would you use self-hosted runners?
5. How do GitHub Actions triggers work, and how would you run a workflow on pull requests and releases?
6. What is a GitHub Actions matrix strategy, and when is it useful?
7. How do you pass data between jobs using outputs and artifacts?
8. How should secrets be stored and accessed in GitHub Actions?
9. What is the difference between GitHub Actions secrets, variables, and environments?
10. How do GitHub deployment environments and required reviewers protect production deployments?
11. How do you authenticate GitHub Actions to Azure using OIDC workload identity federation?
12. Why is OIDC preferable to a long-lived service principal secret in a pipeline?
13. How do you pin third-party GitHub Actions to a secure version?
14. What are reusable workflows and composite actions, and when would you use them?
15. How do you prevent two deployments from racing for the same environment?
16. How would you implement approval gates in GitHub Actions?
17. How do you build and publish a container image from GitHub Actions to ACR?
18. How do you cache dependencies safely in a CI pipeline?
19. What is the difference between an artifact and a cache in GitHub Actions?
20. How do you debug a failing GitHub Actions workflow?
21. What are Azure DevOps organizations, projects, repositories, and pipelines?
22. How do YAML pipelines differ from classic pipelines in Azure DevOps?
23. What are stages, jobs, steps, and deployment jobs in Azure Pipelines?
24. How do Azure DevOps variable groups work, and how do you protect their secrets?
25. How do Azure DevOps service connections authenticate to Azure?
26. How do you use workload identity federation for an Azure DevOps service connection?
27. What are environments, checks, and approvals in Azure DevOps?
28. How do deployment groups and agent pools differ?
29. What are Microsoft-hosted and self-hosted agents, and how do you choose?
30. How do pipeline artifacts differ from build artifacts and pipeline caches?
31. How would you implement multi-stage promotion from dev to test to production?
32. How do you implement blue-green or canary deployment in Azure DevOps?
33. How do you roll back a failed deployment safely?
34. What are branch policies, and how do they support release quality?
35. How would you prevent secrets from appearing in pipeline logs?
36. How do you handle database schema changes in a CI/CD pipeline?
37. How do you scan source code, dependencies, and container images in a pipeline?
38. What is a software bill of materials (SBOM), and where would you generate it?
39. How do you make pipeline builds reproducible?
40. How do you prevent untrusted pull requests from accessing secrets?
41. How do you design pipeline permissions using least privilege?
42. What is a release artifact, and why should the same artifact be promoted across environments?
43. How do you version application artifacts and container images?
44. How can pipeline concurrency and cancellation behavior affect deployments?
45. How do you monitor deployment health and automatically stop a bad rollout?
46. How would you design a pipeline for a monorepo with several services?
47. How do you test infrastructure changes before applying them in a pipeline?
48. How do you structure shared pipeline templates across multiple teams?
49. Describe a pipeline failure you diagnosed and the permanent fix you implemented.
50. How would you design a secure CI/CD pipeline for a production application running on AKS?

## 3. Terraform — 50 Questions

1. What is Infrastructure as Code, and why use Terraform?
2. What are providers, resources, data sources, and modules?
3. What is Terraform state, and why is it required?
4. What is the difference between local and remote Terraform state?
5. How do you configure an Azure Storage backend for remote state?
6. How does state locking work, and what happens if a lock becomes stale?
7. Why should Terraform state be treated as sensitive data?
8. What do `terraform init`, `validate`, `plan`, and `apply` do?
9. What is the difference between `terraform plan` and `terraform apply`?
10. What does `terraform destroy` do, and how can you protect critical resources?
11. What are input variables, locals, and outputs?
12. How do variable files and environment variables affect Terraform inputs?
13. What are sensitive variables and outputs, and what limitations do they have?
14. What are Terraform modules, and how do you design reusable modules?
15. How do you version and consume a module from a Git repository or registry?
16. What is the difference between a resource argument and a data source?
17. What is an implicit dependency, and when should you use `depends_on`?
18. How do `count` and `for_each` differ, and when is each appropriate?
19. What is a dynamic block, and what risks can it introduce?
20. What are lifecycle meta-arguments such as `create_before_destroy` and `ignore_changes`?
21. What does Terraform refresh do, and how has refresh-only planning changed workflow?
22. How do you import an existing Azure resource into Terraform state?
23. What is a Terraform state move, and when would you use `terraform state mv`?
24. What is state drift, and how do you detect and remediate it?
25. What is the difference between drift correction and replacing a resource?
26. How do you handle a resource that must not be destroyed during a refactor?
27. What does `terraform taint` do, and what is the modern replacement workflow?
28. How do you recover from a failed or partially completed apply?
29. What causes a Terraform state lock, and how do you resolve it safely?
30. How do you separate Terraform state across environments or teams?
31. What are workspaces, and when are they a poor fit for environment separation?
32. How do you manage secrets used by Terraform on Azure?
33. Why can marking a value sensitive still leave it in state?
34. How do you authenticate Terraform to Azure in a CI/CD pipeline?
35. How would you use OIDC federation with Terraform in GitHub Actions or Azure DevOps?
36. How do you pin Terraform and provider versions for repeatable deployments?
37. What is the Terraform dependency lock file, and should it be committed?
38. How do you upgrade a provider version safely?
39. How do you test Terraform modules before release?
40. What are `terraform fmt` and `terraform validate`, and what do they not verify?
41. How do you review a Terraform plan in a pull request?
42. How can policy as code be applied to Terraform plans?
43. What are common risks of using `-target`?
44. How do you manage resource naming and tagging consistently in Terraform?
45. How do you design a Terraform module for an Azure VNet with subnets and NSGs?
46. How would you troubleshoot a Terraform plan that wants to replace a production resource?
47. Two engineers need to run Terraform at the same time. How do you prevent conflicts?
48. How do you structure Terraform repositories for a growing platform team?
49. Describe a Terraform incident or state issue you handled and how you recovered.
50. What steps would you take to bring manually created Azure infrastructure under Terraform management?

## 4. Kubernetes — 50 Questions

1. What is Kubernetes, and what problems does it solve?
2. What are the main components of the Kubernetes control plane?
3. What are kubelet, kube-proxy, and the container runtime responsible for?
4. What is the difference between a Pod, Deployment, ReplicaSet, and StatefulSet?
5. What is a DaemonSet, and what workloads commonly use it?
6. What is a Job, and how does a CronJob work?
7. What is a Kubernetes Service, and how do ClusterIP, NodePort, and LoadBalancer differ?
8. What is Ingress, and what role does an ingress controller play?
9. How does cluster DNS allow Pods to discover Services?
10. What are ConfigMaps and Secrets, and how should sensitive values be protected?
11. What are requests and limits for CPU and memory?
12. What happens when a container exceeds its memory limit?
13. What are liveness, readiness, and startup probes, and how do they differ?
14. What are pod scheduling and node selectors?
15. What are node affinity, pod affinity, and anti-affinity?
16. What are taints and tolerations?
17. How does the Kubernetes scheduler decide where to place a Pod?
18. What is a PersistentVolume, PersistentVolumeClaim, and StorageClass?
19. How do StatefulSets provide stable identity and storage?
20. What are Kubernetes namespaces, and what do they isolate?
21. How does RBAC work in Kubernetes?
22. What are Roles, ClusterRoles, RoleBindings, and ClusterRoleBindings?
23. What is a ServiceAccount, and how do Pods use it?
24. How do NetworkPolicies control traffic between Pods?
25. What is the difference between a container image and a running container?
26. What is a container registry, and how do you secure image pulls?
27. How do rolling updates work in a Deployment?
28. How do you roll back a Kubernetes Deployment?
29. What are maxSurge and maxUnavailable in a rolling update?
30. How does Horizontal Pod Autoscaler (HPA) work?
31. How does Cluster Autoscaler differ from HPA?
32. What is the Vertical Pod Autoscaler, and when might it be used?
33. What are PodDisruptionBudgets, and what do they protect?
34. What is a resource quota, and how does it differ from a LimitRange?
35. What happens during a Kubernetes node drain?
36. How do you upgrade a Kubernetes cluster safely?
37. What does `CrashLoopBackOff` mean, and how do you troubleshoot it?
38. A Pod is stuck in `Pending`. What do you check first?
39. A Pod is in `ImagePullBackOff`. What are common causes?
40. A service has no endpoints. How do you diagnose the issue?
41. A Pod can reach another Pod by IP but not by service name. What do you investigate?
42. How do you debug a container that exits immediately?
43. How do you inspect logs from a previous crashed container instance?
44. How do you manage application configuration across dev, test, and production namespaces?
45. What is Helm, and how does a Helm chart package Kubernetes resources?
46. How do you manage Kubernetes manifests with Kustomize?
47. What is GitOps, and how do tools such as Flux or Argo CD apply it?
48. How do you secure a Kubernetes cluster and reduce container attack surface?
49. How would you deploy an application to AKS with zero downtime and autoscaling?
50. Describe a Kubernetes production incident you handled, how you diagnosed it, and what you changed afterward.
