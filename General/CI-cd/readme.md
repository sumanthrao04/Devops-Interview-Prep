Below are **150 high-frequency CI/CD interview questions**—**50 on GitHub Actions**, **50 on Jenkins**, and **50 on Azure DevOps Pipelines**—structured from fundamentals through senior production scenarios and updated with verified late-2026 release and deprecation notes. Each question pairs a concise **Concept** with a practical **Example / Gotcha**.

---

## 1. GitHub Actions (Q1–Q50)

1. **Explain the hierarchy: Workflow → Job → Step → Action.**
* **Concept:** A Workflow (`.github/workflows/*.yml`) defines automation triggered by events; Jobs run on runners (in parallel by default); Steps run sequentially inside a Job executing shell commands (`run:`) or reusable Actions (`uses:`).
* **Example:** A CI workflow runs `test` and `lint` Jobs in parallel, followed by a `build` Job containing checkout, Maven, and Docker push Steps.


2. **What are the most common workflow triggers (`on:`)?**
* **Concept:** `push`, `pull_request`, `workflow_dispatch` (manual UI/API runs), `schedule` (UTC cron), `release`, `workflow_call` (reusable workflow), `workflow_run`, and `repository_dispatch` (external webhook).
* **Example:** Run unit tests on `pull_request` and trigger manual hotfix rollbacks with typed inputs via `workflow_dispatch`.


3. **Why is `pull_request_target` dangerous compared to `pull_request`?**
* **Concept:** `pull_request_target` runs in the context of the base branch with access to repository secrets and a write-scoped `GITHUB_TOKEN`, making explicit checkouts of untrusted fork PR code risky ("pwn request"). `actions/checkout` introduced `allow-unsafe-pr-checkout` in `v6.1.0` (backported across `v2–v6`) to enforce safer `pull_request_target` defaults.
* **Example:** Never execute `npm test` or build scripts against fork PR code inside a `pull_request_target` job holding production credentials.


4. **How do you apply least privilege to `GITHUB_TOKEN`?**
* **Concept:** Set default repository workflow permissions to read-only and declare explicit `permissions:` at workflow or job scope (`contents: read`, `pull-requests: write`, `id-token: write`).
* **Example:** Granting `contents: read` globally and `packages: write` solely inside the `publish` job reduces blast radius if a test dependency is compromised.


5. **How does GitHub Actions OIDC authenticate to AWS or Azure without static keys?**
* **Concept:** Enabling `permissions: id-token: write` lets the runner request a short-lived signed JWT containing claims (`repo`, `ref`, `environment`) exchanged via AWS STS (`AssumeRoleWithWebIdentity`) or Microsoft Entra ID federated credentials.
* **Example:** Scoping an IAM trust policy strictly to `repo:org/payments:environment:production` blocks feature branches from assuming Prod roles.


6. **Compare Reusable Workflows (`workflow_call`) vs Composite Actions.**
* **Concept:** Reusable Workflows share entire multi-job pipelines (supporting secrets, environments, and matrices); Composite Actions bundle reusable Step sequences running inside a single caller Job.
* **Example:** Standardize an org-wide Spring Boot CI/CD flow with `workflow_call`, and bundle `setup-java` + Maven caching + Trivy checks in a Composite Action.


7. **How does `strategy.matrix` work (`include`, `exclude`, `fail-fast`, `max-parallel`)?**
* **Concept:** Spawns parallel job variations across combinations (OS, Java/Node versions, regions); `fail-fast: true` (default) cancels siblings on first failure, while `max-parallel` caps simultaneous runs.
* **Example:** Testing Java `17` and `21` across `ubuntu-latest` while setting `fail-fast: false` so every failure reports completely.


8. **How do `concurrency` groups behave for PR checks vs production deploys?**
* **Concept:** Groups queued/running workflows sharing a key (e.g., `${{ github.workflow }}-${{ github.ref }}`). Setting `cancel-in-progress: true` aborts obsolete PR runs; keeping it `false` queues deploys safely.
* **Example:** Cancel old PR build runs automatically on new pushes, but keep `cancel-in-progress: false` for Terraform `apply` so state locks stay clean.


9. **How do you pass values between Steps vs between Jobs?**
* **Concept:** Steps write `key=value` to `$GITHUB_OUTPUT` (read via `steps.<id>.outputs.key`). Jobs expose step values under `jobs.<job>.outputs` and consume them downstream via `needs.<job>.outputs.key`.
* **Example:** Output an immutable Docker image tag (`sha-abc123`) from the `build` job into a downstream `deploy` job.


10. **What is the difference between `env:`, `$GITHUB_ENV`, and `$GITHUB_PATH`?**
* **Concept:** Static `env:` sets variables at workflow/job/step scope; writing to `$GITHUB_ENV` sets dynamic env vars for subsequent steps in the same job; `$GITHUB_PATH` prepends binary directories to `PATH`.
* **Example:** Download a pinned CLI tool and append its folder to `$GITHUB_PATH` so later steps call it cleanly without full paths.


11. **Compare `actions/upload-artifact` v7 / `download-artifact` v8 vs `actions/cache` v5.**
* **Concept:** Artifacts persist build outputs (JARs, reports, `tfplan`) between jobs or for post-run download (default up to 90 days retention, supporting `archive: false` single-file direct uploads and `overwrite` controls in v7). Cache (`actions/cache@v5`) speeds repeat builds by storing dependencies (`~/.m2`, `node_modules`) keyed by lockfile hash.
* **Example:** Cache Maven packages across runs, and upload compiled `app.jar` + test reports as Artifacts for the deploy job.


12. **How does `actions/cache` `restore-keys` fallback and branch scoping work?**
* **Concept:** Exact `key` matches restore directly; otherwise GitHub matches prefix patterns listed in `restore-keys`. Feature branches can read caches from the default branch (`main`) and their own branch, never sibling feature branches.
* **Example:** Falling back from `maven-linux-${{ hashFiles('**/pom.xml') }}` to `maven-linux-` avoids cold downloads after minor dependency bumps.


13. **Compare GitHub-hosted standard runners, Larger runners, and Self-hosted runners.**
* **Concept:** Hosted runners provide ephemeral managed VMs (zero patching); Larger runners add static IPs, higher vCPU/RAM, GPUs, and autoscaling; Self-hosted runners sit inside private VPCs/VNets to reach private DBs, internal registries, or specialized hardware.
* **Example:** Use private self-hosted runners to run `helm upgrade` against a private-endpoint EKS or AKS cluster.


14. **What changed with Node 20 deprecation on GitHub Actions in 2026?**
* **Concept:** Following Node 20 EOL (April 2026), GitHub forced actions onto **Node 24** by default starting **June 16, 2026**, and scheduled full Node 20 removal for **September 23, 2026** (ending the `ACTIONS_ALLOW_USE_UNSECURE_NODE_VERSION=true` opt-out). Node 24 also drops support for **macOS 13.4 and lower** plus **ARM32 self-hosted runners**.
* **Example:** Pin updated major releases targeting `node24` (such as `actions/checkout` v6+, `actions/cache` v5, `actions/upload-artifact` v6/v7, and `actions/github-script` v8).


15. **What happened to GitHub Actions runner pricing in 2026?**
* **Concept:** GitHub reduced hosted-runner prices by up to **39%** effective **January 1, 2026**, while postponing its planned per-minute billing charge for self-hosted runners to re-evaluate the approach (public repos and GHES remained unaffected).
* **Example:** Re-benchmark hosted vs self-hosted TCO after the Jan 2026 price cut before committing heavy ops effort solely to save runner minutes.


16. **What is the status of legacy Actions Runner Controller (ARC) in Kubernetes?**
* **Concept:** GitHub announced deprecation of legacy ARC in favor of the newer scale-set architecture (`gha-runner-scale-set-controller` / ARC 0.14+ lineage) for improved reliability, observability, and scaling.
* **Example:** Deploy ephemeral autoscaling runner scale sets on EKS/AKS rather than legacy `RunnerDeployment` CRDs.


17. **Compare the 3 types of custom Actions (JavaScript, Docker container, Composite).**
* **Concept:** JavaScript (`runs.using: node24`) executes fast across Linux/macOS/Windows; Docker container actions guarantee identical Linux tooling dependencies (Linux runners only, slower build/pull); Composite actions combine YAML steps/scripts across OSes.
* **Example:** Package a complex Python+CLI linter as a Docker action on Linux, or glue existing tools cleanly with a Composite action.


18. **Why adjust `fetch-depth` and `persist-credentials` in `actions/checkout`?**
* **Concept:** Default `fetch-depth: 1` performs a fast shallow clone; set `fetch-depth: 0` when tools need full Git history (SonarQube blame, semantic-release, changelog generators). Setting `persist-credentials: false` drops the auth token from `.git/config` after checkout.
* **Example:** Set `persist-credentials: false` on build/test steps running third-party plugins so tokens aren't left readable on disk.


19. **Why pin third-party Actions to full 40-character commit SHAs instead of tags like `@v4`?**
* **Concept:** Git tags are mutable—if a maintainer account is compromised, a tag can be repointed to malicious code. Commit SHAs are immutable and auditable (add a `# v6.0.2` comment for readability).
* **Example:** Pair SHA pinning with Dependabot (`github-actions` ecosystem) to automate safe version bumps.


20. **How do script injection vulnerabilities happen in GitHub Actions?**
* **Concept:** Interpolating untrusted inputs like `${{ github.event.pull_request.title }}` or branch names directly inside a `run:` shell script lets attackers break quotes and execute arbitrary commands.
* **Example:** Pass untrusted context expressions through step `env:` (`PR_TITLE: ${{ ... }}`) and reference `"$PR_TITLE"` safely inside Bash.


21. **How do GitHub Environments protect Production deployments?**
* **Concept:** Environments group deployment protection rules—Required Reviewers, Wait Timers, Deployment Branch Policies (e.g., `main` only), and scoped Environment Secrets/Variables unavailable to unauthorized branches.
* **Example:** Gate `Deploy to Prod` behind an `environment: production` rule requiring 2 platform leads to approve before OIDC Prod credentials unlock.


22. **What is the difference between Secrets (`secrets.*`) and Variables (`vars.*`)?**
* **Concept:** Secrets are encrypted, masked in logs (still avoid echoing derived transformations like base64!), and inaccessible on forked PRs; Variables store plaintext non-sensitive config (region names, account IDs, cluster names) visible in logs.
* **Example:** Keep `AWS_REGION=ap-south-1` in `vars` and `SLACK_WEBHOOK_URL` in `secrets`.


23. **Explain `if:` status check functions (`success()`, `failure()`, `always()`, `cancelled()`).**
* **Concept:** Steps default to `success()`. `always()` runs even after failure or cancellation; `failure()` runs only when an earlier step failed; `cancelled()` runs on explicit abort.
* **Example:** Upload JUnit test reports or post a Slack alert using `if: failure()` / `if: always() && !cancelled()`.


24. **How do `needs:` dependencies control fan-out/fan-in pipelines?**
* **Concept:** Jobs run in parallel unless constrained by `needs: [jobA, jobB]`. Combining `needs` with `if: always()` lets a summary job evaluate upstream outcomes even when one dependency failed.
* **Example:** Fan out `unit-test`, `sast`, and `trivy`, then fan into `deploy` only after all three succeed.


25. **Compare `container:` vs `services:` in a job.**
* **Concept:** `container:` runs the job's steps *inside* that container image instead of directly on the runner OS. `services:` spawns companion containers (PostgreSQL, Redis) accessible over localhost/service hostname during integration tests.
* **Example:** Spinning up `postgres:16` in `services:` to run Spring Boot integration tests cleanly in CI.


26. **What is the `paths:` filter trap with Required Status Checks on PRs?**
* **Concept:** If a branch protection rule mandates a check (`build-billing`), and a PR touching only `docs/README.md` skips that workflow via `paths:`, the PR blocks forever displaying `Expected — Waiting for status`!
* **Example:** Use a path-filter action (e.g., `dorny/paths-filter`) inside a job that always runs and skips heavy steps conditionally—so the check still reports green.


27. **What do `defaults.run` and `continue-on-error` control?**
* **Concept:** `defaults.run` sets shared `shell` (e.g., `bash -euo pipefail`) and `working-directory` across steps/jobs. `continue-on-error: true` lets an experimental check fail without marking the whole job red.
* **Example:** Setting `working-directory: infra/prod` once at job scope avoids repeating `cd` in every Terraform step.


28. **Why always set `timeout-minutes` on CI jobs?**
* **Concept:** Default job timeout is 360 minutes (6 hours); a hanging prompt or stalled container pull burns runner quota and holds concurrency locks all afternoon.
* **Example:** Cap unit test jobs at `timeout-minutes: 15` and Terraform applies at `timeout-minutes: 45`.


29. **What are `$GITHUB_STEP_SUMMARY` and workflow command annotations?**
* **Concept:** Writing Markdown to `$GITHUB_STEP_SUMMARY` renders rich tables/diffs on the workflow run summary page; printing `::error file=a.tf,line=12::msg` places inline annotations directly on PR diffs.
* **Example:** Rendering a Terraform plan summary table or Trivy CVE breakdown straight inside the run summary.


30. **When is `workflow_run` used securely?**
* **Concept:** Fires a privileged follow-up workflow after an unprivileged `pull_request` workflow finishes (keeping untrusted fork execution completely isolated from secrets/comments).
* **Example:** Download a PR test-coverage artifact uploaded by `pull_request` and post a formatted PR comment using `workflow_run`.


31. **What is the difference between `github.actor` and `github.triggering_actor`?**
* **Concept:** `github.actor` is the user/bot that initiated the original event; `github.triggering_actor` identifies who pressed **Re-run** on the workflow later.
* **Example:** Auditing who manually re-triggered a stale production deployment job.


32. **What is the `GITHUB_SHA` subtlety on `pull_request` events?**
* **Concept:** On `pull_request`, `GITHUB_SHA` points to GitHub's synthetic **merge commit** (`refs/pull/<n>/merge`), whereas `github.event.pull_request.head.sha` points to the actual PR branch tip.
* **Example:** Tools tagging PR preview images or posting commit statuses may need `head.sha` rather than the temporary merge ref.


33. **How does `if-no-files-found` guard artifact uploads?**
* **Concept:** Defaults to `warn` in `actions/upload-artifact` v7; setting `if-no-files-found: error` fails the step loudly if a broken build path produces zero output files.
* **Example:** Preventing an empty `dist/` folder from silently passing a React build step.


34. **Why use `actions/github-script@v8` instead of obscure community actions?**
* **Concept:** Runs inline JavaScript directly against the authenticated GitHub REST/GraphQL `octokit` client (already updated to Node 24), reducing supply-chain exposure to unmaintained third-party actions.
* **Example:** Replacing an abandoned PR-commenting action with 10 lines of `actions/github-script`.


35. **Why should public repositories avoid persistent self-hosted runners?**
* **Concept:** Any stranger opening a PR can trigger arbitrary code on your machine, pivot into internal networks, read residual workspace files, or poison future builds.
* **Example:** If self-hosted runners are required, isolate jobs in single-use ephemeral containers/microVMs with strict egress controls.


36. **How do Runner Groups and custom Labels scale self-hosted fleets?**
* **Concept:** Org/Enterprise Runner Groups restrict *which repositories* may dispatch to sensitive runners (e.g., Prod runners only for infra repos); labels target specific hardware (`runs-on: [self-hosted, linux, arm64, gpu]`).
* **Example:** Keeping Production deploy runners strictly isolated from sandbox developer repositories.


37. **How do you validate GitHub Actions workflows before pushing?**
* **Concept:** Run **`actionlint`** locally/in CI to catch expression typos, invalid YAML keys, shellcheck issues inside `run:`, and runner mismatches; use `act` selectively to emulate simple Docker-based workflows locally.
* **Example:** Catching an undefined `needs.missing_job.outputs` reference in 1 second offline.


38. **What are common `schedule` cron pitfalls?**
* **Concept:** Runs exclusively in **UTC**, evaluates only workflows sitting on the **default branch**, can delay during top-of-the-hour load (`0 * * * *`), and auto-disables after 60 days of repo inactivity on public repos.
* **Example:** Offset nightly drift checks to `17 20 * * *` instead of `0 0 * * *` to reduce queue latency.


39. **Why add `merge_group` to workflows when enabling GitHub Merge Queues?**
* **Concept:** Merge Queues batch PRs onto a temporary merge-group branch; without `merge_group:` in `on:`, CI won't trigger on queue branches and PRs stall waiting for checks.
* **Example:** Mirroring `pull_request` build/test triggers under `merge_group: { types: [checks_requested] }`.


40. **How do you automate keeping GitHub Actions up to date across 40 repos?**
* **Concept:** Enable Dependabot (`package-ecosystem: "github-actions"`) with weekly grouped PRs—automatically updating SHA pins and Node-runtime majors.
* **Example:** Catches Node 20→24 major action upgrades cleanly before runner deprecation deadlines hit.


41. **How do you optimize Docker build times in GitHub Actions?**
* **Concept:** Use `docker/build-push-action` backed by BuildKit layer caching (`cache-from/to: type=gha` or registry cache mode `max`), multi-stage Dockerfiles, and `.dockerignore`.
* **Example:** Turning a 7-minute Spring Boot container rebuild into under 90 seconds on code-only changes.


42. **How do you build multi-arch (`amd64` + `arm64`) container images cleanly?**
* **Concept:** Combine `docker/setup-qemu-action` + `docker/setup-buildx-action` with `platforms: linux/amd64,linux/arm64`—or use native ARM64 runners for much faster parallel builds merged via manifest list.
* **Example:** Supporting mixed x86 and AWS Graviton EKS worker pools seamlessly from one pipeline.


43. **How do GitHub Rulesets & `CODEOWNERS` harden CI/CD pipelines?**
* **Concept:** Rulesets enforce PR reviews, signed commits, required status checks, and block force-pushes; `CODEOWNERS` requires platform/security team approval on `.github/workflows/**` edits so devs can't weaken scans.
* **Example:** Preventing feature teams from bypassing `trivy` or `checkov` gates in workflow files.


44. **What is the trade-off of `secrets: inherit` in reusable workflows?**
* **Concept:** Convenient for internal repos, yet passes *every* caller secret to the reusable workflow—violating least privilege when only 1–2 tokens are needed.
* **Example:** Explicitly passing `AWS_ROLE_ARN` instead of `secrets: inherit` when calling shared cross-repo workflows.


45. **Scenario: After adding a `paths: ['services/api/**']` filter, a docs PR hangs forever saying `Waiting for status`. Fix?**
* **Concept:** Required status checks expect the named check to report explicitly—skipped workflows never report.
* **Example:** Trigger the workflow on all PRs and gate heavy jobs with a fast `changes` job (`dorny/paths-filter`), ensuring the final required status check reports success even when skipped.


46. **Scenario: A self-hosted runner fails running `actions/upload-artifact@v6`/`v7` or Node 24 actions. Why?**
* **Concept:** Node 24 actions (`upload-artifact@v6+`) require Actions Runner version **`>= 2.327.1`**, supported OS (not macOS ≤ 13.4), and 64-bit architectures (ARM32 dropped).
* **Example:** Upgrade runner binaries across the fleet (and verify OS/architecture compatibility) before bumping action majors.


47. **Scenario: Two merged Terraform PRs run `apply` concurrently on `main` and hit state-lock conflicts. Fix?**
* **Concept:** Add `concurrency: { group: tf-prod, cancel-in-progress: false }` on the apply job (keeping `true` only for PR plans) alongside S3 `use_lockfile = true` / Azure Blob leases.
* **Example:** Never set `cancel-in-progress: true` on `apply`, or aborted runs risk partial infra and stuck locks.


48. **Scenario: A security review flags a workflow using `pull_request_target` + `actions/checkout` checking out `github.event.pull_request.head.sha`. Fix?**
* **Concept:** Switch to `pull_request` (no secrets), or decouple privileged comment/label steps into `workflow_run`—and note `actions/checkout` v6.1.0+ safer `pull_request_target` protections via `allow-unsafe-pr-checkout`.
* **Example:** Ensure untrusted PR code executes purely in an unprivileged, read-only token context.


49. **Scenario: A GitHub-hosted runner fails late with `No space left on device` during a big Docker/ML build. Fix?**
* **Concept:** Standard runners ship preloaded toolkits (Android/Java/.NET/Haskell images) consuming disk. Free unused packages upfront (`df -h`), prune Docker layers, or move to a larger runner.
* **Example:** Removing unused `/usr/local/lib/android` and cached SDKs typically frees 20–30 GB in seconds.


50. **Scenario: Design a GitOps pipeline in GitHub Actions for Spring Boot → ECR → Argo CD.**
* **Concept:** PR runs unit tests, SonarQube, Checkov/Trivy, Docker dry-build. Merge to `main` authenticates via AWS OIDC → builds/pushes immutable SHA-tagged image to ECR → signs digest with Cosign → commits bumped tag to the GitOps config repo via PR/auto-commit so Argo CD reconciles EKS (no direct `kubectl apply` or cluster-admin kubeconfig inside GitHub Actions!).
* **Example:** Zero static AWS keys or EKS admin tokens sit inside GitHub Secrets.



---

## 2. Jenkins (Q1–Q50)

1. **Explain the Jenkins Controller vs Agent architecture.**
* **Concept:** The Controller manages UI, job configs, scheduling, credentials, and plugins; Agents (static VMs or ephemeral pods/containers) execute actual build steps.
* **Example:** Set Controller executors to `0` so untrusted build scripts cannot consume Controller CPU/RAM or read `JENKINS_HOME` secrets directly.


2. **Compare Declarative Pipeline vs Scripted Pipeline.**
* **Concept:** Declarative (`pipeline {}`) enforces structured, readable syntax (`agent`, `stages`, `post`, `when`), pre-validated before execution. Scripted (`node {}`) uses flexible raw Groovy control flow for complex dynamic logic.
* **Example:** Standardize CI/CD repos on Declarative Pipelines, dropping into targeted `script {}` blocks only when looping dynamic matrices.


3. **Compare Freestyle Job, Pipeline, Multibranch Pipeline, and Organization Folder.**
* **Concept:** Freestyle uses brittle UI clicks (poor auditability). Pipeline runs a single `Jenkinsfile`. Multibranch auto-discovers branches/PRs containing a `Jenkinsfile`. Organization Folder scans entire GitHub/Bitbucket orgs automatically.
* **Example:** Use Multibranch Pipelines so opening a feature branch or PR automatically spawns CI checks with zero manual job setup.


4. **Name the core sections of a Declarative `Jenkinsfile`.**
* **Concept:** `pipeline`, `agent`, `options`, `parameters`, `triggers`, `environment`, `tools`, `stages` → `stage` → `steps`, and `post`.
* **Example:** Declaring `agent none` at top level and assigning per-stage `agent` blocks avoids locking idle nodes across approvals.


5. **Compare Agent launch methods: Inbound (JNLP/WebSocket) vs SSH.**
* **Concept:** SSH requires the Controller to reach Agents on port `22`; Inbound WebSocket lets private-subnet Agents initiate outbound HTTPS (`443`) to the Controller cleanly through firewalls/proxies without exposing SSH.
* **Example:** Ephemeral Kubernetes Jenkins agents typically connect via WebSocket straight to the Controller service.


6. **What is the current Jenkins LTS release line and supported Java versions (late 2026)?**
* **Concept:** Latest LTS release is **`2.580.3`** (November 25, 2026), tested on **Java 21 and Java 25** (Java 25 support arrived starting with LTS `2.541.1`).
* **Example:** Ensure both Controller and Agent JVMs match compatible major Java versions when upgrading from Java 21 to Java 25.


7. **What happened to Jenkins **Blue Ocean**, and what replaces it?**
* **Concept:** **Blue Ocean has been deprecated since July 2026** with no further security fixes or feature updates; the actively maintained **`Pipeline Graph View`** plugin replaces it directly inside the standard Jenkins UI (alongside `Pipeline: Stage View`).
* **Example:** Uninstall Blue Ocean during LTS upgrades to reduce unpatched UI plugin exposure and switch teams to Pipeline Graph View.


8. **What platform change hit Windows Jenkins controllers in July 2026?**
* **Concept:** Starting with LTS **`2.568.1`** (July 8, 2026), **Windows 2019 controller images were dropped** (remaining Windows controller users must upgrade OS or install via MSI / custom image).
* **Example:** Run production Jenkins controllers on hardened Linux hosts/containers whenever feasible.


9. **Explain Jenkins Shared Libraries (`vars/`, `src/`, `resources/`).**
* **Concept:** External Git repo loaded via `@Library('corp-lib@v2.0') _` containing reusable pipeline steps (`vars/*.groovy`), Groovy classes/helpers (`src/`), and templates/configs (`resources/`).
* **Example:** Keeping 40 Spring Boot `Jenkinsfile`s at 5 lines each (`springBootPipeline(service: 'orders')`) while centralizing Maven, Trivy, and Helm standards.


10. **Explain `post` block execution conditions.**
* **Concept:** `always`, `changed`, `fixed`, `regression`, `aborted`, `success`, `unstable`, `failure`, `unsuccessful`, and `cleanup` (runs *last*, after all other `post` blocks).
* **Example:** Publish JUnit results in `always`, notify Slack in `failure`, and run `cleanWs()` in `cleanup`.


11. **How does `when {}` work, and what does `beforeAgent true` do?**
* **Concept:** Controls conditional stage execution (`branch`, `tag`, `environment`, `changeset`, `expression`, `allOf`/`anyOf`). Setting `beforeAgent true` evaluates the condition *before* allocating an agent executor—saving compute!
* **Example:** Skipping a `Deploy to Prod` stage on feature branches without spinning up a Kubernetes build pod first.


12. **How do `parallel` stages and `failFast true` work?**
* **Concept:** Runs multiple child stages concurrently across executors; `failFast true` aborts sibling parallel branches immediately if any branch fails.
* **Example:** Running backend Maven tests, frontend Jest tests, and Trivy image scans simultaneously to cut feedback time.


13. **Explain `parameters {}` types and the "first run" behavior.**
* **Concept:** Supports `string`, `text`, `booleanParam`, `choice`, and `password`. Parameters defined in a `Jenkinsfile` only register in the Jenkins UI *after* the pipeline runs once (reading the file from SCM).
* **Example:** On initial branch creation, parameter checks may fall back to defaults until the first indexing build runs.


14. **How does the Credentials Plugin integrate securely with `withCredentials`?**
* **Concept:** Stores encrypted secrets in Jenkins (`credentials.xml` encrypted via `master.key`/`hudson.util.Secret`) and binds them transiently inside a block (`usernamePassword`, `string`, `sshUserPrivateKey`, `file`, `aws`).
* **Example:** Prefer fetching runtime secrets from AWS Secrets Manager / Azure Key Vault / Vault rather than storing long-lived creds inside `JENKINS_HOME`.


15. **What is the Groovy double-quote vs single-quote secret-masking trap?**
* **Concept:** Using double quotes (`sh "aws login -p ${PASS}"`) performs Groovy interpolation before shell invocation—exposing secrets in logs/warnings and risking command injection! Use single quotes (`sh 'aws login -p "$PASS"'`) so the shell resolves the env var safely.
* **Example:** Always pass secrets to `sh` steps using single-quoted strings.


16. **How does `environment {}` block scoping and `credentials()` work?**
* **Concept:** Top-level `environment {}` applies across all stages; stage-level scopes strictly to that stage. `MY_KEY = credentials('id')` auto-creates `_USR`/`_PSW` variables for username/password credentials and masks console output.
* **Example:** Binding `PROD_CREDS` only inside the `Deploy Prod` stage rather than exposing it to unit-test steps.


17. **Name the top `options {}` directives every production `Jenkinsfile` sets.**
* **Concept:** `buildDiscarder(logRotator(numToKeepStr: '20'))`, `disableConcurrentBuilds()`, `timeout(time: 30, unit: 'MINUTES')`, `timestamps()`, `ansiColor('xterm')`, `skipDefaultCheckout()`.
* **Example:** Omitting `buildDiscarder` quietly fills controller disk with thousands of retained build logs and artifacts.


18. **What happens if you place an `input` approval step inside a stage holding a live `agent`?**
* **Concept:** The executor stays locked and billed for hours/days waiting for human approval—starving the entire cluster! Wrap `input` in a stage using `agent none` (with `timeout`) outside the build/deploy agents.
* **Example:** Build finishes → agent releases → `input` waits with zero executors held → approval allocates a fresh deploy agent.


19. **Compare `stash`/`unstash` vs `archiveArtifacts` vs `copyArtifacts`.**
* **Concept:** `stash`/`unstash` passes small temporary files across stages/agents inside *one* build run (loads through Controller memory/disk—avoid huge gigabyte files!). `archiveArtifacts` saves build outputs long-term on the build record; `copyArtifacts` pulls archived files across separate jobs.
* **Example:** Stash compiled `target/*.jar` between build and scan stages, but upload final large bundles directly to S3/ACR/Nexus instead.


20. **Why do you see `java.io.NotSerializableException` inside pipelines, and how does `@NonCPS` fix it?**
* **Concept:** Jenkins executes pipelines using **CPS (Continuation Passing Style)**, persisting program state to disk after each step so builds survive restarts. Non-serializable Java objects (like `JsonSlurper` `LazyMap`, `Matcher`, iterators) crash serialization!
* **Example:** Wrap parsing helper logic in a `@NonCPS` Groovy method returning plain Strings/Lists/Maps—and never call Pipeline steps (`sh`, `echo`) inside `@NonCPS`!


21. **Explain Jenkins CPS durability levels.**
* **Concept:** `MAX_SURVIVABILITY` writes state frequently to disk (safest across crashes, slowest I/O); `SURVIVABLE_NONATOMIC` balances safety and speed; `PERFORMANCE_OPTIMIZED` minimizes disk writes (fastest, higher risk of lost state on sudden restart).
* **Example:** High-volume CI repos use `PERFORMANCE_OPTIMIZED`, reserving `MAX_SURVIVABILITY` for critical release pipelines.


22. **How do `lock` (Lockable Resources) and `milestone` prevent out-of-order Prod deploys?**
* **Concept:** `lock('prod-deploy')` enforces mutual exclusion so only one deploy runs at a time. `milestone` cancels older queued builds automatically whenever a newer build passes the same milestone first.
* **Example:** Prevents Build #101 (slow) from overwriting Build #102 (newer) in Production.


23. **Compare SCM Triggers: Webhooks vs Poll SCM vs Cron (`triggers {}`).**
* **Concept:** Webhooks push events instantaneously on commit/PR (lowest latency & zero wasted API load). Poll SCM (`H/5 * * * *`) checks Git periodically (use only when inbound webhooks are blocked). Cron (`H 2 * * *`) runs scheduled builds regardless of Git changes (`H` hashes job load across minutes!).
* **Example:** Always use `H` instead of `0` in cron expressions so 50 jobs don't storm the Controller simultaneously at `:00`.


24. **What is **JCasC** (Jenkins Configuration as Code)?**
* **Concept:** Configures Jenkins declaratively via YAML files (plugins, security realms, RBAC, agent clouds, credentials placeholders, tool paths) instead of clicking through "Manage Jenkins".
* **Example:** Rebuilding an identical patched Jenkins Controller container in minutes during DR or version upgrades.


25. **How do you back up `JENKINS_HOME` cleanly for Disaster Recovery?**
* **Concept:** Back up `config.xml`, `jobs/` (config/history, skipping heavy workspaces), `plugins/`, `secrets/`, `users/`, and `master.key` (ThinBackup plugin or EBS/volume snapshots)—never omit `secrets/` + `master.key`, or encrypted credentials become unrecoverable!
* **Example:** Test restoring a backup into a staging Controller before upgrading Jenkins LTS or Java.


26. **Walk through upgrading Jenkins Controller & Agents from Java 21 to Java 25.**
* **Concept:** Back up `JENKINS_HOME` → verify plugin compatibility with Java 25 → stop Controller → install Java 25 (`temurin-25-jdk`) & update `JAVA_HOME`/`JENKINS_JAVA_CMD` → upgrade Jenkins LTS → verify running JVMs across Agents using the **`Versions Node Monitors`** plugin (disconnecting mismatched nodes) → upgrade Agents to Java 25 and reconnect.
* **Example:** Running mismatch checks via System Information or Script Console prevents subtle agent remoting failures.


27. **What does the **Script Security Plugin** do (and why avoid approving risky signatures blindly)?**
* **Concept:** Sandboxes Groovy scripts inside Pipelines so non-admins cannot invoke unrestricted Java APIs (like `Jenkins.instance.getItem(...)` or reading host files). Approving broad signatures in "In-process Script Approval" grants effective admin access across all repos!
* **Example:** Keep privileged Groovy strictly inside globally trusted admin-reviewed Shared Libraries rather than approving random repo PR methods.


28. **How do you implement enterprise AuthN and AuthZ on Jenkins?**
* **Concept:** Integrate **OIDC/SAML/LDAP** (Entra ID, Okta, Keycloak) for authentication, and use the **Role-Based Authorization Strategy** plugin for folder/project-scoped RBAC (Admins vs Team Developers vs Read-Only Auditors).
* **Example:** Team A triggers jobs strictly under `folder/team-a/*` without seeing or replaying Team B's Prod deploys.


29. **List key Jenkins Controller security hardening steps.**
* **Concept:** Zero executors on Controller; HTTPS/TLS reverse proxy; CSRF protection enabled; Agent→Controller security active; disable anonymous reads; audit plugins regularly against Jenkins Security Advisories; restrict Script Console to admins only.
* **Example:** Leaving the Script Console open to any authenticated user lets anyone dump decrypted credentials in 3 lines of Groovy.


30. **How do you cache Maven/Gradle/npm dependencies on ephemeral Kubernetes agents?**
* **Concept:** Mount a shared ReadWriteX cache PVC (or S3/object-cache helper / Nexus/Artifactory mirror / BuildKit registry cache) so freshly spawned build pods avoid downloading gigabytes from Maven Central every run.
* **Example:** Pointing Maven builds at an internal Nexus/Artifactory proxy trims CI runtime dramatically.


31. **Why avoid mounting `/var/run/docker.sock` inside Jenkins Kubernetes agent pods?**
* **Concept:** Grants effective root control over the host worker node (trivial container escape, access to kubelet certs and other pods' secrets). Replace with rootless **BuildKit**, **Kaniko**, or external AWS CodeBuild.
* **Example:** Untrusted PR branches must not share privileged Docker daemon sockets.


32. **How do you call the Jenkins REST API securely from external scripts?**
* **Concept:** Authenticate using a per-user **API Token** (scoped, revocable, never the user's SSO password!) with CSRF Crumb headers where required, using `POST /job/<name>/buildWithParameters`.
* **Example:** Triggering a smoke-test Jenkins job automatically from a monitoring webhook.


33. **Compare `Replay` vs `Restart from Stage`.**
* **Concept:** `Replay` lets you tweak Groovy in-browser and re-run the whole pipeline without committing to Git (quick debugging, non-persistent!). `Restart from Stage` resumes cleanly at a failed stage reusing earlier stashes (`preserveStashes`) without rebuilding upstream stages.
* **Example:** Restarting at `Deploy` after fixing a transient network glitch without waiting 10 minutes to recompile Java.


34. **Explain `currentBuild.result` states and `catchError` / `warnError`.**
* **Concept:** States: `SUCCESS`, `UNSTABLE` (tests failed/yellow), `FAILURE` (red), `ABORTED`. `catchError(buildResult: 'SUCCESS', stageResult: 'FAILURE')` lets a non-critical stage show red visually without aborting the entire pipeline.
* **Example:** Marking JUnit failures as `UNSTABLE` so downstream reports still publish.


35. **What do `dir {}`, `ws {}`, `withEnv {}`, and `cleanWs()` do?**
* **Concept:** `dir` changes working directory; `ws` allocates a custom workspace; `withEnv` injects transient env vars inside a block; `cleanWs()` deletes leftover artifacts to protect disk space and avoid leaking prior run files.
* **Example:** Wrapping Terraform commands in `dir('environments/prod')` cleanly keeps state separation explicit.


36. **How do you gate Jenkins builds on a SonarQube Quality Gate?**
* **Concept:** Run analysis inside `withSonarQubeEnv('sonar')`, then call `waitForQualityGate abortPipeline: true` (configured with a SonarQube webhook back to Jenkins) inside a `timeout` block.
* **Example:** Automatically failing builds if code coverage drops below 80% or a blocker vulnerability introduces.


37. **How do you ensure immutable artifact promotion across Dev → QA → Prod in Jenkins?**
* **Concept:** Build **once**, tag immutably (`app-${GIT_SHA}-${BUILD_NUMBER}`), push to ECR/ACR/Nexus, and **promote the exact same image digest/JAR** through Dev → QA → Prod—never rebuild per environment!
* **Example:** Eliminates "worked in QA, failed in Prod" caused by freshly pulled floating dependency updates.


38. **How does the Jenkins Kubernetes Plugin run multi-tool stages cleanly?**
* **Concept:** Define a `podTemplate` (or inline YAML) containing separate sidecar containers (`maven`, `trivy`, `helm`, `buildkit`), switching execution via `container('maven') { sh 'mvn package' }`. Pods spin up on demand and disappear immediately after the build!
* **Example:** Eliminates bloated "kitchen sink" VM agents containing conflicting JDK/Python/Terraform versions.


39. **Which Jenkins metrics do you scrape into Prometheus / Grafana?**
* **Concept:** Expose `/prometheus` via the Jenkins **Prometheus metrics** plugin—tracking `jenkins_queue_size_value`, `jenkins_executor_in_use_value`, `vm_memory_heap_usage`, GC pauses, job durations, and failure rates.
* **Example:** Alerting when build queue wait time stays high across 15 minutes indicates agent autoscaling bottlenecks.


40. **How should Jenkins running on EC2 authenticate to AWS?**
* **Concept:** Attach a least-privilege **EC2 IAM Instance Profile** (with **IMDSv2** enforced) rather than pasting static `AWS_ACCESS_KEY_ID`/`SECRET_ACCESS_KEY` into Jenkins Credentials.
* **Example:** Assume cross-account deploy roles via `sts:AssumeRole` scoped strictly to target Prod accounts.


41. **How do you trigger selective microservice builds inside a Jenkins monorepo?**
* **Concept:** Use `when { changeset "services/orders/**" }` (or inspect `git diff --name-only` between commits) so modifying one service avoids rebuilding all 20 microservices.
* **Example:** Remember first builds on new branches may match broadly—handle fallback cleanly.


42. **How do you avoid "plugin hell" when managing 100+ Jenkins plugins?**
* **Concept:** Use `jenkins-plugin-cli` with a pinned, version-controlled `plugins.txt` baked into the Controller Docker image, drop unmaintained plugins (like deprecated Blue Ocean), and test updates on a staging Controller clone first.
* **Example:** Avoid clicking "Update All Plugins" directly on a live Production Controller!


43. **How do you diagnose and fix a Jenkins Controller hitting `Disk Full`?**
* **Concept:** Check `df -h` and `df -i` on `JENKINS_HOME`, locate bloated folders via `du -sh /var/lib/jenkins/jobs/*/builds`, purge stale workspaces/artifacts, enforce `buildDiscarder` globally, and resize EBS/PVC if needed.
* **Example:** Retained 500 MB build artifacts across 100 branches quickly consume terabytes without log rotation.


44. **Scenario: A Jenkins pipeline waits at a manual `input` approval overnight, and every other team's build queues up blocked! Root cause & fix?**
* **Concept:** Top-level `agent any` held an executor open during `input`. Move `agent none` to the pipeline level and assign `agent` strictly to active build/deploy stages—wrapping `input` inside `timeout(time: 4, unit: 'HOURS')` with zero executor allocated.
* **Example:** Frees build nodes immediately while waiting on human sign-off.


45. **Scenario: A pipeline fails with `java.io.NotSerializableException: groovy.json.internal.LazyMap`. Fix?**
* **Concept:** CPS attempted serializing a `JsonSlurperClassic` / `LazyMap` across a step boundary. Use `readJSON` (Pipeline Utility Steps plugin) or isolate parsing inside a `@NonCPS` helper returning primitive Maps/Strings, or null out the variable before the next `sh` step.
* **Example:** One of the most frequent Groovy Jenkins interview debugging questions.


46. **Scenario: A Jenkins console log warns of secret interpolation or leaks a token inside `sh "curl -H 'Authorization: Bearer ${TOKEN}' ..."`. Fix?**
* **Concept:** Replace Groovy double quotes with single quotes (`sh 'curl -H "Authorization: Bearer $TOKEN" ...'`) so bash reads the masked environment variable directly.
* **Example:** Prevents both console disclosure warnings and shell-escaping bugs if tokens contain `$` or quotes.


47. **Scenario: After upgrading Jenkins Controller from Java 21 to Java 25, 10 static VM agents fail to reconnect! Diagnosis?**
* **Concept:** Agent JVM versions are likely outdated relative to the Controller's remoting/Java baseline. Audit nodes via the **`Versions Node Monitors`** plugin, install Java 25 (`temurin-25-jdk`), update `update-alternatives` / service `JAVA_HOME`, and reconnect agents.
* **Example:** Always validate agent JVM parity in staging before upgrading Prod controllers.


48. **Scenario: Jenkins UI freezes and hits `OutOfMemoryError` during peak Monday morning commits. Fixes?**
* **Concept:** Inspect JVM heap/GC logs (tune `-Xmx` + G1GC), move builds off Controller (`0` executors), drop heavy `stash`/console logs (`buildDiscarder`), switch heavy jobs to `PERFORMANCE_OPTIMIZED` durability, and audit memory-leaking plugins or giant monolithic multibranch indexes.
* **Example:** Splitting 1 overloaded Controller across domain Controllers (Platform vs Apps) bounds blast radius at scale.


49. **Scenario: Two concurrent Jenkins builds on `main` overwrite `app-1.0.jar` on S3, causing AZ-A and AZ-B instances to run mismatched code! Fix?**
* **Concept:** Name artifacts immutably (`app-${GIT_SHA}-${BUILD_NUMBER}.jar`), enable `disableConcurrentBuilds()`, and use `lock` + `milestone` on deploy stages so deployments execute sequentially and older builds never overwrite newer ones.
* **Example:** Guarantees traceable parity between Git commit SHA and live runtime JAR.


50. **Scenario: Design a zero-downtime migration from 80 legacy Freestyle Jenkins jobs to Declarative Shared Libraries (or GitHub Actions/Azure DevOps).**
* **Concept:** Inventory jobs (group by tech stack: Java, React, Terraform) → extract common build/scan/deploy logic into a versioned Shared Library (or reusable YAML template) → pilot 2 low-risk services in parallel comparing artifacts & outputs → convert remaining teams in waves with golden templates → lock/decommission Freestyle jobs read-only.
* **Example:** Keeps releases uninterrupted while cutting copy-pasted maintenance toil dramatically.



---

## 3. Azure DevOps Pipelines (Q1–Q50)

1. **Name the 5 core services in Azure DevOps.**
* **Concept:** **Azure Boards** (work items/Agile), **Azure Repos** (Git), **Azure Pipelines** (CI/CD), **Azure Artifacts** (Maven/npm/NuGet/Python packages), and **Azure Test Plans**.
* **Example:** Enterprises often pair GitHub Enterprise repos with Azure Boards and Azure Pipelines for governance approvals.


2. **Explain the hierarchy of `azure-pipelines.yml`.**
* **Concept:** `Pipeline` → `Stages` (Build, Dev, QA, Prod) → `Jobs` (run on an agent, parallel by default) → `Steps` (`script`, `bash`, `pwsh`, `task`).
* **Example:** Grouping Terraform `Plan` and `Apply` across distinct Stages gated by Environments.


3. **Why choose Multi-Stage YAML Pipelines over Classic Build/Release UI Pipelines?**
* **Concept:** YAML pipelines live in Git alongside application code, get PR code reviews and diffs, reuse governed templates, and support Environment approval gates and Exclusive Locks cleanly.
* **Example:** Auditing who modified a production deploy task via Git blame instead of undocumented UI history.


4. **Compare triggers: `trigger:` vs `pr:` vs `schedules:` vs `resources:`.**
* **Concept:** `trigger:` reacts to branch pushes; `pr:` validates Pull Requests (note Azure Repos uses Branch Policy **Build Validation** rather than YAML `pr:`!); `schedules:` runs UTC cron; `resources:` chains upstream pipelines, container updates, or multi-repo changes.
* **Example:** A subtle interview favorite: mentioning that **`pr:` YAML blocks work for GitHub/Bitbucket repos, while Azure Repos requires UI Branch Policies**!


5. **Compare Microsoft-hosted Agents, Self-hosted Agents, and **Azure Managed DevOps Pools**.**
* **Concept:** Microsoft-hosted agents run ephemeral SaaS images (e.g., `ubuntu-24.04` / `ubuntu-latest`) with no private VNet access. Self-hosted VMs sit inside your VNet but require patching/scaling. **Managed DevOps Pools** deliver Microsoft-managed elastic VNet-joined pools with custom images, Key Vault trusted root certs, and reduced ops toil.
* **Example:** Reaches Private AKS, Private Key Vault, and Private `tfstate` Storage without opening public firewalls.


6. **What notable improvements exist on **Managed DevOps Pools** (2025–2026)?**
* **Concept:** Key additions include **Pool Aliases** (April 2026), **portal creation without Dev Center** (rolling out in 2026), **Key Vault trusted root certificate** auto-loading, **project-level pool creation permissions**, image-version pinning, and faster standby allocation.
* **Example:** Preloading corporate CA certificates straight from Key Vault eliminates adding custom cert-install tasks in every repo YAML.


7. **What is the **Generation 1 vs Generation 2** image trap on Managed DevOps Pools?**
* **Concept:** Original Gen 1 Azure Pipelines images (such as bare `ubuntu-24.04` without `-g2`) **no longer receive updates** (leaving agents stuck on stale Azure CLI/packages!). Migrate to **Gen 2** (`ubuntu-24.04-g2`, or **`ubuntu-24.04-g2-nvme`** for NVMe-based `v6`/`v7` VM SKUs) and update `ImageOverride` demands.
* **Example:** Caught live when a pool on `ubuntu-24.04` stayed frozen on a January 2026 build instead of receiving November updates.


8. **How do **Spot VMs** fit into Managed DevOps Pools?**
* **Concept:** Managed DevOps Pools lists **Spot Virtual Machines** support on its roadmap (late 2026 / TBD) to cut CI/CD costs up to ~90% for ephemeral non-time-critical builds.
* **Example:** Ephemeral build/test agents tolerate preemption much better than stateful production servers.


9. **Compare Workload Identity Federation (OIDC) vs static Service Principal client secrets in Service Connections.**
* **Concept:** Static SP secrets expire every 6–24 months and risk leakage. **Workload Identity Federation** exchanges short-lived OIDC tokens dynamically with Microsoft Entra ID—zero expiring secrets to rotate.
* **Example:** Standardizing every Azure RM and ACR Service Connection on WIF eliminates annual secret-expiry outages.


10. **What is the legacy Azure DevOps WIF issuer deprecation and retirement deadline?**
* **Concept:** The deprecated issuer uses prefix **`[https://vstoken.dev.azure.com](https://vstoken.dev.azure.com)`** in federated credentials and retires **July 1, 2027**; new WIF Service Connections use the updated Microsoft Entra issuer.
* **Example:** Inventory and convert older Service Connections well ahead of July 2027 so production deploys don't halt suddenly.


11. **How do **Variable Groups** and **Azure Key Vault** integrate?**
* **Concept:** Variable Groups store shared environment variables centrally—and can link directly to an **Azure Key Vault** (pulling selected secrets dynamically at pipeline runtime via a Service Connection).
* **Example:** Linking `kv-prod-payments` avoids duplicating rotating DB strings across 15 microservice pipelines.


12. **Compare compile-time `${{ }}`, macro `$(var)`, and runtime `$[ ]` syntax.**
* **Concept:** `${{ }}` expands **before** the pipeline runs (template logic, loops, parameters); `$(var)` expands right before each step executes; `$[ ]` evaluates at runtime inside `condition:` and variable assignment expressions.
* **Example:** Using `${{ if eq(parameters.env, 'prod') }}` strips dev steps completely before queueing, whereas `condition: eq(variables['x'], 'y')` evaluates dynamically after earlier steps run.


13. **Compare `parameters:` (runtime parameters) vs `variables:`.**
* **Concept:** Parameters are strictly typed (`string`, `boolean`, `object`, `stepList`, `values:`) inputs rendered as UI dropdowns and resolved at **compile time**; Variables hold mutable strings evaluated throughout execution.
* **Example:** Letting release managers pick `targetEnv: [dev, qa, prod]` safely from typed dropdowns with zero free-text typos.


14. **How do you pass an output variable across Steps, Jobs, and Stages?**
* **Concept:** Emit `##vso[task.setvariable variable=tag;isOutput=true]v1.2`. Read across Jobs with `dependencies.<job>.outputs['<step>.tag']`, and across **Stages** with `stageDependencies.<stage>.<job>.outputs['<step>.tag']`!
* **Example:** Passing a freshly built container tag from `Stage: Build` cleanly into `Stage: Deploy_Prod`.


15. **Compare YAML Templates: `extends` vs `includes`.**
* **Concept:** `includes` inserts reusable `steps`/`jobs`/`stages` snippets optionally. **`extends`** wraps an entire pipeline inside a mandated base structure—enforced via Environment **Required Template Checks** so teams cannot skip security scans!
* **Example:** Corporate governance teams lock Production Environments so only pipelines extending `security-golden-pipeline.yml` can deploy.


16. **How do `deployment:` jobs and `Environments` strategies work?**
* **Concept:** `deployment:` jobs target named **Environments** (tracking deployment history across AKS namespaces, VMs, or PaaS) and support `runOnce`, `rolling` (`maxParallel`), and `canary` (`increments: [10, 25]`) lifecycle hooks (`preDeploy`, `deploy`, `routeTraffic`, `postRouteTraffic`, `on: failure/success`).
* **Example:** Modeling zero-downtime staging verification inside `routeTraffic` before shifting full load.


17. **Name the key **Environment Approvals & Checks** protecting Production.**
* **Concept:** **Approvals** (manual sign-off), **Exclusive Lock** (prevents concurrent runs), **Branch Control** (e.g., `refs/heads/main` only), **Required Template**, **Invoke REST API / Azure Monitor** (automated health gates), and **Business Hours**.
* **Example:** Combining Branch Control + Approval + Exclusive Lock protects Production Terraform applies end-to-end.


18. **Explain `condition:` functions (`succeeded()`, `failed()`, `always()`, `canceled()`).**
* **Concept:** Stages/jobs default to `succeeded()`. `always()` runs regardless of upstream failures; `canceled()` triggers rollback/alerts on user abort; `succeededOrFailed()` runs whether prior steps passed or failed (skips canceled).
* **Example:** Publishing Cobertura coverage and JUnit logs using `condition: succeededOrFailed()`.


19. **How does `dependsOn:` control parallel vs sequential execution?**
* **Concept:** Stages run sequentially by default (unless `dependsOn: []` declares parallel start); Jobs run in parallel by default (unless `dependsOn:` chains them).
* **Example:** Setting `dependsOn: []` on `Lint` and `UnitTests` jobs cuts stage wall time in half.


20. **How do `checkout: self` flags (`fetchDepth`, `clean`, `persistCredentials`) optimize pipelines?**
* **Concept:** Shallow clones (`fetchDepth: 1`) speed checkout vs `fetchDepth: 0` for Git blame/SonarQube; `clean: true` scrubs stale workspace files on self-hosted agents; `persistCredentials: false` drops the token after checkout.
* **Example:** Avoid leaving persistent OAuth tokens inside `.git/config` during third-party test steps.


21. **Compare `Cache@2` vs Pipeline Artifacts vs Build Artifacts.**
* **Concept:** `Cache@2` persists reusable external dependencies (`~/.m2`, `node_modules`) across *different* pipeline runs; **Pipeline Artifacts** (`PublishPipelineArtifact@1` / `DownloadPipelineArtifact@2`, faster deduplicated replacement for legacy Build Artifacts) pass outputs across Jobs/Stages inside one run.
* **Example:** Cache Maven packages across runs while publishing compiled JARs as Pipeline Artifacts.


22. **How do **Azure Artifacts** views and upstream sources protect builds?**
* **Concept:** Views (`@Local`, `@Prerelease`, `@Release`) promote immutable approved package versions; **Upstream Sources** proxy public registries (Maven Central, npmjs, PyPI) privately, reducing public outage exposure and dependency-confusion attacks.
* **Example:** Pinning production Java/React builds strictly to internal Azure Artifacts feeds.


23. **Name essential built-in Azure Pipelines deployment tasks.**
* **Concept:** `AzureCLI@2` (scripted ops), `AzureWebApp@1` (App Service/slots), `Docker@2` (ACR build/push), `HelmDeploy@0` / `KubernetesManifest@1` (AKS), `BicepDeploy@0` (Bicep/Stacks), `TerraformTask` (marketplace extension).
* **Example:** Prefer `AzureCLI@2` + native tooling versions for portability over opaque deprecated wrapper tasks.


24. **How do `strategy: matrix` and `parallel` speed up test suites?**
* **Concept:** `matrix` fans out parameterized environments (Node/Java versions, regions); `parallel: 4` splits automated tests across 4 simultaneous agents.
* **Example:** Splitting 200 Selenium/Playwright UI tests across 4 parallel jobs cuts PR feedback from 24 min to 6 min.


25. **Compare `container:` jobs vs `services:` sidecars in Azure Pipelines.**
* **Concept:** `container:` executes the job's steps inside a specific pinned tool image (reproducible toolchain across agents); `services:` starts companion dependency containers (PostgreSQL, Redis) accessible during tests.
* **Example:** Pinning `[mcr.microsoft.com/azure-cli](https://mcr.microsoft.com/azure-cli)` or a custom Terraform+Checkov runner image via `container:`.


26. **How do `demands:` work with self-hosted agent pools?**
* **Concept:** Route jobs strictly onto agents carrying matching capabilities (e.g., `Agent.OS -equals Linux`, `docker -exists`, custom tags like `gpu -equals true` or `ImageOverride` on Managed DevOps Pools).
* **Example:** Updating `ImageOverride` demands whenever migrating Managed DevOps Pools from Gen 1 to Gen 2 images.


27. **How do you run autoscaling ephemeral Azure DevOps agents on AKS?**
* **Concept:** Pair a self-hosted agent container image with **KEDA `ScaledJob`** (`azure-pipelines` scaler) polling queue depth—spinning up 1 fresh pod per job and scaling down to `0` when idle.
* **Example:** Compare against **Managed DevOps Pools**, which avoids managing AKS build-agent pods altogether.


28. **How do monorepo `paths:` filters interact with Azure Repos Branch Policies?**
* **Concept:** Combine `trigger: paths:` with separate Azure Repos **Build Validation** branch policies scoped by path filter (`services/billing/*`) so PRs editing only `services/orders` never wait on skipped billing builds.
* **Example:** Keeps monorepo PR turnaround fast with accurate required status gates.


29. **What is **GitHub Advanced Security for Azure DevOps (GHAzDO)**?**
* **Concept:** Integrates CodeQL static analysis (supporting faster CodeQL default setup), open-source dependency vulnerability scanning, and secret Push Protection directly inside Azure Repos and Azure Pipelines.
* **Example:** Blocks accidental pushes of Azure/AWS keys before commits even land in Azure Repos.


30. **How do you lock down who can consume a sensitive Prod Service Connection?**
* **Concept:** Disable "Grant access permission to all pipelines" on every Service Connection, Variable Group, and Environment—explicitly authorizing only approved YAML pipelines (plus Branch Control + Required Template checks).
* **Example:** Stops a sandbox repo from borrowing the Production ACR or AKS Service Connection.


31. **What are Azure DevOps Logging Commands (`##vso[...]`)?**
* **Concept:** Special stdout lines instructing the agent runtime to set variables, flag errors/warnings (`##vso[task.logissue type=error]`), tag builds (`##vso[build.addbuildtag]`), or prepend `PATH`.
* **Example:** Tagging release builds automatically with `prod-candidate` when smoke checks pass.


32. **What are `timeoutInMinutes` and `cancelTimeoutInMinutes`?**
* **Concept:** Default job timeout is 60 min on private Microsoft-hosted agents (360 min max on public/self-hosted); `cancelTimeoutInMinutes` (default 5 min) sets the grace window before killing hung tasks on cancel.
* **Example:** Tune Terraform jobs higher on first provisioning while keeping PR lint/test timeouts tight (`10–15m`).


33. **Explain `retryCountOnTaskFailure` vs `continueOnError: true`.**
* **Concept:** `retryCountOnTaskFailure: 2` retries flaky network/registry pulls automatically before failing; `continueOnError: true` turns a task failure into `SucceededWithIssues` (amber) so subsequent steps still run.
* **Example:** Avoid `continueOnError: true` on security gates or production Terraform applies.


34. **Compare Classic `Task Groups` vs YAML Templates + multi-repo `resources.repositories`.**
* **Concept:** Task Groups are Classic UI-only snippets hard to diff/version; YAML Templates stored inside a dedicated `devops-templates` repo (`resources.repositories` pinned to a Git tag `@refs/tags/v2.1`) support strict versioned rollouts across teams.
* **Example:** Testing template `v2.2` inside one pilot repo before updating 30 consuming services.


35. **How do `resources.pipelines` chain CI and CD across separate repositories?**
* **Concept:** Declares an upstream CI pipeline artifact/run as a trigger inside a separate CD repository (with branch filters), decoupling build permissions from production deploy permissions.
* **Example:** App repo builds/pushes image; protected Infra/Release repo triggers on green CI completion to deploy to Prod.


36. **Explain `lockBehavior` with Environment Exclusive Locks (`sequential` vs `runLatest`).**
* **Concept:** `runLatest` (default) cancels queued older runs waiting for the lock so only the newest run deploys; **`sequential`** executes every queued run strictly in order one at a time.
* **Example:** Use `sequential` when every queued DB/Terraform migration must run, or `runLatest` for stateless app rollouts.


37. **How do you prevent secrets from leaking in `system.debug = true` diagnostic logs?**
* **Concept:** Azure Pipelines masks declared secret variables with `***`, yet printing base64/URL-encoded variants or dumping `env` exposes transformed strings. Restrict who can run diagnostics on Prod pipelines and avoid echoing secrets inside scripts.
* **Example:** Prefer short-lived OIDC/Managed Identity tokens over static passwords everywhere feasible.


38. **Compare `Agent Pool`, Classic `Deployment Group`, and YAML `Environment` VM resources.**
* **Concept:** Agent Pools run build/release jobs on agents. Deployment Groups target Classic release VMs. YAML `Environment` VM resources install lightweight agents directly on target VMs supporting rolling/tag-based targeting inside modern YAML pipelines.
* **Example:** For modern cloud platforms, prefer PaaS/AKS/VMSS orchestration over managing individual VM deployment agents.


39. **How does Azure DevOps link commits/PRs cleanly to **Azure Boards** work items?**
* **Concept:** Referencing `AB#1234` inside GitHub or Azure Repos commit messages/PR titles automatically links status transitions (`Fixes AB#1234`), tracking end-to-end traceability from ticket → PR → build → Prod Environment release.
* **Example:** Enables instant release-note generation and compliance audit trails during SOX reviews.


40. **How do you push/pull **OCI Helm charts** to ACR without enabling ACR Admin User?**
* **Concept:** Authenticate inside `AzureCLI@2` via a WIF Service Connection (`az acr login` / `helm registry login <acr>.azurecr.io`) using temporary Entra tokens backed by `AcrPush`/`AcrPull` RBAC—keeping ACR Admin User disabled via Azure Policy.
* **Example:** Eliminates static registry passwords inside pipeline Variable Groups.


41. **How do you run Terraform (`azurerm`) securely in Azure Pipelines?**
* **Concept:** Set `use_oidc = true` and `use_azuread_auth = true` in the `azurerm` backend, grant `Storage Blob Data Contributor` on the `tfstate` container, run `fmt`/`validate`/`tflint`/`checkov`/`plan -out=tfplan` on PRs, and serialize `apply tfplan` behind an Environment with Approval + Exclusive Lock + Branch Control.
* **Example:** Native Azure Blob leases handle locking with zero extra DynamoDB-style table.


42. **How do you perform zero-downtime Spring Boot deploys to **Azure App Service** via Azure Pipelines?**
* **Concept:** Deploy JAR/container to a `staging` Deployment Slot via `AzureWebApp@1` → run warmup/smoke checks (`curl /actuator/health/readiness`) → swap `staging` ↔ `production` via `AzureAppServiceManage@0` (keeping DB URLs marked as **sticky slot settings**!).
* **Example:** Rollback takes seconds by swapping slots back if post-swap telemetry spikes.


43. **How do you deploy to a **Private AKS Cluster** cleanly from Azure DevOps?**
* **Concept:** Route deployment stages onto a VNet-injected **Managed DevOps Pool** (or self-hosted VNet agent) linked to the Private Cluster DNS Zone—never open the AKS API server publicly to `0.0.0.0/0` just for CI convenience!
* **Example:** Use `az aks command invoke` only for occasional ad-hoc troubleshooting, not standard high-volume CD.


44. **Explain Azure Pipelines parallel jobs licensing.**
* **Concept:** Private projects include 1 free Microsoft-hosted parallel job (1,800 min/month) and 1 free self-hosted parallel job; scaling simultaneous hosted or self-hosted jobs requires purchasing additional parallel jobs (or running Managed DevOps Pools billing Azure VM compute alongside Azure DevOps parallel licenses).
* **Example:** Optimizing slow jobs with caching reduces queue wait times before buying extra parallel capacity.


45. **Scenario: A Managed DevOps Pool configured with `ubuntu-24.04` keeps serving 11-month-old Azure CLI packages even on brand-new agents! Root cause & fix?**
* **Concept:** The bare `ubuntu-24.04` alias points to a **Generation 1** image that stopped receiving updates. Migrate the pool to **Generation 2** (`ubuntu-24.04-g2`, or `ubuntu-24.04-g2-nvme` if using NVMe-based `v6`/`v7` VM sizes) and update any `ImageOverride` demands.
* **Example:** Keeps CLI, Docker, and security patch baselines current on every build.


46. **Scenario: Warning banners flag your Azure DevOps Service Connections using `[https://vstoken.dev.azure.com](https://vstoken.dev.azure.com)`. Action plan?**
* **Concept:** Legacy WIF issuer **`vstoken.dev.azure.com` retires July 1, 2027**. Inventory all projects via Azure DevOps CLI/REST API, convert Service Connections in batches (`Dev → QA → Prod`) to the new Microsoft Entra issuer, and run smoke builds confirming token exchange.
* **Example:** Existing pipeline YAML stages usually require no edits after updating Service Connection issuer metadata.


47. **Scenario: Two PR merges seconds apart trigger simultaneous Production Terraform `apply` runs! Guardrails?**
* **Concept:** Attach `environment: prod` with an **Exclusive Lock** check (`lockBehavior: sequential` for Terraform!) + **Branch Control** (`main` only) on the apply deployment job, backed by Azure Blob native state leases.
* **Example:** Queues the second apply safely without risking lock errors or canceled partial runs.


48. **Scenario: An Azure Pipeline deploying Terraform to a Private `tfstate` Storage Account fails with timeout on `ubuntu-latest`. Fix?**
* **Concept:** Microsoft-hosted agents sit outside your corporate VNet and hit Storage Private Endpoints/firewalls. Move the job onto a VNet-injected **Managed DevOps Pool** (or self-hosted VNet agent) linked to Private DNS Zones.
* **Example:** Keeps Storage public network access disabled completely.


49. **Scenario: One squad deletes the `Trivy` and `SonarQube` scan steps inside their cloned repo's `azure-pipelines.yml`! Prevention?**
* **Concept:** Move pipeline control into a centrally governed **`extends` YAML Template** and configure a **Required Template Check** on the `prod` Environment—blocking deployment unless the pipeline extends the exact approved template commit/branch!
* **Example:** Turns optional security conventions into enforceable release gates.


50. **Scenario: A downstream `Deploy_Prod` stage reads `$(imageTag)` produced in `Build` stage, and receives an empty string! Fix?**
* **Concept:** Regular variables don't cross Jobs/Stages. Export with `##vso[task.setvariable variable=imageTag;isOutput=true]`, name the producer step (`name: setTag`), and consume via **`stageDependencies.<BuildStage>.<BuildJob>.outputs['setTag.imageTag']`** inside `Deploy_Prod`.
* **Example:** Missing `isOutput=true` or forgetting the step prefix in `outputs['step.var']` are the two most common bugs.



---

### Quick Side-by-Side Comparison for Interviews

| Dimension | GitHub Actions | Jenkins | Azure DevOps Pipelines |
| --- | --- | --- | --- |
| **Config Format** | `.github/workflows/*.yml` | `Jenkinsfile` (Groovy) | `azure-pipelines.yml` |
| **Reuse Pattern** | Reusable Workflows (`workflow_call`) / Composite Actions | Shared Libraries (`vars/`, `src/`) | YAML Templates (`extends` / `includes`) |
| **Approval / Lock Gate** | Environments + `concurrency` | `input` (`agent none`) + `lock`/`milestone` | Environments + Exclusive Lock + Checks |
| **Secretless Cloud Auth** | OIDC (`id-token: write`) | IAM Instance Profile / OIDC plugin | WIF OIDC (**Entra issuer** before Jul 1, 2027) |
| **Private VNet Runners** | Self-hosted / ARC Scale Sets | K8s Pod Agents / EC2 VMs | **Managed DevOps Pools (Gen 2)** |
| **Key 2026 Gotcha** | Node 20 removed Sep 23, 2026 → **Node 24** | **Blue Ocean deprecated** Jul 2026 → Graph View; LTS `2.580.3` / Java 21 & 25 | Gen 1 `ubuntu-24.04` frozen → **Gen 2**; `vstoken` retires Jul 1, 2027 |

Want me to run a **strict 5-question CI/CD mock interview** mixing GitHub Actions (`pull_request_target`/Node 24/OIDC), Jenkins (`@NonCPS`/agent locks/Blue Ocean migration), and Azure DevOps (`stageDependencies`/Managed DevOps Pools/WIF), scoring each answer out of 10?