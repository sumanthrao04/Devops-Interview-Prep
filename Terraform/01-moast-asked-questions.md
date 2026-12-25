Below are **200 high-frequency Terraform interview questions** organized from fundamentals through senior production troubleshooting, tailored for a **5-year Senior DevOps Engineer** working across **AWS, Azure, Kubernetes (EKS/AKS/OpenShift), Jenkins, GitHub Actions, Azure DevOps, and Argo CD**. Each question pairs a concise **Concept** with a practical **Example**, reflecting current releases as of **December 2026** (Terraform **1.17.3**, AWS Provider **v6.x**, OpenTofu **v1.13.0**).

---

## 1. Core Architecture, Workflow & Fundamentals (Q1–Q25)

1. **What is Terraform and what core problem does it solve?**
* **Concept:** Declarative Infrastructure as Code (IaC) tool that translates HCL configuration into versioned, repeatable cloud and SaaS API calls tracked via state.
* **Example:** Provisioning identical Multi-AZ VPC, EKS, and RDS setups across `dev`, `staging`, and `prod` instead of clicking through consoles.


2. **How does declarative IaC (Terraform) differ from imperative scripting (Bash/AWS CLI)?**
* **Concept:** Declarative describes *desired end state* and lets Terraform compute the diff; imperative scripts dictate *step-by-step commands* and usually require manual idempotency logic.
* **Example:** Re-running `terraform apply` on an existing VPC yields no changes, whereas repeating `aws ec2 create-vpc` creates duplicates.


3. **Compare Terraform vs AWS CloudFormation vs Azure Bicep vs Ansible.**
* **Concept:** Terraform is multi-cloud/SaaS provisioning with tracked state; CloudFormation/Bicep are cloud-native with no user-managed state file; Ansible is primarily agentless configuration management (OS patching, app setup).
* **Example:** Provision AWS VPC/EKS and Azure VNet/AKS with Terraform, then harden OS packages on bastion/Kafka VMs with Ansible.


4. **Explain Terraform Core vs Terraform Providers.**
* **Concept:** Terraform Core builds the dependency graph, parses HCL, and manages state; Providers are separate gRPC plugin binaries translating graph nodes into target API calls (AWS, Azure, Kubernetes, Helm).
* **Example:** Core runs on your CI runner while `hashicorp/aws` translates `aws_s3_bucket` into AWS S3 SDK calls.


5. **Walk through the core Terraform workflow (`init`, `fmt`, `validate`, `plan`, `apply`, `destroy`).**
* **Concept:** `fmt` formats HCL; `validate` checks syntax/types offline; `init` downloads providers/modules and binds backends; `plan` refreshes state and computes diffs; `apply` executes changes; `destroy` tears down managed resources.
* **Example:** PR checks run `fmt -check`, `validate`, and `plan -out=tfplan`; protected merges run `apply tfplan`.


6. **What happens internally during `terraform init`?**
* **Concept:** Initializes the backend, downloads required provider binaries matching `.terraform.lock.hcl` (or constraints), installs referenced modules into `.terraform/modules`, and verifies checksums.
* **Example:** Passing `-backend=false` in CI lets you run `validate` without AWS/Azure backend credentials.


7. **Why use `terraform plan -out=tfplan` followed by `terraform apply tfplan`?**
* **Concept:** Saves the exact planned graph, variable values, and provider diff into a binary plan file so `apply` executes strictly what reviewers approved—and skips re-prompting.
* **Example:** Prevents a resource added by another commit or drift between PR review and merge from slipping into production unreviewed.


8. **How does Terraform determine execution order when creating/destroying resources?**
* **Concept:** Builds a **Directed Acyclic Graph (DAG)** from implicit references (`aws_subnet.a.vpc_id`) and explicit `depends_on` edges, running independent branches in parallel (default parallelism `10`).
* **Example:** Subnets automatically wait for `aws_vpc.main.id`, while an IAM policy and an S3 bucket can create concurrently.


9. **What is the difference between implicit and explicit (`depends_on`) dependencies?**
* **Concept:** Implicit derives automatically from attribute interpolation; `depends_on` forces ordering when Terraform cannot see a runtime dependency in HCL.
* **Example:** Making `helm_release.alb_controller` use `depends_on = [aws_iam_role_policy_attachment.lbc]` ensures IAM propagates before the controller starts.


10. **Why can overusing `depends_on` on modules or data sources slow plans?**
* **Concept:** Forces downstream data sources to defer reads until apply time (`(known after apply)`), shrinking preview visibility and serializing the graph.
* **Example:** Putting `depends_on` on a data source reading an existing VPC turns clean static plan diffs into unknown cascades.


11. **What does `terraform validate` catch vs what does it miss?**
* **Concept:** Checks HCL syntax, attribute names, types, and duplicate declarations locally—it does not verify live cloud quotas, IAM permissions, globally unique bucket names, or backend reachability.
* **Example:** A valid `aws_s3_bucket` name already taken globally passes `validate` and fails only during `apply`.


12. **What is `terraform plan -detailed-exitcode` used for?**
* **Concept:** Returns `0` for no changes, `1` for error, and `2` when changes/drift are detected—ideal for automated drift alerts in CI.
* **Example:** A nightly GitHub Actions/Jenkins drift job triggers a Slack alert whenever exit code equals `2`.


13. **What is the difference between `terraform apply -refresh-only` and legacy `terraform refresh`?**
* **Concept:** `refresh` mutates state silently without preview; `apply -refresh-only` shows the exact state diff for review and approval before updating state—without modifying live cloud resources.
* **Example:** Safely reconciling manually updated RDS tags into `terraform.tfstate` without touching the running database.


14. **How does `terraform plan -minimal-refresh` (Terraform 1.17+) help large roots?**
* **Concept:** Refreshes only resources that have proposed configuration changes instead of querying every unchanged resource in state.
* **Example:** Speeds up targeted microservice tweaks inside a root stack holding hundreds of cloud resources.


15. **What is the difference between `terraform apply -replace` and deprecated `terraform taint`?**
* **Concept:** `taint` mutated the state file to mark a resource broken ahead of time; `-replace="aws_instance.web"` plans and previews the destroy-and-recreate inside one atomic `plan`/`apply` pass without mutating state prematurely.
* **Example:** Replacing one misbehaving EC2 instance cleanly without leaving a tainted flag behind if a teammate runs `plan` first.


16. **When is `terraform apply -target=...` justified, and why is it risky?**
* **Concept:** Limits planning/applying to a subset of resources (e.g., emergency recovery or breaking rare provider cycles); risky for routine deploys because it can leave partial, drifted dependencies and skip downstream updates.
* **Example:** Bootstrapping an EKS VPC target temporarily during a stuck tear-down recovery, followed by a full un-targeted `plan`.


17. **What are `terraform console`, `terraform show`, and `terraform graph`?**
* **Concept:** `console` evaluates HCL expressions interactively against state; `show` inspects state or saved binary plans (human or `-json`); `graph` exports the DAG (supports `-format=mermaid` in Terraform 1.16+).
* **Example:** Testing a complex `cidrsubnet()` loop in `terraform console` before putting it in `vpc.tf`.


18. **Why should a Terraform `resource` block stay idempotent?**
* **Concept:** Running the same HCL repeatedly should converge to identical state with `0 to add, 0 to change, 0 to destroy` once applied.
* **Example:** Using `timestamp()` inside an EC2 `user_data` or tag creates perpetual diffs on every single `plan`.


19. **What is HCL (HashiCorp Configuration Language)?**
* **Concept:** Human-readable declarative language supporting blocks, arguments, typed expressions, and functions—with an equivalent JSON syntax (`.tf.json`) for machine generation.
* **Example:** Defining `aws_vpc` in `.tf` files while tooling like CDKTF emits `.tf.json`.


20. **How does Terraform merge multiple `.tf` files in one directory?**
* **Concept:** Loads all `.tf` and `.tf.json` files in a directory alphabetically as a single flat root module—filenames are strictly for human readability.
* **Example:** Splitting `vpc.tf`, `eks.tf`, `rds.tf`, `variables.tf`, and `outputs.tf` behaves identically to concatenating them into one `main.tf`.


21. **What are `_override.tf` files and when should you avoid them?**
* **Concept:** Files ending in `_override.tf` (or named `override.tf`) merge onto and override matching blocks declared in regular `.tf` files; generally discouraged in prod repos because they obscure true values during PR review.
* **Example:** Temporarily overriding a module source locally while debugging an unpublished patch—kept out of Git.


22. **What is the difference between a `resource` block and a `data` source?**
* **Concept:** `resource` creates, updates, and destroys infrastructure owned by that state; `data` performs read-only lookups against external or pre-existing resources.
* **Example:** Looking up the latest Amazon Linux AMI via `data "aws_ami"` instead of hardcoding region-specific AMI IDs.


23. **How does Terraform handle `provider` configuration vs `required_providers`?**
* **Concept:** `required_providers` (inside `terraform {}`) declares plugin source addresses and version constraints; `provider` blocks configure authentication, default tags, regions, and endpoints.
* **Example:** Pinning `hashicorp/aws` to `~> 6.0` in `required_providers`, while setting `default_tags` inside `provider "aws"`.


24. **Does Terraform automatically roll back if `apply` fails halfway through?**
* **Concept:** No—unlike CloudFormation, successfully created resources remain live and recorded in state; Terraform converges forward once you fix the failing error and re-run `apply`.
* **Example:** Creating 6 of 10 resources before hitting an EC2 vCPU quota leaves those 6 live until you raise the quota and re-apply.


25. **What is the `terraform_data` resource and how did it replace `null_resource`?**
* **Concept:** Built-in replacement for `hashicorp/null`'s `null_resource` with no external provider download, supporting `triggers_replace`, `input`/`output`, and (since 1.16) a `store` block for persisting ephemeral/sensitive values across plan and apply.
* **Example:** Triggering a provisioner or tracking a checksum change when an artifact file hash updates.



---

## 2. Variables, Outputs, Data Sources, Locals & HCL Expressions (Q26–Q50)

26. **What is the exact variable precedence order in Terraform (lowest to highest)?**
* **Concept:** `default` → `TF_VAR_*` env vars → `terraform.tfvars` → `terraform.tfvars.json` → `*.auto.tfvars` / `*.auto.tfvars.json` (lexical order) → `-var` and `-var-file` CLI flags (last flag wins).
* **Example:** Passing `-var-file="prod.tfvars"` overrides a default `instance_type = "t3.micro"` safely.


27. **Compare `variable` vs `locals` vs `output`.**
* **Concept:** `variable` accepts external inputs; `locals` computes reusable internal values/expressions (like naming prefixes and merged tags); `output` exposes values to CLI users, parent modules, or `terraform_remote_state`.
* **Example:** Using `local.name_prefix = "${var.project}-${var.env}"` across VPC, ALB, and RDS resources.


28. **Explain primitive vs complex types in Terraform.**
* **Concept:** Primitives: `string`, `number`, `bool`. Collections: `list(T)`, `set(T)`, `map(T)`. Structural: `tuple([...])`, `object({...})`. `any` defers type inference.
* **Example:** Using `optional(string, "gp3")` inside an `object({...})` type avoids breaking existing module callers when adding new attributes.


29. **Compare `count` vs `for_each` (and why `for_each` usually wins for named infra).**
* **Concept:** `count` indexes resources numerically (`[0]`, `[1]`); removing index `0` shifts later indices and triggers destroy/recreate cascades. `for_each` keys resources by stable string keys (`["orders"]`, `["billing"]`), isolating additions/removals.
* **Example:** Using `for_each = toset(["orders", "payments"])` lets you delete `"orders"` without recreating `"payments"`.


30. **Why can't `count` or `for_each` accept values unknown until apply time?**
* **Concept:** Terraform builds the full resource graph during `plan`; if a map key or list length depends on a newly created resource ID/output, Terraform cannot know how many resource instances exist ahead of time.
* **Example:** Using `data.aws_availability_zones.available.names` works at plan time, whereas `keys(aws_subnet.created)` inside a `for_each` of the same run fails.


31. **How do you conditionally create a resource in Terraform?**
* **Concept:** Use `count = var.create_nat ? 1 : 0` (reference via `[0]` or `try(aws_nat_gateway.this[0].id, null)`) or `for_each = var.create_nat ? toset(["main"]) : toset([])`.
* **Example:** Creating dual NAT Gateways in `prod` (`var.enable_ha_nat = true`) and a single NAT in `dev`.


32. **Explain `for` expressions (list vs map comprehension and filtering).**
* **Concept:** `[for v in list : upper(v) if v != "skip"]` outputs a tuple/list; `{for k, v in map : k => v.id}` outputs an object/map. Add `...` to group duplicate keys (`k => v...`).
* **Example:** Building a subnet-ID map keyed by Availability Zone: `{for az, s in aws_subnet.private : az => s.id}`.


33. **What is the splat expression `[*]` and when does it differ from a `for` expression?**
* **Concept:** Shorthand extracting an attribute from a list/tuple (`aws_subnet.private[*].id`); does not work directly on maps (`for_each` sets require `values(aws_subnet.private)[*].id` or a `for` loop).
* **Example:** Extracting all private EC2 IDs cleanly from a `count`-based block into an output list.


34. **What are `dynamic` blocks and when should you avoid them?**
* **Concept:** Generates repeated nested configuration blocks (like Security Group `ingress {}` rules or ALB `condition {}`) dynamically from a variable; overusing them hurts readability when static blocks or standalone rule resources are clearer.
* **Example:** Generating multiple listener header rules dynamically inside an ALB resource (prefer standalone `aws_vpc_security_group_ingress_rule` for SGs to prevent inline rule conflicts).


35. **Explain `try()` vs `can()` vs `coalesce()`.**
* **Concept:** `try(expr1, expr2)` returns the first expression evaluating without error; `can(expr)` returns `bool` (popular in `validation {}` blocks); `coalesce(a, b)` returns the first non-null, non-empty string/value.
* **Example:** `validation { condition = can(cidrhost(var.vpc_cidr, 0)) }` checks CIDR validity before plan proceeds.


36. **Explain `merge()`, `flatten()`, `concat()`, `zipmap()`, and `distinct()`.**
* **Concept:** `merge()` combines maps (later keys win); `flatten()` collapses nested lists; `concat()` joins lists; `zipmap(keys, vals)` builds a map; `distinct()` removes duplicates.
* **Example:** Combining module `default_tags` with caller overrides using `merge(local.common_tags, var.tags)`.


37. **How does `cidrsubnet(prefix, newbits, netnum)` work?**
* **Concept:** Calculates deterministic non-overlapping subnet CIDRs from a VPC supernet without manually typing IP math.
* **Example:** `cidrsubnet("10.0.0.0/16", 8, 1)` returns `"10.0.1.0/24"`; `cidrsubnet("10.0.0.0/16", 4, 2)` returns `"10.0.32.0/20"`.


38. **What is `templatefile()` and how does it beat deprecated `data.template_file`?**
* **Concept:** Built-in function rendering template files (`user_data.sh.tftpl`) locally with typed variables and loops—no extra provider binary required.
* **Example:** Rendering EC2 Spring Boot bootstrap `user_data` injecting S3 bucket name and CloudWatch config path.


39. **Explain `jsonencode()` / `yamlencode()` vs heredoc (`<<EOF`) strings.**
* **Concept:** `jsonencode()`/`yamlencode()` produce valid escaped JSON/YAML guaranteed against stray trailing commas or injection bugs, while raw heredocs easily break on special characters or quotes.
* **Example:** Authoring IAM policies or Kubernetes ConfigMaps via `jsonencode({...})` or `aws_iam_policy_document`.


40. **How do `variable` `validation` blocks work, including cross-variable checks?**
* **Concept:** Enforce constraints (regex, CIDR range, enum) on inputs and return readable error messages; modern Terraform supports referencing other variables/locals inside validation conditions (check blocks handle runtime post-plan invariants too).
* **Example:** Rejecting `env == "prod"` if `var.multi_az == false` right during `plan`.


41. **What does `sensitive = true` on a variable or output actually protect (and NOT protect)?**
* **Concept:** Redacts the value from CLI terminal output and plan logs (`(sensitive value)`), **not** from `terraform.tfstate`—state still stores regular attributes in plaintext!
* **Example:** Always pair sensitive values with encrypted remote backends and **ephemeral/write-only** attributes (1.11+) when hiding secrets from state.


42. **What are `nullable = false` variables?**
* **Concept:** Prevents callers from passing explicit `null` to override a variable's default value (default `nullable = true` replaces defaults with `null`).
* **Example:** Ensures `var.retention_days` falls back to `14` instead of failing on `null` inside downstream resources.


43. **How do `file()` vs `filebase64()` vs `filesha256()` help trigger updates?**
* **Concept:** `file()` reads UTF-8 text; `filebase64()` encodes binaries; `filesha256()` produces a content hash (often passed to `etag` or `source_code_hash`).
* **Example:** Setting `etag = filemd5("dist/index.html")` ensures S3 updates static objects whenever contents change.


44. **What are `output` type constraints (Terraform 1.15+) and why use them?**
* **Concept:** Explicit `type = string` (or object/list) constraints inside `output` blocks validate and document module outputs just like input variables.
* **Example:** Catching an accidental output type change from `string` to `list(string)` before breaking downstream module callers.


45. **How do `deprecated` variables and outputs (Terraform 1.15+) simplify module evolution?**
* **Concept:** Adding `deprecated = "Use X instead"` emits structured diagnostics whenever callers pass the old variable or reference the old output.
* **Example:** Giving 20 consuming squads deprecation warnings before removing a legacy `subnet_id` variable in v2.0.


46. **Explain `one()`, `element()`, and `lookup()`.**
* **Concept:** `one()` returns the single element of a 1-item list (or `null` if empty, error if >1); `element()` wraps around via modulo; `lookup(map, key, default)` retrieves keys safely with fallback.
* **Example:** `lookup(var.instance_sizes, var.env, "t3.medium")` picks `m6i.large` for prod and defaults safely otherwise.


47. **What does the `moved` block vs `lookup` with `for_each` solve when inputs are lists?**
* **Concept:** Convert lists to maps keyed by unique immutable strings before `for_each` (`{for s in var.services : s.name => s}`), avoiding positional index shifts.
* **Example:** Reordering microservices in a `.tfvars` list triggers zero resource replacements.


48. **What is `precondition` vs `postcondition` inside `lifecycle`?**
* **Concept:** `precondition` validates assumptions *before* creating/updating a resource (e.g., AMI architecture matches instance type); `postcondition` verifies attributes *after* reading/applying (e.g., subnet exists in expected AZ).
* **Example:** Failing fast with a custom error if a referenced VPC has `enable_dns_hostnames == false`.


49. **What are `check` blocks (Terraform 1.5+)?**
* **Concept:** Continuous assertions evaluated during `plan`/`apply` that emit **warnings** (do *not* block apply), supporting scoped `data` lookups such as HTTP health checks.
* **Example:** Warning the operator if the newly deployed ALB `/actuator/health` endpoint does not return `200 OK`.


50. **How do `yamldecode()` and `jsondecode()` bridge Terraform with Kubernetes/Helm?**
* **Concept:** Parse existing external YAML/JSON config files directly into HCL maps/objects for looping or validation.
* **Example:** Driving `aws_ecr_repository` creation from a single shared `services.yaml` inventory file.



---

## 3. State Management, Remote Backends & Locking (Q51–Q75)

51. **What is `terraform.tfstate` and why does Terraform need it?**
* **Concept:** JSON mapping linking HCL resource addresses (`aws_vpc.main`) to real cloud resource IDs (`vpc-0abc...`), metadata, dependencies, and cached attributes for fast diffs and cleanup.
* **Example:** Without state, Terraform cannot tell whether an S3 bucket was renamed, needs deletion, or already exists.


52. **Why should teams avoid committing `terraform.tfstate` to Git?**
* **Concept:** State often holds sensitive values in plaintext (even `sensitive = true` inputs), lacks atomic locking against concurrent runs, and bloats Git history with noisy diffs.
* **Example:** Use an encrypted remote backend (`s3`, `azurerm`, `gcs`, or HCP Terraform) instead.


53. **Explain the modern AWS S3 backend configuration (`use_lockfile = true`).**
* **Concept:** Uses S3 conditional writes to create a `.tflock` file alongside state directly in S3—replacing legacy DynamoDB locking (`dynamodb_table`, which is deprecated).
* **Example:** Enabling `encrypt = true`, `use_lockfile = true`, S3 Bucket Versioning, and Block Public Access on one bootstrap state bucket.


54. **Which IAM permissions are needed for the S3 backend with `use_lockfile = true`?**
* **Concept:** `s3:ListBucket` on the bucket, `s3:GetObject` + `s3:PutObject` on the state object key, and `s3:GetObject` + `s3:PutObject` + **`s3:DeleteObject`** on the `*.tflock` object path (plus KMS permissions if SSE-KMS is used).
* **Example:** Omitting `s3:DeleteObject` on `*.tflock` causes every run to hang unable to release its own lock!


55. **How do you migrate safely from `dynamodb_table` locking to S3 native `use_lockfile = true`?**
* **Concept:** Keep both parameters configured temporarily in a transition window if older runners share access, confirm all CI runners run Terraform 1.11+/supported versions with `*.tflock` IAM rights, run `terraform init -reconfigure`, verify lock acquisition, then remove `dynamodb_table` and retire the table.
* **Example:** Prevents breaking concurrent jobs while shifting away from deprecated DynamoDB flags.


56. **How does the Azure `azurerm` backend handle remote state locking and authentication?**
* **Concept:** Stores state as a Blob inside Azure Storage Account Container using **native Blob Storage leases** for locking—no separate lock table needed. Recommended auth uses Microsoft Entra ID (`use_azuread_auth = true`) via OIDC/Workload Identity Federation or Managed Identity rather than Storage Access Keys or SAS tokens.
* **Example:** Granting the CI Managed Identity `Storage Blob Data Contributor` on the `tfstate` container.


57. **Why bootstrap the remote state bucket outside of the Terraform stack that uses it?**
* **Concept:** Prevents a chicken-and-egg cycle where the backend state lives inside a bucket managed by that very state file.
* **Example:** Create the state bucket/container once via a tiny bootstrap CLI script or separate local-state bootstrap stack stored safely.


58. **What happens during `terraform state lock` and why is locking critical?**
* **Concept:** Prevents two engineers or CI jobs from modifying the same state concurrently, which would otherwise overwrite JSON entries and orphan or corrupt cloud resources.
* **Example:** Pipeline B fails immediately with `Error acquiring the state lock` while Pipeline A applies a VPC route change.


59. **How do you unblock a stuck state lock safely?**
* **Concept:** First verify *no* active CI job, engineer, or CloudTrail/Azure Activity mutation is currently running. Then copy the Lock ID from the error and run `terraform force-unlock <LOCK_ID>`, followed immediately by `terraform plan` to confirm state health.
* **Example:** Recovering cleanly after a Jenkins agent gets OOM-killed mid-apply.


60. **What is `terraform_remote_state` and what are its security/coupling trade-offs?**
* **Concept:** Reads outputs from another Terraform root's state file. Trade-off: requires granting the consumer read access to the producer's *entire* state file (potentially exposing unrelated secrets!) and couples stacks tightly.
* **Example:** Many platform teams prefer publishing VPC/subnet IDs into **SSM Parameter Store** or **Azure Key Vault/App Config** and reading them via data sources instead.


61. **Compare `terraform state mv` vs `moved {}` blocks.**
* **Concept:** `state mv` mutates remote state imperatively from CLI (easy to forget on other envs). Declarative `moved {}` blocks live in Git, apply cleanly across Dev → Staging → Prod pipelines during `plan`/`apply`, and keep PR audit history.
* **Example:** Renaming `aws_subnet.pub` to `aws_subnet.public` or wrapping resources into `module.vpc` with zero destroy/recreate.


62. **Compare `terraform state rm` vs `removed {}` blocks.**
* **Concept:** `state rm` stops tracking a resource immediately via CLI without destroying it. Declarative `removed { from = ... lifecycle { destroy = false } }` achieves the same handoff cleanly through CI/CD review (and defaults to destroying if `destroy = true`).
* **Example:** Handing an AKS Ingress or Helm release over from Terraform to Argo CD without deleting live workloads.


63. **What is the difference between `lifecycle { destroy = false }` (Terraform 1.16+) and `prevent_destroy = true`?**
* **Concept:** `prevent_destroy = true` **aborts** any plan attempting to destroy the resource (a safety guardrail). `destroy = false` **removes the resource from state without destroying it** in the cloud—treating it like a hand-off switch rather than a deletion blocker.
* **Example:** Misreading `destroy = false` as a protection lock on RDS risks silently orphaning your database from Terraform state!


64. **What is the Terraform state `serial` and `lineage`?**
* **Concept:** `lineage` is a unique UUID created when state initializes (blocks overwriting unrelated projects' state); `serial` increments by 1 on every state write to detect stale concurrent writes.
* **Example:** If someone mistakenly pushes an older local backup with a lower `serial`, Terraform rejects it unless forced carefully.


65. **How do you recover if someone accidentally deletes `terraform.tfstate` from S3 or Azure Blob?**
* **Concept:** Restore the previous object version directly from **S3 Bucket Versioning** (or Azure Blob Soft Delete / Versioning), then run `terraform plan` to confirm convergence—zero live resources recreated.
* **Example:** Always turn on versioning + deletion protection/MFA policies on backend state buckets.


66. **How do you break up a monolithic state file that takes 15–20 minutes to plan?**
* **Concept:** Split by **blast radius and change cadence**: `01-network/`, `02-data-rds/`, `03-eks-cluster/`, `04-app-addons/`. Smaller roots plan faster, reduce API throttling, and limit who can touch stateful resources.
* **Example:** An app-layer typo cannot accidentally propose changes to Prod VPC or Multi-AZ RDS.


67. **How do you migrate a backend (e.g., local → S3, or splitting one key into another)?**
* **Concept:** Update the `backend {}` block, run `terraform init -migrate-state` (answer `yes` to copy existing state), inspect `terraform plan` expecting `0` changes, then delete the old state copy once verified.
* **Example:** Use `-reconfigure` (not `-migrate-state`) only when intentionally pointing to a different existing backend without copying.


68. **What is partial backend configuration (`-backend-config`)?**
* **Concept:** Keeps common backend keys omitted from `backend.tf` and injects bucket/key/region dynamically via `-backend-config=dev.hcl` at `init` time.
* **Example:** Handy inside reusable CI templates where `key` changes dynamically per PR or environment.


69. **Can you use variables inside a `backend {}` block?**
* **Concept:** No—Terraform initializes backends before evaluating variables or locals. Use folder-per-environment layouts, partial `-backend-config`, or Terragrunt `generate` blocks instead.
* **Example:** Passing `-backend-config="key=${ENV}/terraform.tfstate"` inside a pipeline job.


70. **Compare Terraform `Workspaces` vs directory-per-environment vs Terragrunt.**
* **Concept:** Workspaces share identical HCL across multiple states (good for ephemeral PR previews); directory-per-env allows diverging architectures, explicit version pinning, and clearer blast-radius separation; Terragrunt wraps directories with DRY remote-state generation and cross-stack orchestration.
* **Example:** Senior teams generally favor folder-per-env (or Terragrunt) for Prod so testing a provider upgrade in Dev never touches Prod workspaces.


71. **What does `terraform state pull` and `terraform state push` do?**
* **Concept:** `pull` downloads raw remote state JSON to stdout (for backups/inspection); `push` overwrites remote state manually (last-resort recovery only—high risk if serial/lineage misused!).
* **Example:** Exporting a quick backup (`terraform state pull > backup.tfstate`) right before major `state mv` surgery.


72. **How do you handle state encryption in Terraform vs OpenTofu?**
* **Concept:** HashiCorp Terraform relies on **backend-side encryption** (SSE-KMS on S3, Azure Storage Encryption, or HCP Terraform encryption) plus ephemeral/write-only attributes. **OpenTofu (1.7+)** additionally offers **native client-side state & plan encryption** (AES-GCM via KMS/Key Vault/PBKDF2).
* **Example:** Even with S3 SSE-KMS, lock IAM policies strictly so general developers cannot call `s3:GetObject` on the state bucket.


73. **What is the `terraform state show` `-json` enhancement (Terraform 1.16+)?**
* **Concept:** Outputs machine-readable JSON for single state resources (alongside `terraform workspace list -json`) without pulling and piping the whole state file through `jq`.
* **Example:** Scripting targeted CI drift audits cleanly against a single resource address.


74. **Why should Terraform state buckets use separate AWS accounts or strict SCP/IAM isolation?**
* **Concept:** Anyone able to read Prod `terraform.tfstate` can inspect sensitive infra metadata and plaintext attributes; anyone able to write it can hijack or destroy managed resources on the next apply.
* **Example:** Putting state buckets inside a locked `Infra-State` or `Shared-Services` account accessible solely to CI execution roles and break-glass admins.


75. **How do `state list`, `state show`, and `state replace-provider` help maintenance?**
* **Concept:** `state list` enumerates tracked resource addresses; `state show` prints full stored attributes; `state replace-provider` updates provider source URIs in state (e.g., migrating registry namespaces or forks to OpenTofu).
* **Example:** Switching `registry.terraform.io/hashicorp/aws` references cleanly to a private mirror URI.



---

## 4. Modules, Providers, Versioning & Code Organization (Q76–Q100)

76. **What is the difference between a root module and a child module?**
* **Concept:** Every directory where you run `terraform apply` is a root module; directories invoked via `module "..." { source = ... }` are child modules encapsulating reusable resources.
* **Example:** `environments/prod/` is a root module calling child modules `modules/vpc`, `modules/eks`, and `modules/rds`.


77. **How do you structure a multi-environment Terraform repository for Dev, Staging, and Prod?**
* **Concept:** Separate `modules/` (versioned reusable blueprints) from `environments/{dev,staging,prod}/` (isolated root callers with separate backend keys and `.tfvars`).
* **Example:** Updating an EKS module tag in `environments/dev` first lets you validate changes before bumping `environments/prod`.


78. **Why shouldn't child modules define `backend {}` or `provider {}` blocks?**
* **Concept:** Backends only belong in root modules; putting `provider` blocks inside child modules breaks `for_each`/`count` on the module, blocks multi-region aliasing, and prevents clean removal. Pass aliases via `providers = { aws = aws.west }` instead.
* **Example:** Declaring `configuration_aliases = [aws.us_east_1]` inside a CloudFront/ACM child module.


79. **How do you handle a CloudFront + ACM cert module needing `us-east-1` alongside `ap-south-1`?**
* **Concept:** Either pass an aliased `aws.us_east_1` provider into the module—or on **AWS Provider v6.x**, use the native per-resource **`region`** attribute without juggling extra provider blocks!
* **Example:** Setting `region = "us-east-1"` directly on `aws_acm_certificate` in AWS provider v6+ simplifies multi-region roots substantially.


80. **What module sources does Terraform support?**
* **Concept:** Local paths (`../../modules/vpc`), Terraform Registry (`terraform-aws-modules/eks/aws`), Git/GitHub (`git::https://...?ref=v2.1.0`), S3/GCS buckets, HTTP zips—and OpenTofu 1.10+ adds **`oci://` OCI container registries**!
* **Example:** Pinning Git modules with immutable release tags (`?ref=v1.4.2`) or commit SHAs avoids silent breaking changes.


81. **What are Dynamic Module Sources (Terraform 1.15+)?**
* **Concept:** Allows constructing `source` paths dynamically using `const = true` variables (mutually exclusive with `sensitive`/`ephemeral`).
* **Example:** Choosing `source = "./modules/${var.cloud}"` cleanly where `var.cloud` is marked `const = true`.


82. **Explain version constraint operators: `=`, `!=`, `>=`, `<=`, `~>` (pessimistic).**
* **Concept:** `~> 6.35.0` permits patch bumps (`6.35.1`, `< 6.36.0`); `~> 6.0` permits minor bumps (`6.1`, `< 7.0`); `>= 6.0.0, < 7.0.0` sets explicit bounds.
* **Example:** Reusable child modules use wide bounds (`>= 5.0, < 7.0`) so callers aren't locked; root modules pin tightly (`~> 6.x`).


83. **Why MUST you commit `.terraform.lock.hcl` to Git?**
* **Concept:** Records exact resolved provider versions and cryptographic hashes across platforms, ensuring reproducible builds across developer laptops and CI runners.
* **Example:** Run `terraform providers lock -platform=linux_amd64 -platform=darwin_arm64` so Mac engineers and Linux CI share verified hashes.


84. **How do you upgrade a Terraform provider safely (e.g., AWS v5 → v6)?**
* **Concept:** Upgrade to latest v5.x first, resolve deprecation warnings, read the v6 upgrade guide (removed services, stricter `aws_ami` filters, nullable bool validation), bump constraint to `~> 6.0`, run `terraform init -upgrade`, soak `plan`/`apply` in `dev` first, and commit updated `.terraform.lock.hcl`.
* **Example:** Fixing `aws_ami` data sources lacking `owners` filters before flipping to AWS provider v6.0.


85. **What is the Trade-off: Building custom internal modules vs public `terraform-aws-modules`?**
* **Concept:** Public community modules accelerate velocity and capture edge cases, yet carry large abstraction layers and occasional breaking upgrades. Internal wrapper modules ("opinionated Golden Paths") enforce company tagging, KMS, and VPC rules with minimal caller boilerplate.
* **Example:** Wrapping `terraform-aws-modules/eks/aws` inside an internal `corp-eks` module that enforces private endpoints and IRSA/Pod Identity defaults.


86. **What is a Terraform `composition` / layered root pattern?**
* **Concept:** Groups low-level atomic modules into higher-level domain stacks (e.g., `vpc + sg + eks + iam + addons`) keeping caller variables tiny and standardizing architecture across squads.
* **Example:** App teams deploy a standardized service stack by passing 5 parameters instead of wiring 40 resources.


87. **How do you share module inputs without repeating tags across 100 resources?**
* **Concept:** Configure `default_tags { tags = { ... } }` inside the `provider "aws"` block (and note `tags_all` behavior). On Azure, pass merged tags via `locals` + enforce via Azure Policy.
* **Example:** Adding `Environment`, `Owner`, and `ManagedBy = "Terraform"` once at the AWS provider layer.


88. **Why is `provider` alias `for_each` / variables in `required_providers` useful in Terraform 1.17+?**
* **Concept:** Terraform 1.17 added support for **variables and locals in provider requirements**, streamlining dynamic provider mirroring and version configuration patterns.
* **Example:** Centralizing shared provider config metadata across templated stacks.


89. **What is `TF_PLUGIN_CACHE_DIR` and its concurrency caveat?**
* **Concept:** Caches downloaded provider binaries locally so repeated `terraform init` calls skip multi-hundred-MB downloads. In older Terraform concurrent CI jobs, sharing one cache directory risked lock races; OpenTofu 1.10+ adds a **global provider cache lock** making parallel sharing safe.
* **Example:** Slashing CI pipeline init times from 45 seconds to ~3 seconds across monorepo directories.


90. **What are `Provider-Defined Functions` (Terraform 1.8+)?**
* **Concept:** Functions implemented directly by providers (`provider::aws::arn_parse(...)`, `provider::kubernetes::manifest_decode(...)`) invoked without creating any resource or data source.
* **Example:** Parsing account ID, region, and service name cleanly out of an ARN without brittle regexes.


91. **How do you handle air-gapped / private Terraform deployments with no internet access?**
* **Concept:** Configure `provider_installation { filesystem_mirror { ... } }` or a **network mirror** / private Artifactory / HCP Private Registry (or **OCI registry mirrors** in OpenTofu 1.10+) in `~/.terraformrc`.
* **Example:** Banking/defense Jenkins runners downloading approved signed provider bundles strictly from internal Artifactory.


92. **What is `terraform init -upgrade` vs plain `terraform init`?**
* **Concept:** Plain `init` honors exact versions locked in `.terraform.lock.hcl`; `-upgrade` updates providers and modules to the newest versions allowed by your version constraints and rewrites the lock file.
* **Example:** Never run `-upgrade` blindly in routine Prod deploys—commit intentional upgrades via PR first.


93. **Why use `module` `for_each` vs putting `for_each` inside the module?**
* **Concept:** `module` `for_each` isolates one whole logical stack per key (clean outputs and `moved` boundaries); internal `for_each` works best when iterating homogeneous sub-resources (e.g., 10 subnets inside one VPC module).
* **Example:** Iterating `module "eks_addons"` across a map of service definitions.


94. **What is `aws_iam_policy_document` vs raw `jsonencode()`?**
* **Concept:** Data source validating IAM policy structure, merging `source_policy_documents`, and enabling strict syntax checks before AWS sees it; `jsonencode()` is lightweight for tiny inline policies.
* **Example:** Merging shared base permissions with environment-specific bucket ARNs cleanly.


95. **Why does putting `ignore_changes = [tags]` clash with `default_tags` on AWS provider?**
* **Concept:** Ignoring `tags` skips resource-level tag diffs yet can still leave provider `default_tags` (`tags_all`) showing unexpected drift if external tools mutate tags. Use `ignore_tags` on the `provider "aws"` block for org-managed tags (like AWS Backup/Kubernetes tags).
* **Example:** Ignoring `kubernetes.io/cluster/*` tags added dynamically by EKS controllers via provider `ignore_tags`.


96. **What is `terraform-docs` and why wire it into CI?**
* **Concept:** Auto-generates Markdown README tables documenting module inputs, outputs, providers, and versions directly from HCL descriptions and types.
* **Example:** Failing PR checks if a developer adds a module variable without regenerating README docs.


97. **What are `tflint` rules and how do they complement `terraform validate`?**
* **Concept:** `validate` checks generic HCL syntax; `tflint` catches **cloud-specific errors** (invalid EC2 instance type, deprecated AWS attribute, unused variable, missing module version pins).
* **Example:** Catching typo `instance_type = "m6i.2xlarg"` before waiting on AWS apply API failures.


98. **How do you test a Terraform module change locally against a consumer before tagging a release?**
* **Concept:** Temporarily point the consumer's `source` to the local path or branch (`?ref=feat/add-kms`), or use `override` locally (never commit), and execute `terraform test` / `plan`.
* **Example:** Validating new optional EKS encryption inputs without publishing half-baked registry versions.


99. **What is a `Circular Dependency` between two Terraform modules/resources and how do you break it?**
* **Concept:** Module A reads Module B's output while Module B reads Module A's output (e.g., two inline Security Groups referencing each other). Break it by extracting the cross-reference into a standalone resource (`aws_vpc_security_group_ingress_rule`) or separating resource creation from attachment.
* **Example:** Splitting `alb_sg` and `eks_node_sg` inline ingress blocks into dedicated rule resources.


100. **How do you design Terraform module versioning with Semantic Versioning?**
* **Concept:** `MAJOR` = breaking variable/output or resource replacement (`moved` omitted); `MINOR` = backward-compatible new optional features; `PATCH` = bug fixes. Automate releases via Git tags / Release Please.
* **Example:** Adding `optional(bool, true)` KMS toggle ships as a safe `v2.3.0` minor bump rather than `v3.0.0`.



---

## 5. Lifecycle Rules, Refactoring, Imports & Drift (Q101–Q125)

101. **Explain `create_before_destroy = true` and its AWS use case.**
* **Concept:** Reverses default destroy-then-create order: spins up the replacement resource and re-attaches references *before* deleting the old resource. Note: propagates upward to dependent resources and fails if the resource requires a globally unique static name!
* **Example:** Eliminates `DependencyViolation` errors when rotating an EC2 Launch Template or Security Group currently attached to an ALB/ASG.


102. **What does `prevent_destroy = true` do—and what is its surprising limitation?**
* **Concept:** Aborts any `plan` that would destroy the resource (`terraform destroy` or attribute-forcing replacement). **Limitation:** if you **delete the entire `resource` block** from HCL, Terraform ignores `prevent_destroy` (because the block holding that meta-argument is gone!)!
* **Example:** Always pair `prevent_destroy = true` with cloud-native protection (e.g., RDS `deletion_protection = true` + AWS Organizations SCPs).


103. **When should you use `ignore_changes` on an AWS resource?**
* **Concept:** Tells Terraform to ignore future drift on specific attributes managed outside Terraform by runtime controllers or autoscalers.
* **Example:** Adding `lifecycle { ignore_changes = [desired_capacity] }` on `aws_autoscaling_group` so `apply` doesn't revert Auto Scaling scale-outs, or ignoring `task_definition` updated by CodeDeploy.


104. **What does `replace_triggered_by` do in `lifecycle`?**
* **Concept:** Forces replacement of resource A whenever resource B (or a specific attribute on B) changes—without fragile `null_resource` hacks.
* **Example:** Replacing an EC2 instance or container task whenever its referenced `aws_ssm_parameter` AMI/config ID changes.


105. **Compare `import {}` blocks (declarative) vs CLI `terraform import`.**
* **Concept:** CLI `import` updates state immediately without touching HCL (manual, error-prone). Declarative `import {}` blocks (1.5+) live in Git, preview during `plan`, support `-generate-config-out=generated.tf`, work with `for_each`, and run cleanly through CI/CD!
* **Example:** Importing an emergency manually created S3 bucket or SG rule across Staging and Prod via PR review.


106. **What changed with `import` blocks in Terraform 1.16+?**
* **Concept:** `import` blocks are now supported **inside child modules** (not strictly restricted to root modules) and properly honor provider local names.
* **Example:** Packaging legacy-adoption import hooks cleanly inside a reusable team migration module.


107. **How does `terraform plan -generate-config-out=generated.tf` help brownfield onboarding?**
* **Concept:** Pairs with `import {}` blocks to automatically synthesize matching HCL resource blocks for existing cloud resources—cutting tedious copy-paste when onboarding legacy accounts.
* **Example:** Always refactor and prune computed/redundant attributes out of `generated.tf` before committing to Git!


108. **What is `Terraform Query` / `List Resources` (`.tfquery.hcl`, GA in Terraform 1.14)?**
* **Concept:** Introduces a top-level `list` block (kept in separate `.tfquery.hcl` discovery files) that queries existing unmanaged cloud resources directly via provider APIs and scaffolds ready-to-use `import` + resource code. Validate offline with `terraform validate -query`.
* **Example:** Discovering 40 legacy EC2/RDS instances inside an inherited account instead of manually scripting `aws describe-*` + ID lists.


109. **How do you safely refactor flat resources into a child module with zero downtime?**
* **Concept:** Move the HCL blocks into `modules/<name>`, add `moved { from = aws_vpc.main  to = module.vpc.aws_vpc.main }` blocks in the caller, run `terraform plan` verifying **`0 to add, 0 to change, 0 to destroy`**, apply to update state addresses, and remove old `moved` blocks after all environments converge.
* **Example:** Refactoring a legacy 2,000-line `main.tf` into `vpc`, `eks`, and `rds` modules safely.


110. **What is Configuration Drift and how do you handle it operationally?**
* **Concept:** Divergence between HCL/state and real cloud settings caused by console hotfixes, scripts, or auto-remediators. Detect via scheduled `terraform plan -detailed-exitcode` jobs; revert unauthorized changes via `apply`, or codify approved P1 fixes via PR (never blind auto-apply over active P1 fixes!).
* **Example:** Flagging an SRE's emergency port tweak the next morning via Slack before merging new infra PRs.


111. **What causes a "Force Replacement" (`-/+ must be replaced`) on a live resource?**
* **Concept:** Changing an immutable cloud attribute that the provider API cannot update in place (e.g., RDS `identifier`, `kms_key_id`, `availability_zone`, subnet `cidr_block`, S3 `bucket` name, EC2 `user_data` without `user_data_replace_on_change = false`).
* **Example:** Always scan PR `plan` output for `-/+` or `destroy` lines—especially on stateful DBs and VPCs!


112. **How do you rename an AWS S3 bucket or RDS identifier safely in Terraform?**
* **Concept:** Cloud APIs generally prohibit renaming them in place. Provision the new resource alongside the old one, replicate/sync data (S3 Batch Replication / AWS DMS CDC), cut over app DNS/Secrets Manager references, verify health, and decommission the old resource later.
* **Example:** Avoid renaming logical resource addresses AND cloud names in the same PR.


113. **Why does changing an inline `ingress` block in `aws_security_group` cause conflicts?**
* **Concept:** Mixing inline `ingress {}` rules inside `aws_security_group` with standalone `aws_vpc_security_group_ingress_rule` / `aws_security_group_rule` resources causes perpetual fighting diffs where each apply deletes the other's rules!
* **Example:** Pick one pattern per Security Group—standalone rule resources are standard for modular setups.


114. **How do you safely delete a Terraform-managed `aws_s3_bucket` that still holds files?**
* **Concept:** AWS refuses deleting non-empty buckets. Either empty objects/versions first intentionally in dev/ephemeral sandboxes (or set `force_destroy = true` *only* on non-prod scratch buckets—usually kept `false` in Prod!).
* **Example:** Keeping `force_destroy = false` in Prod blocks accidental wipes of logs or customer uploads.


115. **What happens if a resource is deleted manually outside Terraform before the next `plan`?**
* **Concept:** During refresh, Terraform receives `404 NotFound`, removes the ghost object from proposed state, and plans `1 to add` to recreate it (unless the HCL block is removed too).
* **Example:** Someone manually deletes an old test SQS queue; next `plan` flags recreating it unless removed from Git.


116. **Why does `terraform apply` sometimes show perpetual diffs (`~ update in-place`) right after applying?**
* **Concept:** Usually caused by non-normalized formatting (JSON whitespace, IAM policy ordering, CIDR casing), provider bugs, `timestamp()`/`uuid()`, or an external controller mutating an attribute.
* **Example:** Wrapping inline IAM JSON in `jsonencode()` or `aws_iam_policy_document` eliminates perpetual JSON formatting diffs.


117. **What are `removed {}` blocks vs `destroy = false` when upgrading/splitting stacks?**
* **Concept:** Move resources from Stack A to Stack B safely by adding `removed { from = ... lifecycle { destroy = false } }` in Stack A (apply drops from state) and `import {}` in Stack B (apply adopts into B)—zero downtime!
* **Example:** Extracting Production RDS out of a monolithic EKS stack into its own `02-data-rds/` state root.


118. **How do `provisioners` (`local-exec`, `remote-exec`, `file`) behave, and why are they a last resort?**
* **Concept:** Imperative shell scripts run during create/destroy with no drift tracking, fragile SSH/agent dependencies, and poor error recovery. Prefer cloud-native `user_data`, Golden AMIs (Packer), SSM Run Command, Ansible, or **Terraform Actions** (1.14+).
* **Example:** Only fall back to `local-exec` when no provider API or Action exists for an unavoidable glue step.


119. **What is the Terraform 1.16+ `bastion_host_key` upgrade note for provisioners?**
* **Concept:** Starting in Terraform 1.16, provisioners apply `bastion_host_key` correctly (fixing a past bug), so teams still using SSH provisioners should verify bastion host keys before upgrading.
* **Example:** Better yet, replace SSH provisioners over bastions with SSM Session Manager where possible.


120. **How do `destroy`-time provisioners work (`when = destroy`)?**
* **Concept:** Execute cleanup scripts just before resource destruction—remember they can only reference `self.*` attributes (cannot reference external deleted resources/variables in modern Terraform!).
* **Example:** Deregistering a legacy monitoring agent before EC2 termination; replace with `before_destroy` Actions (1.16+) where supported.


121. **How do you break `aws_db_instance` minor vs major upgrades safely in Terraform?**
* **Concept:** Set `auto_minor_version_upgrade = true` with a defined `maintenance_window` for patches; for major PostgreSQL bumps (`15 → 16`), use AWS RDS Blue/Green deployments or snapshot-backed staging tests rather than letting `apply` upgrade Prod in place unverified.
* **Example:** Set `apply_immediately = false` in Prod so parameter/sizing changes wait for maintenance windows unless urgently required.


122. **Why does `terraform plan` show `(known after apply)` on downstream resources during first build?**
* **Concept:** Attributes generated by the cloud API (VPC ID, subnet ID, ARN, endpoint hostname) do not exist until creation returns, so dependent attributes display as computed placeholders during initial planning.
* **Example:** An RDS Security Group ingress rule referencing a brand-new EKS node SG ID resolves concretely on `apply`.


123. **How do you avoid recreating an entire EKS node group when tweaking `desired_size` or tags?**
* **Concept:** Place `desired_size` in `ignore_changes` (managed by Cluster Autoscaler/Karpenter); adjust `min_size`/`max_size` cleanly in place, and verify whether Launch Template changes trigger a rolling node update vs immediate replacement.
* **Example:** Always review `plan` carefully on `aws_eks_node_group` before approving Prod merges.


124. **What is `user_data_replace_on_change` on `aws_instance`?**
* **Concept:** Defaults to `false` (updates in-place with no effect on already-booted OS!); setting `true` forces instance replacement whenever `user_data` text changes.
* **Example:** For EC2 ASG fleets, prefer versioned `aws_launch_template` + Instance Refresh over singleton `aws_instance`.


125. **How do you audit which IAM role/user executed a `terraform apply` change in AWS?**
* **Concept:** Correlate CloudTrail event timestamps, `userIdentity.arn` (your CI OIDC/IAM Role), and `userAgent` (contains Terraform version and AWS provider SDK info!) plus commit SHA metadata in CI logs.
* **Example:** Embedding `repo:commit-sha` tags or GitHub Actions job URLs inside pipeline approvals speeds post-incident audits.



---

## 6. Testing, Policy-as-Code, Security & Secrets Management (Q126–Q150)

126. **How do `ephemeral` resources and write-only arguments (Terraform 1.11+) keep secrets out of `terraform.tfstate`?**
* **Concept:** `ephemeral` blocks (e.g., `ephemeral "aws_secretsmanager_secret_version"`, `ephemeral "random_password"`) fetch/generate values strictly in memory during an operation—never persisted in state or plan files. They feed **write-only (`_wo`)** provider attributes paired with a `_wo_version` bump counter!
* **Example:** Passing `password_wo = ephemeral.random_password.db.result` (or `manage_master_user_password = true` on AWS RDS!) keeps plaintext DB passwords completely out of `terraform.tfstate`.


127. **Why use `manage_master_user_password = true` on `aws_db_instance`?**
* **Concept:** Delegates RDS master password generation, KMS encryption, Secrets Manager storage, and automatic rotation entirely to AWS—zero plaintext passwords ever touch HCL or `terraform.tfstate`.
* **Example:** Combine with External Secrets Operator (ESO) to sync that AWS-managed secret straight into EKS/Spring Boot Pods.


128. **What is the `terraform_data` `store` block (Terraform 1.16+) used for with ephemeral/sensitive values?**
* **Concept:** Stores a value from plan to apply (controlled by an explicit `version` knob, supporting `sensitive_output` when `sensitive = true`)—remember any attribute placed in `store` IS persisted in state if sensitive (sensitive ≠ encrypted/excluded from state!).
* **Example:** Review `store` blocks carefully in PRs so secrets aren't unintentionally persisted into state files.


129. **How do you pass secrets safely into Terraform CI pipelines?**
* **Concept:** Never hardcode credentials in `.tfvars` or Git. Authenticate via **OIDC** (GitHub Actions / Azure DevOps Workload Identity Federation / HCP Dynamic Credentials) and fetch runtime secrets via ephemeral lookups from AWS Secrets Manager, Azure Key Vault, or Vault.
* **Example:** Using AWS Temporary Delegation dynamic credentials in HCP Terraform eliminates long-lived IAM keys.


130. **Explain `terraform test` (`*.tftest.hcl`) unit tests (`command = plan`) vs integration tests (`command = apply`).**
* **Concept:** Native test framework executing `run` blocks with `assert {}` checks: `command = plan` validates HCL logic quickly with zero cloud cost (especially with `mock_provider`); `command = apply` provisions real sandbox resources and auto-destroys them (ignores `prevent_destroy` during cleanup since 1.14!).
* **Example:** Asserting that a VPC module always creates 3 private subnets and enables KMS encryption before merging PRs.


131. **What are `mock_provider` and recent `terraform test` improvements (1.12, 1.15, 1.17)?**
* **Concept:** `mock_provider` simulates cloud API responses offline with zero cloud creds; Terraform 1.12 added `parallel = true` for concurrent test runs, 1.15 allowed **functions inside mock blocks** (e.g., `uuid()`, `format()`), and 1.17 added **`mock_provider` support for `ephemeral` resources**!
* **Example:** Running fast offline module unit tests on every PR in seconds without touching AWS/Azure accounts.


132. **Compare Policy-as-Code options: HashiCorp Sentinel, OPA/Rego, Checkov, and Trivy.**
* **Concept:** **Sentinel** runs natively inside HCP Terraform/Enterprise (paid tiers) across plan JSON; **OPA/Rego** is open-source CNCF policy-as-code reusable across Terraform, Kubernetes, and APIs; **Checkov** and **Trivy config** scan raw HCL/plans immediately in any CI pipeline with hundreds of built-in CIS/AWS/Azure rules.
* **Example:** Failing any PR opening SSH port `22` to `0.0.0.0/0`, leaving S3 public, or omitting `storage_encrypted = true` on RDS.


133. **How do you implement Checkov/Trivy exceptions cleanly without disabling whole checks?**
* **Concept:** Use inline `#checkov:skip=CKV_AWS_XX:Ticket-123 approved reason` suppressions scoped strictly to that single resource with mandatory PR CODEOWNERS review and expiration tickets.
* **Example:** Suppressing public-access check solely on a deliberately public CloudFront logging/edge WAF exception with documented justification.


134. **What is the IAM least-privilege pitfall with Terraform CI execution roles?**
* **Concept:** Many teams leave `AdministratorAccess` on Jenkins/GitHub Actions roles "just so apply works." Mitigate by generating scoped policies via **IAM Access Analyzer** (from CloudTrail), splitting **read-only `plan` roles** (for PRs!) from **write `apply` roles** (protected `main` branch only), and restricting `iam:PassRole` to approved role ARNs!
* **Example:** A compromised PR branch running `terraform plan` cannot mutate Prod resources or attach admin roles to EC2s.


135. **How do you prevent PR-branch exfiltration of CI secrets via Terraform `external` data source or `local-exec`?**
* **Concept:** Never run `terraform plan` using privileged Prod credentials on untrusted forked PRs! Arbitrary HCL (`external` data sources, malicious module sources) can execute arbitrary code during `plan`. Gate privileged plans to trusted branch commits or isolated runners with zero Prod write tokens.
* **Example:** Restricting GitHub Environment secrets and OIDC Prod trust policies strictly to `environment:production` / `refs/heads/main`.


136. **What is `allowed_account_ids` in the AWS `provider` block?**
* **Concept:** Guardrail verifying the STS caller identity matches the expected AWS account ID before touching any resource—preventing cross-environment disasters if someone misconfigures `AWS_PROFILE` or `.tfvars`.
* **Example:** Pinning `allowed_account_ids = ["111122223333"]` inside `environments/prod/providers.tf`.


137. **How do you defend against accidental S3/RDS destruction across 3 independent layers?**
* **Concept:** Layer 1 (HCL): `prevent_destroy = true`. Layer 2 (Cloud): RDS `deletion_protection = true` / S3 Object Lock. Layer 3 (Governance): AWS Organizations **SCP** (or Azure Resource Lock `CanNotDelete`) blocking delete APIs for standard CI roles.
* **Example:** Even deleting the entire `resource` block in HCL cannot wipe Prod RDS while cloud deletion protection and SCPs stay active.


138. **How do you verify cryptographic integrity of downloaded Terraform providers?**
* **Concept:** `.terraform.lock.hcl` stores `h1:` zip hashes and `zh:` registry hashes verified on every `init`; HashiCorp signs registry releases with GPG keys verified automatically by Terraform Core.
* **Example:** Alert immediately if CI hits a provider checksum mismatch—could signal mirror tampering or unapproved platform drift.


139. **What is `gitleaks` / `trufflehog` in a Terraform pipeline?**
* **Concept:** Pre-commit and CI secret scanners scanning Git diffs and history for accidentally committed AWS keys, PATs, `.tfstate` JSON fragments, or hardcoded RDS passwords before merge.
* **Example:** Blocking `terraform.tfstate` uploads via both `.gitignore` and CI path/content checks.


140. **How do you enforce mandatory cost/ownership tagging via Terraform AND cloud governance?**
* **Concept:** Apply `default_tags` in AWS provider (or module locals), validate allowed keys via `Checkov`/`OPA` in PRs, and backstop at cloud level with **AWS Organizations Tag Policies + SCPs** (or **Azure Policy** `Deny` effects).
* **Example:** Blocking untagged EC2/EBS/RDS launches even if someone bypasses Terraform via console break-glass.


141. **What security checks should run against Terraform `plan.json` (`terraform show -json tfplan`)?**
* **Concept:** Evaluating rendered JSON catches resolved module values, conditional variables, and effective IAM policies that static HCL linters miss!
* **Example:** Checking via OPA/Conftest that no resolved IAM policy grants `Action: "*"` on `Resource: "*"`.


142. **What is `terraform test` vs **Terratest** (Go)?**
* **Concept:** `terraform test` uses native HCL with zero Go tooling needed—ideal for unit tests, mocking, and straightforward assertions. **Terratest** uses Go giving full HTTP probing, SSH/kubectl checks, retries, and complex end-to-end cloud assertions.
* **Example:** Use native `terraform test` with `mock_provider` on every module PR; use Terratest sparingly for full nightly EKS/RDS integration suites.


143. **How do you secure `terraform_remote_state` outputs?**
* **Concept:** Expose minimal non-sensitive IDs (`vpc_id`, `subnet_ids`), apply strict least-privilege IAM bucket prefix policies per environment, or publish IDs into SSM Parameter Store / Azure App Config so consumers never read full raw state files.
* **Example:** App squads read `/infra/prod/vpc_id` from SSM instead of accessing `prod/network/terraform.tfstate`.


144. **What is the risk of `data "http"` or `provider "external"` in regulated enterprise repos?**
* **Concept:** Calls arbitrary external URLs or shells out to host binaries (`python`/`jq`) during `plan`—breaking reproducibility, introducing SSRF/command-injection risks, and failing on hardened CI runners lacking those binaries.
* **Example:** Replace `data "http"` IP lookups with pinned CIDR variables or official provider prefix lists (`data.aws_ec2_managed_prefix_list`).


145. **How do you protect AWS EKS access configured via Terraform?**
* **Concept:** Disable public API server endpoint (or restrict CIDR allowlist strictly), enable control-plane audit logs, turn on KMS envelope encryption for Secrets in `etcd`, and manage access via **EKS Access Entries** (`aws_eks_access_entry`) instead of editing legacy `aws-auth` ConfigMaps.
* **Example:** Scoped Terraform access entries grant DevOps admins and read-only developers cleanly with zero lockout risk.


146. **How do you detect unencrypted EBS/RDS/S3 defaults in Terraform PRs?**
* **Concept:** Enforce `encrypted = true` (EBS), `storage_encrypted = true` (RDS), KMS CMK policies, and `aws_s3_bucket_public_access_block` inside reusable modules + Checkov/Trivy CI gates.
* **Example:** Make encryption `true` by default inside every internal module rather than leaving it opt-in.


147. **What are `AWS Temporary Delegation` dynamic credentials in HCP Terraform (March 2026)?**
* **Concept:** Simplifies OIDC/dynamic credential onboarding by letting HCP Terraform automatically set up short-lived dynamic AWS credentials instead of storing static IAM access keys.
* **Example:** Pairs with **Maximum TTL for API Tokens** (also added March 2026) to cut long-lived credential exposure across org workspaces.


148. **What is `SCIM` and SSO token TTL governance in enterprise Terraform platforms?**
* **Concept:** Auto-provisions/deprovisions team memberships from Entra ID/Okta via SCIM and bounds API token lifetimes with org-level max TTL guardrails.
* **Example:** Offboarding an engineer in corporate SSO automatically revokes Terraform org access and token validity.


149. **What is the Azure `Storage Account` backend security checklist?**
* **Concept:** Disable public blob access, enforce TLS 1.2+, enable Blob Versioning and Soft Delete, authenticate via Microsoft Entra ID (`use_azuread_auth = true`) + Workload Identity / Managed Identity, and lock down network access via Private Endpoints where feasible.
* **Example:** Removing Shared Key Access (`allow_shared_key_access = false`) prevents static Storage Account key usage altogether.


150. **Why audit IAM permissions for **Terraform Actions** (1.14+) separately?**
* **Concept:** Actions inherit the provider's IAM credentials and execute non-CRUD side effects (e.g., invoking Lambdas, stopping EC2 instances, invalidating CloudFront)—so overly broad provider roles let `apply -invoke=...` trigger unintended operational mutations.
* **Example:** Scope CI IAM policies tightly to approved action target ARNs and gate `-invoke` flags behind manual workflow triggers.



---

## 7. CI/CD Pipelines, GitOps & Multi-Cloud (AWS + Azure) (Q151–Q170)

151. **Design an end-to-end Jenkins / GitHub Actions / Azure DevOps pipeline for Terraform.**
* **Concept:** PR triggers: checkout → OIDC/MI auth (read-only role!) → `fmt -check` → `validate` → `tflint` → `Checkov`/`Trivy` → `plan -out=tfplan` (posted to PR comment + saved artifact). Merge to `main`: manual approval gate (Staging/Prod) → download saved `tfplan` → `apply` (write role) → post-apply checks/Slack alert.
* **Example:** Zero developers hold standing `apply` permissions from personal laptops against Prod.


152. **Why serialize Terraform applies per environment in CI/CD (`concurrency` / `disableConcurrentBuilds`)?**
* **Concept:** Prevents wasted queue contention, lock conflicts, and out-of-order applies when two PRs merge seconds apart.
* **Example:** Setting GitHub Actions `concurrency: { group: tf-prod, cancel-in-progress: false }` (never cancel a live `apply` mid-run!).


153. **Why MUST `cancel-in-progress` be `false` for Terraform `apply` jobs?**
* **Concept:** Canceling an active `apply` leaves locks stuck (`.tflock`) and partial cloud resources mid-creation—turning a queue delay into manual state cleanup!
* **Example:** Allow `cancel-in-progress: true` on PR `plan` jobs only, never on `apply`.


154. **How does Jenkins authenticate to AWS and Azure for Terraform without static keys?**
* **Concept:** On AWS EC2 agents, attach a least-privilege **IAM Instance Profile** (IMDSv2 enforced) or assume cross-account roles via STS; on Azure DevOps/Azure VMs, use **Service Connections backed by Workload Identity Federation (OIDC) or Managed Identity** (`use_azuread_auth = true`, `use_msi = true`).
* **Example:** Mapping Jenkins/GitHub credentials to Azure DevOps Variable Groups + Key Vault Service Connections.


155. **How do you handle Terraform **plan review on PRs** using Atlantis / Spacelift / env0 / GitHub Actions?**
* **Concept:** **Atlantis** runs self-hosted PR-comment automation (`atlantis plan` / `atlantis apply` with locks); **Spacelift / env0 / HCP Terraform** add managed drift detection, RBAC, policy engines, private registries, and dependency stacks.
* **Example:** Teams outgrowing raw GitHub Actions scripts adopt Atlantis or Spacelift/HCP Terraform for multi-stack approvals and drift views.


156. **Where should Terraform stop and **Argo CD / Helm** begin on EKS/AKS?**
* **Concept:** **Terraform** owns cloud plumbing (VPC/VNet, EKS/AKS, node pools, IAM/Workload Identity, RDS/DB, ECR/ACR, Secrets Manager/Key Vault, and bootstrapping Argo CD). **Argo CD + Helm** owns in-cluster workloads (Deployments, Services, Ingress/HTTPRoutes, ConfigMaps, ExternalSecrets, HPA).
* **Example:** Prevents Terraform from fighting Argo CD over app image tags or fighting HPA over `spec.replicas`.


157. **Why avoid mixing the AWS/Azure provider and heavy Kubernetes app `helm_release` manifests inside one Terraform root?**
* **Concept:** If the Kubernetes API endpoint is unreachable (private VPC endpoint or upgrade), `terraform plan` for RDS or IAM fails completely! Keep cloud infra and cluster bootstrap/apps in separate roots/pipelines.
* **Example:** Install core EKS plumbing add-ons cleanly via GitOps (`Argo CD` app-of-apps) after Terraform outputs cluster metadata.


158. **How do you automate **cost estimation** directly inside Terraform PRs?**
* **Concept:** Integrate **Infracost** into PR pipelines (posts monthly cost delta comments like `+$420/mo` right on the PR) or **HCP Terraform Cloudability native tasks** (beta, Nov 2026) evaluating FinOps policies inside runs.
* **Example:** Catching an accidental `db.r6g.8xlarge` typo in `prod.tfvars` before merge!


159. **Compare Terraform **multi-account AWS** setup vs **multi-subscription Azure** setup.**
* **Concept:** On AWS, use separate `provider "aws"` blocks (or account-per-folder) assuming cross-account IAM `DeployRole` via STS; on Azure, pass distinct `subscription_id` values per environment folder using Entra ID Workload Identity roles scoped per subscription.
* **Example:** Keeping `dev`, `staging`, and `prod` isolated across separate accounts/subscriptions caps blast radius even on IAM errors.


160. **What are common differences between AWS (`aws`) and Azure (`azurerm`) Terraform resources?**
* **Concept:** Azure requires explicit `azurerm_resource_group` containers and handles `location`/tags per resource (no provider-level `default_tags` equivalent); Azure Provider updates also lag brand-new Azure API fields occasionally (bridged via **`azapi`** provider!).
* **Example:** Using `azapi_resource` temporarily for preview AKS features until `azurerm` exposes native HCL attributes.


161. **How do you run **Ansible** right after Terraform finishes provisioning VMs?**
* **Concept:** Export VM private IPs via Terraform outputs (or dynamic cloud inventory plugin `aws_ec2` / `azure_rm` reading tags!) so Ansible discovers freshly launched instances via SSM/SSH without hardcoded `hosts.ini` files.
* **Example:** Terraform stands up on-prem/VM Kafka brokers/bastions and tags them `Role=kafka`; Ansible runs hardening and `server.properties` roles.


162. **How do you handle Terraform **CloudFront / S3 React SPA** deployments cleanly?**
* **Concept:** Provision S3 (private, OAC, Block Public Access), CloudFront, WAF, Route 53 Alias, and `us-east-1` ACM cert via Terraform—let the **frontend CI pipeline** sync compiled JS/CSS/HTML (`aws s3 sync`) and run CloudFront invalidation (or trigger via Terraform Actions only on infra changes).
* **Example:** Keeps rapid daily UI builds decoupled from slow 10-minute CloudFront Terraform runs.


163. **How do you structure a **monorepo vs polyrepo** for Terraform?**
* **Concept:** **Monorepo** (`modules/` + `environments/` in one repo) simplifies atomic cross-module PRs and discovery, needing path-filtered CI triggers (`services/vpc/**`) to avoid running all plans. **Polyrepo** gives independent Git tags, strict RBAC, and smaller module repos per team/domain.
* **Example:** Common enterprise hybrid: one versioned repo per core module + one `live-infra` monorepo calling pinned tags.


164. **What is **Ephemeral PR Preview Infrastructure** with Terraform?**
* **Concept:** PR open triggers CI selecting a dynamic workspace/key (`pr-${NUMBER}/terraform.tfstate`), provisions lightweight sandbox resources, and PR close runs `terraform destroy` automatically + sweeps stale leftovers older than N days.
* **Example:** Pairing temporary EKS namespaces (Argo CD PR Generator) with shared dev DBs avoids slow per-PR RDS creation.


165. **How do you handle **manual approvals** safely in GitHub Actions / Azure DevOps / Jenkins?**
* **Concept:** Use GitHub **Environments** (`required reviewers`), Azure DevOps **Environment Approval checks**, or Jenkins `input` step with RBAC—ensure the approval gate sits *between* `plan` (saved artifact) and `apply` (downloads exact saved artifact).
* **Example:** Saving `tfplan` as a short-lived, encrypted CI artifact (remember plan files can contain secrets!) and expiring/deleting it after apply.


166. **Why are saved binary `tfplan` files sensitive artifacts?**
* **Concept:** Saved plan files embed variable values, state snapshots, and computed attributes—treat them like `terraform.tfstate` (encrypt storage, lock access strictly to CI, set 1-day retention, never post publicly in PR logs!).
* **Example:** Masking sensitive outputs and posting *summary* human-readable diffs to PR comments rather than uploading raw plan files openly.


167. **How do you manage **Terraform API throttling (`RequestLimitExceeded`)** inside CI/CD?**
* **Concept:** Reduce parallelism (`-parallelism=5` vs default `10`), split monolithic root stacks into smaller state files, enable retry backoff on providers, and avoid running 20 simultaneous drift plans against one AWS account at midnight!
* **Example:** Staggering nightly drift cron schedules across accounts eliminates API throttling storms.


168. **What is **GitOps for Terraform** (Flux Terraform Controller / Crossplane) vs CI-driven Terraform?**
* **Concept:** Flux `tofu-controller` reconciles Terraform/OpenTofu continuously from inside Kubernetes; **Crossplane** replaces HCL with native Kubernetes CRDs (`DatabaseClaim`) reconciled continuously inside the cluster. CI-driven Terraform stays standard for foundational VPC/cluster provisioning.
* **Example:** Using Terraform for VPC + EKS + RDS base layers and optionally Crossplane/Argo CD for app-tier self-service.


169. **How do you handle **scheduled non-prod teardown / start-stop** alongside Terraform?**
* **Concept:** Tag non-prod resources (`AutoStop = true`) in Terraform, run Instance Scheduler / Cloud Custodian externally to stop compute overnight, and ensure Terraform uses `ignore_changes` on stopped/scaled runtime state fields so nightly plans don't fight the scheduler.
* **Example:** Cutting sandbox EC2/RDS/EKS node costs ~50–60% on weekends and evenings without running `terraform destroy`.


170. **How do you handle multi-stage **Terraform → EKS → App** bootstrap ordering?**
* **Concept:** Layer 1 (`network` outputs VPC/subnets) → Layer 2 (`eks` reads network, outputs cluster endpoint/OIDC) → Layer 3 (`data` creates RDS/ECR referencing EKS node SG) → Layer 4 (Argo CD / Helm deploys platform add-ons & Spring Boot apps).
* **Example:** Eliminates circular references and keeps blast radius narrow across every release.



---

## 8. Modern Terraform (1.10–1.17), AWS Provider v6 & OpenTofu (Q171–Q185)

171. **What are the latest Terraform and OpenTofu versions as of December 2026?**
* **Concept:** HashiCorp (IBM) Terraform latest is **1.17.3** (Dec 2, 2026; only **1.16** and **1.17** remain in active security support—1.15 hit EOL Oct 21, 2026). **OpenTofu** latest noted release is **v1.13.0** (Sep 29, 2026).
* **Example:** Pinning CI images to `1.16.x` or `1.17.x` keeps security patches current.


172. **How did HashiCorp's licensing and ownership shift affect enterprise IaC choices?**
* **Concept:** HashiCorp moved Terraform to **BUSL-1.1** (triggering the MPL-2.0 **OpenTofu** Linux Foundation fork). **IBM completed its $6.4B acquisition of HashiCorp on February 27, 2025**, driving deeper enterprise ties with Red Hat OpenShift, Vault, and Cloudability.
* **Example:** Check legal/vendor policy when evaluating Terraform + HCP vs OpenTofu (especially for SaaS vendors wrapping IaC engines).


173. **What are **Terraform Actions** (1.14, enhanced in 1.16)?**
* **Concept:** Top-level declarative `action` blocks for non-CRUD operational side effects (`aws_lambda_invoke`, `aws_cloudfront_create_invalidation`, `aws_ec2_stop_instance`), fired standalone (`terraform apply -invoke=action...`) or bound via `lifecycle { action_trigger { events = [after_create, after_update, before_destroy, after_destroy] } }`—showing `WILL INVOKE` in plan output. Terraform 1.16 added `on_failure` modes and destroy events.
* **Example:** Automatically firing a CloudFront invalidation or Lambda warm-up right after updating an edge asset without `null_resource` + `local-exec`.


174. **What are **Terraform Stacks** vs Terragrunt / layered roots?**
* **Concept:** HCP Terraform feature managing multiple interdependent components/deployments (across regions/accounts) declaratively from a single VCS config (supports working directories since March 2026, deferred unknowns, and structured action output)—reducing manual `terraform_remote_state` wiring and `terragrunt run-all` scripts.
* **Example:** Deploying identical VPC → EKS → Add-ons components across 4 regions in coordinated waves.


175. **Explain `Terraform Query` (`.tfquery.hcl`) and `list` blocks (Terraform 1.14+).**
* **Concept:** Declarative discovery language separated from regular plans that queries cloud APIs via `list` blocks and outputs ready-to-import resource scaffolding.
* **Example:** Replacing ad-hoc Python/AWS CLI inventory scripts when adopting brownfield accounts into IaC.


176. **What is the **Enhanced Region Support** game-changer in AWS Provider v6.0?**
* **Concept:** Adds a per-resource **`region`** attribute across most AWS resources, dramatically reducing the need to declare multiple aliased `provider "aws"` blocks solely to deploy into secondary regions.
* **Example:** Managing `ap-south-1` EKS, `ap-southeast-1` DR backups, and `us-east-1` ACM certs inside one provider block.


177. **Name 3 breaking changes to watch when upgrading AWS Provider v5 → v6.**
* **Concept:** (1) Removed EOL service resources/endpoints (OpsWorks, SimpleDB, WorkLink); (2) `aws_ami` data source now **errors** without narrowing filters like `owners` (preventing CVE-2018-15869 hijack risk unless `allow_unsafe_filter` is set); (3) Nullable booleans reject `0`/`1` (requiring `""`, `true`, or `false`) and `aws_redshift_cluster` dropped its unsafe `publicly_accessible = true` default.
* **Example:** Audit all `data "aws_ami"` blocks and launch-template boolean fields before bumping `~> 6.0`.


178. **What key developer-experience additions landed in **Terraform 1.15** (April 2026)?**
* **Concept:** Dynamic module sources (`const = true`), variable/output `deprecated` warnings, explicit `type` constraints on `output` blocks, inline type conversions, function calls inside `terraform test` mock blocks, and Windows ARM64 binaries.
* **Example:** Generating realistic mocked Azure Resource IDs with `format("/subscriptions/%s", uuid())` in offline unit tests.


179. **What key features landed in **Terraform 1.16** (August 2026)?**
* **Concept:** `import` blocks inside child modules, `terraform_data` `store` block, `lifecycle { destroy = false }`, action `on_failure` modes & destroy events, `-json` on `state show`/`workspace list`, and `terraform graph -format=mermaid`.
* **Example:** Generating clean Mermaid architecture dependency graphs directly inside GitHub/GitLab Markdown docs.


180. **What key features landed in **Terraform 1.17** (October 2026)?**
* **Concept:** Variables and locals inside provider requirements, **`-minimal-refresh`** planning flag (refreshing only resources with proposed changes), and **`mock_provider` support for `ephemeral` resources**.
* **Example:** Running offline tests against modules that fetch ephemeral Secrets Manager passwords.


181. **How does **OpenTofu** differentiate itself from HashiCorp Terraform in 2026?**
* **Concept:** MPL-2.0 open-source license, native **client-side state & plan encryption** (1.7+), **`oci://` OCI registry mirrors & modules** (1.10+), native S3 `use_lockfile`, experimental **OpenTelemetry tracing**, **`-target-file`/`-exclude-file`**, global provider cache lock, and dynamic `for_each` / provider configs. Note: Terraform 1.14+ features like Actions and List Resources aren't mirrored identically in OpenTofu.
* **Example:** Air-gapped companies storing both container images and IaC modules in one OCI registry benefit from OpenTofu's OCI support.


182. **What is the **remote Terraform MCP server** in HCP Terraform (beta, Nov 2026)?**
* **Concept:** Hosted Model Context Protocol endpoint letting AI coding agents query HCP Terraform orgs, private registries, and the public registry safely without running a local MCP server.
* **Example:** Letting IDE assistants pull verified internal module schemas instead of hallucinating outdated AWS attributes.


183. **How do you make a module safely compatible across Terraform AND OpenTofu?**
* **Concept:** Stick to shared HCL core syntax (avoid HashiCorp-exclusive `action` / `list` blocks or OpenTofu-only encryption blocks inside reusable shared modules), document minimum versions clearly (`# requires: terraform >= 1.14` when using new syntax), and test both binaries in CI if supporting multi-engine consumers.
* **Example:** Keeping shared VPC/EKS modules engine-neutral while confining backend config to root callers.


184. **Compare **CDK for Terraform (CDKTF)** vs raw HCL vs **Pulumi**.**
* **Concept:** CDKTF wraps Terraform providers in TypeScript/Python/Go/Java synthesizing to `.tf.json`; Pulumi runs general-purpose languages natively with its own state engine. Most DevOps teams stick with **HCL** because it stays simpler to read, review, lint, and hire for at scale.
* **Example:** App-heavy shops sometimes pick Pulumi/CDK; platform teams standardize on HCL modules.


185. **Why does **Terraform `required_version`** matter when adopting features like `use_lockfile` or `ephemeral`?**
* **Concept:** Older binaries in a developer's laptop or legacy Jenkins agent fail cryptically on newer syntax—pinning `required_version = ">= 1.16.0"` (or `tfenv`/`mise` `.terraform-version` files) fails fast with a clear version mismatch error.
* **Example:** Pairing `.terraform-version` with pinned CI Docker runner tags keeps local and pipeline plans consistent.



---

## 9. Senior Production Troubleshooting & Scenario-Based Questions (Q186–Q200)

186. **Two Jenkins jobs ran `terraform apply` simultaneously on an old S3 backend without locking, corrupting state. Exact recovery playbook?**
* **Concept:** Freeze CI pipelines → inspect **S3 Bucket Versioning** to restore the last clean `terraform.tfstate` → run `terraform plan` to reconcile deltas (use `import {}` for any orphaned created resources or `removed { destroy = false }` for dropped ones) → enable `use_lockfile = true` + verify `*.tflock` IAM rights → enable CI serialization (`disableConcurrentBuilds` / `concurrency`).
* **Example:** Restoring version `N-1` from S3 avoids recreating live VPC or RDS resources.


187. **A CI job running `terraform apply` got OOM-killed mid-run, leaving a stuck `.tflock` file blocking every team PR. Safe unblock?**
* **Concept:** Confirm *no* active CI job or CloudTrail/Azure Activity API mutation is still running against that state. Once confirmed idle, grab the Lock ID from the error and run `terraform force-unlock <LOCK_ID>`, then execute `terraform plan` to verify clean convergence.
* **Example:** Running `force-unlock` prematurely while an active run finishes risks overwriting state.


188. **A teammate removed element `[0]` from a `count`-indexed subnet/SG list and `plan` now wants to destroy and recreate all subsequent items! Fix?**
* **Concept:** Abort the apply! Refactor the resource from `count` to **`for_each`** keyed by stable strings (`"ap-south-1a"`, `"orders-svc"`), add declarative `moved {}` blocks mapping `[0]`, `[1]` → `["ap-south-1a"]`, `["ap-south-1b"]`, and verify `0 to destroy` before applying.
* **Example:** Zero downtime migration off brittle positional indexing.


189. **Renaming a `DBSubnetGroup` or `kms_key_id` makes `terraform plan` propose `-/+ must be replaced` on Production RDS! Immediate steps?**
* **Concept:** Stop PR merge immediately! Check `deletion_protection = true` and `prevent_destroy = true`. Keep old resource names untouched, or execute a parallel Blue/Green DB migration (DMS CDC / snapshot restore) + endpoint cutover if a real structural change is truly mandatory.
* **Example:** Always configure automated PR checks flagging any `replace`/`delete` action on stateful resource types (`aws_db_instance`, `aws_eks_cluster`, `aws_vpc`).


190. **A Terraform apply modifying a Security Group attached to an ALB fails with `DependencyViolation: resource sg-xxx has a dependent object`. Fix?**
* **Concept:** Add `lifecycle { create_before_destroy = true }` so Terraform builds the replacement SG and swaps attachments before deleting the old one—or better yet, decouple rules into standalone `aws_vpc_security_group_ingress_rule` resources so rules update in place with zero SG recreation!
* **Example:** Same pattern resolves `DependencyViolation` on in-use EC2 Launch Templates.


191. **Your monolithic `terraform.tfstate` covers VPC, EKS, RDS, CloudFront, and EC2 ASG—plans take 18 minutes and terrify the team. Refactor plan?**
* **Concept:** Slice into layered roots (`01-network`, `02-data-rds`, `03-eks`, `04-frontend-cdn`, `05-ec2-asg`). In the old monolith add `removed { destroy = false }`; in the new roots add `import {}` blocks—verifying `0` destroys and publishing shared IDs via SSM Parameter Store / Key Vault.
* **Example:** Lets app squads iterate quickly without waiting on full VPC/RDS refreshes.


192. **An SRE manually widened a Prod Security Group port at 2 AM during a P1 outage. Next morning's drift job fires. Action?**
* **Concept:** Do *not* blindly run `apply` reverting the fix! Check with the incident owner and ticket: if the port stays required, codify it cleanly via PR (matching `plan` to `0` changes); if temporary, revert via PR once root cause closes.
* **Example:** Preserves service availability while bringing Git back into alignment.


193. **A security scanner flags plaintext RDS passwords sitting inside `terraform.tfstate` on S3. Full remediation?**
* **Concept:** (1) Restrict S3 bucket IAM strictly to CI + infra leads + confirm SSE-KMS encryption; (2) rotate the exposed DB password immediately; (3) migrate to `manage_master_user_password = true` on `aws_db_instance` (or `ephemeral` + write-only `_wo` attributes on Terraform 1.11+); (4) purge obsolete S3 state versions containing leaked credentials per security policy.
* **Example:** Marking `sensitive = true` alone does *not* remove plaintext from state.


194. **Terraform resets an ASG's `desired_capacity` from `8` (live peak traffic) back down to `2` during a routine tag update! Fix?**
* **Concept:** Add `lifecycle { ignore_changes = [desired_capacity] }` inside `aws_autoscaling_group` so Terraform governs `min_size`/`max_size` boundaries while AWS Auto Scaling governs live capacity.
* **Example:** Apply the same pattern for EKS managed node group `desired_size` managed by autoscalers.


195. **Deleting a VPC stack with `terraform destroy` hangs for 30+ minutes and fails with `DependencyViolation`. Root cause?**
* **Concept:** Out-of-band cloud resources created by Kubernetes controllers (`AWS Load Balancer Controller` ALBs/NLBs, orphaned Security Groups, EBS PVCs) or Lambda Hyperplane ENIs aren't tracked in Terraform state! Delete Kubernetes Ingress/Service/PVC manifests first and confirm cloud ENIs detach before destroying VPC Terraform roots.
* **Example:** Automating pre-destroy cleanup scripts inside ephemeral test pipelines prevents stuck zombie VPCs.


196. **Terraform hits `Error: Invalid for_each argument: The "for_each" map includes keys derived from resource attributes that cannot be determined until apply`. Fix?**
* **Concept:** Separate the producer and consumer into **two separate applies** (or two layered roots: `01-vpc` outputs subnet map → `02-workloads` consumes known static IDs), or key `for_each` on static input map keys rather than computed `.id` values!
* **Example:** Keying `for_each` on `["subnet-a", "subnet-b"]` (known at plan time!) rather than `[aws_subnet.a.id, aws_subnet.b.id]`.


197. **A CI run fails saying `Error: Provider produced inconsistent result after apply`. What does it mean and how do you handle it?**
* **Concept:** A mismatch between the provider's planned attribute value and what the cloud API returned after apply (e.g., server-side normalization, eventual consistency, or a provider bug). Inspect `TF_LOG=INFO` / `DEBUG`, confirm live cloud state, re-run `plan` to see if it settled, or check provider GitHub issues / patch upgrade release notes.
* **Example:** Remember to sanitize sensitive tokens before pasting `TF_LOG=TRACE` output into tickets or Slack!


198. **A teammate ran `terraform apply` from their laptop pointing `dev.tfvars` at the `prod` state key! Prevent it permanently.**
* **Concept:** Separate AWS Accounts/Azure Subscriptions per env, pin `allowed_account_ids` inside each root's `provider` block, use distinct S3/Blob keys and folders (`envs/dev/` vs `envs/prod/`), block laptop `apply` IAM rights in Prod, and require CI OIDC + manual approval gates.
* **Example:** Makes cross-environment mistakes fail fast at provider auth before planning a single resource.


199. **An interviewer asks: "When should a team NOT use Terraform?"**
* **Concept:** (1) Rapidly changing **application deployments/config** (use Helm/Argo CD/GitOps, not slow Terraform state runs); (2) OS-level config/patching (use Ansible/Golden AMIs); (3) Single-cloud teams deeply invested in native rollback/zero-state governance (CloudFormation StackSets or Bicep); (4) App teams preferring Kubernetes-native self-service APIs (Crossplane).
* **Example:** Senior DevOps engineers pick the right boundary per lifecycle layer instead of forcing everything into one giant HCL repo.


200. **Finale Whiteboard: "Walk me through the hardest Terraform problem you owned—how did you decide whether to fix it in HCL, in the CI/CD pipeline, or in the cloud architecture?"**
* **Concept:** Frame in 3 clean layers: **Cloud architecture** (decouple lifecycle—e.g., pulling immutable JARs from S3 or apps via Argo CD instead of rebuilding infra every commit); **Terraform HCL** (`create_before_destroy`, `ignore_changes = [desired_capacity]`, `moved`/`for_each`, standalone SG rules, `use_lockfile = true`, split state roots); **CI/CD pipeline** (PR `plan` + Checkov/tflint + Infracost + saved `tfplan` + manual approval gate + scheduled drift checks).
* **Example:** Finishing with how that change cut plan times, stopped destructive diffs, and protected Prod state demonstrates true 5-year Senior DevOps judgment.



---

### Quick Revision Note for Your 5-Year Round 2 Loops

Memorize these **high-signal 2026 deltas** that interviewers spot fast:

* **S3 Locking:** `use_lockfile = true` (native S3 `.tflock` conditional writes) replaces deprecated `dynamodb_table`; Azure Blob uses native Blob leases + Entra ID (`use_azuread_auth = true`).
* **Secrets Out of State:** `ephemeral` + write-only `_wo` attributes (1.11+) and `manage_master_user_password = true` on AWS RDS (because `sensitive = true` alone still writes plaintext to state!).
* **Lifecycle Precision:** `destroy = false` (1.16+, removes from state without destroying) vs `prevent_destroy = true` (blocks destroy plans, bypassed if the block itself is deleted!).
* **Current Versions (Dec 2026):** Terraform **1.17.3** (`-minimal-refresh`, ephemeral `mock_provider`), AWS Provider **v6.x** (per-resource `region`, strict `aws_ami` filters), OpenTofu **v1.13.0**, IBM completed HashiCorp acquisition Feb 27, 2025.
