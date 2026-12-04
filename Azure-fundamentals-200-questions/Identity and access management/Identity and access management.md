## Identity and access management

### 21. What is Microsoft Entra ID, formerly Azure Active Directory?

**Answer:** Microsoft Entra ID is Microsoft’s cloud identity and access management service. It authenticates users and applications, issues tokens, and supports features such as single sign-on, multifactor authentication, Conditional Access, and application identity management.

**Example:** When a user signs in to the Azure portal, Entra ID authenticates them. Azure RBAC then determines which Azure resources they can manage.

### 22. How does Azure RBAC evaluate role assignments at different scopes?

**Answer:** Azure RBAC grants permissions through role assignments that connect a principal, a role, and a scope. Scopes include management group, subscription, resource group, and individual resource. A role assigned at a parent scope is generally inherited by child scopes, so I use the narrowest scope that meets the need. I also check for deny assignments, which can block actions even when a role assignment grants access. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/role-based-access-control/role-assignments?utm_source=chatgpt.com)

**Example:** If a deployment identity only needs to read blobs in one storage account, I’d assign it a suitable data role at that storage account, rather than granting broad access across the subscription.

### 23. What is the difference between an Azure role, an Entra role, and a resource policy?

**Answer:** An **Azure role** grants access to Azure resources, such as managing a VM or reading blob data. A **Microsoft Entra role** grants administrative permissions over identity and directory tasks, such as managing users or app registrations. **Azure Policy** evaluates resource configurations and can audit, deny, or help remediate configurations; it does not grant a user permission to perform actions.

**Example:** An engineer might have an Azure role to deploy to a resource group, while an Entra administrator manages user accounts. A Policy assignment could require the deployed resources to use approved regions.

### 24. What are built-in roles, and when would you create a custom role?

**Answer:** Built-in roles are predefined roles maintained by Microsoft, such as Reader, Contributor, and Storage Blob Data Reader. I’d use one when it provides the permissions needed. I’d consider a custom role when no built-in role fits and the permissions can be kept narrowly scoped. I’d also document and review the custom role over time.

**Example:** If a pipeline needs to restart one app service but should not manage other resources, I’d check whether a built-in role is sufficiently narrow; if not, I’d define a custom role with only the required actions and assign it at the app’s scope.

### 25. What is a managed identity, and how does system-assigned differ from user-assigned?

**Answer:** A managed identity is an identity for an Azure workload whose credentials are managed by Azure. A **system-assigned** identity is tied to one Azure resource and is removed when that resource is deleted. A **user-assigned** identity is a separate resource, can be assigned to multiple supported resources, and has an independent lifecycle. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/active-directory/msi-overview?utm_source=chatgpt.com)

**Example:** For a single App Service accessing Key Vault, I might use its system-assigned identity. If several application instances need the same identity and permissions, a user-assigned identity may be easier to manage.

### 26. How would an application running in Azure authenticate to Key Vault without a stored password?

**Answer:** I’d enable a managed identity on the application and grant that identity only the required Key Vault permissions. The application would request a token through Azure’s identity endpoint or an Azure SDK credential, then use that token to access Key Vault. This avoids placing a client secret or password in the application configuration.

**Example:** An App Service could use its managed identity to retrieve a database credential from Key Vault at runtime. I’d grant the identity only the needed secret access at the appropriate scope.

### 27. What are service principals, and how do they differ from managed identities?

**Answer:** A service principal is an application identity in a Microsoft Entra tenant. It can authenticate with a certificate, a client secret, or—where supported—workload identity federation. A managed identity is a special type of service principal for an Azure resource, with credential management handled by Azure. For Azure-hosted workloads, I’d generally consider managed identity first. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/devops/integrate/get-started/authentication/service-principal-managed-identity?view=azure-devops\&utm_source=chatgpt.com)

**Example:** An Azure VM can use a managed identity to reach a storage account. A CI/CD system running outside Azure might use a service principal with workload identity federation.

### 28. What are workload identity federation and OIDC, and how can they be used in CI/CD?

**Answer:** OpenID Connect (OIDC) is an identity protocol that can provide a signed identity token to a workload. With workload identity federation, Entra ID is configured to trust tokens from an external identity provider, such as GitHub Actions. The pipeline exchanges its trusted OIDC token for an Azure access token, avoiding a long-lived client secret. [Microsoft Learn](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation?utm_source=chatgpt.com)

**Example:** I could configure an Entra app registration or user-assigned managed identity to trust a specific GitHub repository and deployment environment. The workflow would then sign in to Azure using OIDC and receive only the permissions assigned to that identity.

### 29. How do Conditional Access policies improve identity security?

**Answer:** Conditional Access evaluates sign-in signals—such as user, application, location, device status, or risk—and applies controls such as requiring MFA, requiring a compliant device, or blocking access. It lets an organization adapt access requirements to context instead of relying only on a password. I’d plan changes carefully and use report-only evaluation where appropriate before enforcement. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/active-directory/conditional-access/concept-conditional-access-policies?utm_source=chatgpt.com)

**Example:** A policy might require administrators to use MFA and a compliant device when accessing the Azure portal. If a user is unexpectedly blocked, I’d inspect the sign-in details and the policy evaluation.

### 30. What is Privileged Identity Management (PIM), and how do just-in-time role activations work?

**Answer:** PIM helps manage privileged access by allowing users to be **eligible** for a role without keeping that role permanently active. When needed, the user activates the role for a limited period and may need to provide MFA, a reason, or approval, depending on policy. The active assignment is removed when the activation expires. [Microsoft Learn](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-activate-role?utm_source=chatgpt.com)

**Example:** A production support engineer could be eligible for a privileged role, activate it for a scheduled incident response, and provide a justification. Outside that activation window, the elevated role would not remain active.

### 31. How would you implement least privilege for a DevOps team?

**Answer:** I’d separate permissions by task and environment, assign roles to groups where practical, and scope each assignment to the smallest resource set needed. I’d use managed identities or federated identities for automation, PIM for human elevation, and access reviews to catch permissions that are no longer needed. I’d also distinguish deployment permissions from identity administration and production access.

**Example:** A CI/CD identity might be allowed to deploy the application to its production resource group but not assign roles or manage the whole subscription. Engineers could receive read access by default and activate extra access through PIM for a production change.

### 32. How do you investigate an unexpected access denied error in Azure?

**Answer:** I first identify the principal, the exact operation, the target resource, and whether it is a management-plane or data-plane request. Then I check effective access, role assignments and scope inheritance, PIM activation status, deny assignments, Policy results, and service-specific network or firewall restrictions. I also check whether a role change has had time to take effect. For identity sign-in failures, I use Entra sign-in logs; for Azure resource changes, I check the Activity Log. The Azure portal’s **Check access** view can help show a principal’s direct and inherited assignments. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/role-based-access-control/check-access?utm_source=chatgpt.com)

**Example:** If an application can access a storage account’s management settings but gets a 403 reading blobs, I’d verify its **data-plane** role, such as an appropriate Blob Data role, rather than assuming a management-plane Contributor role grants blob access.

### 33. What are access reviews, and how do they help remove stale permissions?

**Answer:** Access reviews let designated reviewers periodically confirm whether users still need access to groups, applications, or privileged roles. Reviewers can approve or remove access based on current responsibilities and usage. They help reduce the risk of permissions remaining after a person changes teams or a project ends. [Microsoft Learn](https://learn.microsoft.com/en-us/entra/id-governance/deploy-access-reviews?utm_source=chatgpt.com)

**Example:** I could schedule a regular review of a production support group. The service owner checks the membership, and access that is no longer required is removed.

### 34. What are Entra ID security groups and dynamic groups used for?

**Answer:** Security groups let administrators manage access for a set of users or service principals together—for example, assigning a group to an Azure role. Dynamic groups use rules based on user or device attributes to add and remove members automatically, subject to the tenant’s licensing and configuration. Group-based access is easier to review and manage than many individual assignments.

**Example:** A security group for a DevOps team could receive Reader access to a development subscription. A dynamic group might automatically include employees whose department attribute matches a defined team.

### 35. How do Azure RBAC and Kubernetes RBAC differ in AKS?

**Answer:** Azure RBAC controls access to Azure resources, such as the AKS cluster resource, its node pools, and supporting resources. Kubernetes RBAC controls permissions inside the Kubernetes API, such as what a user can do in a namespace. AKS can use Microsoft Entra ID for authentication, then Kubernetes RBAC or Azure RBAC for Kubernetes authorization, depending on the cluster configuration. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/aks/kubernetes-rbac-entra-id?utm_source=chatgpt.com)

**Example:** A platform engineer might have Azure permissions to manage the AKS resource, while an application developer has permission to view pods in one namespace but not change cluster-wide resources.

### 36. How do you grant a workload access to a storage account using Entra ID?

**Answer:** I’d give the workload an identity, such as a managed identity, then assign the appropriate storage **data role** at the narrowest scope that supports the requirement. The application would authenticate with Entra ID and request a token for Storage. Management roles and storage data roles serve different permissions, so I’d verify that the role covers the actual data operation. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/common/storage-auth-aad-rbac-cli?utm_source=chatgpt.com)

**Example:** If an App Service needs to read and write blobs in a particular account, I could assign its managed identity **Storage Blob Data Contributor** at that storage account, then verify the application can access the expected container.

### 37. What is a service principal credential, and how should its secrets or certificates be rotated?

**Answer:** A service principal credential is a credential used by an application to prove its identity, typically a client secret or certificate. I’d prefer workload identity federation when supported, or a certificate over a client secret when federation isn’t available. If credentials are required, I’d store them securely, restrict who can retrieve them, set an expiry, monitor usage, and rotate with an overlap period so the application can be updated before the old credential is removed. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/devops/integrate/get-started/authentication/service-principal-managed-identity?view=azure-devops\&utm_source=chatgpt.com)

**Example:** For an integration that still uses a certificate, I’d add the new certificate, update and validate the application, then remove the old certificate after confirming the new one works.

### 38. What is passwordless authentication, and what are common methods for administrators?

**Answer:** Passwordless authentication lets a user sign in without entering a traditional password, using a stronger method tied to a device or cryptographic credential. Common options include passkeys or FIDO2 security keys, Windows Hello for Business, and Microsoft Authenticator phone sign-in. For administrators, I’d choose methods supported by the organization’s security policies and maintain an approved recovery process. [Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-sign-in-log-activity-details?utm_source=chatgpt.com)

**Example:** An administrator could sign in to the Azure portal using a FIDO2 security key and satisfy a Conditional Access policy without entering a password.

### 39. How do sign-in logs and audit logs help with identity investigations?

**Answer:** **Sign-in logs** help investigate authentication: whether a sign-in succeeded, which methods and Conditional Access policies were applied, and what failure reason or error code was recorded. **Audit logs** help investigate changes to identity objects and configuration, such as changes to users, groups, applications, or role assignments. For Azure resource control-plane operations, I’d also check the Azure Activity Log. [Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-sign-in-log-activity-details?utm_source=chatgpt.com)

**Example:** If a user reports being unexpectedly blocked, I’d inspect their sign-in log for the failure reason and applied policy. If a service principal’s permissions changed unexpectedly, I’d look for the corresponding change in Entra audit logs.

### 40. How would you separate human access from application access in production?

**Answer:** I’d use named human identities for engineers and separate workload identities for applications and pipelines. Human access would be group-based, scoped, monitored, and elevated through PIM when needed. Application access would use managed identities for Azure-hosted workloads or federation for supported CI/CD systems, with only the permissions required for their tasks. I’d avoid sharing user accounts or reusing an engineer’s credentials in automation.

**Example:** Engineers could activate time-limited production access through PIM, while a deployment pipeline uses its own federated identity to deploy to a specific production resource group. I’d review both sets of access regularly.