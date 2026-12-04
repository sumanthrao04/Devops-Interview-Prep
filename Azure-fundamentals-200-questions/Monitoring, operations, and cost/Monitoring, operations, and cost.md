### Monitoring, operations, and cost

### 146. What are Azure Monitor, Log Analytics, and Application Insights?

**Answer:** **Azure Monitor** is the platform for collecting and analyzing telemetry from Azure resources and applications. **Log Analytics** is where you query log data using KQL. **Application Insights** provides application-focused monitoring, including requests, dependencies, exceptions, and distributed traces.

**Example:** I’d use Azure Monitor to review an App Service’s health, Application Insights to find a slow API dependency, and Log Analytics to query related application and platform logs. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-monitor/monitor-azure-monitor?utm_source=chatgpt.com)

### 147. What is the difference between metrics, logs, traces, and events?

**Answer:** **Metrics** are numeric measurements over time, such as CPU percentage. **Logs** are records of activities or conditions. **Traces** follow a request across services, while **events** record notable occurrences such as a deployment or configuration change.

**Example:** During a slow request, I’d check latency metrics, inspect application error logs, follow the distributed trace through the API and database, and compare the timeline with a deployment event. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/monitoring-and-diagnostics/monitoring-overview-metrics?utm_source=chatgpt.com)

### 148. How do you write and run a Kusto Query Language (KQL) query?

**Answer:** KQL queries read from a table and pass data through operators such as `where`, `summarize`, and `project`. I run them in the Logs experience for a Log Analytics workspace or Application Insights resource, then refine the query based on the question I’m investigating.

**Example:** To review recent activity log entries, I could run:  
```kusto
AzureActivity
| where TimeGenerated > ago(24h)
| project TimeGenerated, OperationNameValue, ActivityStatusValue, ResourceGroup
| order by TimeGenerated desc
``` :chatgpt-content-reference{index="2"}
```

### 149. What are diagnostic settings, and where can they send resource logs?

**Answer:** Diagnostic settings select which supported resource logs and metrics to collect and where to send them. Destinations include a Log Analytics workspace, an Azure Storage account, or an Event Hub. Resource logs aren’t collected until diagnostic settings are configured.

**Example:** I’d configure diagnostic settings on a production Key Vault to send audit logs to Log Analytics for investigation and alerting. :chatgpt-content-reference{index="3"}

### 150. How do Azure Monitor alerts differ for metrics and logs?

**Answer:** **Metric alerts** evaluate numeric measurements against thresholds or dynamic thresholds. **Log alerts** run a Log Analytics query on a schedule, which supports more complex conditions involving log data.

**Example:** I’d use a metric alert for sustained high VM CPU, and a log alert for repeated failed sign-ins or a specific error pattern across application logs. :chatgpt-content-reference{index="4"}

### 151. What are action groups, and how do you avoid noisy alerting?

**Answer:** An action group defines who is notified and what automated actions run when an alert fires, such as email, webhook, Azure Function, or Logic App actions. To reduce noise, I’d alert on user-impacting conditions, tune thresholds and evaluation windows, group related alerts, and use alert processing rules for planned maintenance.

**Example:** Instead of paging the team for every brief CPU spike, I’d alert when CPU stays high long enough to affect the service, and route that alert to the on-call team. :chatgpt-content-reference{index="5"}

### 152. How would you build an end-to-end view of a request across services?

**Answer:** I’d instrument the application with distributed tracing, propagate trace context between services, and collect telemetry in Application Insights and Azure Monitor. The application map and transaction diagnostics can help show which service or dependency contributed to a failure or delay.

**Example:** If a user request passes through a frontend, API gateway, and Java backend, I’d use the trace to find whether the delay came from the gateway, backend processing, or a database call. :chatgpt-content-reference{index="6"}

### 153. How do you troubleshoot high CPU or memory use on an Azure VM?

**Answer:** I’d first confirm the time range and affected VM, then compare CPU, memory, and disk metrics with process-level data, system logs, and recent deployments or scheduled tasks. I’d use VM insights or Performance Diagnostics where appropriate, and check whether the issue is application load, a process leak, or a VM sizing constraint.

**Example:** If CPU rises after a release, I’d correlate the spike with the deployment time, identify the top CPU-consuming process, and check its application logs before deciding whether to roll back or scale. :chatgpt-content-reference{index="7"}

### 154. What is Application Insights availability monitoring?

**Answer:** Availability tests send recurring requests to an application from selected locations and report whether it responds and how long it takes. You can create alerts based on failures or slow responses.

**Example:** I’d configure a test against the application’s health endpoint from multiple locations and alert if consecutive checks fail or response time exceeds the agreed target. :chatgpt-content-reference{index="8"}

### 155. How do you set up alerts for Azure service health and planned maintenance?

**Answer:** I’d create Azure Service Health alerts for the services, regions, and subscriptions the workload depends on, then connect them to an action group. This can notify the team about service issues, planned maintenance, and health advisories.

**Example:** If planned maintenance may affect the region hosting production VMs, the alert can notify the operations channel so the team can review workload impact and readiness. :chatgpt-content-reference{index="9"}

### 156. How do you identify which Azure resource is driving a cost increase?

**Answer:** I’d use Cost Analysis to compare the current period with a previous one, then group or filter costs by resource, service, subscription, resource group, and tags. I’d also check for usage changes, newly deployed resources, and cost anomalies before deciding on a fix.

**Example:** If the monthly bill rises, I’d group the cost by resource and discover whether a VM was left running or a logging workspace started ingesting more data. :chatgpt-content-reference{index="10"}

### 157. What are Azure Cost Management budgets, alerts, and exports?

**Answer:** A **budget** sets a spending target for a scope and period. **Alerts** notify stakeholders when actual or forecasted costs reach configured thresholds. **Exports** can send cost data to Storage on a schedule for reporting. A budget alert is a notification and doesn’t automatically stop spending.

**Example:** I’d set a monthly budget for a development subscription, notify the team at selected thresholds, and export cost data so it can be reviewed alongside project tags. :chatgpt-content-reference{index="11"}

### 158. How do reservations and savings plans affect Azure compute costs?

**Answer:** Reservations commit to specific eligible usage and generally fit predictable workloads. Savings plans apply an hourly spending commitment across eligible compute usage, offering more flexibility than a reservation. I’d compare recommendations against actual usage and review commitment utilization before purchasing.

**Example:** For VMs that run consistently with predictable sizes and regions, I’d evaluate reservations; for compute usage that varies across eligible services, I’d consider a savings plan. :chatgpt-content-reference{index="12"}

### 159. How do you reduce costs for nonproduction environments?

**Answer:** I’d identify idle or oversized resources, schedule development systems to stop when they aren’t needed, use autoscaling where suitable, and remove unused disks, IPs, or environments. I’d also check storage tiers, logging volume, and budgets while confirming that changes don’t disrupt testing.

**Example:** I could schedule a development VM to stop overnight and on weekends, then verify that its disk and required test data remain available. :chatgpt-content-reference{index="13"}

### 160. What is the Azure Advisor, and how do you evaluate its recommendations?

**Answer:** Azure Advisor analyzes resource configuration and usage data, then recommends ways to improve cost, reliability, performance, security, and operational excellence. I’d validate each recommendation against application requirements, expected savings or reliability gains, and implementation risk before applying it.

**Example:** If Advisor recommends resizing a VM, I’d compare recent CPU and memory usage and check expected peak demand before changing its size. :chatgpt-content-reference{index="14"}

### 161. What does an Azure resource lock protect, and what does it not protect?

**Answer:** A resource lock applies to Azure Resource Manager control-plane operations: `CanNotDelete` blocks deletion, while `ReadOnly` blocks control-plane changes. Locks don’t generally protect data-plane operations, such as deleting blobs inside a storage account.

**Example:** I’d use a `CanNotDelete` lock to help prevent accidental deletion of a production resource, but I’d separately protect its data with access controls, soft delete, or backups. :chatgpt-content-reference{index="15"}

### 162. How do you automate operational runbooks for recurring Azure tasks?

**Answer:** I’d turn a repeatable, well-understood procedure into a version-controlled script or runbook, authenticate it with an appropriate identity, and add logging, error handling, and a schedule or trigger. I’d test it in a nonproduction environment and make potentially disruptive steps require approval.

**Example:** I could automate stopping tagged development VMs outside working hours and record the VM names and result of each action in the job output. :chatgpt-content-reference{index="16"}

### 163. What is Azure Automation, and when might you use it?

**Answer:** Azure Automation provides runbooks that can execute scheduled or triggered management tasks in Azure, and can also use a Hybrid Runbook Worker for tasks that need access to connected environments. I’d use it for recurring operational work that benefits from a managed schedule, identity, and job history.

**Example:** I could use an Azure Automation runbook to perform a regular inventory check or start and stop nonproduction resources on a schedule. :chatgpt-content-reference{index="17"}

### 164. How do you maintain an inventory of cloud resources and ownership?

**Answer:** I’d use Azure Resource Graph to query resources across the subscriptions I can access, and standardize ownership, application, and environment tags through policy and deployment templates. I’d periodically reconcile the results with the organization’s CMDB or service inventory.

**Example:** I could query all resources missing an `Owner` tag across several subscriptions, then send the results to the relevant teams to correct. :chatgpt-content-reference{index="18"}

### 165. How would you set SLOs and alert thresholds for a production service?

**Answer:** I’d define service-level indicators around user-facing behavior, such as request availability and latency, then set objectives over an agreed evaluation period. I’d alert when the service is at risk of missing its objective or consuming its error budget too quickly, rather than relying only on infrastructure thresholds.

**Example:** If the service’s availability objective is being missed because failed requests are rising, I’d alert the on-call team and investigate the affected endpoint and dependencies.