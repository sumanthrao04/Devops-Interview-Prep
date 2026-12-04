## Networking

### 41. What is an Azure Virtual Network (VNet), and what is a subnet?

**Answer:** A VNet is a private network boundary in Azure where resources can communicate with one another, the internet, and connected networks. A subnet divides a VNet into smaller address ranges, which helps organize resources and apply network controls.

**Example:** I could create separate web, application, and database subnets so I can apply different NSG rules to each tier.

### 42. What is VNet peering, and what are its limitations?

**Answer:** VNet peering connects two VNets over Microsoft’s private network, allowing resources to communicate using private IP addresses. Address spaces must not overlap. Peering is non-transitive, so if VNet A is peered with B, and B with C, that alone does not let A communicate with C. Peering itself doesn’t provide traffic inspection or firewall rules. [Microsoft Learn](https://learn.microsoft.com/en-in/azure/virtual-network/virtual-network-peering-overview?utm_source=chatgpt.com)

**Example:** If development and shared-services VNets need to communicate, I can peer them directly and control allowed traffic with NSGs or a firewall.

### 43. How does transitive routing work—or not work—between peered VNets?

**Answer:** Standard VNet peering does not forward traffic transitively. To route traffic between spokes, I can use a network virtual appliance (NVA) or Azure Firewall in a hub and configure routes through it. For large, global networks with managed transit routing, I’d consider Azure Virtual WAN. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/architecture/reference-architectures/hybrid-networking/virtual-network-peering?utm_source=chatgpt.com)

**Example:** If two application VNets need to communicate through a central inspection point, I’d route both through the hub firewall and verify the UDRs and peering settings support that path.

### 44. What is an Azure Virtual WAN, and when would you use it?

**Answer:** Azure Virtual WAN is a managed networking service that brings together connectivity and routing for VNets, branches, and remote users. I’d consider it for a large or geographically distributed environment that needs centralized, scalable connectivity across regions and on-premises locations. For a small environment with a few VNets, a traditional hub-and-spoke design may be simpler. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/virtual-wan/virtual-wan-about?utm_source=chatgpt.com)

**Example:** A company with branch offices and application VNets across several Azure regions could use Virtual WAN hubs to manage connectivity and routing centrally.

### 45. What is a Network Security Group (NSG), and how are its rules evaluated?

**Answer:** An NSG contains inbound and outbound rules that allow or deny network traffic at a subnet or network interface. Azure evaluates rules by priority, with the **lowest number evaluated first**; the first matching rule determines the result. NSGs are stateful, so return traffic for an allowed connection is handled automatically. [Microsoft Learn](https://learn.microsoft.com/azure/virtual-network/network-security-group-how-it-works?utm_source=chatgpt.com)

**Example:** On an application subnet, I could allow inbound traffic from the web subnet on the application port and deny other inbound traffic that is not required.

### 46. What is an Application Security Group (ASG), and how can it simplify NSG rules?

**Answer:** An ASG groups network interfaces by application role, such as web servers or application servers. NSG rules can refer to ASGs instead of hard-coded IP addresses, making rules easier to understand and maintain as resources change. [Microsoft Learn](https://learn.microsoft.com/azure/networking/design-guide/network-application-security-groups?utm_source=chatgpt.com)

**Example:** I could create a rule allowing the `web-asg` to reach the `app-asg` on the application port. When a new app VM is added to that ASG, the rule still describes the intended traffic.

### 47. What is the difference between an NSG and Azure Firewall?

**Answer:** An NSG provides basic network filtering at a subnet or network interface. Azure Firewall is a managed, centralized network security service with capabilities such as network and application rules, logging, and outbound or inbound traffic control. I’d use NSGs for workload-level segmentation and a firewall when I need centralized traffic inspection and policy management. [Microsoft Learn](https://learn.microsoft.com/en-us/azure///firewall/firewall-faq?utm_source=chatgpt.com)

**Example:** NSGs can restrict which tiers communicate inside a VNet, while Azure Firewall can control and log which destinations spoke workloads can reach.

### 48. How do user-defined routes (UDRs) affect traffic flow?

**Answer:** UDRs let me override Azure’s default routing for a subnet by specifying a destination prefix and next hop, such as a virtual appliance, virtual network gateway, or Internet. I check the effective routes to confirm which route actually wins and where the traffic will go.

**Example:** A `0.0.0.0/0` route with a virtual appliance as the next hop can send general outbound traffic from an application subnet through a firewall.

### 49. How would you force outbound traffic through a firewall or network virtual appliance?

**Answer:** I’d associate a route table with the workload subnet and add a default route, typically `0.0.0.0/0`, pointing to the firewall or NVA’s private IP. I’d confirm the device is configured to forward traffic, the network path is permitted, and return traffic follows a compatible route. Then I’d validate the effective routes and test a connection from a workload.

**Example:** To ensure application VMs use a central firewall for internet access, I’d route their outbound traffic through the firewall and check its logs for the expected source and destination.

### 50. What is Azure NAT Gateway, and how is it different from a public IP on a VM?

**Answer:** NAT Gateway provides managed outbound internet connectivity for a subnet. It translates outbound connections to its public IP address or prefix and doesn’t allow unsolicited inbound connections. A public IP attached directly to a VM makes that VM directly addressable from outside, subject to network controls. I’d use NAT Gateway when workloads need predictable outbound IPs without direct inbound exposure. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/nat-gateway/secure-nat-gateway?utm_source=chatgpt.com)

**Example:** If private VMs need to reach an external API that requires IP allowlisting, I could use a NAT Gateway with a known outbound IP.

### 51. What is the difference between a public IP, private IP, and service endpoint?

**Answer:** A **public IP** is reachable through public network routing, subject to firewall and access controls. A **private IP** is used within a VNet or connected private network. A **service endpoint** lets a VNet subnet connect to supported Azure services over the Azure network while the service continues to use its public endpoint; access can be restricted to selected VNets.

**Example:** A VM can use a private IP to communicate with another VM in its VNet. For a supported Azure service, a service endpoint can help restrict access to traffic from selected subnets without creating a private IP for the service.

### 52. What is a Private Endpoint, and how does private DNS resolution work with it?

**Answer:** A Private Endpoint is a network interface with a private IP in my VNet that connects to a specific Azure service through Private Link. Private DNS is commonly configured so the service hostname resolves to that private IP from connected VNets. The private endpoint provides private connectivity, but I also need to review the service’s public network access setting if the goal is to prevent public access. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview?utm_source=chatgpt.com)

**Example:** For a storage account, I could create a blob private endpoint and configure the `privatelink.blob.core.windows.net` private DNS zone so application VMs resolve the blob hostname to the endpoint’s private IP.

### 53. What is a service endpoint, and how is it different from a Private Endpoint?

**Answer:** A service endpoint extends a VNet subnet’s identity to a supported Azure service while the service remains addressed through its public endpoint. A Private Endpoint gives the service a private IP in my VNet and routes access through Private Link. I’d choose based on the required isolation, DNS changes, and whether the service must be reachable through a private address. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/networking/design-guide/private-platform-as-a-service?utm_source=chatgpt.com)

**Example:** If a storage account needs to be accessed through a private IP, I’d use a private endpoint. If subnet-based access restriction is sufficient and the service’s public endpoint is acceptable, I could consider a service endpoint.

### 54. What is Azure Private Link, and which connectivity problem does it solve?

**Answer:** Azure Private Link provides private connectivity from a VNet to supported Azure services or customer-owned services, using a Private Endpoint. Traffic stays on Microsoft’s network rather than requiring access to the service over the public internet. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/private-link/?utm_source=chatgpt.com)

**Example:** A database that should be accessed only from private application networks can be exposed through a private endpoint, with DNS configured for those networks.

### 55. How would you troubleshoot a VM that cannot reach a storage account?

**Answer:** I’d check in layers:

1. Confirm the storage account name resolves to the expected IP.
2. Verify the VM’s effective routes and any UDRs.
3. Check NSG rules, firewall rules, and the storage account’s network access settings.
4. Confirm the VM’s identity has the required data-plane role if authentication is involved.
5. Use Network Watcher or a connection test to identify routing or filtering problems.

**Example:** If a VM gets a timeout, I’d focus first on DNS, routing, NSGs, and storage network restrictions. If it connects but receives an authorization error, I’d check its storage data role and authentication configuration. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/network-watcher/connection-troubleshoot-overview?utm_source=chatgpt.com)

### 56. How do Azure DNS private zones work across peered VNets?

**Answer:** A private DNS zone provides name resolution for records that should be reachable within private networks. To resolve names from a VNet, I link that VNet to the zone. Peering alone does not automatically make the zone resolvable from both networks; the VNet doing the DNS lookup must have the appropriate zone link or use a DNS forwarding design. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/networking/design-guide/dns-security?utm_source=chatgpt.com)

**Example:** If application VMs in two peered VNets must resolve a private endpoint’s hostname, I’d ensure both VNets can resolve the associated private DNS zone.

### 57. How do custom DNS servers affect name resolution in a VNet?

**Answer:** A VNet can use Azure-provided DNS or custom DNS servers. With custom DNS, VMs use the configured servers for name resolution, so those servers must be reachable and able to resolve or forward queries for Azure and private zones. Changes to DNS settings may require VMs to refresh their network configuration before they use the updated settings.

**Example:** If VMs use company DNS servers, I’d configure those servers to forward private Azure DNS queries appropriately. If resolution fails, I’d check the VM’s configured DNS server, connectivity to it, and the forwarding rules.

### 58. What are Azure Load Balancer and Application Gateway, and how do their use cases differ?

**Answer:** Azure Load Balancer operates at Layer 4 and distributes TCP/UDP traffic regionally. Application Gateway operates at Layer 7 for web traffic and supports features such as TLS termination, host- and path-based routing, and WAF integration. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/networking/load-balancer-content-delivery/load-balancing-content-delivery-overview?utm_source=chatgpt.com)

**Example:** I could use Application Gateway to route `/api` and `/portal` requests to different web backends, while using an internal Load Balancer to distribute non-HTTP traffic across VMs.

### 59. What is the difference between Application Gateway and Azure Front Door?

**Answer:** Application Gateway provides regional Layer 7 routing for applications in a region. Azure Front Door provides global Layer 7 delivery for HTTP/HTTPS applications, including multi-region routing and edge capabilities. They can be combined when global routing and regional application routing are both needed. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/networking/load-balancer-content-delivery/load-balancing-content-delivery-overview?utm_source=chatgpt.com)

**Example:** For a web application hosted in two regions, Front Door could select a healthy region, while an Application Gateway in each region routes requests to the correct backend service.

### 60. What is a Web Application Firewall (WAF), and where can it be deployed in Azure?

**Answer:** A WAF helps protect web applications by inspecting HTTP/HTTPS traffic for common web attacks and applying configured security rules. In Azure, WAF is available with services including Application Gateway and Azure Front Door. I’d select the deployment point based on whether protection and routing need to be regional or global. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/networking/load-balancer-content-delivery/load-balancing-content-delivery-overview?utm_source=chatgpt.com)

**Example:** I could use Application Gateway WAF to protect a regional web app, or Front Door WAF to inspect traffic at the global edge before it reaches a region.

### 61. How does Azure Traffic Manager route requests, and how is it different from Front Door?

**Answer:** Traffic Manager is DNS-based: it returns a DNS response pointing clients to an endpoint selected by the configured routing method and health status. The client then connects directly to that endpoint. Front Door is a global HTTP/HTTPS service that sits in the traffic path, so it can provide web-layer routing and edge capabilities. DNS caching can also make Traffic Manager failover slower than a proxy-based service. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/traffic-manager/traffic-manager-overview?utm_source=chatgpt.com)

**Example:** I could use Traffic Manager to direct clients to one of two public regional endpoints based on priority. For global web traffic needing path-based routing or edge WAF, I’d consider Front Door.

### 62. What is a health probe, and how does it affect load balancing?

**Answer:** A health probe checks whether a backend is available on a configured protocol, port, or path. The load balancer uses probe results to decide which backends should receive traffic. A poorly configured probe can mark healthy instances down or send traffic to an instance whose application is not actually ready.

**Example:** If an app returns an error on `/health` during startup, the probe may keep it out of rotation until it becomes healthy. I’d use a health endpoint that reflects the readiness needed to serve requests.

### 63. How would you design hub-and-spoke networking for several application teams?

**Answer:** I’d use a hub VNet for shared services such as firewall, DNS, and hybrid connectivity, and separate spoke VNets for application teams or workloads. Spokes can peer with the hub, while UDRs and firewall policies control traffic that must be inspected. I’d plan non-overlapping address spaces and define which communication paths are allowed. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/architecture/networking/architecture/hub-spoke?utm_source=chatgpt.com)

**Example:** Separate development and production application spokes could use shared DNS and firewall services in the hub, with NSGs controlling traffic between each application’s tiers.

### 64. What are ExpressRoute and site-to-site VPN, and when would you use each?

**Answer:** Site-to-site VPN uses an encrypted IPsec/IKE tunnel over the public internet to connect an on-premises network to Azure. ExpressRoute uses a private connection through a connectivity provider. I’d consider VPN for smaller, development, or backup scenarios; ExpressRoute for workloads that need higher bandwidth, more predictable latency, or a private connectivity path. Requirements and service details should guide the choice. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/networking/design-guide/hybrid-connectivity?utm_source=chatgpt.com)

**Example:** A team could start with VPN for a development environment, while a production hybrid workload with large data transfers might use ExpressRoute and retain VPN as a backup path.

### 65. How do you troubleshoot asymmetric routing in a hub-and-spoke network?

**Answer:** Asymmetric routing occurs when request and response traffic take different paths, which can break stateful firewall or NVA sessions. I’d inspect effective routes in both directions, UDRs, BGP-propagated routes, peering settings, and firewall/NVA forwarding configuration. I’d also check whether the NVA has IP forwarding enabled and whether return traffic bypasses it.

**Example:** If traffic from a spoke reaches an on-premises system through the hub firewall but the response returns directly to the spoke, I’d adjust route propagation or UDRs so both directions use a compatible path. Network Watcher Connection Troubleshoot can help surface route issues. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/network-watcher/connection-troubleshoot-overview?utm_source=chatgpt.com)

### 66. How do Network Watcher tools such as Connection Troubleshoot and IP flow verify help?

**Answer:** **Connection Troubleshoot** tests reachability between a source and destination and can report issues such as blocked ports, NSG rules, UDRs, or DNS failures. **IP flow verify** checks whether a particular packet flow is allowed or denied and identifies the rule responsible. They help narrow down the cause before changing network configuration. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/network-watcher/connection-troubleshoot-overview?utm_source=chatgpt.com)

**Example:** If a VM cannot connect to another VM on a specific port, I’d use IP flow verify to check NSG decisions and Connection Troubleshoot to investigate the broader path.

### 67. What is an Azure DDoS Protection plan, and when is it needed?

**Answer:** Azure DDoS Protection provides enhanced monitoring and mitigation for protected public IP resources in Azure VNets. Azure has baseline infrastructure protection, while the DDoS service adds protections and telemetry tuned to an application’s expected traffic. I’d assess it for important internet-facing workloads based on risk, business impact, and the number and type of public IP resources. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/ddos-protection/ddos-faq?utm_source=chatgpt.com)

**Example:** For a customer-facing production service with public endpoints, I’d review the DDoS Protection options and design the service to scale and remain resilient under attack.

### 68. How do you design subnet address spaces to avoid future overlap?

**Answer:** I’d inventory existing on-premises and cloud address ranges before assigning VNet CIDRs, and reserve non-overlapping ranges for future regions, environments, and application teams. I’d size subnets for expected growth and platform requirements, rather than choosing only the smallest range that works today. Azure requires connected and peered network address spaces to avoid overlaps. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/virtual-network/manage-virtual-network?utm_source=chatgpt.com)

**Example:** Before creating development and production VNets, I’d allocate separate ranges in an IP plan and reserve space for future application subnets and regional expansion.

### 69. What are the implications of changing a subnet's address range?

**Answer:** A subnet range must be within the VNet address space and must not overlap another subnet. Changing it can affect the IP addresses available to resources and may require moving or reconfiguring resources that use the subnet. I’d check the affected services and dependencies first, plan a maintenance window if needed, and validate the change before applying it. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/virtual-network/manage-virtual-network?utm_source=chatgpt.com)

**Example:** If a subnet is too small for a growing application, I’d check for free, non-overlapping space in the VNet and review the subnet’s attached resources before expanding or migrating workloads.

### 70. How would you securely expose an internal application to external users?

**Answer:** I’d place a managed edge or regional entry point in front of the application, use HTTPS and a WAF where appropriate, and keep backend resources on private networks. I’d restrict backend access so only the approved entry point can reach it, and use identity controls and monitoring suited to the application. The exact design depends on whether it needs global reach or only regional access.

**Example:** For a multi-region web app, I could use Front Door with WAF for external HTTPS traffic and route to regional backends. The application servers and database would remain private, with network rules allowing only necessary traffic.