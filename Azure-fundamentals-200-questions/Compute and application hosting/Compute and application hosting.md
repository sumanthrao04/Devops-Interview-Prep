## Compute and application hosting

### 71. How do Azure Virtual Machines, Virtual Machine Scale Sets, and App Service differ?

**Answer:** Azure Virtual Machines provide control over the operating system and installed software. Virtual Machine Scale Sets (VMSS) manage groups of VMs that can scale and distribute workloads across instances. App Service is a managed platform for hosting web apps and APIs, so I don’t manage the underlying VMs.

**Example:** I’d use a VM for an application that requires custom OS configuration, a VMSS for a stateless service that needs a pool of VMs, and App Service for a web app that fits the managed platform.

### 72. What is a VM Scale Set, and how does autoscaling work?

**Answer:** A VMSS manages a group of VMs from a common configuration. Autoscale rules can add or remove instances based on metrics such as CPU or schedules, within configured minimum and maximum instance counts. I’d also check that the application can handle traffic across instances and that scale-out has enough capacity available. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-autoscale-overview?utm_source=chatgpt.com)

**Example:** If CPU stays above a threshold for several minutes, a scale rule can add VM instances. When demand drops, another rule can reduce the count while keeping the configured minimum.

### 73. How do availability sets differ from zones for virtual machines?

**Answer:** Availability sets distribute VMs across fault and update domains within a datacenter, reducing exposure to some hardware failures and planned maintenance. Availability zones place resources in separate physical locations within a region, providing stronger isolation from a datacenter-level failure. I’d use zones when the region and VM configuration support them and the workload needs that level of resilience.

**Example:** For a zonal production service, I could deploy VM instances in multiple zones and put them behind a load balancer. If zones aren’t available, an availability set can help reduce correlated failures within the datacenter.

### 74. What is a VM image, and how do you create and maintain a golden image?

**Answer:** A VM image is a reusable source for creating VMs, containing an operating system and possibly preinstalled software or configuration. To maintain a golden image, I’d start from a supported base image, apply approved hardening and agents, run validation tests, version the result in Azure Compute Gallery, and publish a new version on a regular schedule. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/architecture/example-scenario/security/virtual-machine-compliance?trk=article-ssr-frontend-pulse_little-text-block\&utm_source=chatgpt.com)

**Example:** A monthly pipeline could build and test a hardened Linux image with approved monitoring and security agents, then publish the version for teams to use in VM deployments.

### 75. How do managed disks differ from unmanaged disks?

**Answer:** Managed disks are Azure-managed disk resources; Azure handles the underlying storage account management. With unmanaged disks, the VM’s VHD files are stored in storage accounts that I manage. Managed disks simplify operations and are the standard choice for most new VM deployments.

**Example:** For new VMs, I’d use managed disks so I don’t need to plan and manage storage accounts for the VM’s OS and data disks.

### 76. What are the main Azure managed disk performance tiers?

**Answer:** The main managed disk types are **Standard HDD**, **Standard SSD**, **Premium SSD**, **Premium SSD v2**, and **Ultra Disk**. They vary in performance, latency, and workload suitability. I’d check the VM’s supported disk types and the disk’s performance limits before selecting a tier. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-types?utm_source=chatgpt.com)

**Example:** I might use Standard SSD for a low-to-moderate performance workload and Premium SSD for a production application needing higher IOPS. For a high-performance database, I’d evaluate Premium SSD v2 or Ultra Disk based on requirements and compatibility.

### 77. How do you resize a VM, and what downtime or compatibility factors should you consider?

**Answer:** I can change the VM size through the Azure portal, CLI, or infrastructure-as-code tools. A running VM restarts during a resize, and it may need to be deallocated if the requested size isn’t available on its current hardware cluster. I’d check the target size’s availability, quotas, disk and network requirements, and application impact before scheduling the change. [Microsoft Learn](https://learn.microsoft.com/azure/virtual-machines/acu?utm_source=chatgpt.com)

**Example:** Before moving a production VM to a larger size, I’d confirm the size is available in the region, arrange a maintenance window, and check that the application can recover after a restart.

### 78. What is Azure App Service, and when would you choose it over AKS?

**Answer:** Azure App Service is a managed hosting platform for web apps and APIs. I’d choose it when the application fits the supported runtime or container model and I want the platform to handle much of the web hosting infrastructure. I’d choose AKS when I need Kubernetes APIs, cluster-level control, or orchestration capabilities that App Service doesn’t provide.

**Example:** A standard REST API might fit App Service with built-in deployment slots. A complex containerized system that needs Kubernetes networking, custom operators, and coordinated workloads might require AKS.

### 79. What is an App Service Plan, and how does it affect cost and scaling?

**Answer:** An App Service Plan defines the compute resources and pricing tier used to run App Service apps. Apps in the same plan share its VM instances, so scaling the plan changes the capacity available to those apps and affects cost. Deployment slots also run on the plan’s instances. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/app-service/overview-hosting-plans?utm_source=chatgpt.com)

**Example:** If several low-traffic development apps share a plan, that may be cost-effective. For a production app needing independent scaling or resource isolation, I’d consider placing it on a separate plan.

### 80. How do deployment slots work in App Service?

**Answer:** Deployment slots are separate live environments for an App Service app, such as staging and production. I can deploy a new version to staging, validate it, and swap slots to promote it. Some settings can be marked as deployment-slot settings so they remain with their slot during a swap. Slot availability depends on the App Service Plan tier. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/app-service/deploy-best-practices?utm_source=chatgpt.com)

**Example:** I could deploy a release to a staging slot, run smoke tests, and swap it into production after validation.

### 81. How would you implement a zero-downtime App Service deployment?

**Answer:** I’d deploy the new build to a staging slot, verify that it starts and passes health checks, then swap it into production. I’d review slot-specific settings, warm-up behavior, and any database changes that must remain compatible with both versions. If an issue appears after the swap, I can swap back while investigating. Microsoft recommends slot deployments where possible to reduce downtime. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/app-service/deploy-best-practices?utm_source=chatgpt.com)

**Example:** A pipeline could deploy a release candidate to staging, run API smoke tests, and swap only if the checks pass.

### 82. What are App Service access restrictions and private endpoints?

**Answer:** App Service access restrictions filter inbound traffic using rules such as IP ranges, service tags, or selected virtual network subnets. A private endpoint gives the app a private IP reachable through Private Link from a connected network. Access restrictions control which requests are allowed; a private endpoint provides private network connectivity. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/app-service/overview-access-restrictions?utm_source=chatgpt.com)

**Example:** I could use a private endpoint for an internal API that should be reached from a VNet. For a public app, I could restrict inbound access to traffic from Front Door.

### 83. How do Azure Functions Consumption and Premium plans differ?

**Answer:** The Consumption plan scales based on events and is suited to workloads that can tolerate its execution and scaling characteristics. The Premium plan provides pre-warmed instances, VNet integration, and longer-running execution options, at a higher baseline cost. Azure Functions also offers **Flex Consumption**, which Microsoft currently recommends for many new serverless workloads, so I’d compare it with both plans for a new design. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-functions/functions-overview?utm_source=chatgpt.com)

**Example:** A sporadic image-processing function might use a consumption-style plan. A latency-sensitive function that needs VNet access and warm instances may fit Premium.

### 84. What are triggers and bindings in Azure Functions?

**Answer:** A **trigger** starts a function when an event occurs, such as an HTTP request, timer, or message arrival. A **binding** connects the function to an input or output resource, reducing the amount of integration code the function needs. [Microsoft Learn](https://learn.microsoft.com/azure/azure-functions/functions-triggers-bindings?utm_source=chatgpt.com)

**Example:** A Service Bus trigger could start a function when a message arrives, and an output binding could write the processed result to a storage queue.

### 85. How would you design an event-driven solution with Functions and Service Bus?

**Answer:** I’d have the producer publish a message to a Service Bus queue or topic, then use a Function with a Service Bus trigger to process it. I’d plan for retries, dead-letter handling, message lock duration, idempotent processing, and monitoring so that transient failures don’t cause message loss or duplicate side effects.

**Example:** An order API could publish an order-created message. A Function validates and processes it; messages that repeatedly fail go to a dead-letter queue for investigation and replay.

### 86. What is Azure Container Apps, and how does it differ from AKS?

**Answer:** Azure Container Apps is a managed platform for running containerized applications and jobs, with features such as scaling and service-to-service communication. AKS provides managed Kubernetes and gives the team direct access to Kubernetes concepts and more cluster-level control. I’d consider Container Apps when I want to run containers without managing a Kubernetes cluster; I’d choose AKS when the workload needs Kubernetes-level control or ecosystem compatibility. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/architecture/guide/choose-azure-container-service?utm_source=chatgpt.com)

**Example:** A few event-driven containerized APIs may fit Container Apps. A platform team running many Kubernetes-native services with custom operators may prefer AKS.

### 87. What is Azure Container Instances, and what workloads suit it?

**Answer:** Azure Container Instances (ACI) runs containers on demand without requiring me to manage a VM or Kubernetes cluster. It suits simple, short-lived, or isolated container workloads that don’t need full orchestration. For larger applications requiring scaling, deployment management, or service discovery, I’d evaluate Container Apps or AKS instead. 

**Example:** I could run a one-off container for a build task, a script, or a small batch operation, then stop it when the task is complete.

### 88. What is Azure Batch, and what kind of jobs is it designed for?

**Answer:** Azure Batch manages pools of compute nodes and schedules jobs across them. It is designed for large-scale parallel or high-performance computing workloads where many tasks can run across a pool of VMs. It can scale the pool based on job demand. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/batch/batch-technical-overview?utm_source=chatgpt.com)

**Example:** A media company could use Batch to transcode thousands of video files in parallel, then scale the pool down when the job finishes.

### 89. What is Azure Virtual Desktop, and what are its major components?

**Answer:** Azure Virtual Desktop (AVD) delivers virtual desktops and remote applications. Its major components include **host pools** that group session hosts, **session host VMs** that run user sessions, **application groups** that define desktops or RemoteApp access, and **workspaces** that present published resources to users. Entra ID and user assignments control access. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/virtual-desktop/deploy-azure-virtual-desktop?utm_source=chatgpt.com)

**Example:** An organization could use a pooled host pool for employees who need a shared desktop image, and assign the appropriate application group through a workspace.

### 90. How do you patch and maintain a fleet of Azure VMs?

**Answer:** I’d use Azure Update Manager to assess and schedule OS updates, and apply patches in controlled waves. Before broad rollout, I’d patch a test group, verify the application, then patch production instances in stages while maintaining service capacity. I’d also track compliance, reboot requirements, backups, image updates, and any failed deployments. Update Manager supports recurring schedules through maintenance configurations. [Microsoft Learn](https://learn.microsoft.com/azure/update-center/scheduled-patching?utm_source=chatgpt.com)

**Example:** For a VMSS-backed service, I’d patch a canary group first, monitor application health, then continue with the rest of the fleet while keeping enough healthy instances available.