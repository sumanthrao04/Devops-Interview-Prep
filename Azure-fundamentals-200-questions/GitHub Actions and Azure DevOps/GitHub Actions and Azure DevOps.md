## 2. CI/CD: GitHub Actions and Azure DevOps — Answers

### 1. What are the main stages in a CI/CD pipeline, and what should each stage verify?

**Answer:** A typical pipeline has **source validation, build, test, security checks, artifact publishing, deployment, and post-deployment verification**. Each stage should produce evidence that the change is ready for the next stage.

**Example:** For a Spring Boot service, I’d compile and test on a pull request, scan dependencies, publish a versioned image, deploy it to test, then run a health check before promoting it. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/stages?tabs=yaml\&view=azure-devops\&utm_source=chatgpt.com)

### 2. How do continuous integration, continuous delivery, and continuous deployment differ?

**Answer:** **Continuous integration** frequently merges changes and runs automated checks. **Continuous delivery** keeps changes ready to release, usually with a production approval. **Continuous deployment** automatically releases every change that passes the required checks.

**Example:** If a successful build waits for a production approval, that’s continuous delivery; if the pipeline deploys it automatically after all checks pass, that’s continuous deployment.

### 3. How do GitHub Actions workflows, jobs, steps, and actions relate?

**Answer:** A **workflow** is the YAML automation file; it contains **jobs**, which run on runners. Each job has **steps**, and a step can run a shell command or use an **action**, which packages reusable automation.

**Example:** A workflow triggered by a pull request could have a test job with checkout, Java setup, and Maven test steps. [GitHub Docs](https://docs.github.com/en/actions/get-started/understand-github-actions?learn=getting_started\&utm_source=chatgpt.com)

### 4. What are GitHub Actions runners, and when would you use self-hosted runners?

**Answer:** Runners are the machines that execute workflow jobs. GitHub-hosted runners are convenient and provisioned for jobs; self-hosted runners provide control over the machine and access to private networks, but the organization must maintain and secure them.

**Example:** I’d use a GitHub-hosted runner for normal builds and a locked-down self-hosted runner when a deployment must reach a private AKS API server. [GitHub Docs](https://docs.github.com/en/actions/concepts/runners/self-hosted-runners?ref=the-pragmatic-engineer\&utm_source=chatgpt.com)

### 5. How do GitHub Actions triggers work, and how would you run a workflow on pull requests and releases?

**Answer:** Triggers are configured under `on:` and can respond to repository events such as pushes, pull requests, releases, schedules, or manual dispatch. I’d use pull-request triggers for validation and a release or tag trigger for packaging or deployment.

**Example:** I’d run unit tests on pull requests targeting `main`, then build and publish the release artifact when a version tag is created. [GitHub Docs](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows?via=aivyx\&utm_source=chatgpt.com)

### 6. What is a GitHub Actions matrix strategy, and when is it useful?

**Answer:** A matrix runs the same job with multiple combinations of values, such as operating systems, language versions, or service configurations. It helps test compatibility in parallel without duplicating job definitions.

**Example:** I’d test a library against Java 17 and 21 on Linux, while keeping deployment jobs outside the matrix. [GitHub Docs](https://docs.github.com/en/actions/get-started/understand-github-actions?learn=getting_started\&utm_source=chatgpt.com)

### 7. How do you pass data between jobs using outputs and artifacts?

**Answer:** I use **job outputs** for small values such as an image tag or version, and **artifacts** for files such as binaries, test reports, or deployment packages. In GitHub Actions, artifacts can also be uploaded by one job and downloaded by another.

**Example:** The build job outputs an image tag based on the commit SHA, while a test report is uploaded as an artifact for review. [GitHub Docs](https://docs.github.com/en/actions/concepts/workflows-and-actions/workflow-artifacts?utm_source=chatgpt.com)

### 8. How should secrets be stored and accessed in GitHub Actions?

**Answer:** I store sensitive values as GitHub secrets or, preferably for cloud authentication, avoid a static credential by using OIDC. I scope secrets to the smallest required repository or environment, never print them, and give `GITHUB_TOKEN` only the permissions the workflow needs.

**Example:** A production deployment job accesses its environment secrets only after approval, while ordinary test jobs have no production credentials. [GitHub Docs](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets?utm_source=chatgpt.com)

### 9. What is the difference between GitHub Actions secrets, variables, and environments?

**Answer:** **Secrets** hold sensitive values, **variables** hold non-sensitive configuration, and **environments** represent deployment targets such as test or production, with their own variables, secrets, and protection rules.

**Example:** I’d store a production endpoint as an environment variable and use a secret or OIDC identity for authentication. [GitHub Docs](https://docs.github.com/en/actions/concepts/workflows-and-actions/variables?utm_source=chatgpt.com)

### 10. How do GitHub deployment environments and required reviewers protect production deployments?

**Answer:** A job that targets a protected environment must pass its configured rules before it starts or accesses that environment’s secrets. Rules can include reviewer approval and restrictions on which branches or tags may deploy.

**Example:** I’d allow production deployments only from `main` or release tags, and require an authorized reviewer to approve the deployment. [GitHub Docs](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/control-deployments?trk=article-ssr-frontend-pulse_little-text-block\&utm_source=chatgpt.com)

### 11. How do you authenticate GitHub Actions to Azure using OIDC workload identity federation?

**Answer:** I configure Azure to trust a federated credential for the intended GitHub repository, branch, or environment. The workflow requests an OIDC token with `id-token: write`, then the Azure login action exchanges it for an Azure access token.

**Example:** A release job requests an OIDC token and logs in to Azure to push an image to ACR without storing a client secret in GitHub. [GitHub Docs](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-azure?source=post_page-----1420f360a086--------------------------------\&utm_source=chatgpt.com)

### 12. Why is OIDC preferable to a long-lived service principal secret in a pipeline?

**Answer:** OIDC avoids storing a reusable credential in pipeline settings. Azure issues an access token after validating the workload’s federated identity claims, which reduces secret-management and rotation work.

**Example:** If someone can read the workflow YAML, they still don’t get a long-lived Azure password; Azure trusts only the configured repository or environment identity. [GitHub Docs](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-azure?source=post_page-----1420f360a086--------------------------------\&utm_source=chatgpt.com)

### 13. How do you pin third-party GitHub Actions to a secure version?

**Answer:** I pin actions to a reviewed, full-length commit SHA rather than a mutable branch or tag, and update the SHA through a controlled dependency review process. This ensures the workflow runs the code that was reviewed.

**Example:** I’d pin a container-build action to its verified commit SHA, then update it through a pull request that checks the upstream release and security notes. [GitHub Docs](https://docs.github.com/en/actions/reference/security/secure-use?learn=getting_started\&learnProduct=Actions\&utm_source=chatgpt.com)

### 14. What are reusable workflows and composite actions, and when would you use them?

**Answer:** A **reusable workflow** shares a larger workflow, potentially with multiple jobs. A **composite action** packages several steps for reuse within a job.

**Example:** I’d use a reusable workflow for a standard build-test-scan pipeline across repositories and a composite action for a repeated setup step, such as installing a common CLI. [GitHub Docs](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows?utm_source=chatgpt.com)

### 15. How do you prevent two deployments from racing for the same environment?

**Answer:** I serialize deployments using a concurrency group keyed to the environment, and choose cancellation behavior carefully so a new run doesn’t interrupt a deployment that must finish safely.

**Example:** I’d put all production deployment jobs in a `production` concurrency group so only one can modify production at a time. [GitHub Docs](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/control-deployments?trk=article-ssr-frontend-pulse_little-text-block\&utm_source=chatgpt.com)

### 16. How would you implement approval gates in GitHub Actions?

**Answer:** I’d define a protected GitHub environment for the target stage and configure required reviewers and branch restrictions. The deployment job references that environment, so its protection rules must pass before the job proceeds.

**Example:** The test deployment runs automatically, but the production job waits for an authorized reviewer after the release artifact is ready. [GitHub Docs](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/control-deployments?trk=article-ssr-frontend-pulse_little-text-block\&utm_source=chatgpt.com)

### 17. How do you build and publish a container image from GitHub Actions to ACR?

**Answer:** I’d authenticate to Azure using OIDC, build the image from a reviewed Dockerfile, tag it with an immutable identifier such as the commit SHA, scan it, and push it to ACR. I’d deploy that same image digest rather than rebuild it for each environment.

**Example:** After tests pass, the workflow builds `myapp:<commit-sha>`, pushes it to ACR, and passes that tag to the AKS deployment job. [GitHub Docs](https://docs.github.com/en/actions/how-tos/deploy/deploy-to-third-party-platforms/azure-kubernetes-service?utm_source=chatgpt.com)

### 18. How do you cache dependencies safely in a CI pipeline?

**Answer:** I cache dependencies using keys based on the operating system and dependency lockfile, so changes to dependencies create a new cache. A cache is only a performance optimization; the build must still work if it is empty. I never store secrets in it.

**Example:** I’d cache Maven dependencies using a key derived from `pom.xml` and the runner OS, but still let Maven download dependencies after a cache miss. [GitHub Docs](https://docs.github.com/en/actions/concepts/workflows-and-actions/dependency-caching?utm_source=chatgpt.com)

### 19. What is the difference between an artifact and a cache in GitHub Actions?

**Answer:** A **cache** reuses data such as downloaded dependencies to speed up later runs. An **artifact** preserves files produced by a run or passes them between jobs, such as binaries, test reports, or a deployment package.

**Example:** I’d cache the Maven repository but upload the built JAR as an artifact for the deployment job. [GitHub Docs](https://docs.github.com/en/actions/concepts/workflows-and-actions/dependency-caching?utm_source=chatgpt.com)

### 20. How do you debug a failing GitHub Actions workflow?

**Answer:** I’d find the first failing step, inspect its logs and exit code, and check the event context, permissions, runner image, environment variables, and dependencies. I’d reproduce the command locally or in a safe debug job, while avoiding logging secrets.

**Example:** If an Azure login step fails, I’d check the OIDC permission, federated subject and audience, then confirm the Azure role assignment and subscription context. [GitHub Docs](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-azure?trk=public_post_comment-text\&utm_source=chatgpt.com)

### 21. What are Azure DevOps organizations, projects, repositories, and pipelines?

**Answer:** An **organization** is the top-level Azure DevOps account boundary. It contains **projects**, which organize teams, permissions, and resources; **repositories** hold source code; and **pipelines** automate build, test, and deployment workflows.

**Example:** I’d create a project for an application team, store its service code in Azure Repos, and define its CI/CD process in an Azure Pipeline. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/devops/pipelines/get-started/key-pipelines-concepts?view=vsts\&utm_source=chatgpt.com)

### 22. How do YAML pipelines differ from classic pipelines in Azure DevOps?

**Answer:** YAML pipelines define the pipeline as version-controlled code, which supports review, branching, and templates. Classic pipelines are configured through the Azure DevOps UI. The right choice depends on the existing process, but YAML is useful when teams want pipeline changes reviewed alongside application changes.

**Example:** I’d define build, test, and deployment stages in YAML so a pull request can show exactly what changes to the pipeline. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/devops/pipelines/get-started/pipelines-get-started?view=azure-devops\&utm_source=chatgpt.com)

### 23. What are stages, jobs, steps, and deployment jobs in Azure Pipelines?

**Answer:** **Stages** are major phases such as build, test, and production deployment. **Jobs** group work that runs on an agent or server; **steps** are tasks or scripts in a job. A **deployment job** targets an environment and can record deployment history and use deployment strategies.

**Example:** A pipeline can have a Build stage with test jobs, followed by a deployment job targeting the test environment. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/stages?tabs=yaml\&view=azure-devops\&utm_source=chatgpt.com)

### 24. How do Azure DevOps variable groups work, and how do you protect their secrets?

**Answer:** Variable groups store values that pipelines can reuse. Secret variables are protected resources, so I’d restrict pipeline permissions, use approvals or checks where needed, and store sensitive values in Key Vault when appropriate.

**Example:** A production variable group is authorized only for the production pipeline and contains non-secret configuration, while credentials are retrieved from Key Vault at runtime. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/devops/pipelines/library/variable-groups?tabs=azure-pipelines-ui\&view=azure-devops\&utm_source=chatgpt.com)

### 25. How do Azure DevOps service connections authenticate to Azure?

**Answer:** A service connection gives a pipeline an identity and access path to an external service such as Azure. For new Azure Resource Manager service connections, Microsoft recommends workload identity federation where feasible, with the Azure role scoped to only the required resources.

**Example:** I’d create an Azure service connection for the application’s resource group and authorize only the deployment pipeline to use it. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/devops/pipelines/library/connect-to-azure?WT.mc_id=MVP_319025\&view=azure-devops\&utm_source=chatgpt.com)

### 26. How do you use workload identity federation for an Azure DevOps service connection?

**Answer:** I configure an Azure Resource Manager service connection with a federated identity, then assign that identity the required Azure role at the needed scope. Azure DevOps presents an OIDC token, and Microsoft Entra exchanges it for an Azure token without a stored client secret.

**Example:** A deployment pipeline uses its federated service connection to deploy to one resource group, with no long-lived Azure credential in the pipeline. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/devops/pipelines/library/connect-to-azure?WT.mc_id=MVP_319025\&view=azure-devops\&utm_source=chatgpt.com)

### 27. What are environments, checks, and approvals in Azure DevOps?

**Answer:** An **environment** represents a deployment target and can provide deployment history and resource tracking. **Checks and approvals** are controls on protected resources that must pass before a stage can use them; they can be configured outside the pipeline YAML.

**Example:** I’d configure an approval check on the production environment so a reviewer must approve the release before its deployment job runs. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/approvals?view=azure-devops\&utm_source=chatgpt.com)

### 28. How do deployment groups and agent pools differ?

**Answer:** An **agent pool** is a set of agents that run pipeline jobs. A **deployment group** is a set of target machines registered with deployment agents, used by classic release pipelines to deploy to those machines.

**Example:** I’d use an agent pool to run build and test jobs; for a classic deployment to several on-premises servers, I’d target the deployment group containing those servers. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/devops/pipelines/get-started/pipelines-get-started?view=azure-devops\&utm_source=chatgpt.com)

### 29. What are Microsoft-hosted and self-hosted agents, and how do you choose?

**Answer:** Microsoft-hosted agents provide managed, clean virtual machines for pipeline jobs. Self-hosted agents are maintained by the organization and are useful when a job needs custom tools, specialized hardware, or access to a private network.

**Example:** I’d use a Microsoft-hosted agent for a standard build, and a self-hosted agent inside a connected VNet when a pipeline needs access to a private AKS cluster. [Microsoft Learn](https://learn.microsoft.com/azure/devops/pipelines/agents/hosted?view=azure-devops\&utm_source=chatgpt.com)

### 30. How do pipeline artifacts differ from build artifacts and pipeline caches?

**Answer:** Pipeline artifacts are files published by a pipeline run and downloaded by later jobs or stages. Build artifacts are the older artifact mechanism commonly found in classic pipelines. Caches store reusable data such as dependencies to speed up a run; they shouldn’t be the only copy of something required for deployment.

**Example:** I’d publish the tested application package as a pipeline artifact and cache Maven dependencies separately. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/devops/pipelines/caching/?view=azure-devops\&utm_source=chatgpt.com)

### 31. How would you implement multi-stage promotion from dev to test to production?

**Answer:** I’d build and test once, publish a versioned artifact, and promote that same artifact through environments. Each stage would have its own configuration, validation, permissions, and production approval.

**Example:** A container built from commit `abc123` is deployed to dev, validated in test, then promoted to production using the same image digest. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/stages?tabs=yaml\&view=azure-devops\&utm_source=chatgpt.com)

### 32. How do you implement blue-green or canary deployment in Azure DevOps?

**Answer:** In a **blue-green deployment**, I deploy the new version alongside the current one, validate it, then switch traffic. In a **canary deployment**, I send a small portion of traffic to the new version first, monitor it, and increase traffic if it remains healthy.

**Example:** For an AKS service, I’d deploy a canary version, route a small share of traffic to it, check error rate and latency, then continue or roll back. [Microsoft Learn](https://learn.microsoft.com/azure/devops/pipelines/process/deployment-jobs?utm_source=chatgpt.com)

### 33. How do you roll back a failed deployment safely?

**Answer:** I’d stop further rollout, determine whether rollback is safe for the application and data state, then redeploy the last known-good artifact or route traffic back to it. I’d verify health after rollback and fix the pipeline or release before trying again.

**Example:** If a canary causes elevated errors, I’d shift traffic back to the stable version, preserve logs and traces, and investigate the failed release before redeployment. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/safe-deployments?utm_source=chatgpt.com)

### 34. What are branch policies, and how do they support release quality?

**Answer:** Branch policies protect important branches by requiring controls such as pull requests, reviewer approvals, successful build validation, and resolved comments before merge.

**Example:** I’d require one or more reviewers and a passing CI build before changes can merge into `main`. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/devops/repos/git/repository-settings?view=azure-devops\&utm_source=chatgpt.com)

### 35. How would you prevent secrets from appearing in pipeline logs?

**Answer:** I’d store secrets in a protected secret store, pass them only to the steps that need them, and avoid printing them or putting them in command-line arguments. I’d treat automatic masking as a safety net, not a guarantee, and review logs for accidental exposure.

**Example:** Instead of echoing a database password, I’d map it to a protected environment variable for the deployment task and verify that error output doesn’t reveal it. [Microsoft Learn](https://learn.microsoft.com/azure/devops/pipelines/security/secrets?utm_source=chatgpt.com)

### 36. How do you handle database schema changes in a CI/CD pipeline?

**Answer:** I’d version schema changes, test them against representative data, and design them to remain compatible with the currently deployed application during rollout. For risky changes, I’d separate the migration from the app deployment, take the appropriate backup, and plan how to recover.

**Example:** I’d add a new nullable column first, deploy code that supports both schemas, backfill data, and remove the old column only after all application versions stop using it. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/safe-deployments?utm_source=chatgpt.com)

### 37. How do you scan source code, dependencies, and container images in a pipeline?

**Answer:** I’d add code analysis for source vulnerabilities, dependency scanning for vulnerable packages, secret scanning for credential leaks, and image scanning for container vulnerabilities. I’d set severity thresholds and an exception process, then prevent releases from proceeding when a policy-blocking finding exists.

**Example:** Before an image is deployed to AKS, I’d scan the source and dependencies in CI, scan the image in ACR, and require critical findings to be resolved or formally approved. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/devops/repos/security/github-advanced-security-code-scanning?utm_source=chatgpt.com)

### 38. What is a software bill of materials (SBOM), and where would you generate it?

**Answer:** An SBOM is an inventory of the software components and dependencies included in an application or image. I’d generate it during the build or security-scanning stage and retain it with the release artifact so teams can trace dependency exposure later.

**Example:** For each container release, I’d attach an SBOM listing its packages and versions to the pipeline run and retain it with the image metadata. [GitHub Docs](https://docs.github.com/en/code-security/how-tos/secure-your-supply-chain/establish-provenance-and-integrity/export-dependencies-as-sbom?utm_source=chatgpt.com)

### 39. How do you make pipeline builds reproducible?

**Answer:** I’d pin the runtime and tool versions, use dependency lockfiles, use versioned base images and actions, and make the build consume known inputs. I’d record the source commit and artifact digest so the same output can be traced and promoted.

**Example:** If a service uses Maven, I’d pin the JDK and plugin versions, build from a lock-controlled dependency set, and tag the image with the source commit SHA.

### 40. How do you prevent untrusted pull requests from accessing secrets?

**Answer:** I’d keep untrusted pull request jobs read-only, withhold secrets, and avoid running pull request code in a privileged workflow. In GitHub Actions, I’d be especially careful with `pull_request_target` and `workflow_run` because those triggers can have elevated access.

**Example:** A forked PR can run tests with a read-only token, while production deployment secrets are available only to a protected environment job after merge and approval. [GitHub Docs](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target?utm_source=chatgpt.com)

### 41. How do you design pipeline permissions using least privilege?

**Answer:** I’d give each pipeline identity only the permissions and scope required for its task, separate build permissions from production deployment permissions, and restrict which pipelines can use protected resources.

**Example:** The CI identity can push images to one ACR, while a separate production identity can deploy only to the production AKS namespace. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/devops/pipelines/security/infrastructure?view=azure-devops\&utm_source=chatgpt.com)

### 42. What is a release artifact, and why should the same artifact be promoted across environments?

**Answer:** A release artifact is the tested output of a build, such as a JAR, package, or container image. Promoting the same artifact avoids rebuilding different binaries for each environment and gives the team a clear link between tested and deployed versions.

**Example:** I’d build a container once, record its digest, and deploy that digest to test and production with environment-specific configuration. [GitHub Docs](https://docs.github.com/en/actions/concepts/workflows-and-actions/workflow-artifacts?utm_source=chatgpt.com)

### 43. How do you version application artifacts and container images?

**Answer:** I’d use a human-readable release version where appropriate and a unique immutable identifier such as the commit SHA for traceability. I’d avoid relying on mutable tags such as `latest` for production deployment and record the image digest.

**Example:** An image could be tagged `1.4.2-abc1234`, with the pipeline recording its digest so the exact image can be redeployed later.

### 44. How can pipeline concurrency and cancellation behavior affect deployments?

**Answer:** Concurrent runs can overwrite each other or deploy commits out of order. Cancellation can leave a deployment halfway through, so I’d serialize deployments per environment and avoid canceling a run that is performing a critical, non-idempotent operation.

**Example:** I’d allow only one production deployment at a time and have a newer run wait until the active deployment completes. [GitHub Docs](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/control-deployments?trk=article-ssr-frontend-pulse_little-text-block\&utm_source=chatgpt.com)

### 45. How do you monitor deployment health and automatically stop a bad rollout?

**Answer:** I’d use readiness and health checks plus application signals such as error rate, latency, and failed dependencies. For a canary, I’d compare those signals with release thresholds and stop promotion or roll back if the new version degrades the service.

**Example:** If the canary’s 5xx rate rises above the agreed threshold, the pipeline stops before sending more traffic to it. [Microsoft Learn](https://learn.microsoft.com/azure/devops/pipelines/process/deployment-jobs?utm_source=chatgpt.com)

### 46. How would you design a pipeline for a monorepo with several services?

**Answer:** I’d organize services clearly, use path filters to run jobs only for changed components, and account for shared libraries or build files that affect multiple services. Each service should produce its own versioned artifact, while common build and security steps come from shared templates.

**Example:** A change under `services/payment/` builds and tests the payment service, while a change to a shared library triggers the affected services as well. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/architecture/microservices/ci-cd?utm_source=chatgpt.com)

### 47. How do you test infrastructure changes before applying them in a pipeline?

**Answer:** I’d run formatting and validation, scan the IaC for security and policy issues, generate a plan or deployment preview, and have the changes reviewed before applying them. Production changes should use a protected identity and approval gate.

**Example:** A Terraform pull request runs `fmt`, `validate`, a security scan, and `plan`; after review, the approved plan is applied to the target environment. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/defender-for-cloud/iac-vulnerabilities?utm_source=chatgpt.com)

### 48. How do you structure shared pipeline templates across multiple teams?

**Answer:** I’d maintain versioned templates for common build, test, scan, and deployment steps, and document the supported inputs and security requirements. In Azure Pipelines, a required-template check can enforce use of an approved template for protected resources.

**Example:** Teams pass service-specific build parameters to a centrally maintained template, while the template applies standard scanning and production approval rules. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/templates?pivots=templates-includes\&view=azure-devops\&utm_source=chatgpt.com)

### 49. Describe a pipeline failure you diagnosed and the permanent fix you implemented.

**Answer:** Use an incident you personally handled and explain the failure, investigation, root cause, fix, and prevention. Don’t claim a specific production incident unless it actually happened to you.

**Example:** “The deployment failed because **[specific cause]**. I traced it through **[logs or pipeline stage]**, fixed **[configuration or script]**, and added **[validation or alert]** so the same issue would be caught earlier.”

### 50. How would you design a secure CI/CD pipeline for a production application running on AKS?

**Answer:** I’d require reviewed changes, run tests and source, dependency, IaC, and image scans, then build and publish an immutable image to ACR. The deployment stage would authenticate using OIDC or workload identity, use a protected production environment, deploy progressively, and monitor health before completing the rollout.

**Example:** A pull request triggers tests and scans; after merge, the pipeline publishes a SHA-tagged image, deploys a canary to AKS using a production-approved identity, and promotes it only if health checks pass. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/architecture/guide/devsecops/devsecops-on-aks?utm_source=chatgpt.com)