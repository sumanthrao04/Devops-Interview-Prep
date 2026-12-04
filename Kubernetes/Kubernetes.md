## 4. Kubernetes — 50 Questions

### 1. What is Kubernetes, and what problems does it solve?

**Answer:** Kubernetes is a platform for deploying and operating containerized applications. It automates tasks such as scheduling, scaling, service discovery, and replacing failed workloads.

**Example:** I deploy a web service with three replicas; if a Pod fails, Kubernetes creates a replacement to maintain the desired count. [Kubernetes](https://kubernetes.io/docs/concepts/index.html?utm_source=chatgpt.com)

### 2. What are the main components of the Kubernetes control plane?

**Answer:** The API server handles cluster requests, etcd stores cluster data, the scheduler assigns Pods to nodes, and the controller manager runs reconciliation loops that move actual state toward desired state.

**Example:** When I apply a Deployment, the API server records it, and controllers create the ReplicaSet and Pods it describes. [Kubernetes](https://kubernetes.io/docs/concepts/overview/components/?utm_source=chatgpt.com)

### 3. What are kubelet, kube-proxy, and the container runtime responsible for?

**Answer:** The **kubelet** manages Pods on its node and reports status. The **container runtime** pulls images and runs containers. **kube-proxy**, or an equivalent networking implementation, helps route traffic for Services.

**Example:** When a Pod is assigned to a node, kubelet works with containerd to start its containers and reports whether they are running. [Kubernetes](https://kubernetes.io/docs/concepts/architecture/nodes/?utm_source=chatgpt.com)

### 4. What is the difference between a Pod, Deployment, ReplicaSet, and StatefulSet?

**Answer:** A **Pod** is the unit Kubernetes schedules. A **Deployment** manages stateless Pods and their updates, usually through a **ReplicaSet** that maintains the requested number of replicas. A **StatefulSet** manages Pods that need stable identities or storage.

**Example:** I use a Deployment for a stateless API and a StatefulSet for a database cluster that needs stable Pod names and persistent volumes. [Kubernetes](https://kubernetes.io/docs/concepts/workloads/?utm_source=chatgpt.com)

### 5. What is a DaemonSet, and what workloads commonly use it?

**Answer:** A DaemonSet ensures a copy of a Pod runs on each selected node, or on each node that matches its scheduling rules. It is commonly used for node-level agents.

**Example:** I run a log collector as a DaemonSet so each worker node can collect its container logs.

### 6. What is a Job, and how does a CronJob work?

**Answer:** A **Job** runs Pods until a task completes successfully. A **CronJob** creates Jobs on a schedule, similar to a cron entry.

**Example:** I use a Job for a one-time data migration and a CronJob to run a cleanup task every night.

### 7. What is a Kubernetes Service, and how do ClusterIP, NodePort, and LoadBalancer differ?

**Answer:** A Service provides a stable endpoint for a set of matching Pods. **ClusterIP** exposes it inside the cluster, **NodePort** exposes it on a port on each node, and **LoadBalancer** asks a supported cloud provider to provision an external or internal load balancer.

**Example:** The frontend reaches the API through a ClusterIP Service, while an internet-facing application may use a LoadBalancer Service. [Kubernetes](https://kubernetes.io/docs/concepts/services-networking/service/?utm_source=chatgpt.com)

### 8. What is Ingress, and what role does an ingress controller play?

**Answer:** Ingress is a Kubernetes API resource for defining HTTP or HTTPS routing rules, such as hostnames and paths. An ingress controller implements those rules and routes traffic; creating an Ingress resource alone does not provide the controller.

**Example:** I route `app.example.com/api` to the API Service and `app.example.com/` to the frontend Service through an ingress controller. [Kubernetes](https://kubernetes.io/docs/concepts/services-networking/ingress/?utm_source=chatgpt.com)

### 9. How does cluster DNS allow Pods to discover Services?

**Answer:** Cluster DNS publishes records for Services, so a Pod can connect using a Service name instead of tracking changing Pod IPs. A Service in another namespace can be addressed with its namespace-qualified name.

**Example:** A backend Pod connects to `orders` within its namespace, or `orders.payments` if that Service is in the `payments` namespace.

### 10. What are ConfigMaps and Secrets, and how should sensitive values be protected?

**Answer:** A ConfigMap stores non-sensitive configuration; a Secret is intended for sensitive data. Secret values are not automatically safe just because they are stored as Kubernetes Secrets: restrict access with RBAC, enable encryption at rest where appropriate, and consider an external secret store.

**Example:** I put a feature flag in a ConfigMap and retrieve a database credential from Azure Key Vault through a supported integration. [Kubernetes](https://kubernetes.io/docs/concepts/configuration/secret/?utm_source=chatgpt.com)

### 11. What are requests and limits for CPU and memory?

**Answer:** A **request** is the amount Kubernetes uses when scheduling a Pod. A **limit** caps how much resource a container can consume: CPU can be throttled, while memory over the limit can trigger an OOM kill.

**Example:** For an API container, I set a CPU request based on normal demand and a memory limit based on load testing, then monitor for throttling and OOM events. [Kubernetes](https://kubernetes.io/docs/concepts/workloads/pods/?utm_source=chatgpt.com)

### 12. What happens when a container exceeds its memory limit?

**Answer:** The container can be terminated by the kernel for exceeding its memory limit and may show an `OOMKilled` reason. If its Pod restart policy and controller allow it, Kubernetes can start it again; repeated kills can lead to `CrashLoopBackOff`.

**Example:** I check `kubectl describe pod` and container memory metrics, then determine whether the limit is too low or the application has a memory leak. [Kubernetes](https://kubernetes.io/docs/concepts/workloads/pods/?utm_source=chatgpt.com)

### 13. What are liveness, readiness, and startup probes, and how do they differ?

**Answer:** A **startup probe** gives a slow-starting app time to initialize. A **liveness probe** detects a container that should be restarted, while a **readiness probe** indicates whether it should receive traffic.

**Example:** A Java service uses a startup probe during initialization, a readiness probe for traffic eligibility, and a liveness probe to detect a stuck process. [Kubernetes](https://kubernetes.io/docs/concepts/workloads/pods/probes/?utm_source=chatgpt.com)

### 14. What are pod scheduling and node selectors?

**Answer:** Scheduling is the process of assigning a Pod to a suitable node. A `nodeSelector` is a simple way to require that a node has specified labels.

**Example:** I label GPU nodes with `accelerator=nvidia` and set that label in a workload’s `nodeSelector`.

### 15. What are node affinity, pod affinity, and anti-affinity?

**Answer:** **Node affinity** attracts or requires a Pod to run on nodes with certain labels. **Pod affinity** places Pods near matching Pods; **pod anti-affinity** prefers or requires separation from matching Pods.

**Example:** I use anti-affinity to spread API replicas across different nodes, reducing the impact of a single-node failure. [Kubernetes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/?utm_source=chatgpt.com)

### 16. What are taints and tolerations?

**Answer:** A taint makes a node repel Pods that do not have a matching toleration. A toleration allows a Pod to be considered for that node, but it does not guarantee that the Pod will be scheduled there.

**Example:** I taint a dedicated node pool for a batch workload and add a matching toleration to its Pods. [Kubernetes](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/?source=post_page---------------------------\&utm_source=chatgpt.com)

### 17. How does the Kubernetes scheduler decide where to place a Pod?

**Answer:** The scheduler filters out nodes that do not meet requirements such as resource requests, affinity, taints, and policies, then scores the remaining nodes and selects one. A Pod can remain Pending if no node meets its requirements.

**Example:** If a Pod requests more memory than any available node can provide, I check its requests and cluster capacity before changing scheduling rules. [Kubernetes](https://kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/?utm_source=chatgpt.com)

### 18. What is a PersistentVolume, PersistentVolumeClaim, and StorageClass?

**Answer:** A **PersistentVolume (PV)** represents storage available to the cluster. A **PersistentVolumeClaim (PVC)** requests storage for a workload, and a **StorageClass** describes how storage can be provisioned.

**Example:** An application requests a 20 GiB PVC using a StorageClass that dynamically provisions an Azure managed disk. [Kubernetes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/?source=post_page---------------------------\&utm_source=chatgpt.com)

### 19. How do StatefulSets provide stable identity and storage?

**Answer:** StatefulSets give each Pod a stable ordinal identity and can create a separate persistent volume claim for each Pod. This suits applications that need stable identity or per-instance storage.

**Example:** In a three-replica database StatefulSet, each replica can retain its own claim when its Pod is rescheduled. [Kubernetes](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/?utm_source=chatgpt.com)

### 20. What are Kubernetes namespaces, and what do they isolate?

**Answer:** Namespaces organize namespaced resources and provide a scope for controls such as RBAC and resource quotas. They are not, by themselves, a strong security boundary for network traffic or every cluster resource.

**Example:** I use separate `dev`, `test`, and `prod` namespaces, then apply role bindings, quotas, and network policies appropriate to each. [Kubernetes](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/?utm_source=chatgpt.com)

### 21. How does RBAC work in Kubernetes?

**Answer:** Role-Based Access Control grants permissions to identities such as users, groups, or ServiceAccounts. Good RBAC follows least privilege by granting only the required verbs and resources, at the narrowest practical scope.

**Example:** I give a deployment ServiceAccount permission to update Deployments in one namespace without granting cluster-wide administration. [Kubernetes](https://kubernetes.io/docs/reference/access-authn-authz/rbac/?utm_source=chatgpt.com)

### 22. What are Roles, ClusterRoles, RoleBindings, and ClusterRoleBindings?

**Answer:** A **Role** defines permissions within one namespace; a **ClusterRole** can define permissions across the cluster or be bound within a namespace. A **RoleBinding** grants permissions in a namespace, while a **ClusterRoleBinding** grants them cluster-wide.

**Example:** I bind a read-only ClusterRole to a support group using a RoleBinding in the `prod` namespace, limiting the access scope.

### 23. What is a ServiceAccount, and how do Pods use it?

**Answer:** A ServiceAccount is an identity for a workload running in a namespace. Pods can use it to authenticate to the Kubernetes API or, with a cloud integration such as workload identity, access permitted external services.

**Example:** An AKS Pod uses a dedicated ServiceAccount mapped to an Azure identity with read access to one Key Vault. [Kubernetes](https://kubernetes.io/docs/concepts/security/service-accounts/?utm_source=chatgpt.com)

### 24. How do NetworkPolicies control traffic between Pods?

**Answer:** NetworkPolicies define allowed ingress and egress traffic for selected Pods. They are enforced only when the cluster’s network plugin supports NetworkPolicy enforcement.

**Example:** I apply a default-deny policy in an application namespace, then allow frontend Pods to reach the API on its application port. [Kubernetes](https://kubernetes.io/docs/concepts/services-networking/network-policies/?utm_source=chatgpt.com)

### 25. What is the difference between a container image and a running container?

**Answer:** An image is a packaged, read-only template containing application files and metadata. A container is a running instance created from an image, with its own runtime state.

**Example:** I build `orders-api:1.4.2` as an image, push it to a registry, and Kubernetes starts containers from that image in Pods.

### 26. What is a container registry, and how do you secure image pulls?

**Answer:** A container registry stores and distributes images. Secure pulls by using a private registry, narrowly scoped identities or `imagePullSecrets`, trusted image sources, and image scanning or signing processes.

**Example:** An AKS workload pulls a versioned image from a private Azure Container Registry using an authorized cluster identity. [Kubernetes](https://kubernetes.io/docs/concepts/containers/images/?utm_source=chatgpt.com)

### 27. How do rolling updates work in a Deployment?

**Answer:** A Deployment gradually replaces old Pods with new ones according to its update strategy and availability settings. Readiness probes help keep Pods out of Service traffic until they are ready.

**Example:** I update an API image tag and watch the rollout while the Deployment replaces Pods in batches. [Kubernetes](https://kubernetes.io/docs/tasks/run-application/update-deployment-rolling/?utm_source=chatgpt.com)

### 28. How do you roll back a Kubernetes Deployment?

**Answer:** First inspect rollout history and identify the known-good revision, then use `kubectl rollout undo` or redeploy the previous image through the normal release pipeline. Verify readiness and application behavior after rollback.

**Example:** If release `1.5.0` causes elevated errors, I restore the previous deployment revision and validate health checks before closing the incident. [Kubernetes](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/?utm_source=chatgpt.com)

### 29. What are `maxSurge` and `maxUnavailable` in a rolling update?

**Answer:** `maxSurge` controls how many extra Pods can be created above the desired replica count during an update. `maxUnavailable` controls how many Pods can be unavailable during that update.

**Example:** For a six-replica API, I might allow one extra Pod and zero unavailable Pods, provided the cluster has enough capacity for the extra Pod.

### 30. How does Horizontal Pod Autoscaler (HPA) work?

**Answer:** HPA adjusts the replica count of a target workload based on observed metrics such as CPU, memory, or supported custom metrics. It needs the relevant metrics API and sensible resource requests or metric configuration.

**Example:** I configure an HPA to scale an API from three to ten replicas when average CPU utilization exceeds its target. [Kubernetes](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/?utm_source=chatgpt.com)

### 31. How does Cluster Autoscaler differ from HPA?

**Answer:** HPA changes the number of Pods. Cluster Autoscaler changes the number of cluster nodes when Pods cannot be scheduled due to insufficient capacity, or when nodes are underused and can be safely removed.

**Example:** HPA increases API replicas during a traffic spike; if those Pods remain Pending for lack of node capacity, Cluster Autoscaler can add nodes.

### 32. What is the Vertical Pod Autoscaler, and when might it be used?

**Answer:** Vertical Pod Autoscaler (VPA) recommends or adjusts CPU and memory requests for Pods. It can help workloads with uncertain resource needs, but its update mode and restart behavior should be considered before enabling automatic changes.

**Example:** I use VPA recommendations to review memory requests for a batch service whose usage varies between runs.

### 33. What are PodDisruptionBudgets, and what do they protect?

**Answer:** A PodDisruptionBudget limits how many selected Pods can be voluntarily disrupted at once, such as during a node drain. It does not prevent involuntary failures and does not control a Deployment’s rolling update strategy.

**Example:** I set a minimum available count for a replicated API so a maintenance drain does not evict too many replicas at once. [Kubernetes](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/?utm_source=chatgpt.com)

### 34. What is a resource quota, and how does it differ from a LimitRange?

**Answer:** A **ResourceQuota** caps aggregate resource consumption or object counts in a namespace. A **LimitRange** can set default or minimum and maximum resource values for individual Pods or containers.

**Example:** I set a namespace quota for total CPU and memory, and a LimitRange that supplies default container requests and limits. [Kubernetes](https://kubernetes.io/docs/concepts/policy/resource-quotas/?utm_source=chatgpt.com)

### 35. What happens during a Kubernetes node drain?

**Answer:** Draining marks a node unschedulable and evicts eligible Pods so controllers can recreate them elsewhere. The operation can be delayed by PodDisruptionBudgets, local storage, or workloads without suitable replacement capacity.

**Example:** Before draining a production node for maintenance, I check Pod health, available capacity, and PDB status, then verify workloads recover on other nodes.

### 36. How do you upgrade a Kubernetes cluster safely?

**Answer:** Review version compatibility and release notes, check workload health and deprecated APIs, and upgrade through a supported sequence. In managed Kubernetes, follow the provider’s upgrade guidance, upgrade nonproduction first, and monitor workloads between stages.

**Example:** For an AKS upgrade, I test the target version in a nonproduction cluster, check add-on compatibility, then upgrade production node pools in a controlled rollout.

### 37. What does `CrashLoopBackOff` mean, and how do you troubleshoot it?

**Answer:** It means a container repeatedly exits and Kubernetes is delaying subsequent restart attempts. Check current and previous logs, Pod events, exit code, probes, configuration, dependencies, and memory termination status.

**Example:** I run `kubectl describe pod` and `kubectl logs <pod> --previous`; if logs show a missing database setting, I correct the Secret or ConfigMap reference.

### 38. A Pod is stuck in `Pending`. What do you check first?

**Answer:** Start with `kubectl describe pod` and inspect events for scheduling or volume errors. Then check resource requests, node capacity, selectors, affinity, taints, PVC status, and quotas.

**Example:** If events say “Insufficient memory,” I compare the Pod request with allocatable node capacity and adjust sizing or add capacity as appropriate.

### 39. A Pod is in `ImagePullBackOff`. What are common causes?

**Answer:** Common causes include an incorrect image name or tag, missing registry credentials, insufficient registry permissions, network or DNS problems, and rate limits. Pod events usually identify the immediate failure.

**Example:** I inspect `kubectl describe pod`; if the event reports unauthorized access, I fix the registry identity or `imagePullSecrets` configuration.

### 40. A service has no endpoints. How do you diagnose the issue?

**Answer:** Check that the Service selector matches the Pod labels and that matching Pods are Ready. Then inspect EndpointSlices, namespace, ports, and readiness probe status.

**Example:** I compare `kubectl get svc` selectors with `kubectl get pods --show-labels`; a label mismatch explains why the Service has no backends.

### 41. A Pod can reach another Pod by IP but not by service name. What do you investigate?

**Answer:** Check CoreDNS Pods and logs, the calling Pod’s DNS configuration, the Service name and namespace, and network rules affecting DNS traffic. Confirm the Service exists and resolves from a test Pod.

**Example:** I run `nslookup api.team-a.svc.cluster.local` from a debug Pod; if that fails, I check CoreDNS health and UDP/TCP access to DNS.

### 42. How do you debug a container that exits immediately?

**Answer:** Inspect its logs, exit code, Pod events, command and arguments, environment variables, mounted configuration, and startup dependencies. For an image that exits too quickly to inspect, use a debug container or temporarily override the command in a safe environment.

**Example:** If the container exits with code 1 because a required config file is missing, I verify the volume mount and ConfigMap key.

### 43. How do you inspect logs from a previous crashed container instance?

**Answer:** Use `kubectl logs <pod> --previous`, specifying the container with `-c` if the Pod has multiple containers. Also inspect Pod events and termination details for context.

**Example:** `kubectl logs api-7c9d -c api --previous` retrieves logs from the prior crashed instance. [Kubernetes](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/?utm_source=chatgpt.com)

### 44. How do you manage application configuration across dev, test, and production namespaces?

**Answer:** Keep common manifests reusable and supply environment-specific values through tools such as Helm values files or Kustomize overlays. Store sensitive values in a secret manager or protected secret workflow, and promote the same application image across environments.

**Example:** I use one base Deployment manifest with separate `dev`, `test`, and `prod` overlays for replica counts, resource settings, and endpoints.

### 45. What is Helm, and how does a Helm chart package Kubernetes resources?

**Answer:** Helm is a package manager for Kubernetes. A chart contains templates, default values, and metadata; values customize the rendered resources for a particular installation.

**Example:** I package an API Deployment, Service, and Ingress in one chart, then use separate values files for test and production.

### 46. How do you manage Kubernetes manifests with Kustomize?

**Answer:** Kustomize composes and patches Kubernetes YAML without requiring templates. A base defines common resources, while overlays apply environment-specific changes.

**Example:** A production overlay adds replicas, resource limits, and a production ConfigMap to the shared application base.

### 47. What is GitOps, and how do tools such as Flux or Argo CD apply it?

**Answer:** GitOps treats a Git repository as the declared source of desired cluster state. A controller such as Flux or Argo CD compares that desired state with the cluster and reconciles differences.

**Example:** I merge a reviewed manifest change, and Argo CD detects it and syncs the application to the target namespace.

### 48. How do you secure a Kubernetes cluster and reduce container attack surface?

**Answer:** Apply least-privilege RBAC, isolate workloads with network policies, restrict and scan image sources, and use Pod security settings such as non-root execution and dropping unnecessary capabilities. Protect secrets, patch nodes and add-ons, and monitor audit and workload events.

**Example:** I run an application as a non-root user with a read-only root filesystem, give it a dedicated ServiceAccount, and allow only required network paths.

### 49. How would you deploy an application to AKS with zero downtime and autoscaling?

**Answer:** Use multiple replicas across nodes or zones where appropriate, configure readiness and startup probes, and use a rolling or progressive deployment strategy. Set an HPA for Pod scaling and Cluster Autoscaler for node capacity; confirm the application can handle termination gracefully.

**Example:** I deploy three API replicas with a readiness probe, a PodDisruptionBudget, and HPA; during a release, new Pods become Ready before old Pods are removed.

### 50. Describe a Kubernetes production incident you handled, how you diagnosed it, and what you changed afterward.

**Answer:** Use a real incident and explain the impact, investigation, root cause, mitigation, and prevention. Be specific about your role and evidence, and avoid claiming work you did not do.

**Example:** “After a release, Pods entered `CrashLoopBackOff`. I checked events and previous-container logs, found the new version expected a missing configuration key, rolled back to restore service, then added a deployment validation step and a configuration checklist.”