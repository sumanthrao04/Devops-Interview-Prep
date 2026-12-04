### Backup, disaster recovery, and migration

### 166. What is an Azure Recovery Services vault, and what can it protect?

**Answer:** A Recovery Services vault stores and manages backup data and recovery points for supported workloads. These include Azure VMs, SQL Server and SAP HANA running on Azure VMs, Azure Files, and certain on-premises workloads. It can also be used with Azure Site Recovery for replication data.

**Example:** I’d configure a Recovery Services vault to back up application VMs and SQL databases, then set retention policies based on the workload’s recovery requirements. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/backup/backup-support-matrix?utm_source=chatgpt.com)

### 167. What are recovery point objective (RPO) and recovery time objective (RTO)?

**Answer:** **RPO** is the maximum amount of data loss the business can tolerate, measured as time. **RTO** is the maximum acceptable time to restore the service after an outage. The business sets these targets, and the recovery design must be able to meet them.

**Example:** If the agreed RPO is 30 minutes and the RTO is four hours, I’d select replication or backup frequency that limits data loss to 30 minutes and test that the service can be restored within four hours. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/well-architected/design-guides/disaster-recovery?utm_source=chatgpt.com)

### 168. How do Azure Site Recovery and Azure Backup differ?

**Answer:** Azure Site Recovery replicates workloads to a recovery location so they can be failed over during an outage. Azure Backup creates recovery points for restoring data or workloads to an earlier state. Replication supports continuity, while backup supports recovery from deletion, corruption, or unwanted changes.

**Example:** I’d use Site Recovery to bring application VMs online in a secondary region after a regional outage, and Azure Backup to restore a database that was accidentally deleted. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/reliability/concept-business-continuity-high-availability-disaster-recovery?source=recommendations\&utm_source=chatgpt.com)

### 169. How would you design disaster recovery for a multi-tier application?

**Answer:** I’d identify the application’s dependencies and business-approved RPO and RTO, then design recovery for each tier, including compute, database, networking, identity, DNS, and secrets. I’d define the startup order in a recovery plan, automate what’s safe, and test the complete user journey in the recovery environment.

**Example:** For a web, API, and database application, I’d recover the database first, then the API tier, then the web tier, and finally validate DNS, authentication, and an end-to-end transaction. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/well-architected/design-guides/disaster-recovery?utm_source=chatgpt.com)

### 170. What is a planned failover versus an unplanned failover?

**Answer:** A planned failover is initiated while the primary environment is available, allowing the workload to be prepared for transition and, where supported, minimizing or avoiding data loss. An unplanned failover is initiated when the primary site is unavailable, so you select an available recovery point and accept the corresponding potential data loss.

**Example:** I’d use planned failover during a scheduled regional move after synchronizing changes; during a sudden regional outage, I’d use unplanned failover to restore service from the latest suitable recovery point. [Microsoft Learn](https://learn.microsoft.com/azure/site-recovery/site-recovery-failover?utm_source=chatgpt.com)

### 171. How often should a disaster recovery plan be tested, and what evidence should be captured?

**Answer:** There isn’t one schedule that fits every workload; I’d set the frequency based on business criticality, risk, and change rate, and test again after significant architecture changes. A successful Site Recovery test that is older than 180 days can trigger a failover-readiness health issue, so I’d keep tests within the organization’s approved interval. I’d capture timings, recovery point used, validation results, issues, owners, and follow-up actions.

**Example:** I’d run a recovery drill for a critical application at the agreed interval in an isolated network, record actual recovery time against the RTO, and track any failed validation steps to closure. [Microsoft Learn](https://learn.microsoft.com/azure/site-recovery/site-recovery-failover?utm_source=chatgpt.com)

### 172. How do you protect Azure Backup recovery points from deletion or ransomware?

**Answer:** I’d enable soft delete and, where supported, immutable vault settings. I’d also use Multi-user authorization (MUA) with Resource Guard for sensitive backup operations, separate backup administration from workload administration, restrict permissions, and monitor backup changes.

**Example:** If an administrator account is compromised, soft delete and MUA can help prevent the attacker from immediately disabling protection and permanently deleting the recovery points. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/backup/security-overview?utm_source=chatgpt.com)

### 173. What are Azure Migrate and its main assessment capabilities?

**Answer:** Azure Migrate is a hub for discovering, assessing, and planning migrations to Azure. Assessments can evaluate Azure readiness, sizing, and estimated costs; dependency analysis can help identify which servers communicate before grouping workloads into migration waves.

**Example:** Before migrating a three-tier application, I’d use Azure Migrate discovery and dependency mapping to identify its database, authentication, and integration dependencies, then plan a migration wave that keeps those components together. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/migrate/migrate-overview?utm_source=chatgpt.com)

### 174. How would you migrate a VM-based application to Azure with minimal downtime?

**Answer:** I’d inventory and assess the workload, map dependencies, prepare the Azure network and security controls, and use a supported migration method to replicate or transfer the servers. I’d test the migrated environment, agree on a cutover window, stop or quiesce writes as needed, complete final synchronization, switch traffic, and keep a rollback plan ready.

**Example:** For a web application and database, I’d test both tiers in Azure before cutover, then migrate the database at the agreed point, bring up the application tier, and switch DNS or load-balancer traffic after validation. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/migrate/migrate-overview?utm_source=chatgpt.com)

### 175. What are common causes of a failed Azure Site Recovery test failover?

**Answer:** Common causes include insufficient target-region quota or VM capacity, incorrect network or subnet mapping, stale resources from an earlier test, inaccessible DNS or domain controllers, and policies that block resource creation. I’d start with the Site Recovery job error details and check the target configuration, quota, network, DNS, and cleanup status.

**Example:** If a test VM fails to start, I’d check whether the selected VM size is available and permitted in the target region, and confirm that the isolated test network can reach its DNS server. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/site-recovery/site-recovery-failover-to-azure-troubleshoot?utm_source=chatgpt.com)

### 176. How do you fail back after a disaster recovery event?

**Answer:** After the primary environment is ready, I’d confirm the target state and replication direction, synchronize changes back as required by the workload’s recovery method, and perform a planned failover to the original site. I’d validate application health and data, then re-enable protection in the intended direction.

**Example:** If VMs are running in Azure after a site outage, I’d restore connectivity to the primary site, reprotect or reverse replication, perform a planned failback, and confirm the application and database are healthy before returning traffic. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/site-recovery/failover-failback-overview-modernized?utm_source=chatgpt.com)

### 177. How would you recover an accidentally deleted Azure resource?

**Answer:** I’d first check whether that resource type supports soft delete or another recovery feature, and use its documented restore process if available. If it can’t be restored, I’d recreate it from Infrastructure as Code and restore its data from backup. A deleted resource group generally can’t be restored as a group, so I’d check each resource’s recovery options.

**Example:** If a deleted Key Vault has soft delete enabled, I’d recover the vault; if a VM can’t be restored, I’d redeploy it from Terraform and recover its data from backup. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/delete-resource-group?utm_source=chatgpt.com)

### 178. What is the difference between backup, replication, and high availability?

**Answer:** **Backup** keeps recovery points for restoring earlier data or workloads. **Replication** copies changes to another location for failover. **High availability** reduces service interruption when a component fails, typically by keeping redundant capacity available. These address different failure scenarios and are often used together.

**Example:** I’d use availability zones for local component failures, replication for regional recovery, and backups to recover from accidental deletion or data corruption. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/reliability/concept-business-continuity-high-availability-disaster-recovery?source=recommendations\&utm_source=chatgpt.com)

### 179. How do you validate application consistency after restoring a database?

**Answer:** I’d confirm that the restore completed to the intended recovery point, run database integrity checks, and validate schema, key records, and application connectivity. I’d also run application smoke tests and compare the recovered data with expected transaction or business checks.

**Example:** After restoring SQL Server, I’d run `DBCC CHECKDB`, confirm that the application can connect, and test a representative read and write before approving the database for production use. [Microsoft Learn](https://learn.microsoft.com/azure/backup/backup-azure-vms-introduction?utm_source=chatgpt.com)

### 180. What should a runbook contain for a regional outage?

**Answer:** A runbook should define activation criteria, decision-makers, roles, contacts, recovery order, failover steps, validation checks, communications, and failback procedures. It should also include dependencies, access requirements, expected RPO/RTO, and a place to record actions and results.

**Example:** For a regional outage, the runbook could tell the incident lead when to authorize failover, guide the team through database and application recovery, and list the DNS and health checks needed before notifying users. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/well-architected/design-guides/disaster-recovery?utm_source=chatgpt.com)