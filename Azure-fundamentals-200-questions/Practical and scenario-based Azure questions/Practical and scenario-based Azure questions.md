### Practical and scenario-based Azure questions

### 181. A VM is running but users cannot connect over SSH or RDP. How do you troubleshoot it?

**Answer:** I’d check the connection path layer by layer: confirm the VM’s IP and access method, inspect effective NSG rules and routes, and verify that firewalls allow the traffic. Then I’d check the guest OS firewall, SSH or RDP service, boot diagnostics, and authentication. Network Watcher’s IP flow verify and connection troubleshooting can help isolate network blocks.

**Example:** If RDP fails, I’d check that TCP 3389 is allowed from the user’s source address at both the subnet and NIC levels, then verify the guest OS firewall and RDP service. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/virtual-machines/troubleshooting/troubleshoot-rdp-connection?utm_source=chatgpt.com)

### 182. An application can resolve a hostname but cannot connect to the service. What do you check?

**Answer:** DNS resolution only confirms that the name maps to an address; it doesn’t prove that the network path or service is working. I’d verify the resolved IP is the intended one, test the service port, and check NSGs, routes, firewalls, the destination listener, and return traffic.

**Example:** If the hostname resolves to a private IP but the app can’t connect on port 443, I’d use Network Watcher to check the route and security rules, then confirm that the destination service is listening on 443. [Microsoft Learn](https://learn.microsoft.com/en-us/troubleshoot/azure/virtual-network/virtual-network-troubleshoot-nsg-blocking-traffic?utm_source=chatgpt.com)

### 183. A deployment succeeds but the app returns HTTP 502. How do you isolate the cause?

**Answer:** I’d identify which component returns the 502, then check its backend health, probe path, port, protocol, hostname, and TLS settings. I’d review Application Gateway or App Service logs and compare the result with the deployment time. If the release caused the failure, I’d roll back while continuing the investigation.

**Example:** If Application Gateway reports an unhealthy backend, I’d check whether the probe uses the correct path and whether the backend certificate and hostname settings match. [Microsoft Learn](https://learn.microsoft.com/en-us/troubleshoot/azure/application-gateway/troubleshoot-http-502-bad-gateway?utm_source=chatgpt.com)

### 184. A private endpoint works from one VNet but not another. What would you investigate?

**Answer:** I’d compare DNS resolution and network access from both VNets. I’d check whether the private DNS zone is linked to the second VNet, whether it has the correct A record, whether custom DNS forwards private-link queries correctly, and whether routes and security rules allow the connection.

**Example:** If the endpoint works from VNet A but its hostname resolves to a public IP from VNet B, I’d check the private DNS zone link and DNS forwarding for VNet B. [Microsoft Learn](https://learn.microsoft.com/en-us/troubleshoot/azure/private-link/troubleshoot-private-endpoint-dns-resolution?utm_source=chatgpt.com)

### 185. An App Service cannot access Key Vault after a deployment. How do you diagnose it?

**Answer:** I’d verify the App Service identity is enabled and has the required Key Vault data permission, such as **Key Vault Secrets User** when using RBAC. Then I’d check the vault reference, networking, VNet integration, private DNS, and whether the vault firewall allows the app’s network path.

**Example:** If the app uses a private Key Vault endpoint, I’d verify that its VNet resolves the vault hostname to the private IP and that the App Service has the necessary VNet routing configured. [Microsoft Learn](https://learn.microsoft.com/azure/app-service/app-service-key-vault-references?utm_source=chatgpt.com)

### 186. A storage account is unexpectedly reachable from the public internet. How do you contain and fix it?

**Answer:** I’d first confirm which public access path is enabled and whether any clients depend on it. Then I’d disable public network access or restrict it to approved networks, configure private connectivity if required, review access logs, and rotate keys or SAS tokens if exposure may have allowed unauthorized access.

**Example:** I’d restrict the storage account to its approved private endpoint, test application access, then use policy and monitoring to catch any future public network changes.

### 187. A database is slow after a release. Which Azure metrics and application signals do you review?

**Answer:** I’d compare the release time with database CPU, data and log I/O, storage, connections, and workload-specific metrics. I’d review query performance and waits, then trace application request latency and database dependency calls to see whether the database is the cause or a downstream symptom.

**Example:** If API latency increased after a release while database CPU stayed normal, I’d inspect the affected request traces and query timings before scaling the database. [learn.microsoft.com](https://learn.microsoft.com/azure/azure-monitor/app/javascript-sdk-configuration?utm_source=chatgpt.com)

### 188. A production workload needs regional resiliency. What requirements do you clarify before designing it?

**Answer:** I’d clarify the business availability target, RPO, RTO, critical user journeys, data consistency requirements, regulatory constraints, and acceptable cost. Then I’d evaluate active-active versus active-passive, regional service availability, traffic routing, capacity, failover dependencies, and how recovery will be tested.

**Example:** If users must continue working during a regional outage with little data loss, I’d assess multi-region deployment and data replication, then test failover and measure the actual recovery time. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/manage/protect?utm_source=chatgpt.com)

### 189. Your team receives an unexpected Azure bill increase. How do you investigate and prevent recurrence?

**Answer:** I’d compare the current bill with earlier periods in Cost Analysis, group costs by resource and service, and check deployment history, usage changes, and cost anomalies. After identifying the driver, I’d take an appropriate action such as rightsizing, scheduling, retention changes, or removing unused resources, then add a budget or alert.

**Example:** If a new workload caused higher monitoring costs, I’d identify the source of increased ingestion and adjust collection or retention without dropping logs required for troubleshooting. [learn.microsoft.com](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/overview-cost-management?utm_source=chatgpt.com)

### 190. A VM Scale Set does not add instances during a traffic spike. What would you check?

**Answer:** I’d check the autoscale profile, metric source, threshold, evaluation window, cooldown, and minimum and maximum instance counts. I’d then inspect autoscale activity and deployment errors, and check regional quota, VM size availability, and whether new instances can provision and join the workload.

**Example:** If the scale rule is based on CPU, I’d confirm that the metric is rising above the configured threshold long enough to trigger scaling and that the maximum instance count hasn’t already been reached. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-troubleshoot?utm_source=chatgpt.com)

### 191. An AKS workload is restarting repeatedly after a node image upgrade. How do you troubleshoot it?

**Answer:** I’d inspect the pod’s events, current and previous container logs, exit code, probes, and resource limits. I’d check node readiness and compare affected workloads on upgraded and unaffected nodes to determine whether the restart is caused by application behavior, resource pressure, probe failures, or a node issue.

**Example:** If the pod shows `OOMKilled` after rescheduling, I’d compare its memory use and limits, then check whether the new node placement exposed a resource requirement the previous node had been masking. [Microsoft Learn](https://learn.microsoft.com/en-us/troubleshoot/azure/azure-kubernetes/availability-performance/troubleshoot-pod-workload-restart?utm_source=chatgpt.com)

### 192. A pipeline can deploy to development but not production. How do you investigate identity and permissions?

**Answer:** I’d compare the production and development pipeline identities, service connections, tenant and subscription, role assignments, and scope. I’d also check federated identity settings, approval gates, Key Vault permissions, network access, Azure Policy, and resource locks, using the error details to identify the failing operation.

**Example:** If production returns `AuthorizationFailed`, I’d verify which identity the pipeline used and whether it has the required role at the production resource group or resource scope.

### 193. A user has Contributor but cannot perform a particular action. What could explain this?

**Answer:** Contributor doesn’t grant every permission: it can’t assign Azure roles, and it may not include the data-plane actions required by a service. I’d also check assignment scope, conditions, deny assignments, resource locks, and Azure Policy if the failure happens during a resource change.

**Example:** A user may be able to manage a storage account’s Azure configuration as Contributor but still lack permission to read or write the blobs inside it. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/role-based-access-control/troubleshooting?utm_source=chatgpt.com)

### 194. A production resource must not be deleted by mistake. What layers of protection do you apply?

**Answer:** I’d use a `CanNotDelete` resource lock where appropriate, restrict permissions through least-privilege RBAC and PIM, and protect recoverable data with backups and soft delete or immutability where supported. I’d also require change review for production and monitor for attempted deletion.

**Example:** I’d place a delete lock on a critical resource and configure protected backups for its data, since the lock alone doesn’t protect data-plane operations such as deleting blobs. [learn.microsoft.com](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources?utm_source=chatgpt.com)

### 195. A workload needs outbound internet access but no inbound public exposure. How would you design networking?

**Answer:** I’d keep the workload on private IPs without a public IP, block unsolicited inbound traffic with network controls, and provide explicit outbound connectivity through a NAT Gateway or Azure Firewall. I’d use firewall rules to limit egress to required destinations and private endpoints for Azure services where appropriate.

**Example:** I’d route a VM subnet’s outbound traffic through Azure Firewall, allow only required package and service endpoints, and leave the VM inaccessible from direct internet connections.

### 196. You need to move a service from a public endpoint to private connectivity. What migration steps do you plan?

**Answer:** I’d inventory all clients and dependencies, create the private endpoint and DNS configuration, and verify routing and access from each consumer network. I’d migrate clients in a controlled sequence, monitor failures, and disable public access once the private path is confirmed.

**Example:** Before disabling a database’s public endpoint, I’d test its private DNS resolution and application connection from every VNet and deployment agent that needs database access. [Microsoft Learn](https://learn.microsoft.com/en-us/troubleshoot/azure/private-link/troubleshoot-private-endpoint-dns-resolution?utm_source=chatgpt.com)

### 197. A region-wide outage occurs. What should your team do in the first hour?

**Answer:** I’d declare or join the incident, confirm the impact through Azure Service Health and application signals, and identify affected user flows and dependencies. The incident lead should compare the situation with the approved RTO and RPO, authorize failover if required, communicate status, and track recovery actions and validation results.

**Example:** If the primary region is unavailable and the recovery plan is approved, I’d coordinate the failover sequence, validate the application in the recovery region, and confirm that users can complete a critical transaction before declaring service restored. [learn.microsoft.com](https://learn.microsoft.com/en-us/azure/service-health/service-health-alert-overview?utm_source=chatgpt.com)

### 198. You discover an expired certificate is causing outages. How do you restore service and prevent recurrence?

**Answer:** I’d renew or reissue the certificate, install or synchronize it to the affected endpoint, verify the hostname and certificate chain, and test the connection from a client. After service is restored, I’d add certificate inventory, expiry alerts, and automated renewal or rotation where supported.

**Example:** For an App Service certificate issue, I’d update the certificate binding, confirm the site serves the renewed certificate, and configure an alert before the next expiry date. [learn.microsoft.com](https://learn.microsoft.com/azure/app-service/configure-ssl-app-service-certificate?utm_source=chatgpt.com)

### 199. A business asks for 99.99% availability. What architecture questions and trade-offs do you discuss?

**Answer:** I’d clarify which user journeys the target covers, how availability is measured, and the acceptable RTO and RPO. Then I’d evaluate zone and regional redundancy, data replication and consistency, failover automation, capacity, testing, and cost; a platform SLA alone doesn’t guarantee that the complete application meets the target.

**Example:** For a critical service, I’d model the whole request path—including application, database, DNS, and dependencies—and test whether the chosen multi-region design can meet the target during a regional failure. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/manage/protect?utm_source=chatgpt.com)

### 200. Describe a difficult Azure production incident you handled, your role, the diagnosis, mitigation, and lessons learned.

**Answer:** Use an incident you personally handled and explain the impact, your investigation, the confirmed cause, the mitigation, and what changed afterward. Don’t present a lab exercise or an unverified guess as a production incident.

**Example:** “During **[real incident]**, users experienced **[impact]**. I checked **[logs, metrics, and recent changes]**, identified **[confirmed cause]**, and helped restore service by **[mitigation]**. Afterward, we added **[alert, runbook, test, or deployment safeguard]** to reduce the chance of recurrence.”