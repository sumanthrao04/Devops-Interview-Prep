## Azure fundamentals and architecture

### 1. What is the difference between an Azure region, availability zone, and region pair?

**Answer:** An Azure region is a geographic area containing one or more datacenters. Availability zones are separate datacenter locations within a region, designed to reduce the impact of a datacenter-level failure. A region pair is a Microsoft-designated pairing of two regions, which can be useful for some disaster recovery scenarios. A paired region does not automatically replicate or fail over my application; I need to design that behavior. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/reliability/regions-overview?utm_source=chatgpt.com)

**Example:** For a production app, I might deploy its instances across availability zones in one region to handle a zone outage. If the business also needs protection from a regional outage, I’d plan a second-region deployment and data replication.

### 2. What are management groups, subscriptions, resource groups, and resources, and how do they relate?

**Answer:** They form a hierarchy for organizing and governing Azure. Management groups can contain subscriptions; subscriptions contain resource groups; and resource groups contain resources such as virtual machines, networks, and databases. Policies and role assignments applied higher in the hierarchy can apply to their descendants. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/governance/management-groups/overview?utm_source=chatgpt.com)

**Example:** I could place development and production subscriptions under a company management group, put each application’s resources in its own resource group, and assign the application team access at the relevant scope.

### 3. What happens when you move a resource to another resource group or subscription?

**Answer:** A move changes the resource’s management scope, but it doesn’t necessarily move the resource to a different region or copy its data. Support varies by resource type, and some moves have dependencies or temporary restrictions. After a move, I’d check resource IDs referenced by scripts or integrations, access, policies, locks, and any dependent resources. I’d verify the service’s move requirements before scheduling it. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/move-resource-group-and-subscription?utm_source=chatgpt.com)

**Example:** If I move an application’s network and compute resources to another resource group, I’d first confirm the resource types support the move and move the required dependencies together. I’d also update deployment pipelines that refer to the old resource IDs.

### 4. How do Azure Resource Manager (ARM) and the Azure Resource Manager control plane work?

**Answer:** Azure Resource Manager is Azure’s management layer. When I create, update, or delete a resource through the portal, CLI, PowerShell, or an ARM/Bicep deployment, the request goes to the ARM control plane. ARM authenticates and authorizes the request, evaluates applicable governance controls, and coordinates with the relevant resource provider to carry it out. [Microsoft Learn](https://learn.microsoft.com/en-gb/azure/azure-resource-manager/management/overview?utm_source=chatgpt.com)

**Example:** When a pipeline deploys a virtual machine using Bicep, ARM processes the deployment and coordinates with the Compute and Network resource providers to create the VM and its network dependencies.

### 5. What is the difference between the control plane and data plane in Azure?

**Answer:** The **control plane** manages resources: creating, configuring, or deleting them. The **data plane** is how applications or users interact with the resources themselves, such as reading a blob or sending a request to a web app. A successful control-plane deployment does not guarantee that the application’s data-plane endpoint is reachable. [Microsoft Learn](https://learn.microsoft.com/en-gb/azure/azure-resource-manager/management/overview?utm_source=chatgpt.com)

**Example:** Creating a storage account is a control-plane operation. Uploading a file to a blob container is a data-plane operation, governed by data access permissions and network settings.

### 6. What are Azure Resource Providers, and how do you register one?

**Answer:** A resource provider supplies the resource types and operations for an Azure service. For example, `Microsoft.Compute` provides virtual machine resources. If a provider isn’t registered for a subscription, deployments using its resource types can fail. I can check and register it in the portal, or with the Azure CLI or PowerShell. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/resource-providers-and-types?utm_source=chatgpt.com)

**Example:** If a pipeline fails because `Microsoft.Batch` isn’t registered, I’d confirm the subscription and register the provider—for example, with `az provider register --namespace Microsoft.Batch`—then retry once registration completes.

### 7. How do Azure tags help with governance, cost allocation, and automation?

**Answer:** Tags are key-value metadata applied to resources, resource groups, or subscriptions. A consistent scheme—such as `Environment`, `Application`, and `CostCenter`—helps teams filter resources, analyze costs, and drive automation. Azure Policy can enforce required tags or help add them. Tags are not a security boundary, and I wouldn’t store secrets in them. [Microsoft Learn](https://learn.microsoft.com/azure/governance/policy/tutorials/govern-tags?utm_source=chatgpt.com)

**Example:** I could tag resources with `Environment=Production` and `CostCenter=Finance`, then use cost reports to break down spend and an automation job to find resources that need a review.

### 8. What is the Azure Well-Architected Framework, and how do its pillars affect a design?

**Answer:** It’s guidance for evaluating workload design across five pillars: **Reliability, Security, Cost Optimization, Operational Excellence, and Performance Efficiency**. The pillars help me make and explain trade-offs based on business requirements—for instance, balancing higher availability against extra infrastructure cost. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/well-architected/pillars?utm_source=chatgpt.com)

**Example:** For a customer-facing service, I might improve reliability with zone redundancy, security with managed identities, and operational excellence with monitoring and deployment automation, while checking the added cost against the availability target.

### 9. How would you choose between a PaaS service, a container platform, and virtual machines?

**Answer:** I’d compare the operational responsibility each option leaves with my team, along with compatibility, scaling needs, deployment model, control requirements, and cost. PaaS is a strong fit when the service meets the application’s needs and I want Azure to manage more of the platform. Containers fit when I need a consistent image-based deployment or container orchestration. VMs fit when I need operating-system-level control or must support software that depends on a specific server setup.

**Example:** For a new web API that fits a managed app service, I’d consider PaaS first. If several services need container orchestration and shared deployment controls, I’d consider a managed Kubernetes platform. If a legacy application requires custom OS settings, I’d consider VMs.

### 10. What are Azure availability sets, and when would you use them?

**Answer:** Availability sets group VMs and spread them across **fault domains** and **update domains** to reduce the chance that planned maintenance or certain hardware failures affect every VM at once. I’d consider one for VM-based workloads in regions where availability zones aren’t available or aren’t suitable. It helps with availability within a datacenter, but doesn’t protect against every datacenter-level outage. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/virtual-machines/availability-set-overview?utm_source=chatgpt.com)

**Example:** For a legacy app that must run on VMs, I could place two instances in one availability set and put a load balancer in front of them so traffic can continue if one instance is unavailable.

### 11. What is an availability zone, and what design changes are needed to use one effectively?

**Answer:** An availability zone is a physically separate location within a region, with independent power, cooling, and networking. To use zones effectively, I need to deploy supported resources across zones and design the application and data layer to tolerate a zone failure. That includes health-based traffic routing, capacity in the remaining zones, and an appropriate data replication strategy. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/reliability/availability-zones-overview?utm_source=chatgpt.com)

**Example:** I could run app instances in multiple zones behind a zone-redundant load balancer. I’d also confirm the database supports the redundancy model I need, rather than assuming the app tier alone makes the workload zone-resilient.

### 12. How do Azure service SLAs work, and how do you calculate a composite SLA?

**Answer:** An SLA defines a service’s availability commitment under specified conditions. For services that all need to work for a request to succeed, I estimate the composite SLA by multiplying their availability values. This is an estimate for the architecture; it doesn’t replace reviewing the actual SLA terms or measuring my workload’s end-to-end availability. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/manage/considerations/commitment?utm_source=chatgpt.com)

**Example:** If a critical path depends on an app service at 99.9% and a database at 99.95%, the simple estimate is `0.999 × 0.9995`, or about **99.85%**. I’d use that estimate to assess whether the design meets the business target.

### 13. What are Azure quotas and service limits, and how do you handle a capacity constraint?

**Answer:** Quotas limit how much of a resource I can use within a scope, while service limits can constrain particular service configurations or operations. I’d check quota and usage for the relevant subscription, region, and resource provider, then determine whether the issue is an adjustable quota or an actual service-capacity constraint. A quota increase request does not guarantee that capacity will be available. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/quotas/quotas-overview?trk=article-ssr-frontend-pulse_little-text-block\&utm_source=chatgpt.com)

**Example:** If a deployment needs more vCPUs than the subscription’s regional quota allows, I’d request an increase early and check whether the required VM size is available in the target region. If it isn’t, I’d evaluate an alternate size or region with the workload owner.

### 14. What is the difference between Azure Policy and Azure RBAC?

**Answer:** Azure RBAC controls **who can perform actions** on Azure resources. Azure Policy controls **which resource configurations are allowed or required**. They work together: RBAC might let a team deploy resources, while Policy can require approved regions or enforce required tags. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/governance/blueprints/overview?utm_source=chatgpt.com)

**Example:** I could give a deployment identity Contributor access to a development subscription, then use Policy to deny deployments in unapproved regions and require an `Environment` tag.

### 15. What is the difference between Azure Blueprints and current governance approaches such as Policy and templates?

**Answer:** Azure Blueprints combined artifacts such as policies, role assignments, and templates into repeatable environment definitions. Current approaches use Azure Policy for ongoing governance and ARM templates or Bicep for infrastructure deployment. Microsoft’s guidance is to migrate Blueprint definitions and assignments toward **Template Specs and Azure Deployment Stacks**. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/governance/blueprints/blueprint-retirement?utm_source=chatgpt.com)

**Example:** If a team still has a Blueprint that provisions a standard environment, I’d inventory its policy, role, and deployment artifacts, then move the infrastructure definition to Bicep and use Policy and a Deployment Stack for the relevant governance and lifecycle needs.

### 16. What are resource locks, and what risks do they prevent?

**Answer:** Resource locks help prevent accidental changes or deletion. A `CanNotDelete` lock allows changes but blocks deletion; a `ReadOnly` lock blocks updates and deletion at its scope. Before applying locks, I’d check which operational actions they might interfere with and document how an authorized administrator can remove them when needed.

**Example:** I might place a `CanNotDelete` lock on a production resource group to reduce the risk of accidental deletion during routine operations, while ensuring the team knows the change process for planned cleanup.

### 17. How do Azure Resource Manager templates differ from Bicep?

**Answer:** Both describe Azure infrastructure declaratively and deploy through ARM. ARM templates use JSON; Bicep offers a more concise, readable syntax and is converted into an ARM template during deployment. I’d choose Bicep for new Azure-native infrastructure code where it fits the team’s tooling, while still being able to work with existing ARM JSON templates. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-resource-manager/template-deployment-overview?utm_source=chatgpt.com)

**Example:** Instead of maintaining a long JSON template for a network and app deployment, I could split the Bicep code into modules for networking and application resources, then deploy them through a pipeline.

### 18. What is a deployment stack, and how can it help manage infrastructure lifecycle?

**Answer:** A deployment stack manages a group of resources deployed from an ARM template or Bicep file as one unit. It can help keep those resources together through updates and define what happens to resources removed from the template—such as detaching them or deleting them—based on the configured behavior. I’d set and review that behavior carefully before using it for cleanup. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deployment-stacks?utm_source=chatgpt.com)

**Example:** For temporary test environments, a stack could manage the resources created for the environment and support a consistent cleanup process when the test project ends.

### 19. What is the Azure Cloud Adoption Framework, and how does it guide a migration?

**Answer:** The Cloud Adoption Framework (CAF) is Microsoft guidance for planning and managing cloud adoption. It helps an organization consider its strategy and plans, prepare its environment, adopt Azure through migration or modernization, and govern and manage what it runs. I’d use it to establish prerequisites and guardrails before migrating workloads, then adapt the plan based on workload needs. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/operating-model/define?utm_source=chatgpt.com)

**Example:** Before migrating an application, I’d assess its dependencies, define its target landing zone and access model, plan the migration and validation steps, then monitor the workload after cutover.

### 20. How would you organize subscriptions for multiple teams and environments?

**Answer:** I’d organize subscriptions around clear governance, access, billing, and operational boundaries, then apply shared controls through management groups. The right structure depends on the organization; I’d avoid creating so many subscriptions that teams struggle to manage them, while keeping production, non-production, and shared platform resources appropriately separated. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/governance/management-groups/overview?utm_source=chatgpt.com)

**Example:** I might use separate subscriptions for production and non-production workloads, with a central platform subscription for shared networking or monitoring. Management groups could apply common policies, while teams receive role assignments scoped to their subscriptions.