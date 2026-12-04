## Containers and AKS

### 111. What is Azure Kubernetes Service (AKS), and what does Azure manage for you?

**Answer:** AKS is Azure’s managed Kubernetes service. Azure manages the Kubernetes control plane, including components such as the API server and scheduler. In a standard cluster, I’m still responsible for workloads and node-pool configuration and maintenance. AKS Automatic provides more platform automation for cluster operations. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/aks/core-aks-concepts?utm_source=chatgpt.com)

**Example:** I can use AKS to run containerized microservices and manage them with Kubernetes, while Azure operates the control plane. My team still plans deployments, resource requests, access, and application monitoring.

### 112. How do AKS system node pools differ from user node pools?

**Answer:** System node pools are intended for critical Kubernetes components such as CoreDNS and Metrics Server. User node pools are intended for application pods and help isolate applications from those system components. Production clusters should have sufficient system-node capacity and availability for their configuration. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/aks/use-system-pools?utm_source=chatgpt.com)

**Example:** I could keep cluster services on a system pool and run Java application pods on a separate user pool, with labels and taints guiding scheduling.

### 113. How do you upgrade an AKS cluster while keeping workloads available?

**Answer:** I’d check Kubernetes version compatibility, deprecated APIs, workload health, replica counts, and Pod Disruption Budgets first. Then I’d upgrade during a planned window, using rolling node-pool upgrades with surge capacity where possible. I’d monitor pod readiness and node drain events throughout. A PDB helps protect workloads from voluntary disruptions, but it can also block an upgrade if it is too restrictive. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/aks/upgrade-cluster?tabs=azure-portal\&utm_source=chatgpt.com)

**Example:** For an API with multiple replicas, I’d confirm the replicas are spread across nodes, check that the PDB permits at least one pod to be evicted, and upgrade a node pool gradually while watching service health.

### 114. What is the AKS control plane SLA, and what does it cover?

**Answer:** AKS Standard and Premium tiers include a financially backed availability SLA for the Kubernetes API server: currently **99.95% with availability zones** and **99.9% without them**. The Free tier is best-effort. This SLA covers API server availability; it does not guarantee that my application or its worker nodes are available. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/aks/free-standard-pricing-tiers?view=azure-devops-2020\&utm_source=chatgpt.com)

**Example:** The API server could be available while an application has no ready pods because of a failed deployment. I’d monitor both the cluster control plane and application health.

### 115. How do you expose an AKS application using a LoadBalancer service or ingress controller?

**Answer:** A Kubernetes `Service` of type `LoadBalancer` can provision an Azure Load Balancer for direct network access to a service. An ingress controller handles HTTP/HTTPS traffic at Layer 7 and can route requests by hostname or path to different services. For production, I’d decide whether the endpoint should be public or internal and add TLS and WAF controls as required.

**Example:** I could use an internal LoadBalancer service for a private backend. For a web application with `/api` and `/portal` routes, I could use an ingress or Gateway API implementation to direct requests to different services.

**Current note:** Microsoft says support for critical security patches for the managed NGINX ingress add-on ends in **November 2026**. For a new long-term design, review Gateway API or Application Gateway for Containers rather than assuming NGINX ingress is the right future choice. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/aks/app-routing?utm_source=chatgpt.com)

### 116. How does Azure CNI differ from kubenet networking?

**Answer:** Azure CNI is a family of AKS networking options. In flat networking modes, pods receive IPs from Azure VNet address space. In Azure CNI Overlay, pods receive IPs from a separate pod CIDR and their outbound traffic is translated to a node IP. Kubenet also uses a separate pod address range but relies on routes for pod connectivity. For new designs, I’d evaluate Azure CNI Overlay; kubenet is scheduled for retirement on **March 31, 2028**. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/aks/concepts-network-cni-overview?utm_source=chatgpt.com)

**Example:** If I have limited VNet address space, Azure CNI Overlay can reduce the number of VNet IPs consumed by pods compared with a flat model.

### 117. What are Azure CNI Overlay and pod address ranges?

**Answer:** Azure CNI Overlay assigns pod IPs from a separate CIDR that is distinct from the node subnet. Pods can communicate using those addresses inside the cluster, while traffic leaving the cluster is SNATed to a node IP. I’d plan the pod CIDR so it doesn’t overlap with the VNet, peered networks, or connected on-premises ranges. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/aks/concepts-network-cni-overview?utm_source=chatgpt.com)

**Example:** I’d reserve one address range for AKS nodes and a separate non-overlapping range for pods, then confirm routes and NSG rules allow the required traffic.

### 118. How do you give AKS workloads access to Azure resources using workload identity?

**Answer:** Microsoft Entra Workload ID uses the AKS cluster’s OIDC issuer and Kubernetes service-account tokens to federate a pod’s identity with a Microsoft Entra identity. I’d configure the trust relationship, assign the identity only the Azure permissions it needs, associate the workload with the Kubernetes service account, and use an Azure Identity library in the application. This avoids storing a client secret in the pod. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/aks/workload-identity-overview?utm_source=chatgpt.com)

**Example:** A Java service could use its Kubernetes service account and workload identity to obtain a token for Key Vault, with the associated Azure identity granted only the necessary secret-read role.

### 119. What are the options for storing and pulling container images in Azure?

**Answer:** Azure Container Registry (ACR) is Azure’s managed private registry and supports private networking and Entra-based access control. AKS can also pull from public registries or other private registries. For ACR, I’d authorize the cluster’s kubelet identity with the correct registry role; the role differs for ABAC-enabled and non-ABAC registries. [Microsoft Learn](https://learn.microsoft.com/en-us/troubleshoot/azure/azure-kubernetes/connectivity/cannot-pull-image-from-acr-to-aks-cluster?utm_source=chatgpt.com)

**Example:** I could build and scan an image in CI, push it to ACR, and let AKS pull it using its kubelet identity rather than embedding registry credentials in a deployment manifest.

### 120. How do you secure an AKS cluster and its node pools?

**Answer:** I’d secure the control plane and workloads separately: restrict API server access, use Entra ID and least-privilege Kubernetes or Azure RBAC, isolate application pools where appropriate, and use network policies to limit pod communication. I’d also use workload identity for Azure access, protect secrets with Key Vault, apply approved image and policy controls, and keep node images and Kubernetes versions maintained. [Microsoft Learn](https://learn.microsoft.com/azure/aks/security-baseline?utm_source=chatgpt.com)

**Example:** For production, I could use a private cluster, allow administrators to connect from a controlled management network, and permit an application namespace to reach only its required backend services.

### 121. How do cluster autoscaler and horizontal pod autoscaler differ?

**Answer:** The **Horizontal Pod Autoscaler (HPA)** changes the number of pod replicas based on metrics such as CPU or memory. The **cluster autoscaler** changes the number of nodes when pods cannot be scheduled because there isn’t enough node capacity, or when nodes are underused. They often work together: HPA adds pods, and cluster autoscaler adds nodes if needed to run them. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/aks/concepts-scale?ns-enrollment-id=learn.aks-cluster-scalability\&ns-enrollment-type=learningpath\&utm_source=chatgpt.com)

**Example:** If request volume rises, HPA can increase API replicas. If those pods remain Pending because the pool is full, the cluster autoscaler can add nodes.

### 122. How would you troubleshoot a pod in AKS that cannot pull an image from ACR?

**Answer:** I’d inspect the pod events with `kubectl describe pod` and identify whether the error is authentication, image name or tag, DNS, network access, or registry availability. Then I’d check the kubelet identity and its ACR role, confirm the registry and repository names, and verify private DNS and network access if ACR is private. ABAC-enabled ACRs require the repository-reader role instead of the classic `AcrPull` role. [Microsoft Learn](https://learn.microsoft.com/en-us/troubleshoot/azure/azure-kubernetes/connectivity/cannot-pull-image-from-acr-to-aks-cluster?utm_source=chatgpt.com)

**Example:** If the pod reports an authorization failure, I’d check that the AKS kubelet identity has the appropriate ACR role and that the assignment targets the correct registry or repository scope.

### 123. How do you configure secrets and certificates for AKS workloads?

**Answer:** I’d avoid hard-coding secrets in images, manifests, or source control. A common pattern is Azure Key Vault with the Secrets Store CSI Driver and Workload ID or a managed identity. The driver can mount secret or certificate material into a pod; I’d grant the workload only the required Key Vault permissions and plan how applications will respond to secret rotation. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/aks/csi-secrets-store-identity-access?utm_source=chatgpt.com)

**Example:** An application could mount a TLS certificate from Key Vault into a pod. I’d test the certificate renewal and confirm the application reloads the updated material as required.

### 124. What are AKS network policies, and what do they control?

**Answer:** Kubernetes network policies control allowed ingress and egress traffic between pods and namespaces, when supported by the cluster’s network-policy implementation. They provide workload-level segmentation. They don’t replace Kubernetes Services, ingress controls, WAF, or API server access controls. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/aks/network-policy-best-practices?trk=article-ssr-frontend-pulse_little-text-block\&utm_source=chatgpt.com)

**Example:** I could allow a frontend namespace to call the API namespace on a specific port while denying direct frontend access to the database pods.

### 125. How would you handle persistent storage for stateful workloads in AKS?

**Answer:** I’d use Kubernetes PersistentVolumeClaims backed by the appropriate Azure CSI storage option. Azure managed disks are commonly suited to block storage for a pod or node use case that needs disk semantics; Azure Files can provide shared file storage for workloads needing shared access. I’d check access modes, performance, zone behavior, backups, and how the workload handles recovery before deploying it. Azure storage remains a separate resource, so I’d include it in the backup and disaster recovery plan.

**Example:** A database pod might use a managed disk through a PVC, while multiple pods that need shared files might use an Azure Files share. I’d confirm the selected storage supports the workload’s access pattern before choosing its StorageClass.