## 3. Terraform — 50 Questions

### 1. What is Infrastructure as Code, and why use Terraform?

**Answer:** Infrastructure as Code (IaC) means defining infrastructure in version-controlled configuration files. Terraform lets teams review, repeat, and automate infrastructure changes through plans before they are applied.

**Example:** I define an Azure VNet and its subnets in Terraform so development and production can use the same reviewed module with different inputs.

### 2. What are providers, resources, data sources, and modules?

**Answer:** A **provider** lets Terraform communicate with a platform such as Azure. A **resource** creates or manages an object, a **data source** reads an existing object, and a **module** groups configuration into a reusable unit.

**Example:** The AzureRM provider manages a VNet resource, reads an existing subscription with a data source, and a networking module packages the VNet and subnet configuration.

### 3. What is Terraform state, and why is it required?

**Answer:** State records the relationship between Terraform configuration addresses and real infrastructure, along with information Terraform needs to plan changes. Terraform uses it to determine what exists and what needs to change.

**Example:** State maps `azurerm_virtual_network.main` to the actual Azure VNet ID so Terraform can compare its configured address space with the deployed one. [HashiCorp Developer](https://developer.hashicorp.com/terraform/language/state?utm_source=chatgpt.com)

### 4. What is the difference between local and remote Terraform state?

**Answer:** Local state is stored on the machine running Terraform. Remote state is stored in a shared backend, which supports team access and can provide locking; it also needs appropriate access controls and protection.

**Example:** A team stores production state in a restricted Azure Storage container so approved pipeline runs can share it.

### 5. How do you configure an Azure Storage backend for remote state?

**Answer:** Create an Azure Storage account and container, then configure the `azurerm` backend with the storage account, container, and state key. Authenticate securely—such as with workload identity federation or a managed identity—and grant access to the state container.

**Example:**

```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "rg-tfstate"
    storage_account_name = "sttfstateprod"
    container_name       = "tfstate"
    key                  = "network/prod.tfstate"
  }
}
```

**Example:** A production pipeline authenticates with OIDC and writes to `network/prod.tfstate` in the protected state container. Azure Blob Storage supports locking for the AzureRM backend. [HashiCorp Developer](https://developer.hashicorp.com/terraform/language/backend/azurerm?utm_source=chatgpt.com)

### 6. How does state locking work, and what happens if a lock becomes stale?

**Answer:** A backend lock prevents concurrent Terraform operations from writing to the same state at once. If a run appears to have left a stale lock, first confirm no operation is still running; only then use the lock ID to force-unlock it.

**Example:** If a pipeline is canceled during an apply, I check the pipeline and backend lock details before deciding whether a force-unlock is safe. [HashiCorp Developer](https://developer.hashicorp.com/terraform/language/state/locking?utm_source=chatgpt.com)

### 7. Why should Terraform state be treated as sensitive data?

**Answer:** State can contain resource attributes and secret values. Marking a value `sensitive` can hide it in normal output, but it does not necessarily remove it from state.

**Example:** I restrict state container access to the deployment identity and platform team, and avoid storing credentials directly in Terraform configuration. [HashiCorp Developer](https://developer.hashicorp.com/terraform/language/values/outputs?utm_source=chatgpt.com)

### 8. What do `terraform init`, `validate`, `plan`, and `apply` do?

**Answer:** `init` initializes the working directory and downloads providers and modules. `validate` checks configuration structure, `plan` previews proposed changes, and `apply` executes them.

**Example:** A pull request runs `init`, `fmt`, `validate`, and `plan`; an approved deployment then applies the reviewed plan. [HashiCorp Developer](https://developer.hashicorp.com/terraform/cli/init?utm_source=chatgpt.com)

### 9. What is the difference between `terraform plan` and `terraform apply`?

**Answer:** `plan` calculates and displays proposed changes without applying them. `apply` performs the changes; in a pipeline, a saved plan can be reviewed and then applied as the approved change.

**Example:** Before changing an AKS node pool, I review the plan for replacements or downtime, then apply the saved plan after approval.

### 10. What does `terraform destroy` do, and how can you protect critical resources?

**Answer:** `destroy` plans to remove the resources Terraform manages in the selected state. Protect critical resources with controls such as `prevent_destroy`, Azure resource locks, scoped permissions, and production approvals.

**Example:** I add `prevent_destroy` to a critical database resource and require a separate reviewed process before changing that protection.

### 11. What are input variables, locals, and outputs?

**Answer:** **Variables** accept values from the caller, **locals** name and reuse expressions inside a configuration, and **outputs** expose selected values from a module or root configuration.

**Example:** A VNet module accepts a CIDR block as a variable, uses a local to build standard tags, and outputs the VNet ID.

### 12. How do variable files and environment variables affect Terraform inputs?

**Answer:** Terraform inputs can come from variable files, CLI arguments, and environment variables such as `TF_VAR_location`. Use variable files for environment-specific nonsecret values, and understand the input precedence used by your pipeline.

**Example:** A pipeline uses `prod.tfvars` for the production region and sets a temporary value through a protected pipeline variable.

### 13. What are sensitive variables and outputs, and what limitations do they have?

**Answer:** The `sensitive` flag redacts a value in many CLI outputs, but it does not guarantee that the value is absent from state or logs produced elsewhere. Where appropriate, use ephemeral values supported by Terraform and the provider, and secure state regardless.

**Example:** I mark a database password input as sensitive, retrieve it securely at runtime, and still restrict access to the resulting state. [HashiCorp Developer](https://developer.hashicorp.com/terraform/language/values/outputs?utm_source=chatgpt.com)

### 14. What are Terraform modules, and how do you design reusable modules?

**Answer:** A module is a collection of Terraform configuration that can be called from another configuration. A useful reusable module has a clear purpose, documented inputs and outputs, sensible validation, and few assumptions about its caller.

**Example:** I create a storage-account module with inputs for region, replication, and tags, and output the account ID and endpoint.

### 15. How do you version and consume a module from a Git repository or registry?

**Answer:** For a registry module, specify its source and version. For a Git module, pin a stable tag or commit using `?ref=` so future runs do not unexpectedly consume different code.

**Example:** I pin a shared network module to `v2.3.1` and upgrade it through a reviewed pull request. [HashiCorp Developer](https://developer.hashicorp.com/terraform/language/modules?utm_source=chatgpt.com)

### 16. What is the difference between a resource argument and a data source?

**Answer:** A resource argument configures an object Terraform manages. A data source queries an existing object for information that the configuration can use.

**Example:** Terraform creates a subnet with a resource and reads an existing Azure subscription or Key Vault with a data source.

### 17. What is an implicit dependency, and when should you use `depends_on`?

**Answer:** Terraform infers an implicit dependency when one resource refers to another resource’s attribute. Use `depends_on` only when there is a real dependency Terraform cannot infer from the configuration.

**Example:** A VM that references a subnet ID depends on that subnet automatically; I might add `depends_on` if it also requires a separate configuration step with no attribute reference. [HashiCorp Developer](https://developer.hashicorp.com/terraform/language/meta-arguments?utm_source=chatgpt.com)

### 18. How do `count` and `for_each` differ, and when is each appropriate?

**Answer:** `count` creates indexed instances and suits a simple fixed number or conditional resource. `for_each` creates instances keyed by map keys or set members, which is useful when each instance has a stable identity.

**Example:** I use `for_each` for named subnets such as `app`, `data`, and `management`, so adding a subnet does not shift other instances’ indexes. [HashiCorp Developer](https://developer.hashicorp.com/terraform/language/meta-arguments?utm_source=chatgpt.com)

### 19. What is a dynamic block, and what risks can it introduce?

**Answer:** A `dynamic` block generates repeated nested configuration blocks from a collection. It can reduce repetition, but excessive use can make configuration harder to read and troubleshoot.

**Example:** I might use a dynamic block for a variable list of firewall rules, but keep a small fixed set of rules explicit.

### 20. What are lifecycle meta-arguments such as `create_before_destroy` and `ignore_changes`?

**Answer:** Lifecycle meta-arguments change how Terraform handles a resource. `create_before_destroy` can create a replacement before deleting the old resource; `ignore_changes` suppresses selected diffs and should be used only when another system intentionally owns those attributes.

**Example:** If a separate controller owns an autoscaled instance count, I may ignore that specific field while Terraform continues managing the rest of the resource. [HashiCorp Developer](https://developer.hashicorp.com/terraform/language/meta-arguments?utm_source=chatgpt.com)

### 21. What does Terraform refresh do, and how has refresh-only planning changed workflow?

**Answer:** Terraform refreshes its view of remote objects during normal planning. A refresh-only plan lets you review how out-of-band changes would update state before applying that state update.

**Example:** After an approved portal change, I run a refresh-only plan, review the differences, and then update configuration if that change should become the desired state. [HashiCorp Developer](https://developer.hashicorp.com/terraform/cli/commands/refresh?utm_source=chatgpt.com)

### 22. How do you import an existing Azure resource into Terraform state?

**Answer:** First write configuration for the resource, then import the existing Azure resource by its ID into the matching Terraform address. Review the resulting plan and adjust the configuration until it accurately represents the existing resource.

**Example:** I define an Azure Storage Account resource, import its Azure resource ID, and review the plan before allowing Terraform to change anything. [HashiCorp Developer](https://developer.hashicorp.com/terraform/cli/import/usage?utm_source=chatgpt.com)

### 23. What is a Terraform state move, and when would you use `terraform state mv`?

**Answer:** A state move changes a resource’s address in state while keeping it associated with the same real object. It is useful for renaming a resource or moving it into a module; a `moved` block can document the transition for the team.

**Example:** When moving `azurerm_virtual_network.main` into `module.network`, I add a `moved` block so Terraform does not plan to destroy and recreate the VNet. [HashiCorp Developer](https://developer.hashicorp.com/terraform/cli/state/move?utm_source=chatgpt.com)

### 24. What is state drift, and how do you detect and remediate it?

**Answer:** Drift occurs when the real infrastructure differs from the configuration or state because of changes outside Terraform. A plan helps detect it; investigate the change, then either update configuration to adopt it or apply a reviewed plan to restore the intended settings.

**Example:** If someone changes an NSG rule in the portal, I review the plan and confirm whether the rule is an intended change before correcting or adopting it. [HashiCorp Developer](https://developer.hashicorp.com/terraform/enterprise/workspaces/run/modes-and-options?utm_source=chatgpt.com)

### 25. What is the difference between drift correction and replacing a resource?

**Answer:** Drift correction brings an existing resource back in line with configuration or updates configuration to match an approved change. Replacement destroys and recreates a resource, often because a required property cannot be changed in place.

**Example:** A tag correction may update an existing resource, while changing an immutable subnet property could require a planned replacement and migration.

### 26. How do you handle a resource that must not be destroyed during a refactor?

**Answer:** Keep the real resource mapped to the same state object by using a state move or `moved` block when changing its address. Review the plan for deletion or replacement, and use `prevent_destroy` as an additional guard where appropriate.

**Example:** When reorganizing resources into modules, I map the old resource address to the new module address and confirm the plan shows no replacement.

### 27. What does `terraform taint` do, and what is the modern replacement workflow?

**Answer:** `taint` marked a resource for replacement. The recommended workflow is to use `terraform plan -replace=ADDRESS` or `terraform apply -replace=ADDRESS`, which makes the intended replacement visible in the plan.

**Example:** To recreate a test VM, I run a plan with `-replace=azurerm_linux_virtual_machine.test`, review it, then apply the reviewed replacement.

### 28. How do you recover from a failed or partially completed apply?

**Answer:** First stop other applies to the same state. Check the logs and actual Azure resources, then run a fresh plan to see what Terraform believes remains; avoid blindly rerunning or editing state before understanding what succeeded.

**Example:** If a subnet was created before a later resource failed, I confirm the subnet exists, refresh with a new plan, and address only the remaining difference.

### 29. What causes a Terraform state lock, and how do you resolve it safely?

**Answer:** A lock normally indicates another operation is using the state. Check whether that run is active; if it is stale, confirm there is no active writer and use the specific lock ID to force-unlock.

**Example:** Before unlocking a state after an agent timeout, I confirm the pipeline job has stopped and no replacement job is applying to the same environment. [HashiCorp Developer](https://developer.hashicorp.com/terraform/language/state/locking?utm_source=chatgpt.com)

### 30. How do you separate Terraform state across environments or teams?

**Answer:** Give environments or independently managed components separate state files and access controls. Separate state reduces the blast radius of changes and prevents unrelated teams from modifying the same state.

**Example:** I use distinct backend keys for development and production, with production state access limited to the production deployment identity and approved maintainers.

### 31. What are workspaces, and when are they a poor fit for environment separation?

**Answer:** Workspaces let the same configuration use different state instances. They are useful for similar deployments, but can be a poor fit when environments need different configuration, access controls, or release processes.

**Example:** If production has different networking and approval requirements from development, I use separate environment roots and backend keys instead of relying only on workspace names. [HashiCorp Developer](https://developer.hashicorp.com/terraform/language/modules?utm_source=chatgpt.com)

### 32. How do you manage secrets used by Terraform on Azure?

**Answer:** Prefer managed identity or workload identity federation for authentication, and retrieve application secrets from a secret-management system when needed. Avoid committing secrets in configuration or variable files, and secure the state because it may still contain sensitive values.

**Example:** A GitHub Actions workflow federates to Azure, reads an application secret from Key Vault, and uses a restricted backend identity for state access.

### 33. Why can marking a value sensitive still leave it in state?

**Answer:** `sensitive` controls how Terraform displays a value in output; it is not an encryption or state-redaction feature. A resource may still need the value to manage the object, so it can be recorded in state.

**Example:** A sensitive database password can be hidden in plan output but still present in state, so I protect the backend and limit who can read it. [HashiCorp Developer](https://developer.hashicorp.com/terraform/language/values/outputs?utm_source=chatgpt.com)

### 34. How do you authenticate Terraform to Azure in a CI/CD pipeline?

**Answer:** Use workload identity federation or a managed identity where available, with only the Azure permissions Terraform requires. Configure backend and provider authentication deliberately, because they may have separate authorization needs.

**Example:** A pipeline uses OIDC for the AzureRM provider and has only the required role assignments for its target resource group and state container.

### 35. How would you use OIDC federation with Terraform in GitHub Actions or Azure DevOps?

**Answer:** Configure a federated identity credential that trusts the expected repository, branch, or environment identity. The pipeline requests a short-lived token and exchanges it for Azure access, avoiding a stored long-lived client secret.

**Example:** A GitHub Actions production environment authenticates with OIDC, and its federated credential trusts only the repository’s protected production deployment context. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-openid-connect?WT.mc_id=AZ-MVP-5000671\&utm_source=chatgpt.com)

### 36. How do you pin Terraform and provider versions for repeatable deployments?

**Answer:** Set a Terraform CLI version constraint and provider version constraints in configuration. Commit the dependency lock file so provider selections and checksums remain consistent across runs.

**Example:** I pin the AzureRM provider to an approved version range and run the same Terraform CLI version in local development and the pipeline. [HashiCorp Developer](https://developer.hashicorp.com/terraform/language/providers/requirements?utm_source=chatgpt.com)

### 37. What is the Terraform dependency lock file, and should it be committed?

**Answer:** `.terraform.lock.hcl` records the selected provider versions and checksums for the configuration. Commit it so team members and CI use consistent provider packages; pin module versions separately.

**Example:** A provider upgrade changes the lock file in a pull request, where reviewers can see and approve the version change. [HashiCorp Developer](https://developer.hashicorp.com/terraform/language/files/dependency-lock?utm_source=chatgpt.com)

### 38. How do you upgrade a provider version safely?

**Answer:** Upgrade deliberately in a separate change: review provider release notes, update constraints, run `terraform init -upgrade`, and review plans in test and production-like environments before rollout.

**Example:** I test an AzureRM provider upgrade against a nonproduction subscription first and check whether any resources now show unexpected replacements. [HashiCorp Developer](https://developer.hashicorp.com/terraform/cli/commands/init?utm_source=chatgpt.com)

### 39. How do you test Terraform modules before release?

**Answer:** Run formatting and validation checks, review plans using representative inputs, and use module tests or integration tests where the setup supports them. Test in an isolated subscription or environment if the module creates real infrastructure.

**Example:** Before releasing a VNet module update, I validate an example configuration, inspect its plan, and deploy it to a temporary test environment.

### 40. What are `terraform fmt` and `terraform validate`, and what do they not verify?

**Answer:** `terraform fmt` applies standard formatting, while `terraform validate` checks configuration syntax and internal consistency. They do not prove the plan is safe or that Azure will accept the change; use a plan with the intended credentials and environment.

**Example:** A config can pass `validate` but still fail to create a subnet because its CIDR overlaps another subnet. [HashiCorp Developer](https://developer.hashicorp.com/terraform/cli/commands/plan?utm_source=chatgpt.com)

### 41. How do you review a Terraform plan in a pull request?

**Answer:** Check what will be created, changed, destroyed, or replaced, and verify the affected environment and resource scope. Pay particular attention to production deletions, replacements, networking, security settings, and changes to state or identity access.

**Example:** If a production database shows a replacement, I stop approval and investigate the specific attribute causing it before deciding on a migration plan.

### 42. How can policy as code be applied to Terraform plans?

**Answer:** A pipeline can evaluate a Terraform plan—often its JSON representation—against rules and reject noncompliant changes. Policies can check requirements such as approved regions, required tags, encryption, or disallowed public endpoints.

**Example:** A policy check fails a plan that exposes a storage account publicly or omits the required `owner` tag.

### 43. What are common risks of using `-target`?

**Answer:** `-target` applies only part of the dependency graph, so it can leave the overall configuration only partially reconciled. Reserve it for exceptional recovery or troubleshooting and run a normal full plan afterward.

**Example:** If I target one failed resource to recover, I follow up with a full plan to check for other changes that the targeted run did not address.

### 44. How do you manage resource naming and tagging consistently in Terraform?

**Answer:** Define naming and tag conventions centrally using shared module inputs and locals, then validate required values. Azure Policy can provide an additional enforcement layer beyond Terraform.

**Example:** A module builds names from application, environment, and region inputs and applies common `owner`, `environment`, and `costCenter` tags.

### 45. How do you design a Terraform module for an Azure VNet with subnets and NSGs?

**Answer:** Give the module inputs for the VNet address space, subnet definitions, and NSG rules. Create subnet and NSG associations, validate CIDR inputs, and output the VNet and subnet IDs for callers.

**Example:** A platform module accepts a map of subnet names and CIDRs, then creates `app` and `data` subnets with different NSG rule sets.

### 46. How would you troubleshoot a Terraform plan that wants to replace a production resource?

**Answer:** Do not apply until you understand the replacement. Inspect the plan and configuration for immutable property changes, resource address or key changes, drift, and provider behavior; then choose a safe migration, state move, or configuration correction.

**Example:** If changing a `for_each` key makes Terraform show destroy-and-create for a subnet, I check whether a state move can preserve the existing subnet’s address.

### 47. Two engineers need to run Terraform at the same time. How do you prevent conflicts?

**Answer:** Use a remote backend with state locking so operations against the same state are serialized. Also use pipeline concurrency controls for each environment and avoid disabling locking.

**Example:** Development and production can deploy in parallel if they use separate state, while two production applies wait for one another. [HashiCorp Developer](https://developer.hashicorp.com/terraform/language/state/backends?utm_source=chatgpt.com)

### 48. How do you structure Terraform repositories for a growing platform team?

**Answer:** Keep reusable modules separate from environment-specific root configurations, document module inputs and outputs, and assign clear ownership. Give independently managed environments or platform components their own state and deployment workflow.

**Example:** A repository can contain versioned networking and AKS modules, plus separate `dev`, `test`, and `prod` root configurations that consume them.

### 49. Describe a Terraform incident or state issue you handled and how you recovered.

**Answer:** Structure the answer around the impact, how you found the cause, how you restored a safe state, and what you changed to prevent recurrence. Use a real incident from your experience rather than claiming a scenario you did not handle.

**Example:** “A deployment was blocked by a state lock after a canceled pipeline. I verified the run had stopped, checked the lock details, cleared the stale lock, reviewed a fresh plan, and added per-environment pipeline concurrency.”

### 50. What steps would you take to bring manually created Azure infrastructure under Terraform management?

**Answer:** Inventory the resources and dependencies, write configuration that matches them, and import each resource into the correct state address. Review plans carefully, reconcile any drift, and adopt the resources in stages without applying unintended replacements.

**Example:** I import an existing VNet and its subnets, compare the resulting plan with the live configuration, and only enable routine applies after the plan shows the intended changes. [HashiCorp Developer](https://developer.hashicorp.com/terraform/cli/import/usage?utm_source=chatgpt.com)