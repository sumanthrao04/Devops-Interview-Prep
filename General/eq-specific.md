Based on your profile, **the GX PCF Retirement Project is the strongest one to elaborate**. It involved migrating services from PCF to OpenShift across six clusters, while managing deployment configurations, traffic routing, canary releases, CI/CD, and production stability. That gives you a clear technical challenge to discuss. 

You can frame the interview answer like this:

> “The most challenging project for me was the GX PCF Retirement Project, where we migrated services from PCF to OpenShift across multiple clusters. The main challenge was moving the applications while maintaining stability and minimizing impact to users. We had to make sure the deployment configurations worked correctly on OpenShift, validate the APIs, and coordinate traffic routing with the gateway and F5 teams.  
>   
> I worked on OpenShift deployment configurations, API validation, release branches, and production routing changes. We also used canary deployments to manage risk, and monitoring tools such as New Relic and Splunk to check service health. The project required close coordination across development, platform, and network teams. We completed the migration of key services without downtime, and it strengthened my experience with container deployments, release planning, and production troubleshooting.”

**Other projects you can use for different interview topics:**

- **DAMS:** A good story for observability, production support, and the New Relic-to-Dynatrace migration.
- **Tech Refresh Program (Fiserv):** A good story for Azure App Service, Key Vault, monitoring, Terraform, and release coordination.

Keep your explanation anchored in what you personally did. If you didn’t directly perform a task mentioned in the project overview, describe your team’s work and then be precise about your contribution.



## .NET, .NET Framework, and Spring Boot

**.NET Framework** is Microsoft’s older development platform, mainly used for Windows applications and services. It’s commonly found in existing ASP.NET and IIS applications.

**.NET Core** was the newer, open-source, cross-platform version. Starting with **.NET 5**, Microsoft dropped “Core” from the product name; today it’s generally called **.NET**. Modern .NET can run on Windows and Linux. 

**Spring Boot** is a Java framework that helps developers build and run web applications and services. A Spring Boot app is commonly packaged as an executable JAR and run with `java -jar`. 

| | .NET Framework | Modern .NET | Spring Boot |
|---|---|---|---|
| What it is | Microsoft platform for older apps | Microsoft’s current cross-platform platform | Java application framework |
| Languages | Mainly C# and other .NET languages | Mainly C# and other .NET languages | Java or Kotlin |
| Runtime | .NET Framework runtime | Modern .NET runtime | Java Virtual Machine (JVM) |
| Typical web technology | ASP.NET | ASP.NET Core | Spring MVC or WebFlux |
| Common deployment | Windows Server and IIS | Windows or Linux, App Service, containers | Java runtime, App Service, containers |

One useful interview point: **.NET is a platform and runtime; Spring Boot is a framework built on Java.** A closer comparison is ASP.NET Core versus Spring Boot for building web services. Microsoft describes .NET Framework as the Windows-focused implementation and modern .NET as cross-platform. 

## Deploying one application to multiple customers with Azure DevOps

The common pattern is: **build once, then deploy the same version separately for each customer**. Keep customer-specific settings outside the application package.

For example, one customer may need a different database connection, Key Vault, hostname, or Azure subscription. The pipeline can keep the deployment steps reusable while providing each customer’s values through a separate variable group, service connection, and Azure DevOps environment. Azure Pipelines supports multi-stage deployments, environments, variable groups, and service connections for this purpose. 

A typical flow looks like this:

1. **Build and test once.** For modern .NET, publish the application; for Spring Boot, build the JAR. Alternatively, package either app as a container image.
2. **Publish one versioned artifact or image.** Record its build number or image digest.
3. **Deploy that same version to each customer’s environment.** Supply customer-specific configuration securely.
4. **Run health checks and smoke tests** after each deployment.
5. **Add approvals and deployment checks** for customer production environments. Azure DevOps can attach these checks to environments and service connections. 

For a container-based setup, the idea is especially clear: build and push the image once, then deploy that exact image version into each customer’s Azure environment. Only the configuration and destination change.

### Interview-ready answer

> “I would use a multi-stage Azure DevOps pipeline. The build stage compiles and tests the application, then publishes a versioned artifact or container image. I would deploy the same artifact to each customer environment using reusable YAML templates, with a separate Azure service connection, environment, and secure configuration for each customer. I’d keep secrets in Key Vault or protected pipeline resources, add production approvals, and run health checks after deployment. This gives us consistent releases and lets us trace which version was deployed to each customer.”

If the customers use **one shared SaaS application**, the app is deployed once and identifies each customer at runtime, usually through tenant-specific data and configuration. If each customer has a **separate installation or Azure subscription**, use the staged deployment approach above. Azure Pipelines supports separate stages and deployment targets for those environments. 

A good interview answer should also mention that **.NET Framework deployments may need Windows and IIS**, while modern .NET and Spring Boot can more readily use Linux or containers. The pipeline’s build task differs by technology, but the release principles—versioned artifact, environment-specific configuration, controlled approvals, and validation—are similar.



There are **two different cases**: a secret the pipeline needs while deploying, and a secret the application needs while running. I’d use Key Vault for both, but the access path differs.

### If the pipeline needs the secret

I’d create an Azure Resource Manager service connection for the pipeline, grant it only the required access to the Key Vault, then fetch the needed secret using either:

- A **variable group linked to Key Vault**—useful when several pipelines need the same selected secrets. Azure DevOps fetches the latest values at run time. Newly added secrets need to be added to the group’s mapping. 
- The **`AzureKeyVault@2` task**—useful when a particular pipeline needs to fetch specific secrets as part of its steps. 

Example:

```yaml
steps:
- task: AzureKeyVault@2
  inputs:
    azureSubscription: 'my-azure-service-connection'
    KeyVaultName: 'my-app-kv'
    SecretsFilter: 'deployment-token'
    RunAsPreJob: false

- bash: ./deploy.sh
  env:
    DEPLOYMENT_TOKEN: $(deployment-token)
```

The script receives the secret through an environment variable. **I would not print it in logs**, commit it to YAML, or pass it as a command-line argument. Azure Pipelines masks recognized secret values, but masking is not a reason to log them. 

### If the application needs the secret at runtime

For an app running on **Azure App Service**, I’d usually enable a **managed identity** for the app, grant that identity read access to the relevant Key Vault secret, and configure the app setting as a Key Vault reference. The app can then use it like a normal setting, without putting the secret in the deployment pipeline. 

### Interview-ready answer

> “I store secrets in Azure Key Vault and give the pipeline access through a restricted Azure service connection. If the pipeline needs a secret during deployment, I use a Key Vault-linked variable group or the `AzureKeyVault@2` task, and pass the value only to the task that needs it. If the application needs the secret at runtime, I prefer a managed identity and a Key Vault reference so the pipeline doesn’t handle the application secret. I avoid hardcoding or logging secrets, and I grant only the required permissions.”

For **multiple customers**, I’d use separate vaults or carefully separated secret scopes and access per customer environment, so a deployment for one customer can’t read another customer’s secrets.


In an interview, show that you balance business urgency with security risk—you don’t silently ignore the vulnerability or bypass the release controls.

> “I’d first verify the finding: which component is affected, whether the vulnerable code is included in this release, and how exposed or exploitable it is. I’d check the severity, available exploit or fix, and potential impact on customer data and service availability.  
>   
> I’d explain the risk and options to the product owner, development team, and security team. If it’s a critical, exploitable vulnerability in an exposed component, I’d recommend holding the affected release until it’s fixed or safely mitigated. If the business need is urgent, I’d look at options such as excluding the affected component, disabling the vulnerable feature, or applying compensating controls, with a clear rollback and monitoring plan.  
>   
> If the risk is assessed as acceptable under policy, I’d proceed only through the required security risk-acceptance process, with the decision, owner, mitigation, and expiry or remediation date documented. Afterward, I’d track the fix to closure.”

**Key point:** the product owner explains the business urgency, but risk acceptance should follow your organization’s security and release policy. Don’t claim you’d personally approve an exception unless that authority is part of your role.



Terraform doesn’t build an application artifact. For infrastructure, “build once, deploy many” means **write and version a reusable Terraform configuration once, then plan and apply it separately for each customer**.

I’d structure it like this:

1. **Reuse a versioned module** for the shared infrastructure pattern, such as a VNet, NSGs, and App Service. Pass customer-specific values as inputs. Terraform modules are designed to reuse groups of resources, and version constraints help keep deployments predictable. 
2. **Keep each customer’s configuration and state separate.** Use that customer’s variable file, Azure subscription/service connection, and remote state key. For Azure, a remote backend can store state in Azure Storage. 
3. **Run a separate plan for each customer**, review the proposed changes, then apply that customer’s saved plan after approval. A saved plan represents decisions for the specific target it was created against; don’t reuse Customer A’s plan for Customer B. 
4. **Roll out progressively**—for example, deploy to a test customer first, validate, then continue to the remaining customers with Azure DevOps approvals.

For example, the pipeline would run these commands for Customer A:

```bash
terraform init \
  -backend-config=backend/customer-a-prod.hcl

terraform plan \
  -var-file=customers/customer-a/prod.tfvars \
  -out=customer-a.tfplan

terraform apply customer-a.tfplan
```

Then it repeats the process using Customer B’s backend configuration, variables, and Azure service connection. Use separate remote state per customer/environment so one customer’s state and changes stay isolated. Store secrets in Key Vault; keep secret values out of `.tfvars` files and source control.

### Interview-ready answer

> “I’d create a reusable, versioned Terraform module and use the same pipeline template for every customer. The pipeline would load that customer’s non-secret configuration, authenticate to the correct Azure subscription through a scoped service connection, and use a separate remote state. It would create and review a plan for that customer, then apply that exact plan after the required approval. I’d roll out to a test customer first and then proceed in stages. I would not apply one customer’s saved plan or state to another customer, because each plan is tied to its target infrastructure.”

One detail to remember: **reuse the Terraform code; create a separate plan and state for each customer.**


In an interview, explain that you would **stop treating repeated reruns as the fix** and make the deployment reliable and resumable.

> “First, I’d capture the exact failure time and error from the pipeline, target server, and network logs. Since it breaks roughly every five hours, I’d investigate whether there’s a session or connection timeout, firewall or proxy reset, credential expiry, or another recurring limit. I wouldn’t assume the network is the cause until I’d confirmed where the connection drops.
>
> “I’d check connectivity from the deployment agent to the server over the actual deployment port, along with packet loss, latency, DNS, server health, and available disk space. I’d also confirm whether the script is still running on the server after the pipeline connection drops.
>
> “For the deployment, I’d upload and verify the script or package first, then run it as a durable job on the target instead of relying on one long-lived connection. I’d split the work into logged, idempotent stages with checkpoints so it can resume from the last successful step. I’d add limited retries with backoff for transient failures, but avoid retrying steps that could cause duplicate or unsafe changes.
>
> “Once the connectivity issue is addressed, I’d rerun in a controlled window, verify the deployed version and service health, and keep a rollback option. If the network issue cannot be resolved quickly, I’d communicate the release risk and agree on a safer deployment window rather than repeatedly launching a process that fails halfway through.”

A useful clue: if it fails at nearly the **same elapsed time** each run, investigate a configured timeout or expiring session first. Don’t just increase the timeout without finding out what is terminating the connection.




## Interview answer: How do you integrate Azure Key Vault with AKS?

> “I use the **Azure Key Vault Provider for the Secrets Store CSI Driver** to make Key Vault values available to AKS workloads. I enable the CSI add-on and Microsoft Entra Workload ID on the cluster. Then I create a user-assigned managed identity, grant it only the required Key Vault permissions, and federate it with a Kubernetes ServiceAccount using the AKS OIDC issuer.
>
> I define the Key Vault objects in a `SecretProviderClass` and reference it from the pod’s CSI volume. When the pod starts, the provider retrieves the authorized values and mounts them as files in the container. This avoids putting Azure credentials in the application. For secret rotation, I enable the CSI rotation feature and make sure the application reloads the mounted file when it changes.”

## Follow-up questions and answers

**1. What is the CSI Driver’s role?**  
CSI means **Container Storage Interface**. The Secrets Store CSI Driver connects Kubernetes pods to an external secrets store. The Azure provider retrieves the requested Key Vault objects and mounts them into the pod as files.

**2. Why use Workload Identity?**  
It lets a pod authenticate to Azure using a federated identity, without storing a client secret in the pod or application configuration.

**3. What does the ServiceAccount do?**  
It gives the pod a Kubernetes identity. Workload Identity uses that ServiceAccount’s name and namespace to link the pod to the Azure managed identity.

**4. What are OIDC and the federated identity credential for?**  
AKS’s OIDC issuer provides tokens for Kubernetes workloads. The federated identity credential tells Microsoft Entra ID to trust a token from a specific issuer and ServiceAccount, allowing it to issue an Azure token for the managed identity.

**5. What does `SecretProviderClass` do?**  
It tells the Azure Key Vault provider which vault and which secret, key, or certificate to retrieve.

**6. How do you control access?**  
Assign the managed identity the minimum required Key Vault role at the appropriate scope. For reading secrets in a vault using Azure RBAC, a common role is **Key Vault Secrets User**.

**7. How does secret rotation work?**  
The CSI provider can periodically refresh mounted files when values change in Key Vault. The application must reload the changed file to use the new value. If the secret is exposed as an environment variable, the pod generally needs restarting to read the updated value.

**8. How would you troubleshoot a failed mount?**  
Check that the CSI add-on is enabled, the secret exists, the `SecretProviderClass` names are correct, the pod uses the intended ServiceAccount, the federated credential’s issuer and subject match the cluster and ServiceAccount, and the managed identity has Key Vault permission. Then inspect the pod events and CSI provider logs.

**Quick flow to remember:**  
**Pod → ServiceAccount → Workload Identity federation → managed identity → Key Vault permissions → CSI mount into the pod**.



Here are interview-ready answers you can practice. Use the wording that matches what you’ve personally done; avoid claiming savings or production changes you can’t support with an example.

## 1. How do you design multiple environments in Terraform?

> “I keep the Terraform code reusable and consistent across environments. I use modules for common components, such as networking and compute, and pass environment-specific values through separate configuration files—for example, development, QA, and production.  
>   
> I keep the state separate for each environment in a remote backend, such as Azure Storage. In the pipeline, I run formatting and validation checks, generate a plan for the selected environment, review it, and apply it only after the required approval. I also use separate service connections with least-privilege access, especially for production.”

Keeping one codebase across environments reduces configuration drift; separate state and controlled deployment stages help isolate changes. 

## 2. What cloud cost optimization work have you done?

> “My Azure cost work has focused on visibility and governance. I use tags to make costs easier to attribute, and Azure Cost Management budgets and alerts to track spend against expectations. I review costs by resource group and resource, then check whether utilization supports the current size or whether resources can be cleaned up or scheduled when they aren’t needed.  
>   
> Before changing production resources, I’d validate the recommendation with usage data and the application owner. I’d track the result afterward so I can confirm the change saved money without affecting performance or availability.”

Azure Cost Management supports cost analysis, budgets, and alerts; Azure Advisor can also identify cost-saving recommendations such as resizing or shutting down underused resources. 

**Be ready with a real example:** name the resource, what you checked, what you changed, and the measured result. If you didn’t measure a saving, don’t quote a percentage.

## 3. What are an NSG and Azure Firewall?

> “A Network Security Group, or NSG, filters network traffic to and from Azure subnets or network interfaces using rules such as source, destination, port, protocol, and priority. It’s useful for controlling access close to the workload.  
>   
> Azure Firewall is a managed firewall service for centralized traffic filtering and inspection across a virtual network or hub-and-spoke environment. Depending on its tier and rules, it supports network and application filtering, logging, and threat intelligence.  
>   
> I’d use NSGs for subnet or workload-level access rules, and Azure Firewall when I need centralized control and inspection across networks. They can be used together.”

Microsoft describes NSGs as traffic filters for Azure virtual network resources and Azure Firewall as a managed service for centralized traffic inspection and filtering. 

## 4. How do you handle change management? What are the best practices?

> “I start by recording the change, its purpose, affected services, risk, dependencies, and implementation window. I make sure the change has been reviewed and tested, and I document the deployment steps, validation checks, and rollback plan.  
>   
> I get the approvals required by the organization’s policy, then communicate the planned impact and timing to the relevant teams. During deployment, I follow the approved steps and monitor the service. Afterward, I validate the outcome, update the change record, and document any issues or follow-up actions. For an emergency change, I follow the emergency approval process and complete the required review afterward.”

In Azure DevOps, approvals and checks can control when deployment stages proceed. The amount of review should fit the risk and your organization’s process. 

**Best practices to mention:** clear ownership, tested changes, least-privilege access, an explicit rollback plan, communication, deployment evidence, and post-change validation.

## 5. How would you install an SSL/TLS certificate for Kubernetes on Azure?

> “For external HTTPS traffic, I usually configure TLS at the ingress or gateway layer, rather than installing a certificate on every worker node. I’d store the certificate securely in Azure Key Vault and give the AKS integration or workload identity only the access it needs.  
>   
> The ingress or gateway then uses the certificate for its TLS listener. Depending on the controller, the certificate may be mounted through the Secrets Store CSI Driver or synced as a Kubernetes TLS Secret. I’d configure the hostname and DNS, test the certificate chain and HTTPS endpoint, and plan for renewal and rotation. If service-to-service traffic also needs encryption, I’d configure that separately.”

Microsoft documents using the Key Vault provider for the Secrets Store CSI Driver with AKS ingress TLS, and also documents Key Vault-based TLS configuration with the AKS application routing add-on. 

## 6. How does traffic reach Kubernetes pods?

> “For external HTTP or HTTPS traffic, DNS resolves the application hostname to a public or private frontend address. Traffic reaches an Azure Load Balancer or Application Gateway, then the ingress controller or gateway routes it based on the hostname and path. That routes to a Kubernetes Service, which selects healthy pod endpoints and sends traffic to a pod.  
>   
> For non-HTTP traffic, a Service of type `LoadBalancer` can expose the service directly, so the ingress layer may not be involved. I’d also check readiness probes, service selectors, network rules, and network policies if traffic isn’t reaching the expected pods.”

Microsoft’s AKS troubleshooting guide shows the ingress path as client → DNS → load balancer or Application Gateway → ingress controller → Service or pods. AKS also supports direct LoadBalancer services and ingress for HTTP traffic. 



Below are two pipelines for a **Java 17 Spring Boot application**. Each builds and tests the app, then lets you choose one deployment target:

- **AKS:** publish a container image to ACR, then update a GitOps manifest. Argo CD notices the change and syncs AKS.
- **Azure Linux VM:** copy the JAR over SSH, switch the active release, restart the systemd service, and check health.

Set up a Dockerfile at `deployment/Dockerfile`:

```dockerfile
FROM eclipse-temurin:17-jre
WORKDIR /app
COPY app.jar /app/app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

This expects the pipeline to copy the built Spring Boot JAR to `deployment/app.jar`. Change Java 17 or port 8080 if your application uses different values.

## 1. Azure DevOps pipeline

Save as `azure-pipelines.yml`. The example builds on pushes to `main`; deployments run only when you manually start the pipeline and select a target.

```yaml
trigger:
  branches:
    include:
      - main                         # Run CI when code is pushed to main.

parameters:
  - name: deployTarget
    displayName: Deployment target
    type: string
    default: aks                     # Default target for a manual run.
    values:
      - aks
      - vm                           # Choose AKS or VM when manually running.

resources:
  repositories:
    - repository: gitops
      type: git
      name: Platform/GitOpsRepo      # Replace with your project/repository.
      ref: refs/heads/main           # Branch Argo CD watches.

variables:
  - name: acrLoginServer
    value: myregistry.azurecr.io     # Replace with your ACR login server.
  - name: imageRepository
    value: springboot-api

stages:
  - stage: Build
    displayName: Build and test
    jobs:
      - job: BuildApp
        pool:
          vmImage: ubuntu-latest     # Microsoft-hosted Ubuntu agent.
        steps:
          - checkout: self           # Check out the Spring Boot source.

          - task: Maven@4
            displayName: Build and test with Maven
            inputs:
              mavenPOMFile: pom.xml
              goals: clean verify    # Compile, run tests, and package the JAR.
              javaHomeOption: JDKVersion
              jdkVersionOption: '1.17'
              publishJUnitResults: true
              testResultsFiles: '**/surefire-reports/TEST-*.xml'

          - bash: |
              set -euo pipefail
              JAR_FILE="$(find target -maxdepth 1 -type f -name '*.jar' ! -name 'original-*' -print -quit)"
              test -n "$JAR_FILE"
              mkdir -p deployment "$(Build.ArtifactStagingDirectory)/springboot"
              cp "$JAR_FILE" deployment/app.jar
              cp "$JAR_FILE" "$(Build.ArtifactStagingDirectory)/springboot/app.jar"
            displayName: Stage the JAR
            # Put one named JAR where the Dockerfile and VM deployment expect it.

          - task: Docker@2
            displayName: Build and push image to ACR
            condition: and(succeeded(), eq('${{ parameters.deployTarget }}', 'aks'))
            inputs:
              command: buildAndPush
              containerRegistry: acr-service-connection
              repository: $(imageRepository)
              Dockerfile: deployment/Dockerfile
              buildContext: deployment
              tags: |
                $(Build.BuildId)
            # The service connection authenticates to ACR; the build ID is the image tag.

          - publish: $(Build.ArtifactStagingDirectory)/springboot
            artifact: springboot-jar
            displayName: Publish the JAR for VM deployment
            # Save the JAR so a later deployment stage can download it.

  - ${{ if eq(parameters.deployTarget, 'aks') }}:
      - stage: Deploy_AKS
        displayName: Update AKS through Argo CD
        dependsOn: Build
        condition: and(succeeded(), eq(variables['Build.Reason'], 'Manual'))
        jobs:
          - deployment: UpdateGitOps
            environment: aks-production
            strategy:
              runOnce:
                deploy:
                  steps:
                    - checkout: gitops
                      persistCredentials: true
                    # Persist the pipeline credential so this job can push a GitOps commit.

                    - bash: |
                        set -euo pipefail
                        cd "$(Pipeline.Workspace)/s/gitops"
                        sed -i "s#image: .*#image: $(acrLoginServer)/$(imageRepository):$(Build.BuildId)#" apps/prod/deployment.yaml
                        git config user.email "azure-pipelines@example.com"
                        git config user.name "Azure Pipelines"
                        if ! git diff --quiet -- apps/prod/deployment.yaml; then
                          git add apps/prod/deployment.yaml
                          git commit -m "Deploy Spring Boot image $(Build.BuildId)"
                          git push origin HEAD:main
                        fi
                      displayName: Commit the new image tag
                    # Update the manifest Argo CD watches. Adjust its path and image line.
                    # Give the pipeline build identity permission to contribute to the GitOps repo.

  - ${{ if eq(parameters.deployTarget, 'vm') }}:
      - stage: Deploy_VM
        displayName: Deploy to Azure Linux VM
        dependsOn: Build
        condition: and(succeeded(), eq(variables['Build.Reason'], 'Manual'))
        jobs:
          - deployment: DeploySpringBoot
            environment: springboot-vm-production
            strategy:
              runOnce:
                deploy:
                  steps:
                    - download: current
                      artifact: springboot-jar
                    # Download the JAR published by the Build stage.

                    - task: CopyFilesOverSSH@0
                      displayName: Copy JAR to VM
                      inputs:
                        sshEndpoint: linux-vm-ssh-service-connection
                        sourceFolder: $(Pipeline.Workspace)/springboot-jar
                        contents: app.jar
                        targetFolder: /tmp/springboot/$(Build.BuildId)
                        overwrite: true
                    # The SSH service connection stores the VM connection details securely.

                    - task: SSH@0
                      displayName: Activate release and check service
                      inputs:
                        sshEndpoint: linux-vm-ssh-service-connection
                        runOptions: commands
                        commands: |
                          set -e
                          sudo install -d -o springboot -g springboot /opt/springboot/releases/$(Build.BuildId)
                          sudo install -o springboot -g springboot /tmp/springboot/$(Build.BuildId)/app.jar /opt/springboot/releases/$(Build.BuildId)/app.jar
                          sudo ln -sfn /opt/springboot/releases/$(Build.BuildId) /opt/springboot/current.new
                          sudo mv -Tf /opt/springboot/current.new /opt/springboot/current
                          sudo systemctl restart springboot.service
                          sudo systemctl is-active --quiet springboot.service
                          curl -fsS http://127.0.0.1:8080/actuator/health
                    # The systemd service should run the JAR at /opt/springboot/current/app.jar.
                    # The final commands restart the service and check its health endpoint.
```

Azure Pipelines supports Maven builds and publishing the resulting JAR as an artifact. Its Linux VM deployment guidance also uses Maven and pipeline artifacts. 

## 2. GitHub Actions workflow

Save as `.github/workflows/springboot.yml`. A push to `main` builds and tests the app. To deploy, manually run the workflow and choose `aks` or `vm`.

```yaml
name: Spring Boot CI and deployment

on:
  push:
    branches: [main]                 # Run build and tests on main.
  workflow_dispatch:
    inputs:
      deployTarget:
        description: Choose deployment target
        type: choice
        required: true
        default: aks
        options:
          - aks
          - vm                           # Manual run asks which target to deploy.

permissions:
  contents: read
  id-token: write                    # Allows Azure login through GitHub OIDC.

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write                # Needed only for the AKS image push.
    steps:
      - uses: actions/checkout@v6    # Check out the application repository.

      - name: Set up Java 17
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
          cache: maven               # Cache Maven dependencies between runs.

      - name: Build and test
        run: mvn --batch-mode clean verify
        # Maven compiles, runs tests, and creates the executable JAR.

      - name: Stage the JAR
        run: |
          set -euo pipefail
          JAR_FILE="$(find target -maxdepth 1 -type f -name '*.jar' ! -name 'original-*' -print -quit)"
          test -n "$JAR_FILE"
          mkdir -p staging deployment
          cp "$JAR_FILE" staging/app.jar
          cp "$JAR_FILE" deployment/app.jar
        # Make the JAR available both as a workflow artifact and Docker build input.

      - name: Upload JAR artifact
        uses: actions/upload-artifact@v4
        with:
          name: springboot-jar
          path: staging/app.jar
        # The VM deployment job downloads this artifact.

      - name: Log in to Azure with OIDC
        if: github.event_name == 'workflow_dispatch' && inputs.deployTarget == 'aks'
        uses: azure/login@v3
        with:
          client-id: ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
        # Configure a federated credential in Azure; avoid a long-lived client secret.

      - name: Build and push image to ACR
        if: github.event_name == 'workflow_dispatch' && inputs.deployTarget == 'aks'
        env:
          ACR_NAME: ${{ vars.ACR_NAME }}
          ACR_LOGIN_SERVER: ${{ vars.ACR_LOGIN_SERVER }}
        run: |
          az acr login --name "$ACR_NAME"
          docker build -f deployment/Dockerfile \
            -t "$ACR_LOGIN_SERVER/springboot-api:$GITHUB_SHA" deployment
          docker push "$ACR_LOGIN_SERVER/springboot-api:$GITHUB_SHA"
        # Use the commit SHA as an immutable image tag for this release.

  deploy_aks:
    needs: build
    if: github.event_name == 'workflow_dispatch' && inputs.deployTarget == 'aks'
    runs-on: ubuntu-latest
    environment: aks-production          # Configure required reviewers in GitHub.
    permissions:
      contents: write                   # Allow this job to commit the manifest update.
    steps:
      - uses: actions/checkout@v6       # GitOps manifest is in this repository.

      - name: Update the GitOps manifest
        env:
          IMAGE: ${{ vars.ACR_LOGIN_SERVER }}/springboot-api:${{ github.sha }}
        run: |
          set -euo pipefail
          sed -i "s#image: .*#image: $IMAGE#" gitops/prod/deployment.yaml
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git config user.name "github-actions[bot]"
          if ! git diff --quiet -- gitops/prod/deployment.yaml; then
            git add gitops/prod/deployment.yaml
            git commit -m "Deploy Spring Boot image ${GITHUB_SHA}"
            git push
          fi
        # Argo CD watches this path and reconciles the cluster to the committed image.

  deploy_vm:
    needs: build
    if: github.event_name == 'workflow_dispatch' && inputs.deployTarget == 'vm'
    runs-on: ubuntu-latest
    environment: springboot-vm-production  # Use environment protection/approvals.
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: springboot-jar
          path: staging
        # Download the JAR produced by the build job.

      - name: Deploy over SSH
        env:
          VM_HOST: ${{ vars.VM_HOST }}
          VM_USER: ${{ vars.VM_USER }}
          VM_SSH_PRIVATE_KEY: ${{ secrets.VM_SSH_PRIVATE_KEY }}
          VM_KNOWN_HOSTS: ${{ secrets.VM_KNOWN_HOSTS }}
        run: |
          set -euo pipefail
          install -m 700 -d ~/.ssh
          printf '%s\n' "$VM_SSH_PRIVATE_KEY" > ~/.ssh/id_ed25519
          printf '%s\n' "$VM_KNOWN_HOSTS" > ~/.ssh/known_hosts
          chmod 600 ~/.ssh/id_ed25519 ~/.ssh/known_hosts

          scp -i ~/.ssh/id_ed25519 -o StrictHostKeyChecking=yes \
            staging/app.jar "$VM_USER@$VM_HOST:/tmp/springboot-$GITHUB_SHA.jar"

          ssh -i ~/.ssh/id_ed25519 -o StrictHostKeyChecking=yes "$VM_USER@$VM_HOST" \
            "sudo install -d -o springboot -g springboot /opt/springboot/releases/$GITHUB_SHA &&
             sudo install -o springboot -g springboot /tmp/springboot-$GITHUB_SHA.jar /opt/springboot/releases/$GITHUB_SHA/app.jar &&
             sudo ln -sfn /opt/springboot/releases/$GITHUB_SHA /opt/springboot/current.new &&
             sudo mv -Tf /opt/springboot/current.new /opt/springboot/current &&
             sudo systemctl restart springboot.service &&
             sudo systemctl is-active --quiet springboot.service &&
             curl -fsS http://127.0.0.1:8080/actuator/health"
        # Store the VM key and pinned host key as GitHub environment secrets.
```

GitHub’s Java/Maven guidance uses `setup-java` and workflow artifacts. For Azure access, GitHub OIDC avoids storing long-lived Azure credentials; configure the matching federated identity in Azure. 

## What happens in the AKS path?

The pipeline publishes an image such as `myregistry.azurecr.io/springboot-api:<tag>`, then commits that tag to the GitOps manifest. **Argo CD deploys from the Git repository** and reconciles AKS to the desired state there. Configure the Argo CD application to watch the correct repository/path and enable auto-sync if you want deployment to start automatically after the commit. 

## What happens in the VM path?

The pipeline copies `app.jar` to a Linux VM, stores it in a versioned release directory, switches the `current` symlink, restarts the systemd service, and checks `/actuator/health`. Configure the service to run `/opt/springboot/current/app.jar`.

For a **private VM**, a Microsoft-hosted runner usually won’t have network access to its private IP. Use an approved self-hosted runner with network access to the VM, and restrict SSH access to that runner. Don’t open SSH broadly to the internet.

### Replace these placeholders before using the examples

- Azure DevOps: ACR service connection, SSH service connection, project/repository names, manifest path, and environment approval settings.
- GitHub: Azure federated identity and `AZURE_*` secrets; `ACR_NAME`, `ACR_LOGIN_SERVER`, `VM_HOST`, and `VM_USER` variables; SSH key and pinned known-host entry secrets.
- Both: ensure the AKS manifest contains the expected `image:` line and the VM has Java 17, a `springboot` user, systemd service, and Actuator health endpoint. Argo CD’s GitOps model keeps Git as the desired-state source for the cluster. 



Below is a Terraform + Ansible pattern for Azure. It provisions a Linux VM with Terraform, then configures it with Ansible.

The runner must have Terraform and Ansible installed and be able to reach the VM’s **private IP**. For a private VM, use a self-hosted Azure DevOps agent or GitHub runner inside the VNet. The VM should have SSH allowed only from the agent’s subnet.

The examples assume your Terraform code is in `infra/`, your playbook is `ansible/site.yml`, and Terraform exports an output called `vm_private_ip`.

## Repository layout

```text
repo/
├── infra/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── backend.tf
└── ansible/
    └── site.yml
```

Configure `backend.tf` to use an Azure Storage remote backend with a state key for this environment, such as `prod.tfstate`. The Azure backend supports state locking, which helps prevent concurrent changes from corrupting state. 

Example Ansible playbook for an Ubuntu VM:

```yaml
- name: Configure the application VM
  hosts: app
  become: true

  tasks:
    - name: Install Java 17 runtime
      ansible.builtin.apt:
        name: openjdk-17-jre-headless
        state: present
        update_cache: true
```

This playbook ensures Java 17 is installed. Ansible modules such as `apt` are designed to converge the machine toward the declared state, so rerunning the playbook should not repeatedly reinstall the same package. 

## 1. Azure DevOps pipeline

Save this as `azure-pipelines.yml`. Replace the service connection, pool, secure file names, and VM username with your own values.

```yaml
trigger:
  branches:
    include:
      - main                           # Run CI when main changes.

pr:
  branches:
    include:
      - main                           # Validate pull requests targeting main.

pool:
  name: AzurePrivateAgents            # Self-hosted agents with Terraform, Ansible, and VNet access.

stages:
  - stage: Validate
    displayName: Validate Terraform and Ansible
    jobs:
      - job: ValidateCode
        steps:
          - checkout: self             # Download the repository onto the agent.

          - bash: terraform -chdir=infra fmt -check -recursive
            displayName: Check Terraform formatting
            # Fails if Terraform files are not formatted consistently.

          - bash: |
              terraform -chdir=infra init -backend=false -input=false
              terraform -chdir=infra validate
            displayName: Validate Terraform
            # Initialize providers without connecting to the remote state backend, then validate HCL.

          - bash: ansible-playbook --syntax-check ansible/site.yml
            displayName: Check Ansible playbook syntax
            # Checks playbook syntax without configuring the VM.

  - stage: Plan
    displayName: Create Terraform plan
    dependsOn: Validate
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
    jobs:
      - job: TerraformPlan
        steps:
          - checkout: self             # Use the same source revision for this plan.

          - task: AzureCLI@2
            displayName: Sign in and create plan
            inputs:
              azureSubscription: azure-prod-service-connection
              scriptType: bash
              scriptLocation: inlineScript
              inlineScript: |
                set -euo pipefail
                mkdir -p "$(Build.ArtifactStagingDirectory)/tfplan"
                terraform -chdir=infra init -input=false
                terraform -chdir=infra plan \
                  -input=false \
                  -lock-timeout=5m \
                  -out="$(Build.ArtifactStagingDirectory)/tfplan/tfplan"
            # The service connection authenticates to Azure; init connects Terraform to its configured backend.
            # plan previews the infrastructure changes and saves the exact plan for the apply stage.

          - task: PublishPipelineArtifact@1
            displayName: Publish saved plan
            inputs:
              targetPath: $(Build.ArtifactStagingDirectory)/tfplan
              artifact: terraform-plan
            # Pass the plan to the next stage instead of creating a different plan during apply.

  - stage: ApplyAndConfigure
    displayName: Apply infrastructure and configure VM
    dependsOn: Plan
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
    jobs:
      - deployment: ApplyAndConfigureVM
        displayName: Apply Terraform and run Ansible
        environment: production             # Configure approval checks on this Azure DevOps environment.
        strategy:
          runOnce:
            deploy:
              steps:
                - checkout: self              # Retrieve the Terraform and Ansible files.

                - task: DownloadPipelineArtifact@2
                  displayName: Download saved plan
                  inputs:
                    artifact: terraform-plan
                    path: $(Pipeline.Workspace)/terraform-plan
                  # Download the plan created in the Plan stage.

                - task: DownloadSecureFile@1
                  name: sshKey
                  displayName: Download Ansible SSH key
                  inputs:
                    secureFile: ansible-prod-private-key
                  # Store the private key as an Azure DevOps Secure File.

                - task: DownloadSecureFile@1
                  name: knownHosts
                  displayName: Download trusted SSH host keys
                  inputs:
                    secureFile: ansible-known-hosts
                  # Store verified VM host keys as a Secure File; keep SSH host checking enabled.

                - task: AzureCLI@2
                  displayName: Apply Terraform and configure VM
                  inputs:
                    azureSubscription: azure-prod-service-connection
                    scriptType: bash
                    scriptLocation: inlineScript
                    inlineScript: |
                      set -euo pipefail

                      chmod 600 "$(sshKey.secureFilePath)"
                      chmod 600 "$(knownHosts.secureFilePath)"

                      terraform -chdir=infra init -input=false
                      terraform -chdir=infra apply \
                        -input=false \
                        "$(Pipeline.Workspace)/terraform-plan/tfplan"

                      VM_IP="$(terraform -chdir=infra output -raw vm_private_ip)"

                      cat > ansible/inventory.ini <<EOF
                      [app]
                      ${VM_IP} ansible_user=$(vmAdminUser) ansible_ssh_private_key_file=$(sshKey.secureFilePath) ansible_ssh_common_args='-o UserKnownHostsFile=$(knownHosts.secureFilePath) -o StrictHostKeyChecking=yes'
                      EOF

                      ansible-playbook \
                        -i ansible/inventory.ini \
                        ansible/site.yml
                  # Apply the reviewed plan, get the private IP from Terraform output,
                  # build a one-host Ansible inventory, and configure the VM.
```

`AzureCLI@2` signs in through an Azure Resource Manager service connection. Configure the backend for Azure CLI authentication, and give the service connection identity the required roles on both the target subscription and the state storage account. 

The `production` environment needs approval checks configured in Azure DevOps. The saved plan lets the apply stage use the changes produced by the Plan stage. Keep that artifact access-controlled: Terraform plan files can contain sensitive values in cleartext. 

## 2. GitHub Actions workflow

Save this as `.github/workflows/terraform-ansible.yml`. This runs validation on pull requests and plans infrastructure changes after a push to `main`. The apply and Ansible job waits for approval on the `production` GitHub environment.

```yaml
name: Terraform and Ansible

on:
  pull_request:
    branches: [main]                  # Validate PRs; they do not apply infrastructure.
  push:
    branches: [main]                   # Plan infrastructure changes after merge.

concurrency:
  group: terraform-production         # Prevent overlapping runs using this state.
  cancel-in-progress: false

jobs:
  validate:
    runs-on: [self-hosted, linux, azure-vnet]
    steps:
      - uses: actions/checkout@v6     # Check out Terraform and Ansible files.

      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: ${{ vars.TERRAFORM_VERSION }}
        # Use a repository variable containing your approved Terraform version.

      - run: terraform -chdir=infra fmt -check -recursive
        # Check formatting.

      - run: |
          terraform -chdir=infra init -backend=false -input=false
          terraform -chdir=infra validate
        # Download provider plugins and validate Terraform without accessing remote state.

      - run: ansible-playbook --syntax-check ansible/site.yml
        # Check the playbook syntax without connecting to the VM.

  plan:
    needs: validate
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: [self-hosted, linux, azure-vnet]
    permissions:
      contents: read
      id-token: write                 # Allow Azure login with GitHub OIDC.
    steps:
      - uses: actions/checkout@v6

      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: ${{ vars.TERRAFORM_VERSION }}

      - uses: azure/login@v3
        with:
          client-id: ${{ vars.AZURE_CLIENT_ID }}
          tenant-id: ${{ vars.AZURE_TENANT_ID }}
          subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }}
        # Configure a federated identity credential in Azure for this GitHub repository.

      - name: Create and save Terraform plan
        run: |
          set -euo pipefail
          mkdir -p "$RUNNER_TEMP/tfplan"
          terraform -chdir=infra init -input=false
          terraform -chdir=infra plan \
            -input=false \
            -lock-timeout=5m \
            -out="$RUNNER_TEMP/tfplan/tfplan"
        # Use the Azure CLI session from azure/login to authenticate Terraform.

      - uses: actions/upload-artifact@v4
        with:
          name: terraform-plan
          path: ${{ runner.temp }}/tfplan/tfplan
          retention-days: 3
        # Store the exact plan for the apply job; restrict access because it may contain secrets.

  apply_and_configure:
    needs: plan
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: [self-hosted, linux, azure-vnet]
    environment: production             # Configure required reviewers in GitHub settings.
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: actions/checkout@v6

      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: ${{ vars.TERRAFORM_VERSION }}

      - uses: azure/login@v3
        with:
          client-id: ${{ vars.AZURE_CLIENT_ID }}
          tenant-id: ${{ vars.AZURE_TENANT_ID }}
          subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }}

      - uses: actions/download-artifact@v4
        with:
          name: terraform-plan
          path: ${{ runner.temp }}/tfplan
        # Retrieve the reviewed plan from the plan job.

      - name: Apply infrastructure and configure VM
        env:
          ANSIBLE_SSH_PRIVATE_KEY: ${{ secrets.ANSIBLE_SSH_PRIVATE_KEY }}
          ANSIBLE_KNOWN_HOSTS: ${{ secrets.ANSIBLE_KNOWN_HOSTS }}
          VM_ADMIN_USER: ${{ vars.VM_ADMIN_USER }}
        run: |
          set -euo pipefail

          printf '%s\n' "$ANSIBLE_SSH_PRIVATE_KEY" > "$RUNNER_TEMP/ansible_key"
          printf '%s\n' "$ANSIBLE_KNOWN_HOSTS" > "$RUNNER_TEMP/known_hosts"
          chmod 600 "$RUNNER_TEMP/ansible_key" "$RUNNER_TEMP/known_hosts"

          terraform -chdir=infra init -input=false
          terraform -chdir=infra apply \
            -input=false \
            "$RUNNER_TEMP/tfplan/tfplan"

          VM_IP="$(terraform -chdir=infra output -raw vm_private_ip)"

          cat > ansible/inventory.ini <<EOF
          [app]
          ${VM_IP} ansible_user=${VM_ADMIN_USER} ansible_ssh_private_key_file=${RUNNER_TEMP}/ansible_key ansible_ssh_common_args='-o UserKnownHostsFile=${RUNNER_TEMP}/known_hosts -o StrictHostKeyChecking=yes'
          EOF

          ansible-playbook \
            -i ansible/inventory.ini \
            ansible/site.yml
        # Apply the planned resources, get the VM's private IP, then configure it with Ansible.
```

GitHub’s Azure login action supports OIDC, so the workflow can authenticate without a long-lived Azure client secret. The `production` environment can require approval before its job runs. 

Ansible uses the private key from the secure store, and the examples keep SSH host-key checking enabled. Host-key checking helps protect against connecting to an impersonated server. 

## Values and prerequisites to configure

- `infra/` must include Terraform resources and an output named `vm_private_ip`.
- Configure the Azure Storage backend and grant the pipeline identity access to the state blob and infrastructure scope.
- `AzurePrivateAgents` and `azure-vnet` must refer to runners with Terraform, Ansible, Azure CLI, and private VNet connectivity.
- Store the SSH private key and verified `known_hosts` entry as Azure DevOps Secure Files or GitHub environment secrets.
- Add an approval rule to the production environment.
- Keep the saved plan artifact restricted and short-lived; if state changes before apply, create a fresh plan and review it again.