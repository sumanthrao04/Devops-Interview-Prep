Here are **200 high-frequency Kubernetes interview questions** structured from **Beginner → Intermediate → Advanced** for a **5-year Senior DevOps Engineer** loop, pairing each question with its core **concept** and a concrete **production example** (tailored around Spring Boot, OpenShift/EKS/AKS, Helm, Argo CD, and observability stacks, and aligned with upstream releases through **Kubernetes v1.38.0** in December 2026).

---

# Tier 1: Beginner Foundations (Q1–Q60)

## A. Kubernetes Basics, Architecture & Control Plane (Q1–Q20)

1. **What problem does Kubernetes solve over running Docker directly on VMs?**
* **Concept:** Orchestrates containers across multiple hosts with automated scheduling, self-healing, service discovery, rolling updates, and declarative desired-state management.
* **Example:** If a VM running 6 Spring Boot containers dies, Kubernetes automatically reschedules them onto healthy nodes without manual SSH restarts.


2. **What is a Kubernetes cluster (Control Plane vs Worker Nodes)?**
* **Concept:** The Control Plane manages global decisions (API, storage, scheduling, reconciliation); Worker Nodes host application Pods, `kubelet`, `kube-proxy`, and a container runtime.
* **Example:** On EKS/AKS, the cloud manages Control Plane availability while your team manages Worker Node pools running business APIs.


3. **What does `kube-apiserver` do?**
* **Concept:** The single REST entry point for all CLI, UI, and controller calls; handles authentication, authorization, admission control, schema validation, and writes to `etcd`.
* **Example:** Running `kubectl get pods` hits `kube-apiserver`, which validates your token and RBAC permissions before returning cluster state.


4. **What is `etcd`?**
* **Concept:** Distributed, strongly consistent key-value database storing all Kubernetes cluster state, ConfigMaps, Secrets, and workload specs using the Raft consensus protocol.
* **Example:** Every Deployment spec, Service IP, and RBAC RoleBinding lives inside `etcd` so control-plane restarts lose no state.


5. **What does `kube-scheduler` do?**
* **Concept:** Watches unscheduled Pods (`nodeName` empty) and binds each Pod to the best eligible Worker Node based on resource requests, taints, affinity, and spread rules.
* **Example:** When a new `orders-api` Pod requests `1Gi` RAM, `kube-scheduler` filters out full nodes and places it on a node with free allocatable memory.


6. **What is `kube-controller-manager`?**
* **Concept:** Runs core control loops (Deployment, ReplicaSet, Node, ServiceAccount, Job) that continuously reconcile current cluster state toward desired state in `etcd`.
* **Example:** If 1 of 3 desired replicas crashes, the ReplicaSet controller detects `2 != 3` and spawns a replacement Pod.


7. **What is `cloud-controller-manager` (CCM)?**
* **Concept:** Separates cloud-provider-specific controllers (LoadBalancers, routes, node metadata/termination) from upstream core Kubernetes code.
* **Example:** Creating a `Service` of type `LoadBalancer` on AKS triggers Azure's CCM to provision an Azure Load Balancer.


8. **What does `kubelet` do on every Worker Node?**
* **Concept:** Primary node agent watching Pods assigned to its node, driving container creation via CRI, executing probes, mounting volumes, and reporting node/Pod health.
* **Example:** When a Pod fails its `livenessProbe` three times, `kubelet` asks `containerd` to restart that container.


9. **What is `kube-proxy`?**
* **Concept:** Node-level network proxy maintaining host packet-forwarding rules (`nftables`/`iptables`) so virtual `ClusterIP` and `NodePort` Services route to live Pod IPs.
* **Example:** Calling `http://payments-svc:8080` hits a virtual IP translated by `kube-proxy` rules to one healthy Payments Pod IP.


10. **What is a Container Runtime and why did Kubernetes drop Docker Engine directly?**
* **Concept:** Software pulling images and executing containers via the Container Runtime Interface (`CRI`). Kubernetes deprecated `dockershim` to avoid wrapping Docker solely to reach `containerd`.
* **Example:** Modern EKS/AKS nodes talk directly to `containerd` or `CRI-O` while still running standard OCI images built with `docker build`.


11. **What are CRI, CNI, and CSI?**
* **Concept:** Standard pluggable interfaces: CRI (container runtimes like `containerd`), CNI (pod networking like VPC CNI, Azure CNI, Cilium), and CSI (storage like EBS CSI or Azure Disk).
* **Example:** You can switch storage backends from EBS to EFS via CSI without changing how Deployments are structured.


12. **What is the difference between declarative and imperative management?**
* **Concept:** Imperative tells Kubernetes *how* (`kubectl run`/`scale`); declarative defines desired *what* in YAML/Git (`kubectl apply -f`), enabling drift recovery and version control.
* **Example:** Editing `replicas: 5` in Git/Helm and applying keeps audit history instead of ad-hoc `kubectl scale` commands.


13. **What is a `Namespace` and what resources are NOT namespaced?**
* **Concept:** Virtual partition providing scope for names, RBAC, and quotas. Cluster-scoped objects (Nodes, PVs, StorageClasses, ClusterRoles, CRDs, Namespaces) live outside namespaces.
* **Example:** Running `orders-api` in both `dev` and `prod` namespaces avoids naming collisions while isolating permissions.


14. **Which default namespaces ship in a fresh cluster?**
* **Concept:** `default` (user objects), `kube-system` (CoreDNS, controllers, system add-ons), `kube-public` (world-readable cluster info), and `kube-node-lease` (node heartbeat Leases).
* **Example:** Never deploy business Spring Boot APIs into `kube-system` or `default`; create dedicated app namespaces.


15. **What is a Kubernetes `Object` (Spec vs Status)?**
* **Concept:** Every object has `apiVersion`, `kind`, `metadata`, `spec` (desired state you provide), and `status` (observed state maintained continuously by controllers).
* **Example:** You set `spec.replicas: 3` on a Deployment; Kubernetes updates `status.readyReplicas: 2` while the third Pod boots.


16. **Explain `kubectl` context, cluster, and user in `~/.kube/config`.**
* **Concept:** A kubeconfig stores cluster endpoints/CAs, user credentials/exec plugins, and **contexts** binding one cluster + user + default namespace.
* **Example:** Switch cleanly between `eks-staging` and `eks-prod` using `kubectl config use-context <name>` before running any apply.


17. **What is the `Pause` container inside every Pod?**
* **Concept:** Lightweight sandbox container spawned first to hold shared Linux namespaces (`net`, `ipc`, `uts`) so app container restarts keep the same Pod IP.
* **Example:** Even when an app container enters `CrashLoopBackOff`, its Pod IP stays unchanged while the pause container remains alive.


18. **What is the difference between a Node being `Ready` vs `NotReady` vs `SchedulingDisabled`?**
* **Concept:** `Ready` accepts workloads; `NotReady` stopped reporting healthy status/heartbeats; `SchedulingDisabled` was cordoned so no *new* Pods schedule (existing Pods keep running).
* **Example:** Before patching a worker node, `kubectl cordon <node>` marks it `SchedulingDisabled` so deployments stop placing new Pods there.


19. **What are `Events` in Kubernetes and how long do they persist?**
* **Concept:** Time-stamped diagnostic records emitted by scheduler, kubelet, and controllers (typically purged after ~1 hour in `etcd` unless exported).
* **Example:** Run `kubectl get events -n prod --sort-by='.lastTimestamp'` during an outage to spot `FailedScheduling` or `ImagePullBackOff` immediately.


20. **What are `Labels`, `Selectors`, and `Annotations`?**
* **Concept:** Labels are short key-value pairs used for grouping and selector queries; Annotations store arbitrary non-identifying metadata (commit SHA, ingress config, scrape flags).
* **Example:** Services use `selector: { app: orders }` (labels), while Ingress uses `alb.ingress.kubernetes.io/healthcheck-path` (annotations).



## B. Pods, Workloads & Labels (Q21–Q35)

21. **What is a `Pod` and why doesn't Kubernetes schedule raw containers?**
* **Concept:** Smallest deployable unit wrapping one or more tightly coupled containers sharing network IP (`localhost`), IPC, and storage volumes.
* **Example:** A Spring Boot container paired with a local Envoy/log sidecar shares `127.0.0.1` inside one Pod.


22. **Why shouldn't you run standalone bare Pods in production?**
* **Concept:** Bare Pods have no self-healing controller—if the node dies or the Pod is evicted, Kubernetes won't recreate it.
* **Example:** Always wrap stateless apps in a `Deployment` (or stateful apps in a `StatefulSet`) rather than `kind: Pod`.


23. **What is a `ReplicaSet` and how does it relate to a `Deployment`?**
* **Concept:** A `ReplicaSet` maintains a fixed number of identical Pods. A `Deployment` manages ReplicaSets declaratively to deliver rolling updates, history, and rollbacks.
* **Example:** Bumping image `v1 → v2` makes the Deployment create a new ReplicaSet, scale it up, and scale the `v1` ReplicaSet down to `0`.


24. **Compare `Deployment`, `StatefulSet`, `DaemonSet`, `Job`, and `CronJob`.**
* **Concept:** `Deployment` (stateless interchangeable Pods), `StatefulSet` (stable DNS ordinals + dedicated PVCs), `DaemonSet` (1 Pod per matching node), `Job` (run to completion), `CronJob` (scheduled Jobs).
* **Example:** REST APIs use `Deployment`; Kafka/PostgreSQL use `StatefulSet`; Fluent Bit uses `DaemonSet`; schema migrations use `Job`.


25. **Explain the 5 `Pod` phases (`Pending`, `Running`, `Succeeded`, `Failed`, `Unknown`).**
* **Concept:** `Pending` (accepted, waiting for scheduling/image pull), `Running` (bound and >=1 container started), `Succeeded` (all exited `0`), `Failed` (terminated non-zero), `Unknown` (node lost communication).
* **Example:** A `Job` finishes in `Succeeded`, whereas a web Pod showing `Running` with `0/1 READY` is up but failing readiness.


26. **What is the difference between `STATUS: Running` and `READY: 1/1`?**
* **Concept:** `Running` confirms containers started; `READY` confirms all containers passed `readinessProbe` and can accept Service traffic.
* **Example:** During Spring Boot startup, Pods show `Running` / `0/1` until `/actuator/health/readiness` returns `200 OK`.


27. **What are `initContainers` and when do you use them?**
* **Concept:** Containers running sequentially to exit code `0` *before* main app containers start; ideal for prerequisite waits or setup scripts without bloating the app image.
* **Example:** An `initContainer` runs `pg_isready` against PostgreSQL before the Spring Boot container boots.


28. **What is a `multi-container Pod` (Sidecar pattern)?**
* **Concept:** Co-located helper container extending the main app (logging, proxying, secret syncing) sharing Pod volumes and localhost without coupling codebases.
* **Example:** Pairing an API container with a Vault Agent or OpenTelemetry collector sidecar.


29. **What does `RollingUpdate` vs `Recreate` do in a `Deployment`?**
* **Concept:** `RollingUpdate` (default) swaps Pods incrementally with zero downtime; `Recreate` kills all old Pods before launching new ones (brief downtime).
* **Example:** Single-replica stateful Deployments mounting ReadWriteOnce EBS disks often use `Recreate` to avoid `Multi-Attach` errors.


30. **Explain `restartPolicy` (`Always`, `OnFailure`, `Never`).**
* **Concept:** Controls kubelet restart behavior when a container exits: `Always` (required for Deployments/StatefulSets/DaemonSets), `OnFailure` (Jobs), `Never` (Jobs keeping failed logs intact).
* **Example:** A flaky data-backfill `Job` sets `restartPolicy: Never` and `backoffLimit: 3` so logs stay inspectable.


31. **What is `imagePullPolicy` default for `:latest` vs pinned version tags?**
* **Concept:** `:latest` (or untagged) defaults to `Always` (checks registry digest every boot); explicit tags (`1.4.2`) default to `IfNotPresent` (uses cached node layers).
* **Example:** Overwriting mutable tag `v1.0` causes node version drift—use immutable Git SHA tags in CI/CD.


32. **What is a `Job` `completions` vs `parallelism` vs `backoffLimit`?**
* **Concept:** `completions` = total successful runs needed; `parallelism` = max simultaneous Pods; `backoffLimit` = max retries before marking the Job failed.
* **Example:** Processing 10 shards with `completions: 10, parallelism: 3` runs 3 workers concurrently until all 10 finish.


33. **What `concurrencyPolicy` options exist on a `CronJob`?**
* **Concept:** `Allow` (default—overlaps allowed), `Forbid` (skips next trigger while current runs), `Replace` (cancels running Job and starts the new one).
* **Example:** Nightly billing reconciliation sets `concurrencyPolicy: Forbid` to prevent duplicate ledger processing.


34. **What is a `Node` `allocatable` vs `capacity`?**
* **Concept:** `capacity` is raw hardware CPU/RAM; `allocatable` subtracts `kube-reserved`, `system-reserved`, and eviction thresholds—actual room available to schedule Pods.
* **Example:** A 16GiB RAM node typically exposes ~14.5GiB `allocatable` to protect kubelet and OS daemons from OOM.


35. **What is `revisionHistoryLimit` on a Deployment?**
* **Concept:** Number of old ReplicaSets kept for rollback (`kubectl rollout undo`), defaulting to `10`.
* **Example:** Keeping `revisionHistoryLimit: 5` preserves rollback safety without accumulating stale ReplicaSet metadata.



## C. Services, ConfigMaps, Secrets & Namespaces (Q36–Q50)

36. **Why do you need a Kubernetes `Service`?**
* **Concept:** Pod IPs are ephemeral and change on restarts/scaling; a `Service` provides a stable virtual IP, internal DNS name, and L4 load balancing across matching Pods.
* **Example:** `orders-api` calls `http://payments-svc:8080` instead of tracking shifting Pod IPs.


37. **Compare `ClusterIP`, `NodePort`, `LoadBalancer`, and `ExternalName`.**
* **Concept:** `ClusterIP` (internal virtual IP, default), `NodePort` (static port `30000–32767` on all nodes), `LoadBalancer` (provisions cloud LB), `ExternalName` (DNS `CNAME` to external host).
* **Example:** Databases use `ClusterIP`; Ingress Controller itself uses `LoadBalancer`; microservices sit behind `ClusterIP`.


38. **What is a `Service` `port` vs `targetPort` vs `nodePort`?**
* **Concept:** `port` is the Service's internal exposed port; `targetPort` is the container port receiving traffic inside the Pod; `nodePort` is the external host port (`30000–32767`).
* **Example:** Calling `orders-svc:80` forwards internally to Spring Boot listening on `targetPort: 8080`.


39. **How does Kubernetes internal DNS format work?**
* **Concept:** CoreDNS creates `<service>.<namespace>.svc.cluster.local` for Services (plus `<service>` within the same namespace).
* **Example:** From `ns: checkout`, calling `payments-svc.billing.svc.cluster.local` crosses namespaces cleanly.


40. **What is a `Headless Service` (`clusterIP: None`)?**
* **Concept:** Skips virtual IP allocation and returns raw Pod IP `A` records directly via DNS—critical for clustered apps discovering specific peers.
* **Example:** Kafka brokers resolve `kafka-0.kafka-headless` and `kafka-1.kafka-headless` directly.


41. **What is the difference between a `ConfigMap` and a `Secret`?**
* **Concept:** `ConfigMap` holds non-sensitive key-value configs/files; `Secret` holds credentials/TLS keys encoded in **base64** (not encrypted by default unless KMS/etcd encryption is enabled!).
* **Example:** Store `SPRING_PROFILES_ACTIVE=prod` in ConfigMap; DB passwords/TLS certs in Secret (synced from Secrets Manager/Key Vault).


42. **How do you inject `ConfigMaps` and `Secrets` into a Pod?**
* **Concept:** Either as environment variables (`env`/`envFrom`) or mounted files (`volumes` + `volumeMounts`). Env vars require Pod restarts on change; mounted files (without `subPath`) refresh automatically.
* **Example:** Spring Boot reads `application.yml` mounted from a ConfigMap volume at `/config/application.yml`.


43. **What are common Kubernetes `Secret` types?**
* **Concept:** `Opaque` (generic key-values), `kubernetes.io/tls` (`tls.crt` + `tls.key`), `kubernetes.io/dockerconfigjson` (private registry pull creds), `kubernetes.io/basic-auth`, `kubernetes.io/ssh-auth`.
* **Example:** `kubectl create secret tls api-tls --cert=tls.crt --key=tls.key` stores certificates for Ingress/Gateway termination.


44. **What is a `ServiceAccount`?**
* **Concept:** In-cluster identity assigned to Pods (unlike human `Users`/`Groups`) used for authenticating to `kube-apiserver` or federating to cloud IAM (IRSA/Pod Identity/Workload Identity).
* **Example:** Dedicated `sa-orders` lets only `orders-api` read its DB secret, rather than sharing the `default` ServiceAccount.


45. **How does `Ingress` differ from a `LoadBalancer` Service?**
* **Concept:** `LoadBalancer` creates one L4 cloud LB per Service (costly at scale). `Ingress` is an L7 HTTP/HTTPS routing spec letting one Ingress Controller/cloud LB route 20+ microservices by host/path and TLS.
* **Example:** Routing `[api.company.com/orders](https://api.company.com/orders)` and `/payments` through a single shared AWS ALB or Azure App Gateway.


46. **What is a `Service` `selector` mismatch symptom?**
* **Concept:** `kubectl get endpoints <svc>` (or `endpointslices`) returns `<none>`, causing immediate `503`/connection refused even when Pods are `Running 1/1`.
* **Example:** Service selects `app: order-service` while Pod label has `app: orders-service`—zero backend targets populate.


47. **What is a `ResourceQuota` vs a `LimitRange`?**
* **Concept:** `ResourceQuota` caps *total* namespace consumption (CPU, RAM, Pods, PVCs); `LimitRange` injects *default* per-container requests/limits and enforces min/max boundaries.
* **Example:** Setting a `LimitRange` prevents devs from accidentally scheduling unbounded `BestEffort` containers into namespaces holding a `ResourceQuota`.


48. **What is a `PersistentVolume` (PV) vs `PersistentVolumeClaim` (PVC)?**
* **Concept:** `PV` is the cluster-scoped underlying storage resource; `PVC` is a namespace-scoped request binding a Pod to matching storage capacity and access mode.
* **Example:** App team requests `20Gi RWO` via PVC without needing raw AWS EBS volume IDs.


49. **What is a `StorageClass`?**
* **Concept:** Defines cloud CSI provisioner, disk tier, encryption, and reclaim policy for **dynamic provisioning** of PVs automatically when PVCs are created.
* **Example:** Setting `storageClassName: gp3-encrypted` creates KMS-encrypted AWS EBS `gp3` volumes automatically.


50. **What is `emptyDir`?**
* **Concept:** Ephemeral scratch volume created when a Pod starts and deleted when the Pod disappears; containers inside the same Pod share it.
* **Example:** Spring Boot writes temporary upload files to `/tmp` backed by `emptyDir` while keeping the root filesystem read-only.



## D. Essential `kubectl`, Containers & Cloud Mapping (Q51–Q60)

51. **What are the top `kubectl` commands every engineer uses first in an outage?**
* **Concept:** `get pods -o wide`, `describe pod` (Events/Exit Code), `logs --previous` (crashed container), `top pods/nodes` (live usage), `get events --sort-by='.lastTimestamp'`, `exec`/`debug`.
* **Example:** `kubectl logs orders-7d9f --previous -n prod` reveals the exact Java exception before the container crashed.


52. **Explain `kubectl apply` vs `kubectl create` vs `kubectl replace`.**
* **Concept:** `create` fails if the object already exists (imperative); `replace` overwrites the full object; `apply` performs declarative three-way merges (or Server-Side Apply) idempotently.
* **Example:** CI pipelines rely on `kubectl apply` so re-running manifests updates changed fields without failing on existing objects.


53. **What is the difference between `kubectl exec` and `kubectl debug`?**
* **Concept:** `exec` runs a command inside an existing container (fails if distroless/no shell or crashing). `debug` injects an **ephemeral container** (e.g., `busybox`/`nicolaka/netshoot`) sharing the target Pod's network/process namespace.
* **Example:** Troubleshooting DNS/curl inside a distroless Java image using `kubectl debug -it <pod> --image=netshoot`.


54. **Explain `kubectl port-forward` vs `kubectl proxy`.**
* **Concept:** `port-forward` tunnels one local TCP port directly to a specific Pod/Service; `proxy` opens a local HTTP gateway straight to `kube-apiserver` using your kubeconfig auth.
* **Example:** Checking an unexposed Prometheus endpoint locally via `kubectl port-forward svc/prom 9090:9090`.


55. **Explain `kubectl cordon`, `drain`, and `uncordon`.**
* **Concept:** `cordon` marks node unschedulable (keeps existing Pods); `drain` cordons + safely evicts Pods respecting PDBs (ignoring DaemonSets with `--ignore-daemonsets`); `uncordon` returns node to service.
* **Example:** Used sequentially during worker node OS patching or kernel upgrades.


56. **How do `Docker` `namespaces` and `cgroups` map to Kubernetes containers?**
* **Concept:** Linux **namespaces** isolate visibility (`pid`, `net`, `mnt`, `ipc`, `uts`); **cgroups v2** meter and enforce CPU/RAM limits. Kubernetes automates both across multi-host fleets via CRI.
* **Example:** Exceeding Kubernetes `resources.limits.memory` triggers a Linux cgroup OOMKill inside that container namespace.


57. **Why use multi-stage Docker builds for Kubernetes images?**
* **Concept:** Separates build SDKs/compilers (Maven/JDK/Node) from the slim runtime stage (JRE/distroless/Nginx), shrinking pull times and trimming attack surface/CVEs.
* **Example:** Dropping a Spring Boot image from `~800MB` (Maven+JDK) down to `~180MB` (Eclipse Temurin JRE Alpine) speeds Pod scale-outs.


58. **How does `CMD` vs `ENTRYPOINT` behave when overridden by Kubernetes `command` and `args`?**
* **Concept:** Kubernetes `spec.containers[].command` overrides Docker **`ENTRYPOINT`**, and Kubernetes **`args`** overrides Docker **`CMD`**.
* **Example:** Passing `args: ["--spring.profiles.active=staging"]` appends flags to the container's Java entrypoint without rebuilding the image.


59. **How does Red Hat OpenShift map to Amazon EKS and Azure AKS?**
* **Concept:** Core Kubernetes workloads, RBAC, probes, and `kubectl`/`oc` workflows are nearly identical; surrounding wrappers differ: Projects→Namespaces, Routes→Ingress/Gateway (ALB/NGINX/AGIC), Quay→ECR/ACR, SCCs+ServiceAccounts→IRSA/Pod Identity (EKS) or Workload Identity (AKS), MachineSets→Managed Node Groups/System & User Node Pools.
* **Example:** Migrating OpenShift Deployments onto EKS or AKS mostly translates Route annotations, registry paths, and cloud IAM bindings.


60. **What is `--dry-run=client` vs `--dry-run=server` vs `kubectl diff`?**
* **Concept:** `client` checks YAML locally; `server` sends the object through API server auth, RBAC, admission webhooks, and validation *without* saving to `etcd`; `diff` previews exact live cluster deltas.
* **Example:** Running `kubectl apply --dry-run=server` in PR CI catches Kyverno/PSA violations prior to merge.



---

# Tier 2: Intermediate Production Operations (Q61–Q135)

## E. Probes, Resource Management & Spring Boot / JVM Tuning (Q61–Q75)

61. **Compare `startupProbe`, `readinessProbe`, and `livenessProbe`.**
* **Concept:** `startupProbe` disables liveness/readiness until slow boot finishes; `readinessProbe` adds/removes Pod IP from Service `EndpointSlices`; `livenessProbe` restarts hung containers.
* **Example:** Setting `startupProbe` (`failureThreshold: 30, periodSeconds: 5`) gives a Spring Boot app up to 150s to initialize safely.


62. **Why should a `livenessProbe` NOT check external dependencies like PostgreSQL?**
* **Concept:** A brief DB blip causes Kubernetes to kill and restart *every* healthy Pod simultaneously, triggering a cascading cold-start storm. Check DB health strictly in `readinessProbe`.
* **Example:** Point `livenessProbe` to `/actuator/health/liveness` (JVM state) and `readinessProbe` to `/actuator/health/readiness` (DB/downstream).


63. **Explain probe parameters: `initialDelaySeconds`, `periodSeconds`, `timeoutSeconds`, `failureThreshold`, `successThreshold`.**
* **Concept:** Wait before first check, check interval, HTTP timeout, consecutive fails to trigger action, consecutive passes to recover.
* **Example:** `timeoutSeconds: 1` default often falsely fails busy JVM GC pauses—bump to `3–5s` under heavy load.


64. **What are `resources.requests` vs `resources.limits` (CPU vs Memory)?**
* **Concept:** `requests` drives scheduler placement and HPA baseline. CPU is **compressible** (exceeding limits = CFS throttling/latency); Memory is **incompressible** (exceeding limits = `OOMKilled`, Exit Code `137`).
* **Example:** Tight CPU limits on bursty Spring Boot APIs create p99 stalls; overly tight memory limits kill Pods mid-request.


65. **Explain QoS classes (`Guaranteed`, `Burstable`, `BestEffort`) and eviction order.**
* **Concept:** `Guaranteed` (all containers have CPU & RAM `requests == limits`), `Burstable` (at least one request/limit, unequal), `BestEffort` (none). Under node `MemoryPressure`, kubelet evicts `BestEffort` → `Burstable` → `Guaranteed`.
* **Example:** Tier-1 payment APIs use `Guaranteed` so disposable batch jobs get evicted first under memory pressure.


66. **Why does a Java/Spring Boot Pod get `OOMKilled` (Exit Code 137) even when `-Xmx` is smaller than `limits.memory`?**
* **Concept:** Total container RSS includes Heap + Metaspace + Thread Stacks + Code Cache + Direct ByteBuffers + GC/native overhead. Pushing combined RSS over the cgroup ceiling triggers OOMKill.
* **Example:** Set `JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=70.0"` on a `2Gi` Pod limit to reserve ~30% off-heap headroom.


67. **Why do multi-container Pods accidentally downgrade from `Guaranteed` to `Burstable`?**
* **Concept:** QoS evaluates *every* container in the Pod; if the app sets `requests == limits` but a logging/mesh sidecar omits them or has `requests < limits`, the whole Pod becomes `Burstable`.
* **Example:** Always set matching requests/limits on Fluent Bit or Envoy sidecars for Tier-1 `Guaranteed` Pods.


68. **Why do some SRE teams omit `limits.cpu` while keeping strict `requests.cpu` and `limits.memory`?**
* **Concept:** Linux CFS quota throttling pauses threads when short bursts cross `limits.cpu` even if the node has idle cores—hurting p99 latency. Accurate `requests.cpu` protects fair share without throttling idle capacity.
* **Example:** Measure actual CFS throttling via `container_cpu_cfs_throttled_periods_total` before locking tight CPU limits.


69. **What happens step-by-step during graceful Pod termination?**
* **Concept:** Pod becomes `Terminating` → **concurrently**, Kubernetes removes Pod IP from `EndpointSlices`/LoadBalancers *and* runs `preStop` hook → sends `SIGTERM` → waits remaining `terminationGracePeriodSeconds` (default 30s) → sends `SIGKILL`.
* **Example:** Add `preStop: sleep 15` + Spring Boot `server.shutdown=graceful` + `terminationGracePeriodSeconds: 45` to eliminate rollout 502s.


70. **What is `maxSurge` and `maxUnavailable` on Deployment RollingUpdates?**
* **Concept:** `maxSurge` caps extra Pods created above desired during rollout; `maxUnavailable` caps Pods allowed unavailable simultaneously.
* **Example:** `maxSurge: 25%, maxUnavailable: 0` guarantees full serving capacity throughout production deploys.


71. **What does `minReadySeconds` catch during a rollout?**
* **Concept:** Forces a newly `Ready` Pod to stay healthy with zero crashes for N seconds before marking it `Available` and replacing the next old Pod.
* **Example:** `minReadySeconds: 30` catches apps that pass initial readiness yet crash 10 seconds later on cache warm-up.


72. **What is `progressDeadlineSeconds`?**
* **Concept:** Maximum seconds (default `600`) a Deployment waits for rollout progress before marking `ProgressDeadlineExceeded` (note: it does *not* auto-rollback).
* **Example:** Wire CI/CD or Argo CD notifications to alert or revert when `ProgressDeadlineExceeded` fires.


73. **What is the `Downward API`?**
* **Concept:** Exposes Pod/Node fields (`metadata.name`, `status.podIP`, `spec.nodeName`, resource limits) as env vars or files without querying `kube-apiserver`.
* **Example:** Injecting `POD_NAME` and `NODE_NAME` into Spring Boot MDC structured JSON logs for fast Dynatrace/Splunk correlation.


74. **Why might `enableServiceLinks: false` prevent subtle Spring Boot crashes?**
* **Concept:** By default, Kubernetes injects legacy `*_SERVICE_HOST`/`*_SERVICE_PORT` env vars for every Service in the namespace, slowing startup and colliding with framework config properties.
* **Example:** A Service named `REDIS` auto-injects `REDIS_PORT=tcp://10.0.x.x:6379`, crashing Spring Boot parsers expecting an integer port!


75. **How do you size `HikariCP` connection pools on autoscaling Spring Boot Pods?**
* **Concept:** Total DB connections = `maxReplicas × hikari.maximum-pool-size`. Unchecked HPA spikes can exhaust RDS `max_connections` immediately.
* **Example:** Cap `maximum-pool-size: 5–10` per Pod (at 30 Pods = 150–300 connections) or place **Amazon RDS Proxy** in front of PostgreSQL.



## F. Scheduling, Affinity, PDB & Autoscaling (Q76–Q90)

76. **Explain `nodeSelector` vs `Node Affinity`.**
* **Concept:** `nodeSelector` matches exact static key-values only. `Node Affinity` supports expressive operators (`In`, `NotIn`, `Exists`) with hard (`requiredDuringScheduling...`) and soft (`preferredDuringScheduling...`) rules.
* **Example:** Preferring Graviton (`arm64`) spot nodes via `preferred` affinity while allowing fallback to `amd64` nodes during capacity crunches.


77. **Explain `Taints` and `Tolerations` (`NoSchedule`, `PreferNoSchedule`, `NoExecute`).**
* **Concept:** Taints repel Pods lacking matching tolerations: `NoSchedule` blocks new Pods; `PreferNoSchedule` avoids softly; `NoExecute` blocks new Pods **and evicts** running non-tolerating Pods.
* **Example:** Taint AKS System or GPU node pools (`sku=gpu:NoSchedule`) so general web APIs never steal specialized hardware.


78. **Why pair `Taint/Toleration` WITH `Node Affinity` for dedicated node pools?**
* **Concept:** Tolerations only *permit* a Pod onto tainted nodes—they do *not* stop it from landing on regular untainted nodes! Affinity attracts it strictly onto the target pool.
* **Example:** GPU Pods need both the GPU toleration and `nodeAffinity` matching `node-pool: gpu`.


79. **Compare `Pod Anti-Affinity` vs `TopologySpreadConstraints`.**
* **Concept:** `podAntiAffinity` enforces strict yes/no exclusion (can deadlock scaling when nodes fill). `TopologySpreadConstraints` balances counts evenly across zones/nodes using `maxSkew`.
* **Example:** Spread 6 replicas across 3 AZs (`maxSkew: 1, topologyKey: topology.kubernetes.io/zone`) to keep 2 Pods per AZ safely.


80. **What is a `PodDisruptionBudget` (PDB) and what does it NOT protect against?**
* **Concept:** Bounds simultaneous *voluntary* disruptions (node drains, upgrades, Karpenter consolidation) via `minAvailable` or `maxUnavailable`. It does *not* stop crashes, OOMs, or hardware loss.
* **Example:** Setting `minAvailable: 1` on a 1-replica Pod blocks `kubectl drain` indefinitely—run >=2 replicas or use `maxUnavailable: 1`.


81. **How does `HorizontalPodAutoscaler` (HPA) calculate desired replicas?**
* **Concept:** Rounds up $\lceil \text{currentReplicas} \times (\text{currentMetric} / \text{targetMetric}) \rceil$ with a default 10% deadband tolerance and `behavior` stabilization windows.
* **Example:** `scaleDown.stabilizationWindowSeconds: 300` prevents flapping down immediately during a brief 20-second traffic lull.


82. **Why does `kubectl get hpa` show `<unknown>/70%`?**
* **Concept:** Usually either `metrics-server` is missing/unhealthy in `kube-system`, OR the target Deployment is missing `resources.requests.cpu` (HPA needs requests as the % denominator).
* **Example:** Verify with `kubectl top pods -n prod` and check `resources.requests.cpu` inside the Pod template.


83. **Compare `HPA`, `VPA`, and `KEDA`.**
* **Concept:** `HPA` scales replica counts; `VPA` right-sizes CPU/RAM requests/limits; `KEDA` drives HPA from external event sources (SQS depth, Kafka lag, cron, Prometheus) including scale-to-zero.
* **Example:** KEDA scales `order-consumer` Pods from `0 → 20` whenever Kafka consumer group lag crosses 1,000 messages.


84. **Why avoid running `HPA` and `VPA` (in Auto mode) on the exact same CPU metric?**
* **Concept:** Both react to the same spike simultaneously—HPA adds Pods while VPA inflates requests, causing oscillation and churn.
* **Example:** Run VPA in `Off` (recommendation) mode alongside CPU HPA, or scale HPA on RPS/queue lag.


85. **Compare `Cluster Autoscaler` vs `Karpenter` (and EKS Auto Mode).**
* **Concept:** `Cluster Autoscaler` scales fixed homogeneous cloud ASGs/VMSS (slower bin-packing). `Karpenter` provisions right-sized heterogeneous instances directly via EC2 Fleet APIs in seconds and consolidates idle nodes.
* **Example:** When memory-heavy Pods go `Pending`, Karpenter launches the exact cheapest Spot/On-Demand fit instead of matching rigid ASG groups.


86. **What are `PriorityClass` and Pod Preemption?**
* **Concept:** Higher numeric `value` lets critical Pods evict lower-priority Pods when cluster capacity runs out.
* **Example:** Tier-1 checkout (`value: 10000`) preempts dev/batch report Jobs (`value: 100`) during flash-sale shortages.


87. **What are `System` vs `User` Node Pools on Azure AKS?**
* **Concept:** `System` pools (`mode: System`) run critical cluster add-ons (CoreDNS, metrics-server, tunnel agents) and stay tainted `CriticalAddonsOnly=true:NoSchedule` in production; `User` pools run business workloads.
* **Example:** Isolating heavy Spring Boot batch spikes on `User` pools prevents starving CoreDNS on `System` nodes.


88. **What is `schedulingGates` (`PodSchedulingReadiness`)?**
* **Concept:** Holds a Pod out of active scheduler loops until external controllers remove the gate—avoiding wasted retries on interdependent batch/AI jobs.
* **Example:** Gang-scheduling ML workers clears gates simultaneously only after all required GPU quota/nodes exist.


89. **What is the `ImagePull` locality / scoring factor in `kube-scheduler`?**
* **Concept:** During Scoring, `kube-scheduler` slightly favors nodes that already cache the container image locally to reduce pull times.
* **Example:** Large ML inference Pods restart faster when rescheduled onto a warm node holding the cached image layers.


90. **How does `Node Lifecycle` handle an unreachable node (`node-monitor-grace-period`)?**
* **Concept:** Default node `Lease` renews every ~10s; missing for ~40s flips node to `Unknown`, and default `300s` eviction tolerations on `unreachable`/`not-ready` taints trigger Pod rescheduling.
* **Example:** Shortening eviction `tolerationSeconds` speeds recovery for stateless APIs, though overly short timers risk flapping during minor network blips.



## G. Networking, DNS, Ingress, Gateway API & NetworkPolicies (Q91–Q108)

91. **Compare `kube-proxy` modes: `iptables`, `ipvs`, `nftables`, and eBPF (`Cilium`).**
* **Concept:** `iptables` uses linear lists ($O(n)$). **`ipvs` mode was deprecated in Kubernetes v1.35**; **`nftables`** is the recommended Linux `kube-proxy` backend. eBPF replaces `kube-proxy` entirely in kernel space.
* **Example:** Clusters planning upgrades beyond v1.35 should migrate off `ipvs` to `nftables` or kube-proxy-less Cilium.


92. **Why did `EndpointSlices` replace legacy `Endpoints`?**
* **Concept:** Legacy `Endpoints` crammed all Pod IPs into one giant object re-broadcast on every churn event. `EndpointSlices` shard into ~100 endpoints per slice and support dual-stack + topology hints.
* **Example:** Rolling out a 1,000-Pod service cuts API server watch traffic dramatically compared to legacy `Endpoints`.


93. **Compare Overlay CNI (`VXLAN`) vs Underlay / VPC-Native CNI (`AWS VPC CNI`, `Azure CNI`).**
* **Concept:** Overlay wraps pod packets inside node headers (saves VPC IPs, adds slight MTU/CPU overhead). VPC-native assigns routable VPC IPs straight to Pods (native SGs, ALB `ip` mode, zero encapsulation).
* **Example:** AWS EKS `alb.ingress.kubernetes.io/target-type: ip` requires VPC CNI pod ENI IPs so ALBs hit Pods directly.


94. **Compare `Azure CNI` vs `Azure CNI Overlay` vs legacy `Kubenet` on AKS.**
* **Concept:** `Kubenet` (deprecated/legacy UDR-based) saves IPs via route tables. Classic `Azure CNI` pulls VNet IPs per Pod (exhausts small subnets). `Azure CNI Overlay` gives Pods a private overlay CIDR (massive scale!) while nodes stay on VNet IPs.
* **Example:** Clusters running thousands of short-lived Pods on AKS prefer `Azure CNI Overlay` to avoid subnet IP exhaustion.


95. **What is the Kubernetes `ndots:5` DNS timeout trap?**
* **Concept:** Default `/etc/resolv.conf` forces domains with <5 dots (`api.stripe.com`) through 4 cluster search domains × A/AAAA lookups—amplifying CoreDNS traffic and triggering Linux UDP `conntrack` SNAT races (5s stalls).
* **Example:** Deploy **NodeLocal DNSCache**, lower `ndots: 2` in `dnsConfig`, or append a trailing dot on external URLs.


96. **How does `NodeLocal DNSCache` fix intermittent 5-second DNS spikes?**
* **Concept:** Runs a node-local DNS caching DaemonSet (`169.254.20.10`) upgrading upstream CoreDNS lookups to **TCP** and answering repeat queries locally in sub-millisecond time.
* **Example:** Eliminates sporadic 5s timeouts inside busy Spring Boot clusters calling external SaaS endpoints.


97. **What happened to community `kubernetes/ingress-nginx` in 2026?**
* **Concept:** Best-effort maintenance ended in **March 2026**—no further releases, bug fixes, or security patches. (Note: F5/NGINX's separate commercial/maintained `nginxinc/kubernetes-ingress` and the `Ingress` API itself continue.)
* **Example:** Plan migrations off retired `kubernetes/ingress-nginx` toward **Gateway API** controllers (NGINX Gateway Fabric, Envoy/`kgateway`, Traefik, or cloud-native ALB/App Gateway).


98. **Compare `Ingress` vs `Gateway API` (v1.5 / v1.6).**
* **Concept:** `Ingress` mixes infra/TLS/routes inside vendor-specific annotations. **Gateway API** splits roles: `GatewayClass` (infra), `Gateway` / `ListenerSet` (ops—Standard in v1.5), and `HTTPRoute`/`GRPCRoute`/`TLSRoute` (v1.5) + `TCPRoute`/`UDPRoute` (Standard in v1.6) owned by app teams.
* **Example:** Native `HTTPRoute` CORS filters (Standard in v1.5) and traffic weights (`90/10`) replace custom NGINX annotations.


99. **What is `ReferenceGrant` in Gateway API (Standard in v1.5)?**
* **Concept:** Explicit opt-in policy letting a Route in `team-a` reference a `Service` or TLS `Secret` sitting in `platform-ns` safely across namespace boundaries.
* **Example:** Prevents rogue tenants from pointing Routes at another team's private backend Service without consent.


100. **Explain `AWS Load Balancer Controller` `target-type: ip` vs `instance` and `group.name`.**
* **Concept:** `ip` mode registers Pod ENI IPs directly (skips `NodePort`/`kube-proxy` hop); `instance` routes via NodePort. Sharing `alb.ingress.kubernetes.io/group.name` consolidates multiple `Ingress` manifests onto one cost-efficient ALB.
* **Example:** Assign unique `group.order` values across teams sharing an External ALB so path rules never collide.


101. **Explain `externalTrafficPolicy: Cluster` vs `Local`.**
* **Concept:** `Cluster` (default) SNATs across any node (masks client IP, adds hop). `Local` keeps packets on the receiving node—preserving real client source IP and requiring LB health checks on `healthCheckNodePort`.
* **Example:** WAF/audit APIs needing exact end-user IPs behind an NLB set `externalTrafficPolicy: Local`.


102. **What does `internalTrafficPolicy: Local` do?**
* **Concept:** Restricts internal `ClusterIP` calls to healthy endpoints on the *same* worker node (fails if no local Pod exists).
* **Example:** Sending app telemetry straight to the node-local OpenTelemetry DaemonSet collector without cross-node egress.


103. **How do `NetworkPolicies` work and what is the #1 silent trap?**
* **Concept:** Namespaced L3/L4 allow-only firewall rules selecting Pods by labels. **Trap:** Without a policy-enforcing CNI (e.g., Calico, Cilium, VPC CNI NP Agent), YAML applies cleanly yet enforces *zero* blocking!
* **Example:** Test actual connectivity via `nc -zv` from a debug Pod to prove isolation really works.


104. **What breaks immediately when you apply a Default-Deny Egress `NetworkPolicy`?**
* **Concept:** Forgetting to allow **UDP/TCP port 53 to CoreDNS** (`kube-system`, `k8s-app: kube-dns`) breaks all internal and external DNS resolution instantly!
* **Example:** Pair every default-deny egress policy with an explicit DNS allow rule on port `53`.


105. **What is the subtle YAML `-` (OR vs AND) trap in `NetworkPolicy`?**
* **Concept:** Putting `namespaceSelector` and `podSelector` as separate list items (with `-` before each) means **OR**; omitting `-` combines them inside one item as **AND**.
* **Example:** Accidentally adding `-` lets *every* Pod in `ns: prod` hit PostgreSQL instead of only `app: billing` inside `ns: prod`!


106. **What is `Topology Aware Routing`?**
* **Concept:** Uses `EndpointSlice` zone hints so `kube-proxy`/CNI prefers same-AZ backend Pods, cutting latency and cloud cross-AZ data transfer fees (falls back gracefully if AZs skew heavily).
* **Example:** Keeping chatty EKS microservice calls inside AZ-A trims AWS inter-AZ transfer costs.


107. **How do `external-dns` and `cert-manager` automate edge plumbing?**
* **Concept:** `external-dns` syncs `Ingress`/`HTTPRoute` hostnames into Route 53/Azure DNS; `cert-manager` automates ACME (HTTP-01 / DNS-01) or internal CA TLS Secret issuance and renewal.
* **Example:** Wildcard `*.staging.company.com` certs renew silently via Route 53 DNS-01 solver using IRSA/Pod Identity.


108. **Why do `hostNetwork: true` Pods fail resolving `.svc.cluster.local`?**
* **Concept:** `hostNetwork: true` defaults `dnsPolicy` to `Default` (node OS DNS) rather than `ClusterFirst`. Set **`dnsPolicy: ClusterFirstWithHostNet`** explicitly.
* **Example:** A host-networked Prometheus/Vector agent resolving `loki.monitoring.svc` needs `ClusterFirstWithHostNet`.



## H. Storage, StatefulSets, Helm & Argo CD / GitOps (Q109–Q125)

109. **Compare `ReadWriteOnce` (RWO), `ReadOnlyMany` (ROX), `ReadWriteMany` (RWX), and `ReadWriteOncePod` (RWOP).**
* **Concept:** RWO (single *node*, block disks like EBS/Azure Disk), ROX (many nodes read-only), RWX (many nodes R/W, NFS/EFS/Azure Files), RWOP (strictly one *Pod* cluster-wide).
* **Example:** Shared uploads across 10 Pods need RWX (EFS CSI); a singleton DB writer uses RWOP to stop dual-mount corruption.


110. **Why set `volumeBindingMode: WaitForFirstConsumer` on multi-AZ `StorageClass`es?**
* **Concept:** Delays cloud disk provisioning until `kube-scheduler` chooses the Pod's exact node and AZ—eliminating `volume node affinity conflict` deadlocks caused by `Immediate` mode picking the wrong AZ.
* **Example:** Essential on AWS EBS and Azure Disk StorageClasses across 3-AZ clusters.


111. **What is `Reclaim Policy: Retain` vs `Delete`?**
* **Concept:** `Delete` removes the underlying cloud disk when the PVC is deleted (risky for Prod data!). `Retain` keeps the PV and disk intact in `Released` state for recovery.
* **Example:** Production StatefulSet StorageClasses typically use `reclaimPolicy: Retain`.


112. **What causes `Multi-Attach error for volume` during a `Deployment` rollout?**
* **Concept:** With default `maxSurge: 1`, the new Pod starts on Node B while the old Pod still holds the RWO EBS volume on Node A. Fix using `strategy: Recreate` (1-replica Deployment) or `StatefulSet`/RWX storage.
* **Example:** Classic deadlock running a single-replica Jenkins controller on EKS with EBS RWO.


113. **Why does mounting a `ConfigMap`/`Secret` via `subPath` disable automatic updates?**
* **Concept:** Regular directory mounts swap symlinks atomically (~60s refresh); `subPath` binds directly to the inode, freezing file contents until Pod restart.
* **Example:** Avoid `subPath` for rotating TLS certs; mount the whole directory instead.


114. **How does `fsGroupChangePolicy: OnRootMismatch` speed up slow StatefulSet startups?**
* **Concept:** Skips recursive `chown` across millions of existing files on mount if the root directory group already matches—cutting mount times from minutes down to seconds.
* **Example:** Essential on large Elasticsearch/Prometheus data PVCs.


115. **What is a `Headless Service` + `volumeClaimTemplates` in a `StatefulSet`?**
* **Concept:** Gives each ordinal Pod (`app-0`, `app-1`) predictable DNS and its own dedicated persistent disk (`data-app-0`, `data-app-1`) that survives restarts and stays retained on scale-down.
* **Example:** Kafka broker `kafka-2` always remounts its exact log segment PVC after node replacement.


116. **Why does a deleted PVC sit stuck in `Terminating` forever?**
* **Concept:** Protected by the `kubernetes.io/pvc-protection` finalizer until zero Pods (including completed/failed ones) still reference it.
* **Example:** Delete the orphaned failed `Job` Pod holding the PVC reference to finish cleanup.


117. **Explain `Helm` chart structure (`Chart.yaml`, `values.yaml`, `templates/`, `charts/`).**
* **Concept:** `Chart.yaml` holds metadata/version/dependencies; `values.yaml` holds default variables overridden per env (`-f values-prod.yaml`); `templates/` holds Go-templated K8s manifests; `charts/` stores subcharts.
* **Example:** Promote one versioned Helm chart across Dev/QA/Prod changing only environment values files.


118. **What changed in **Helm v4** (and when does Helm v3 reach EOL)?**
* **Concept:** Released Nov 2025: optional WebAssembly plugin runtime, `kstatus` readiness tracking, **Server-Side Apply** default for new releases, multi-document values files, flag renames (`--atomic`→`--rollback-on-failure`, `--force`→`--force-replace`), post-renderers as plugins, and domain-only `helm registry login`. **Helm v3 security fixes end February 10, 2027** (extended from Nov 2026).
* **Example:** Audit CI/CD pipelines for renamed `--rollback-on-failure` flags and upgrade before the Feb 2027 EOL deadline.


119. **Compare `Helm` vs `Kustomize`.**
* **Concept:** Helm offers versioned releases, Go templating, hooks, rollbacks, and OCI packaging (great for third-party + reusable app charts). Kustomize overlays clean, template-free YAML via patches (great for simple env diffs).
* **Example:** Install platform add-ons via Helm and patch small environment differences via Kustomize or Argo CD values files.


120. **How do you roll out ConfigMap changes automatically with Helm (`checksum/config`) or Kustomize?**
* **Concept:** Inject `checksum/config: {{ sha256 }}` into `PodTemplateSpec` annotations in Helm (or rely on Kustomize `configMapGenerator` hash suffixes) so changed configs alter the Pod hash and trigger rolling restarts.
* **Example:** Updating `DB_POOL_SIZE` restarts Pods automatically without manual `kubectl rollout restart`.


121. **How do `Helm` lifecycle hooks (`pre-upgrade`, `post-install`) work?**
* **Concept:** Run Kubernetes `Job` manifests ordered by `helm.sh/hook-weight`, cleaned up via `helm.sh/hook-delete-policy`.
* **Example:** Running a backward-compatible Flyway DB migration Job before swapping Spring Boot replicas.


122. **Explain Pull-based GitOps (**Argo CD**) vs Push-based CI (`kubectl apply`).**
* **Concept:** Push CI stores broad cluster-admin kubeconfigs in Jenkins/GitHub Actions and ignores drift. Pull GitOps places Argo CD inside the cluster—CI updates Git only, and Argo CD continuously reconciles cluster state toward Git.
* **Example:** Even if a CI plugin is compromised, attackers don't gain live `prod-eks` cluster-admin tokens.


123. **Explain Argo CD's `Auto-Sync`, `Self-Heal`, and `Prune` (and the `Prune` trap).**
* **Concept:** `Auto-Sync` applies Git commits; `Self-Heal` reverts manual live edits; `Prune` deletes live objects removed from Git. **Trap:** refactoring paths/deleting a PVC manifest wipes live resources if `Prune=false` isn't annotated!
* **Example:** Annotate critical PVCs/Namespaces with `argocd.argoproj.io/sync-options: Prune=false`.


124. **Why shouldn't you run `kubectl rollout undo` under Argo CD `Self-Heal`?**
* **Concept:** Self-Heal detects live cluster state diverges from Git and immediately re-applies the broken revision. Roll back cleanly using **`git revert`**.
* **Example:** Preserves single-source-of-truth Git audit trails during P1 recovery.


125. **How do you stop Argo CD from fighting HPA over `spec.replicas`?**
* **Concept:** Omit `replicas` from the Deployment template or configure `ignoreDifferences` on `/spec/replicas` alongside `RespectIgnoreDifferences=true` in `syncOptions`.
* **Example:** Lets HPA scale freely from `3 → 15` without Argo CD marking the app `OutOfSync`.



## I. Day-2 Troubleshooting & Observability (Q126–Q135)

126. **Triage playbook: Pod stuck in `CrashLoopBackOff`.**
* **Concept:** Not a root cause itself—exponential backoff (10s → 5m) after crashes. Run `describe pod` (check `Last State` / Exit Code), `logs --previous` (stack trace), inspect ConfigMaps/Secrets, and fix/roll back.
* **Example:** Finding `BeanCreationException: Could not resolve DB_PASSWORD` in `--previous` logs points straight to a missing Secret key.


127. **Triage playbook: Pod killed with `OOMKilled` (`Exit Code 137`).**
* **Concept:** Linux OOM killer sent `SIGKILL` (`128 + 9 = 137`) after crossing `limits.memory`. Check `describe pod`, memory trend graphs in Prometheus/Dynatrace, and tune limits + JVM heap (`-XX:MaxRAMPercentage=70–75`).
* **Example:** Check for native/off-heap leaks in Netty buffers or thread pools if heap graphs stay flat while RSS climbs.


128. **Triage playbook: Pod stuck in `Pending`.**
* **Concept:** Logs are empty—always check `describe pod` `FailedScheduling` events first: (1) CPU/RAM `requests` exceeding node allocatable, (2) unbound PVC/AZ mismatch, (3) untolerated taint, (4) affinity mismatch, (5) IP exhaustion/ResourceQuota.
* **Example:** `kubectl top` shows 25% actual CPU, yet `describe node` shows 96% **requested**—the classic scheduler trap!


129. **Triage playbook: Pod stuck in `ImagePullBackOff` / `ErrImagePull`.**
* **Concept:** Check `describe pod` event message: typo in image tag, missing registry IAM/ACR attach/`imagePullSecrets`, Docker Hub `429` rate limit, missing VPC endpoints/NAT GW, or CPU arch mismatch (`exec format error`).
* **Example:** ECR Pull-Through Cache resolves public Docker Hub `429` throttling during node scale-outs.


130. **Triage playbook: `503 Service Unavailable` behind an AWS ALB or NGINX Ingress.**
* **Concept:** Trace top-down: ALB Target Group health → `kubectl get endpoints <svc>` (empty = selector mismatch or failing readiness `0/1`) → `describe pod` / `logs --previous` → Node SG allowing ALB port + health check path (`/actuator/health/readiness` permitted past Spring Security!).
* **Example:** Health check hitting `/` (`404`) or JWT-protected `/actuator/health` (`401`) marks healthy Pods `Unhealthy`.


131. **Triage playbook: `502 Bad Gateway` vs `504 Gateway Timeout` from ALB/Ingress.**
* **Concept:** `502` = backend crashed, invalid HTTP, or closed idle keep-alive socket *before* ALB (`server.tomcat.keep-alive-timeout` < ALB 60s!). `504` = backend hung past proxy idle timeout or SG/NACL dropped return packet.
* **Example:** Raising Tomcat keep-alive timeout to `65s` (above ALB `60s`) usually cures intermittent 502 spikes.


132. **Explain `CreateContainerConfigError` vs `RunContainerError`.**
* **Concept:** `CreateContainerConfigError` occurs *before* container start (missing ConfigMap, Secret key, or env var reference). `RunContainerError` happens at runtime invocation (bad entrypoint binary, missing mount permission, SELinux/read-only path).
* **Example:** `kubectl describe externalsecret` uncovers an `AccessDenied` IRSA error blocking creation of `springboot-db-secret`.


133. **Decode common container exit codes: `0`, `1`, `126`, `127`, `137`, `143`.**
* **Concept:** `0` (clean exit), `1` (app error/exception), `126` (permission denied/not executable), `127` (command not found), `137` (`SIGKILL` / often `OOMKilled`), `143` (`SIGTERM` graceful stop/eviction).
* **Example:** `Exit Code 143` during rolling deploys is normal; `137` usually means `OOMKilled` or exceeded `terminationGracePeriodSeconds`.


134. **What are the Prometheus / Grafana 4 Golden Signals for Kubernetes workloads?**
* **Concept:** **Latency** (p95/p99 HTTP duration), **Traffic** (RPS), **Errors** (5xx ratio), **Saturation** (CPU throttling, memory vs limit %, queue lag, PVC free %)—backed by `kube-state-metrics` + `cAdvisor` + `node_exporter`.
* **Example:** Alert on p99 latency and 5xx SLO burn rate rather than noisy 30-second node CPU spikes.


135. **How do you cut observability/logging ingestion costs in large Kubernetes clusters?**
* **Concept:** Drop noisy `200 OK /healthz` access logs in Fluent Bit/Vector before shipping, bound label cardinality in Prometheus (never put `user_id`/`request_id` as metric labels!), enforce log retention policies, and emit OTel traces with tail/head sampling.
* **Example:** Dropping health-check log lines cuts Splunk/CloudWatch/ELK ingest volume by ~30–60% immediately.



---

# Tier 3: Advanced Senior DevOps & Platform Engineering (Q136–Q200)

## J. Internals, API Machinery & Modern K8s v1.35–v1.38 (Q136–Q155)

136. **Trace `kubectl apply -f deploy.yaml` internally through the control plane.**
* **Concept:** Client → `kube-apiserver` (AuthN → AuthZ → Mutating admission → Schema validation → Validating admission/CEL) → writes to `etcd` → Informers fire `kube-controller-manager` (Deployment → ReplicaSet → Pods) → `kube-scheduler` (Filter → Score → Bind) → `kubelet` (CRI pull/start + CNI + CSI) → `kube-proxy`/eBPF updates routes.
* **Example:** Admission rejection stops the request before `etcd` persists anything.


137. **Why does `etcd` require odd replica counts (3 or 5) and low disk fsync latency?**
* **Concept:** Raft quorum needs $\lfloor N/2 \rfloor + 1$ healthy members (4 tolerates only 1 failure, same as 3). Leader heartbeats and WAL writes rely on fast fsync (<10ms p99 on NVMe/SSD); slow disks trigger false leader elections and cluster stalls.
* **Example:** Watch `etcd_disk_wal_fsync_duration_seconds` and `etcd_server_leader_changes_seen_total` in Prometheus.


138. **What happens when `etcd` hits its storage quota (`NOSPACE` alarm)?**
* **Concept:** Default quota is ~2 GB (max recommended ~8 GB). Hitting it flips `etcd` read-only—no Pods, leases, or Secrets can write until compacted, defragmented (`etcdctl defrag`), and alarm disarmed.
* **Example:** Large unpruned Helm release Secrets or bloated CRD statuses often trigger `NOSPACE` alarms.


139. **How do SharedInformers, List-Watch, and `resourceVersion` protect `kube-apiserver`?**
* **Concept:** Controllers issue one `LIST`, stream incremental updates via HTTP/2 `WATCH` from that `resourceVersion` into local caches, and use optimistic concurrency (`409 Conflict` on stale writes) to prevent silent lost updates.
* **Example:** Operators never poll `kube-apiserver` inside tight reconciliation loops.


140. **How does **Resilient WatchCache Initialization** (Stable in v1.37) protect clusters?**
* **Concept:** Prevents API server startups/restarts from hammering `etcd` with uncached list/watch storms—safely rejecting excess requests with `HTTP 429` (`Retry-After`) while watchcache warms.
* **Example:** Custom Go/Python operators should honor `Retry-After` headers with exponential backoff.


141. **What is API Priority and Fairness (APF)?**
* **Concept:** `FlowSchema` + `PriorityLevelConfiguration` inside `kube-apiserver` queue and throttle requests per persona so runaway controllers cannot starve `node` heartbeat Leases or probes.
* **Example:** Leader-election Leases ride exempt/system priority lanes even during noisy Helm/Argo CD sync storms.


142. **Explain the Kubernetes Version Skew Policy.**
* **Concept:** `kube-apiserver` HA replicas differ by max ±1 minor; **`kubelet`** may trail up to **3 minor versions** behind `kube-apiserver` (never newer); controllers/scheduler up to 1 minor behind; `kubectl` within ±1 minor.
* **Example:** Allows staged control-plane upgrades ahead of rolling worker node pools across large fleets.


143. **What is the Kubernetes **release support window** right now (Dec 2026)?**
* **Concept:** Latest upstream release is **v1.38.0** (Dec 16, 2026; EOL Feb 28, 2028). Actively supported minors: **v1.35** (EOL Feb 2027), **v1.36** (EOL June 2027), **v1.37** (EOL Oct 2027), **v1.38**; **v1.34** hit upstream EOL Oct 27, 2026.
* **Example:** Upgrade clusters sitting on v1.34 or older promptly (or verify cloud Extended Support cost surcharges on EKS/AKS!).


144. **What are **Server-Side Apply (SSA)** and `managedFields`?**
* **Concept:** Moves merge/conflict ownership tracking from client annotations (`last-applied-configuration`, 256KB limit) into `kube-apiserver` per-field managers.
* **Example:** Terraform, HPA, and Helm v4 each manage disjoint fields on one Deployment cleanly without overwriting each other.


145. **What is a `Finalizer` vs an `OwnerReference`?**
* **Concept:** `OwnerReferences` trigger cascading garbage collection of child objects (Deployment → RS → Pod). `Finalizers` pause deletion until a controller cleans up external dependencies (e.g., AWS ALB/EBS).
* **Example:** Strip a stuck finalizer manually *only after* verifying the underlying cloud load balancer/disk is already deleted.


146. **Explain `ValidatingAdmissionPolicy` vs `MutatingAdmissionPolicy` (GA in v1.36).**
* **Concept:** Native CEL-based validation and **in-process mutation** (`MutatingAdmissionPolicy` GA in v1.36) run directly inside `kube-apiserver`—no external webhook TLS servers, network hops, or SPOF timeouts!
* **Example:** Automatically injecting default `requests`/`limits` or labels on Pods using CEL `ApplyConfiguration` natively instead of deploying a custom webhook.


147. **What are **Linux User Namespaces** (`hostUsers: false`, GA in v1.36)?**
* **Concept:** Maps container UID `0` (root) onto an unprivileged high UID range on the host node kernel (using ID-mapped mounts for `O(1)` volume ownership without slow recursive `chown`).
* **Example:** Legacy apps requiring UID `0` inside the container still land as unprivileged users on the host if compromised.


148. **What happens with `cgroup v1`, `containerd 1.x`, and `ipvs` when upgrading past v1.35?**
* **Concept:** Since v1.35, `failCgroupV1` defaults to `true` (requiring `cgroup v2` Linux hosts unless temporarily overridden with `failCgroupV1: false` still present in v1.38); **v1.35 was the final release supporting `containerd 1.x`** (`2.0+` required on v1.36+); `kube-proxy` `ipvs` was deprecated in v1.35 (`nftables` recommended).
* **Example:** Audit `kubelet_cri_losing_support`, cgroup v2 boot flags, and kube-proxy mode before upgrading worker AMIs.


149. **What is **In-Place Pod Resize** (GA in v1.35)?**
* **Concept:** Updates container CPU/RAM `requests`/`limits` on live Pods (`kubectl patch pod --subresource resize`) often without restarting containers—emitting `PodResizePending` / `PodResizeInProgress` conditions.
* **Example:** Temporarily boosting CPU during heavy JIT warmup and scaling down later without dropping active connections (note JVM heap flags still typically require restart for RAM changes).


150. **What is **HPA Scale-to-Zero** (`HPAScaleToZero`, Beta default in v1.37)?**
* **Concept:** Core HPA now accepts `minReplicas: 0` with `object`/`external` metrics (never CPU/RAM—no Pods exist to measure!), tracking `ScaledToZero=True` so automatic scale-down isn't confused with manual pause (`replicas: 0`).
* **Example:** Scaling idle Kafka/SQS batch consumers down to `0` natively without third-party add-ons (accepting cold-start queue wait).


151. **What is **Dynamic Resource Allocation (DRA)**?**
* **Concept:** Replaces rigid Device Plugins with PVC-like APIs (`DeviceClass`, `ResourceSlice`, `ResourceClaim`, `ResourceClaimTemplate`) for expressive GPU/FPGA scheduling, sharing, CEL filters, and prioritized fallback.
* **Example:** Requesting 1 high-memory GPU with automatic fallback to alternate accelerators in AI inference pools.


152. **What is **Manifest-Based Admission Control** (Beta in v1.37)?**
* **Concept:** Loads admission webhooks and CEL policies straight from static disk manifests (`staticManifestsDir` in `AdmissionConfiguration`) so policies apply from API server boot and protect API-stored admission rules even if `etcd` fails.
* **Example:** Guarding against privileged escalations or unauthorized webhook tampering at cluster bootstrap.


153. **What changed for `kubectl` WebSockets and `kuberc` in v1.38?**
* **Concept:** Opt-out WebSocket env vars (`KUBECTL_REMOTE_COMMAND_WEBSOCKETS`, `KUBECTL_PORT_FORWARD_WEBSOCKETS`) were removed (`kubectl` tries WebSockets first with SPDY fallback); `kuberc` (`kubectl.config.k8s.io/v1`) separates CLI prefs from kubeconfigs and drops deprecated `name` in favor of `command`.
* **Example:** Remove legacy SPDY env overrides from CI scripts before adopting v1.38 `kubectl`.


154. **What are `AdmissionWebhook` virtual resources exclusion changes (v1.37–v1.38)?**
* **Concept:** With `ExcludeAdmissionWebhookVirtualResources` enabled by default since v1.37, webhooks no longer receive virtual review requests (`TokenReview`, `SubjectAccessReview`, `SelfSubjectAccessReview`, etc.).
* **Example:** Prevents broken custom webhooks from deadlocking API authentication/authorization checks cluster-wide.


155. **What is an **Aggregated API Server** vs a **CRD**?**
* **Concept:** CRDs persist custom objects cleanly inside `etcd` with zero extra server. Aggregated API servers plug independent REST services behind `kube-apiserver` for non-`etcd`/ephemeral data.
* **Example:** `metrics-server` (`metrics.k8s.io/v1`) serves real-time memory/CPU straight from memory without hammering `etcd`.



## K. Advanced Networking, Service Mesh, Envoy & eBPF (Q156–Q167)

156. **How does `Cilium` eBPF datapath outperform legacy `iptables`?**
* **Concept:** Injects sandboxed programs directly into Linux kernel socket/driver hooks (`XDP` drops floods before `sk_buff` allocation), replacing $O(n)$ sequential rule traversal with $O(1)$ eBPF hash maps and native L7/DNS policies.
* **Example:** Clusters with 5,000+ Services avoid latency spikes and `kube-proxy` sync churn during rolling deploys.


157. **Compare Sidecar Service Mesh (Istio classic / Linkerd) vs **Ambient Mesh** (sidecarless Istio).**
* **Concept:** Sidecar injects Envoy into every Pod (RAM/CPU tax, pod restart on mesh upgrades). Ambient runs L4 mTLS inside a node-level `ztunnel` DaemonSet and L7 policy inside shared `waypoint` proxies—slashing overhead and decoupling Pod lifecycles.
* **Example:** Rolling mTLS across 500 Java Pods without doubling container count or sidecar memory budgets.


158. **How does Service Mesh `mTLS` authenticate Pod-to-Pod traffic?**
* **Concept:** Issues short-lived X.509 SPIFFE identities bound to Kubernetes ServiceAccounts, encrypting traffic and enforcing L7 `AuthorizationPolicy` per caller identity on both ends.
* **Example:** Blocking `frontend` from calling `POST /refund` on `payments-svc` even inside the same namespace.


159. **Why pick **Envoy Gateway** / Gateway API over custom NGINX Ingress setups?**
* **Concept:** Envoy Gateway implements standard Gateway API CRDs (`HTTPRoute`, `GRPCRoute`, `TLSRoute`, `TCPRoute`/`UDPRoute`) backed by battle-tested Envoy data plane—supporting canary traffic splits, rate limiting, ext-authz (OIDC/Keycloak), and multi-tenant `ListenerSets` without vendor lock-in.
* **Example:** Integrating Keycloak JWT validation centrally at Envoy Gateway `SecurityPolicy` before requests ever touch Spring Boot Pods.


160. **What is Gateway API `ListenerSet` (Standard in v1.5) and `TCPRoute`/`UDPRoute` (Standard in v1.6)?**
* **Concept:** `ListenerSet` lets separate teams attach independent TLS listeners to one parent Gateway without editing central infra YAML (lifting old 64-listener ceilings too!). `TCPRoute`/`UDPRoute` standardize L4 non-HTTP routing under `gateway.networking.k8s.io/v1`.
* **Example:** Routing Kafka/DB TLS passthrough (`TLSRoute`), DNS/VoIP (`UDPRoute`), and HTTP APIs (`HTTPRoute`) through one consistent API model.


161. **How do you implement FQDN/domain-based egress filtering in Kubernetes?**
* **Concept:** Core `NetworkPolicy` supports L3/L4 IPs/ports only—use **CiliumNetworkPolicy** (`toFQDNs`), a Service Mesh egress gateway, or an explicit Squid/Envoy egress proxy enforcing TLS SNI/HTTP domain allowlists.
* **Example:** Allowing `payments` Pods outbound access strictly to `api.stripe.com:443` while blocking arbitrary internet IPs.


162. **How does `conntrack` table exhaustion silently break healthy Kubernetes nodes?**
* **Concept:** Linux tracks active TCP/UDP tuples in `nf_conntrack`. Hitting `nf_conntrack_max` drops packets silently (`table full, dropping packet` in `dmesg`) despite normal CPU/RAM.
* **Example:** Short-lived HTTP clients without keep-alive pools exhaust conntrack; enable connection reuse and monitor `node_nf_conntrack_entries`.


163. **What is `AWS VPC CNI` Prefix Delegation and its subnet fragmentation trap?**
* **Concept:** Assigns `/28` (16-IP) prefixes per ENI slot instead of single secondary IPs, raising Pod density per node ~10x. **Trap:** requires contiguous `/28`-aligned free space (minimum `/26` subnet)—mixed ENIs fragment subnets and trigger `InsufficientCidrBlocks`.
* **Example:** Dedicate secondary CGNAT (`100.64.0.0/16`) subnets via Custom Networking strictly for EKS Pods when `/22` RFC1918 space runs tight.


164. **Explain **dual-stack IPv4/IPv6** clusters and why large platforms adopt them.**
* **Concept:** Assigns both IPv4 and IPv6 addresses to Pods/Services (`ipFamilyPolicy: RequireDualStack`/`PreferDualStack`), avoiding RFC1918 IPv4 exhaustion and reducing public IPv4 charges.
* **Example:** IPv6-native EKS subnets let clusters run 10,000+ ephemeral Pods effortlessly while reaching legacy IPv4 SaaS via NAT64/DNS64.


165. **Explain **L4 vs L7 Load Balancing** and API Gateway vs Ingress vs Load Balancer choice.**
* **Concept:** L4 NLB/Azure LB forwards TCP/UDP ultra-fast with static IPs; L7 ALB/Envoy/NGINX inspects HTTP paths, headers, TLS termination, and WAF; API Gateway adds developer portals, auth/OIDC, quotas, throttling, and API lifecycle governance.
* **Example:** Common enterprise chain: Route 53 → CloudFront/WAF → External ALB/Envoy Gateway (TLS + routing + rate limits) → ClusterIP → Spring Boot Pods.


166. **How do you implement **Zero-Downtime Blue/Green** or **Canary** shifting across clusters?**
* **Concept:** Use Route 53 Weighted Routing (or Azure Traffic Manager/Global Accelerator) splitting `1% → 10% → 50% → 100%` between old and new clusters with low DNS TTL (`60s`), shared JWT signing keys, and automated Prometheus rollback checks.
* **Example:** Migrating OpenShift workloads onto EKS cleanly while keeping the old cluster warm 48h for instant reversion.


167. **What causes **hairpinning** or cross-AZ latency blowups behind `Cluster` traffic policy?**
* **Concept:** External LB hits Node A → `kube-proxy` forwards to Pod on Node B in another AZ → extra hop + inter-AZ transfer fees! Mitigate with `target-type: ip` (AWS ALB), `externalTrafficPolicy: Local`, or `Topology Aware Routing`.
* **Example:** Combining AWS ALB `ip` mode + VPC CNI removes both `kube-proxy` hops and extra SNAT hops.



## L. Security, Multi-Tenancy (`vCluster`, OIDC/Keycloak), Supply Chain (Q168–Q182)

168. **Explain RBAC privilege escalation traps (`escalate`, `bind`, `impersonate`, `secrets`, `pods/exec`).**
* **Concept:** `escalate`/`bind`/`impersonate` allow minting `cluster-admin` rights. Similarly, granting `get secrets` or `create pods/exec` in Prod exposes live DB passwords and tokens immediately.
* **Example:** Default developer Prod roles grant read-only `pods`/`logs`/`events`/`deployments` *without* `secrets` or `pods/exec`.


169. **How does `ClusterRole` + `RoleBinding` vs `ClusterRoleBinding` isolate teams?**
* **Concept:** Binding a reusable `ClusterRole` (like built-in `edit`) via a namespaced `RoleBinding` restricts permissions strictly to that single namespace—never use `ClusterRoleBinding` for namespace-scoped app teams.
* **Example:** Use `ClusterRole` templates once and apply per-team `RoleBinding`s automatically via GitOps.


170. **How do you integrate **Keycloak / OIDC** authentication with Kubernetes API and apps?**
* **Concept:** Configure `kube-apiserver` (or cloud SSO / Teleport / Dex) with `--oidc-issuer-url`, `--oidc-client-id`, and group claims mapped directly to RBAC `RoleBinding`s—eliminating static client certificates and shared kubeconfigs. (For APIs, validate Keycloak JWTs at Envoy Gateway or Spring Security.)
* **Example:** Revoking an engineer's Keycloak group immediately strips cluster access cluster-wide with zero kubeconfig hunting.


171. **How do **Bound Projected ServiceAccount Tokens** + **IRSA / Pod Identity / Workload Identity** kill static secrets?**
* **Concept:** Short-lived, audience-bound JWTs auto-rotated by `kubelet` exchange via STS/Entra ID for temporary IAM credentials scoped strictly to `namespace:serviceAccountName`.
* **Example:** Set `automountServiceAccountToken: false` on Pods that never call Kubernetes APIs.


172. **Explain **Pod Security Admission (PSA)** profiles and rollout strategy.**
* **Concept:** Built-in replacement for PSPs: `privileged`, `baseline`, and `restricted` (non-root, drop `ALL` caps, `RuntimeDefault` seccomp, no escalation), configured via namespace labels (`warn`, `audit`, `enforce`).
* **Example:** Enable `warn=restricted` and `audit=restricted` first to catch incompatible charts before flipping `enforce=restricted`.


173. **What is the hardened `securityContext` baseline for production containers?**
* **Concept:** `runAsNonRoot: true`, explicit high UID (`10001`), `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true` (+ `emptyDir` for `/tmp`), `capabilities.drop: ["ALL"]`, `seccompProfile.type: RuntimeDefault`.
* **Example:** Stops post-RCE attackers from dropping binaries on root disks or executing `setuid` escalations.


174. **Compare `seccomp`, `AppArmor`, and `SELinux`.**
* **Concept:** `seccomp` filters allowed Linux syscalls (`RuntimeDefault`); `AppArmor` restricts file/socket paths per binary (Ubuntu/Debian); `SELinux` enforces mandatory access labels (RHEL/OpenShift).
* **Example:** OpenShift `restricted-v2` SCC combines SELinux labels + random high UIDs, requiring group-`0` writable dirs in custom images.


175. **How do you encrypt Kubernetes `Secrets` at rest inside `etcd`?**
* **Concept:** Base64 is encoding, not encryption. Enable `EncryptionConfiguration` using **`kms` v2** envelope encryption backed by AWS KMS, Azure Key Vault, or Vault, then rewrite existing Secrets so old values re-encrypt.
* **Example:** EKS enables KMS envelope encryption cleanly on cluster creation via Terraform `encryption_config`.


176. **Compare **External Secrets Operator (ESO)** vs **Secrets Store CSI Driver**.**
* **Concept:** ESO syncs AWS Secrets Manager/Key Vault/Vault secrets into native K8s `Secret` objects (easy env-var/Ingress TLS integration, though stored in `etcd`). CSI Driver mounts secrets directly as in-memory `tmpfs` (can stay completely out of `etcd`).
* **Example:** Use ESO for broad DX + KMS-encrypted `etcd`; use CSI tmpfs mounts for strict zero-`etcd` compliance mandates.


177. **Compare **Kyverno** vs **OPA Gatekeeper** vs native CEL policies.**
* **Concept:** Native `Validating`/`MutatingAdmissionPolicy` (CEL) runs zero-hop inside API server. **Kyverno** writes K8s-native YAML for validation, mutation, generation, and Cosign image verification. **OPA Gatekeeper** uses Rego suited for shared org-wide policy-as-code across non-K8s tooling.
* **Example:** Use native CEL for core guardrails, and Kyverno for generating default NetworkPolicies + verifying image signatures.


178. **How do you avoid webhook bricking (`failurePolicy: Fail`)?**
* **Concept:** Exclude `kube-system` and the webhook's own namespace via `namespaceSelector`, run >=2 replicas with PDBs, keep timeouts tight, and rely on native CEL admission where possible.
* **Example:** Misconfigured `failurePolicy: Fail` covering `kube-system` blocks CoreDNS restarts after a reboot.


179. **Design an end-to-end **Container Supply Chain Security** gate.**
* **Concept:** Multi-stage/distroless build → **Trivy/Grype** CVE scan → CycloneDX/SPDX **SBOM** → **Cosign** (Sigstore) / AWS Signer cryptographic signing of image **digest** → **Kyverno** admission gate rejecting unsigned or untrusted images.
* **Example:** Even if registry push creds leak, tampered images fail admission before scheduling.


180. **How does **Falco** (eBPF) catch runtime attacks that static scans miss?**
* **Concept:** Inspects live Linux kernel syscalls against behavioral rules—spawning interactive shells in Prod, reading `/etc/shadow`, outbound crypto-mining connections—alerting SIEM/Slack in real time.
* **Example:** Flags a Spring/Log4j RCE executing `/bin/sh` inside a previously clean CVE-scanned image.


181. **Compare Soft vs Hard Multi-Tenancy—and where **`vCluster`** fits.**
* **Concept:** Soft = shared cluster via Namespaces/RBAC/NetworkPolicy/Quotas (trusted squads). **vCluster** runs isolated lightweight **virtual control planes** (own API server/CRDs/RBAC!) inside host namespaces—letting tenants install conflicting CRDs/Helm operators without paying for full dedicated node fleets. Hard = separate clusters or microVM sandboxes (Kata/gVisor) for untrusted tenants.
* **Example:** Data-science/platform squads test custom Operator versions inside isolated vClusters hosted on one shared EKS cluster.


182. **What is the Kubernetes **Audit Policy** pitfall on `Secrets`?**
* **Concept:** Setting `level: RequestResponse` broadly logs **plaintext Secret payloads** directly into SIEM/CloudWatch logs! Use `Metadata` for Secrets, `Request` for mutations, and `None` for noisy health reads.
* **Example:** Alert specifically on `create ClusterRoleBinding` and `pods/exec` events inside `prod`.



## M. Multi-Cluster GitOps, Operators, Upgrades, FinOps & DR (Q183–Q200)

183. **How do you scale **Argo CD** across 50+ microservices and 10+ clusters?**
* **Concept:** Use **`ApplicationSet`** (`Git`, `Cluster`, and `Matrix` generators), isolate teams via **`AppProjects`** (allowed repos/clusters/namespaces), wire **SSO/RBAC**, separate `Sync Waves` (`PreSync`/`PostSync`), and set **`preserveResourcesOnDeletion: true`** to prevent accidental fleet wipes during refactors.
* **Example:** Labeling a new cluster `env: prod` auto-provisions all platform add-ons and microservice charts identically.


184. **Compare **Argo CD** vs **Flux CD**.**
* **Concept:** Both are CNCF pull-based GitOps tools. Argo CD shines with centralized Web UI, SSO portal, and visual resource trees; Flux CD is lightweight, modular, CLI/CRD-first, and runs decentralized per cluster.
* **Example:** Large developer orgs pick Argo CD for self-service visibility; constrained edge clusters favor Flux.


185. **How does **Argo Rollouts** deliver automated metric-gated Canary releases?**
* **Concept:** Splits traffic incrementally (`5% → 25% → 50% → 100%`) via Gateway API/ALB/Istio while running **`AnalysisTemplates`** against Prometheus/Datadog/Dynatrace—auto-aborting and reverting on p99 or 5xx breach.
* **Example:** Catching a bad DB query inside v2 on 5% live traffic before exposing 95% of paying users.


186. **Explain the **Operator Pattern** (and real examples like CloudNativePG / Strimzi).**
* **Concept:** Pairs a `CRD` with a custom controller encoding Day-2 human runbooks (failover, leader switch, backups, TLS rotation, broker rebalance) into automated reconciliation loops.
* **Example:** **Strimzi** manages Kafka brokers/ACLs/rolling restarts declaratively via `Kafka` and `KafkaTopic` CRDs; **CloudNativePG** automates Postgres HA/PITR.


187. **How do you safely handle **CRD schema upgrades** without breaking existing CRs?**
* **Concept:** Serve backward-compatible versions (`v1alpha1` + `v1`), pin one `storage: true`, use a conversion webhook when schemas diverge, migrate stored objects, and *then* remove old served versions.
* **Example:** Deleting an old CRD API version prematurely breaks reads on legacy custom resources in `etcd`.


188. **How does **Crossplane** differ from **Terraform**?**
* **Concept:** Terraform runs via external CI pipelines storing state in S3/Blob; Crossplane runs continuously *inside* Kubernetes reconciling cloud resources (RDS, S3, MSK) as native CRDs with self-healing drift correction and Compositions for developer self-service.
* **Example:** App teams request a compliant DB via a simple `PostgreSQLClaim` YAML alongside their Helm chart (while Terraform often still bootstraps the VPC and base cluster!).


189. **How do you handle Secrets safely in GitOps repositories?**
* **Concept:** Never store plaintext `Secret` YAML in Git. Prefer **External Secrets Operator** / **CSI Driver** referencing AWS Secrets Manager / Azure Key Vault / HashiCorp Vault, or **Mozilla SOPS** / **Sealed Secrets** when external vaults aren't available.
* **Example:** Committing an `ExternalSecret` manifest referencing `prod/rds/postgres` keeps zero credentials inside Git history.


190. **Walk through a **Zero-Downtime Kubernetes Cluster Upgrade** playbook.**
* **Concept:** Promote Dev → QA → Staging → Prod. Pre-check: backup `etcd`/Velero, scan deprecated APIs (`pluto`/`kubent`), verify PDBs + `containerd 2.x` + `cgroup v2` + `kube-proxy` mode, upgrade Control Plane one minor version → upgrade add-ons (VPC CNI, CoreDNS, kube-proxy, LB Controller, CSI, ESO) → roll worker nodes cleanly (cordon/drain honoring PDBs + `preStop`) or use Blue-Green cluster cutover for regulated prod.
* **Example:** Remember **v1.34** hit upstream EOL Oct 2026 and `ingress-nginx` hit EOL March 2026—audit add-ons *before* bumping control plane.


191. **How do you run **Blue-Green Kubernetes Cluster Upgrades** for zero-risk regulated environments?**
* **Concept:** Provision a brand-new v1.37/v1.38 cluster via Terraform → sync all workloads via Argo CD → verify synthetic smoke tests → shift production traffic smoothly with Route 53 Weighted Routing (`1% → 10% → 50% → 100%`) → keep old cluster warm 24–48h before tearing down.
* **Example:** Completely removes in-place CNI/CRD/add-on rollback anxiety on payment-critical clusters.


192. **How do you back up and restore stateful Kubernetes clusters (`Velero` + CSI Snapshots)?**
* **Concept:** Velero archives API manifests (tarballs in object storage) + CSI `VolumeSnapshot`s (or `Kopia`/`Restic` file backups), remapping StorageClasses/namespaces during restore. Test restores monthly into an isolated DR cluster!
* **Example:** Excluding volatile `Events` and restoring `prod` cleanly into a secondary region cluster during DR GameDays.


193. **What are the top **Kubernetes FinOps** levers saving 30–60% on EKS/AKS?**
* **Concept:** Right-size CPU/RAM `requests` using Prometheus p95 / VPA recommendations (`OpenCost`/`Kubecost` + EKS Split Cost Allocation Data in CUR 2.0), run **Karpenter** node consolidation + **Spot** (fault-tolerant) + **Graviton/ARM64** (`multi-arch` images), enable **HPA scale-to-zero** (v1.37+) / KEDA on idle queues, and tear down overnight dev/preview namespaces.
* **Example:** Cutting over-provisioned Java `requests.cpu: 1000m → 250m` often halves worker node count immediately with zero performance drop.


194. **How do you design **Ephemeral Pull Request Preview Environments** in Kubernetes?**
* **Concept:** Argo CD `ApplicationSet` PR Generator spins up an isolated namespace (`pr-142`) per open PR behind wildcard DNS/TLS (`pr-142.preview.company.com`), tearing it down automatically on merge/close (with a 7-day TTL sweep cron).
* **Example:** Using shared idle Aurora Serverless v2 schemas keeps per-PR DB cost near zero.


195. **When should you **NOT** run stateful databases inside Kubernetes?**
* **Concept:** Without mature Operator engineering (CloudNativePG/Zalando), automated WAL archiving/PITR, backup drills, split-brain fencing, and IOPS tuning create higher outage risk and TCO than managed RDS/Cloud SQL.
* **Example:** Run stateless Spring Boot APIs on EKS/AKS and persist data on managed Multi-AZ RDS PostgreSQL unless portability/regulatory rules force in-cluster DBs.


196. **How do you build **Golden Paths** for internal app teams on Kubernetes (Platform Engineering)?**
* **Concept:** Publish standardized Helm **library charts** (hardened `securityContext`, OTel env vars, probes, PDBs, network defaults), GitHub Actions/GitLab CI templates, and self-service PR workflows so squads ship production-ready microservices in minutes without ticket queues.
* **Example:** Upgrading one central `platform-lib` chart rolls out a new corporate compliance label or probe baseline across 50 services.


197. **What breaks first in Kubernetes at **10x viral traffic**?**
* **Concept:** (1) Cloud API/subnet IP exhaustion (`VPC CNI` / `Azure CNI`), (2) `kube-apiserver` / CoreDNS saturation & `conntrack` limits, (3) Downstream DB `max_connections` (HikariCP × maxReplicas!), (4) Slow image pulls without ECR Pull-Through Cache / SOCI, (5) Cold starts lacking pre-warming/Predictive Scaling.
* **Example:** Load-testing 2x–3x peak in staging with k6 catches HikariCP exhaustion and CoreDNS CPU spikes weeks ahead.


198. **How do you troubleshoot a **`Node` showing `NotReady`** in production?**
* **Concept:** Check `describe node` Conditions (`MemoryPressure`, `DiskPressure`, `PIDPressure`, `NetworkUnavailable`, `KubeletNotReady`) → inspect cloud host health → via SSM/console inspect `systemctl status kubelet`, `journalctl -u kubelet -u containerd`, `df -h` / `df -i` (inodes!), `free -m`, and `dmesg` for OOM or disk errors.
* **Example:** Logs filling `/var/lib/containerd` or running out of inodes routinely flips healthy EC2 hosts to `NotReady` via `DiskPressure`.


199. **How do you design a **Multi-Cluster Disaster Recovery** architecture on Kubernetes?**
* **Concept:** Stateless GitOps-rebuilt active-passive or active-active clusters across 2 regions (identical Argo CD + Terraform codebases), DNS/Global Accelerator failover, replicated encrypted object stores/DBs (`Aurora Global DB` / `Velero`), tested quarterly via automated GameDays/chaos experiments (LitmusChaos / AWS FIS).
* **Example:** Proving failover RTO against real traffic drills beats assuming untested DR runbooks work under regional outages.


200. **Whiteboard Finale: Explain one Kubernetes production failure you resolved, the trade-offs you made, and what permanent guardrail prevented recurrence.**
* **Concept:** Structure tightly in **STAR** (<2 mins): **Situation** (impacted SLO/service), **Task** (your ownership), **Action** (exact commands/telemetry—e.g., `kubectl describe` Exit Code `137`, `--previous`, Dynatrace/Splunk/Grafana traces, tuning `-XX:MaxRAMPercentage=75`, splitting `startupProbe`/`readinessProbe`/`livenessProbe`, load testing), **Result** (MTTR/restart reduction + permanent Helm library / Kyverno / CEL admission policy so no new team repeats the mistake).
* **Example:** Emphasizing *systemic prevention* (turning a 2 AM fix into a CI/admission guardrail across all clusters) cleanly separates a 5-year Senior/Lead DevOps answer from a mid-level troubleshooter.



