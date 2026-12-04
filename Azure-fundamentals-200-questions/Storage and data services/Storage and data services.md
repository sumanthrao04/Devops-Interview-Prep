## Storage and data services

### 91. What are the main Azure Storage services and their typical use cases?

**Answer:** Azure Storage includes Blob Storage for object data, Azure Files for managed file shares, Queue Storage for simple messaging, Table Storage for NoSQL key-value data, and managed disks for VM storage. Azure Data Lake Storage Gen2 builds on Blob Storage for analytics workloads.

**Example:** I might store application logs in Blob Storage, share files over Azure Files, and put background-job messages in a queue.

### 92. What is the difference between Blob Storage, Files, Queue Storage, and Table Storage?

**Answer:** Blob Storage stores unstructured objects such as files, images, and backups. Azure Files provides managed file shares accessed through protocols such as SMB or NFS. Queue Storage holds messages for asynchronous processing. Table Storage stores structured NoSQL key-value entities.

**Example:** A web application could store uploaded documents as blobs, share configuration files through Azure Files, queue image-processing work, and store lightweight lookup records in Table Storage. [Microsoft Learn](https://learn.microsoft.com/en-in/azure/storage/common/storage-account-overview?utm_source=chatgpt.com)

### 93. What are hot, cool, cold, and archive blob access tiers?

**Answer:** The tiers are designed for different access patterns and costs. **Hot** is for frequently accessed data, **cool** for infrequently accessed data, **cold** for rarely accessed online data, and **archive** for long-term data that can tolerate hours of rehydration time. Cool, cold, and archive tiers have recommended minimum retention periods of 30, 90, and 180 days respectively, and early deletion charges may apply. Archive is not supported with every redundancy option. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview?utm_source=chatgpt.com)

**Example:** I’d keep active application files in hot, older logs in cool or cold, and long-term compliance copies in archive if the retrieval delay is acceptable.

### 94. What are LRS, ZRS, GRS, RA-GRS, GZRS, and RA-GZRS?

**Answer:** These describe how Azure replicates storage data:

- **LRS:** Copies data within one datacenter.
- **ZRS:** Replicates synchronously across availability zones in one region.
- **GRS:** Replicates locally in the primary region and asynchronously to a secondary region.
- **RA-GRS:** GRS with read access to the secondary region.
- **GZRS:** ZRS in the primary region plus asynchronous replication to a secondary region.
- **RA-GZRS:** GZRS with read access to the secondary region.

Geo-replication is asynchronous, so a secondary may be behind the primary. [Microsoft Learn](https://learn.microsoft.com/en-in/azure/storage/common/storage-redundancy?utm_source=chatgpt.com)

**Example:** For a workload needing protection from a zone outage and a regional disaster, I’d evaluate GZRS. If it also needs to read from the secondary during an outage, I’d consider RA-GZRS where supported.

### 95. How do you choose a storage redundancy option for a workload?

**Answer:** I’d start with the workload’s availability target, recovery objectives, read requirements during an outage, region support, service compatibility, and cost. I’d also distinguish resilience from backup: replication can copy accidental deletion or corruption, so it does not replace a recovery plan.

**Example:** Development data that can be recreated may be suitable for LRS. Business-critical data that must survive a zone failure may require ZRS or GZRS, plus a tested restore process.

### 96. What is a Shared Access Signature (SAS), and how do you limit its exposure?

**Answer:** A SAS is a token that grants scoped access to a storage resource for a defined period and set of permissions. I’d use the narrowest resource scope and permissions, short expiry, HTTPS, and IP restrictions where appropriate. When supported, I’d prefer a user-delegation SAS backed by Entra credentials over one signed with an account key. I’d also avoid placing SAS tokens in logs, source code, or long-lived configuration. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview?utm_source=chatgpt.com)

**Example:** If a client needs to upload one file, I’d issue a short-lived SAS limited to that blob and the required write permission rather than sharing a storage account key.

### 97. How does Azure Storage authentication with Entra ID compare with account keys?

**Answer:** Entra ID supports identity-based authorization through Azure roles and can work with managed identities, making access easier to scope and audit. An account key is a shared secret that can grant broad access to the storage account. I’d prefer Entra ID and managed identities when the service supports the required operation; I’d protect and rotate keys when they’re necessary. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/common/authorize-data-access?utm_source=chatgpt.com)

**Example:** An App Service can use its managed identity with a storage data role to access blobs, rather than keeping an account key in application settings.

### 98. How would you rotate storage account keys without service disruption?

**Answer:** Storage accounts provide two keys, so I’d rotate them in stages. First, I’d identify consumers and confirm they can be updated. Then I’d update consumers from one key to the other, validate access, regenerate the now-unused key, and repeat for any remaining consumers. I’d check whether any SAS tokens depend on the key being regenerated, since those may stop working. Microsoft recommends using Key Vault to manage keys and rotating them regularly. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-keys-manage?utm_source=chatgpt.com)

**Example:** If services currently use key1, I’d switch them to key2 and validate them before regenerating key1. I’d then plan the next rotation for key2.

### 99. What are blob versioning, soft delete, and point-in-time restore?

**Answer:** **Versioning** retains earlier versions of blobs when they change. **Soft delete** retains deleted blobs or versions for a configured period so they can be recovered. **Point-in-time restore** can restore a range of block blobs to an earlier timestamp; it requires versioning, soft delete, and change feed to be enabled. [Microsoft Learn](https://learn.microsoft.com/azure/storage/blobs/soft-delete-blob-overview?utm_source=chatgpt.com)

**Example:** If a deployment accidentally overwrites a group of configuration blobs, versioning or point-in-time restore may help recover the prior content.

### 100. How do lifecycle management policies reduce storage costs?

**Answer:** Lifecycle policies apply rules to blobs based on conditions such as age, last modification, or last access, moving data between tiers or deleting it when it is no longer needed. I’d test the rules against retention requirements and recovery needs before applying them broadly.

**Example:** A policy could move logs from hot to cool after a set number of days, then delete them after the organization’s retention period expires. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview?utm_source=chatgpt.com)

### 101. What are immutable blobs and legal holds used for?

**Answer:** Immutable storage protects blob data from modification or deletion for a defined retention period or while a legal hold is active. It is useful for regulatory retention, audit records, and litigation requirements. I’d confirm the retention rules with the compliance owner before locking a policy, since the protection can intentionally prevent changes or deletion. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/blobs/immutable-storage-overview?utm_source=chatgpt.com)

**Example:** An organization could store finalized audit records under a time-based immutability policy so they cannot be altered during the required retention period.

### 102. How do you securely connect an application to Azure Files?

**Answer:** I’d choose the access method based on the application and protocol. For SMB access, Azure Files supports identity-based authentication options such as AD DS, Microsoft Entra Domain Services, or Microsoft Entra Kerberos, with share-level roles and file or directory permissions. I’d restrict network access—using private connectivity where appropriate—and avoid exposing the storage account key in code. For applications using supported Storage APIs, I’d use Entra ID and a managed identity where possible. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/files/secure-files?utm_source=chatgpt.com)

**Example:** A Windows VM mounting an SMB share could use an approved identity-based authentication setup, with permissions assigned to the application’s group and network access limited to its subnet.

### 103. What is Azure Data Lake Storage Gen2, and how does hierarchical namespace help?

**Answer:** Data Lake Storage Gen2 is Azure Blob Storage with hierarchical namespace enabled. The namespace supports directories and file-system-style operations, including directory-level access control, which is useful for analytics workloads that organize and process large datasets. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/blobs/data-lake-storage-introduction?view=azure-devops\&utm_source=chatgpt.com)

**Example:** A data platform could organize files into `raw`, `processed`, and `curated` directories and apply different access permissions to each.

### 104. What are Azure SQL Database, SQL Managed Instance, and SQL Server on a VM?

**Answer:** **Azure SQL Database** is a managed database service suited to applications that can use a database-level PaaS model. **SQL Managed Instance** offers broader SQL Server compatibility and instance-level features while keeping much of the platform management with Azure. **SQL Server on an Azure VM** provides the most control over the SQL Server engine and operating system, with more maintenance responsibility for the customer. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-sql/azure-sql-iaas-vs-paas-what-is-overview?view=azuresql\&utm_source=chatgpt.com)

**Example:** I’d consider Azure SQL Database for a new app, Managed Instance for a migration needing more instance compatibility, and SQL Server on a VM if the workload requires OS or engine-level control.

### 105. How do SQL failover groups and geo-replication support recovery?

**Answer:** Active geo-replication and failover groups replicate databases to another region. A failover group provides listener endpoints that applications can use after failover, reducing the need to change connection strings. Replication is asynchronous, so I’d account for possible replication lag and data loss, and test the recovery process. [Microsoft Learn](https://learn.microsoft.com/azure/azure-sql/database/auto-failover-group-overview?utm_source=chatgpt.com)

**Example:** If the primary SQL region becomes unavailable, the application can connect through the failover group listener after the secondary is promoted. I’d validate both failover and failback procedures.

### 106. What is Azure Cosmos DB, and what do its consistency levels mean?

**Answer:** Azure Cosmos DB is a globally distributed NoSQL database service. It offers five consistency levels, from strongest to weakest: **Strong**, **Bounded staleness**, **Session**, **Consistent prefix**, and **Eventual**. Stronger consistency provides stricter read guarantees but can affect latency, availability, and throughput; weaker levels can offer more flexibility and performance for distributed reads. [Microsoft Learn](https://learn.microsoft.com/azure/cosmos-db/consistency-levels?utm_source=chatgpt.com)

**Example:** For a user-facing profile app where a user should see their own recent update, session consistency may be suitable. A workload requiring the latest globally committed value on every read may need a stronger level.

### 107. How do partition keys affect Cosmos DB performance and cost?

**Answer:** A partition key determines how items are distributed into logical partitions. A good key spreads storage and request load while matching common query patterns; a poor key can create hot partitions or force expensive cross-partition queries. Cosmos DB charges throughput in request units, so I’d monitor RU consumption as part of tuning. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/cosmos-db/partitioning-overview?utm_source=chatgpt.com)

**Example:** If most queries fetch records by customer, `customerId` might be a candidate partition key. I’d check that one customer cannot dominate the workload and create a hot partition.

### 108. What is Azure Cache for Redis, and what are common cache invalidation challenges?

**Answer:** Azure Cache for Redis is an in-memory cache used to reduce database load and improve response times. Cache invalidation is challenging because cached values can become stale, updates may not invalidate every related key, and many requests can rush to refill an expired item. I’d use deliberate TTLs, invalidation on data changes where appropriate, and protections against cache stampedes.

**Current note:** Microsoft has announced retirement timelines for Azure Cache for Redis and recommends moving existing instances to Azure Managed Redis. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-cache-for-redis/cache-migration-guide?utm_source=chatgpt.com)

**Example:** If product details are cached, I could expire them after a suitable TTL and invalidate the relevant key when the product changes. For an existing Redis deployment, I’d include migration planning in the service lifecycle.

### 109. How do you back up and restore an Azure SQL database?

**Answer:** Azure SQL Database automatically takes backups that support point-in-time restore, geo-restore, and—when configured—long-term retention. I’d choose retention based on recovery and compliance requirements, then practice restoring to a separate database and validate the result. For regional continuity requirements, I’d evaluate geo-replication or failover groups in addition to backups. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-sql/database/automated-backups-overview?view=azuresql\&utm_source=chatgpt.com)

**Example:** If a deployment corrupts data, I could restore the database to a point before the incident and validate it before redirecting the application.

### 110. What are Azure Service Bus queues and topics, and when do you use each?

**Answer:** A **queue** supports point-to-point messaging: a message is typically processed by one consumer. A **topic** supports publish-subscribe messaging: multiple subscriptions can receive their own copy of a message, optionally filtered by rules. Service Bus also supports features such as dead-letter queues and sessions for scenarios requiring ordered processing. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-queues-topics-subscriptions?WT.mc_id=AZ-MVP-5005172\&utm_source=chatgpt.com)

**Example:** I’d use a queue to distribute order-processing work among workers. I’d use a topic if separate billing, inventory, and notification services all need to react to an order-created event.