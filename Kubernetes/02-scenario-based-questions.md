These **200 scenario-based Kubernetes interview questions** progress from **Beginner → Intermediate → Advanced** and are tailored to a 5-year Senior DevOps profile spanning Red Hat OpenShift, Amazon EKS, Azure AKS, Java/Spring Boot, React, Terraform, Helm, Argo CD, Jenkins/Azure DevOps, and observability platforms like Dynatrace, Splunk, CloudWatch, Prometheus, and Grafana. Each entry pairs a realistic situation with the **triage/fix approach** and the **gotcha** interviewers listen for.

---

# Tier 1: Beginner Scenarios (S1–S60)

## A. Pods, Deployments, ReplicaSets & Basic Lifecycle (S1–S20)

1. **You deploy a bare `kind: Pod` for a Spring Boot API, and the worker node reboots overnight. Why didn't the API come back?**
* **Action:** Wrap stateless apps in a `Deployment` (or stateful apps in a `StatefulSet`) so a controller recreates Pods automatically. | **Gotcha:** Standalone bare Pods have no reconciliation controller watching them.


2. **A `Deployment` has `replicas: 3`, and you accidentally run `kubectl delete pod <one-pod>`. What happens next?**
* **Action:** Nothing manual is needed—the `ReplicaSet` controller detects `2 != 3` and spawns a replacement Pod. | **Gotcha:** Deleting a Pod managed by a Deployment does not scale the app down; update `spec.replicas` instead.


3. **A developer updates a `Deployment` image tag from `v1` to `v2`, and all 3 Pods stay stuck on `v1`. What do you check first?**
* **Action:** Run `kubectl describe deploy <name>` and `kubectl get rs` to inspect the new `ReplicaSet` and events (quota, image pull, or probe failure). | **Gotcha:** Default `maxUnavailable`/`maxSurge` settings keep old `v1` Pods running until `v2` becomes `Ready`.


4. **A Pod shows `STATUS: Running` yet `READY: 0/1`, and users see connection errors. Why?**
* **Action:** Run `kubectl describe pod <name>` and inspect `Events` for failing `readinessProbe` checks, then check app logs for startup delays or DB errors. | **Gotcha:** `Running` only means the container started; `READY` gates whether traffic reaches it.


5. **A new image `orders-api:latest` was pushed to Quay/ECR with a bug fix, but restarted Pods still run the old code. Why?**
* **Action:** Verify `imagePullPolicy` (set to `Always` for mutable tags) or better yet switch CI/CD to immutable Git SHA/semver tags. | **Gotcha:** Explicit non-`latest` tags default to `IfNotPresent`, leaving stale cached layers on worker nodes.


6. **A developer sets `command: ["/bin/sh"]` on a Pod spec and the Spring Boot JAR stops launching. Why?**
* **Action:** Remove the overriding `command` or include the original Java entrypoint; use `args` alone to pass extra Spring flags. | **Gotcha:** Kubernetes `command` replaces Docker `ENTRYPOINT`, and `args` replaces Docker `CMD`.


7. **A `Deployment` needs to wait for PostgreSQL to accept connections before starting Spring Boot, without putting `nc` inside the app image. How?**
* **Action:** Add an `initContainer` (small busybox/alpine image) looping `pg_isready` or `nc -z` against the DB Service before app startup. | **Gotcha:** `initContainers` run sequentially and must exit `0` before main containers start.


8. **A `CronJob` set to run every 5 minutes starts taking 8 minutes per run, overloading the database with overlapping Pods. Fix?**
* **Action:** Set `spec.concurrencyPolicy: Forbid` (skips the next run while active) or `Replace` (cancels the stale run). | **Gotcha:** The default `concurrencyPolicy` is `Allow`, which lets overlapping Jobs pile up.


9. **A data-migration `Job` fails due to a transient network blip and retries endlessly, making debugging hard because old Pods vanish. How do you tune it?**
* **Action:** Set `backoffLimit: 3` and `restartPolicy: Never` so failed attempt Pods and logs stay inspectable. | **Gotcha:** `Always` is invalid for `kind: Job`; only `OnFailure` or `Never` are accepted.


10. **You need a logging agent (Fluent Bit) running on every current and future Linux worker node automatically. Which workload?**
* **Action:** Deploy a `DaemonSet` (with tolerations for any node pool taints you want covered). | **Gotcha:** A `Deployment` can place multiple Pods on one node and leave other nodes uncovered.


11. **After pushing a bad `v2` release via `kubectl apply`, you need the fastest CLI rollback to `v1`. Command?**
* **Action:** Run `kubectl rollout undo deployment/<name>` and monitor `kubectl rollout status`. | **Gotcha:** Check `revisionHistoryLimit` (default 10) and remember GitOps (`Self-Heal`) setups prefer `git revert` so controllers do not re-apply `v2`.


12. **A `Pod` shows `CreateContainerConfigError` immediately after creation. Where do you look?**
* **Action:** Run `kubectl describe pod <name>` and inspect the referenced `ConfigMap`, `Secret`, or specific missing key name. | **Gotcha:** App logs will be empty because the container has not started yet.


13. **A container finishes running a batch script and keeps restarting in `CrashLoopBackOff` with `Exit Code 0`. Why?**
* **Action:** Move finite scripts from a `Deployment` into a `Job` or `CronJob` with `restartPolicy: OnFailure` or `Never`. | **Gotcha:** `Deployment` enforces `restartPolicy: Always`, restarting even cleanly exited (`0`) containers.


14. **A developer runs `kubectl get pods` and sees nothing, insisting their app just deployed. First checks?**
* **Action:** Pass `-n <namespace>` (or `-A` across all namespaces) and check `kubectl config current-context` to confirm the target cluster. | **Gotcha:** `kubectl` defaults to the `default` namespace (or context default), hiding workloads in `prod`/`dev`.


15. **A `Pod` enters `Pending` state with zero logs. What is your first command?**
* **Action:** Run `kubectl describe pod <name> -n <ns>` and read the `Events` section (typically `FailedScheduling`). | **Gotcha:** `kubectl logs` returns nothing until a Pod is scheduled and starts running.


16. **A Pod fails to start with `ErrImagePull` / `ImagePullBackOff` on a brand-new cluster. Top suspects?**
* **Action:** Check image tag spelling, registry permissions (node IAM/ACR attach or `imagePullSecrets`), and outbound network/proxy path via `describe pod`. | **Gotcha:** A typo in the image repository name causes the same `ImagePullBackOff` status as bad auth.


17. **A `Deployment` specifies `app: orders` on its selector but `app: order` on the Pod template labels. What happens?**
* **Action:** `kube-apiserver` rejects the manifest during schema validation—align `spec.selector.matchLabels` with `spec.template.metadata.labels`. | **Gotcha:** Deployment selectors are immutable after creation; changing them usually requires recreating the Deployment.


18. **Two containers inside one Pod (Spring Boot + local Nginx proxy) try binding to port `8080`, and one crashes. Why?**
* **Action:** Reconfigure one container to listen on a separate port (e.g., Nginx on `80` proxying to Spring Boot on `8080`). | **Gotcha:** Containers inside the same Pod share one Linux network namespace (`localhost`) and port space.


19. **A developer complains a `kubectl exec` command stopped working after the container switched to a distroless image. Alternative?**
* **Action:** Run `kubectl debug -it <pod> --image=nicolaka/netshoot --target=<app>` to attach an ephemeral troubleshooting container. | **Gotcha:** Distroless images strip `/bin/sh`, `curl`, and `ls` on purpose to shrink attack surface.


20. **A Deployment update finishes, yet `kubectl get pods` shows 3 `v2` Pods plus 1 stuck `Terminating` `v1` Pod for 10 minutes. Checks?**
* **Action:** Check `describe pod` on the `Terminating` Pod for stuck volume unmounts, hanging `preStop` hooks, finalizers, or node `NotReady` status. | **Gotcha:** Avoid jumping straight to `--force --grace-period=0` on stateful Pods—risk of split-brain disk corruption.



## B. Services, ConfigMaps, Secrets & Namespaces (S21–S35)

21. **A `ClusterIP` Service exists and Pods are `Running 1/1`, yet calling the Service returns `Connection refused`. First command?**
* **Action:** Run `kubectl get endpointslices -l kubernetes.io/service-name=<svc>` (or `kubectl get endpoints <svc>`). | **Gotcha:** Empty endpoints point to a Service `selector`-to-Pod-label mismatch or failing readiness probes.


22. **A Service sets `port: 80` and `targetPort: 80`, while Spring Boot listens on `8080`. Symptom and fix?**
* **Action:** Clients see connection refused/503; update `targetPort: 8080` (or use a named port like `http`) while keeping `port: 80`. | **Gotcha:** Leaving `targetPort` blank defaults it to match `port`.


23. **A microservice in namespace `checkout` tries calling `http://payments-svc:8080` located in namespace `billing` and gets `UnknownHostException`. Fix?**
* **Action:** Use the cross-namespace DNS name `payments-svc.billing.svc.cluster.local` (or `payments-svc.billing`). | **Gotcha:** Short Service names only resolve within the caller's own namespace.


24. **An admin updates a `ConfigMap` mounted as environment variables (`envFrom`), yet the running Pods still read old values. Why?**
* **Action:** Trigger a rolling restart (`kubectl rollout restart deploy/<name>`) or add a template checksum annotation in Helm/Kustomize. | **Gotcha:** Environment variables are evaluated once at container start and do not hot-reload.


25. **A `Secret` contains `db_password: cGFzc3dvcmQ=`. A junior dev assumes it is securely encrypted. How do you respond?**
* **Action:** Explain that base64 is reversible encoding—enable `etcd` KMS envelope encryption, strict RBAC, and sync from AWS Secrets Manager / Azure Key Vault. | **Gotcha:** Anyone with `get secrets` RBAC can decode base64 values in one command.


26. **A Pod fails to start with `FailedMount: secret "tls-cert" not found` even though it exists in another namespace. Why?**
* **Action:** Replicate or sync the Secret into the Pod's namespace (e.g., via External Secrets Operator or cert-manager/trust-manager). | **Gotcha:** `ConfigMaps` and `Secrets` are strictly namespace-scoped.


27. **You try running `kubectl apply` on a `Deployment` referencing a `ServiceAccount` that does not exist yet. Result?**
* **Action:** Create the `ServiceAccount` first (or order it via Argo CD sync waves / Helm templates); Pod creation fails until it exists. | **Gotcha:** Pods stay stuck uncreated inside the ReplicaSet events (`serviceaccount "..." not found`).


28. **A teammate exposes an internal PostgreSQL Pod using `type: LoadBalancer` to let another namespace connect. Better choice?**
* **Action:** Switch the Service back to `ClusterIP` (internal virtual IP) and restrict access with RBAC/NetworkPolicy. | **Gotcha:** `type: LoadBalancer` provisions a billable cloud LB and risks exposing databases publicly.


29. **You need a simple way for Pods to reach an external legacy database hostname (`legacy-db.corp.local`) using in-cluster DNS `http://db`. Option?**
* **Action:** Create a Service of `type: ExternalName` pointing `externalName: legacy-db.corp.local` (note: port remapping does not apply). | **Gotcha:** `ExternalName` returns a DNS `CNAME`, so TLS hostname verification still checks the real target domain unless handled carefully.


30. **An entire team's `dev` namespace gets hit by `kubectl delete namespace dev` by mistake. What disappeared?**
* **Action:** Nearly every namespaced resource inside `dev` (Deployments, Services, ConfigMaps, Secrets, PVCs) gets garbage-collected. | **Gotcha:** Cluster-scoped PVs with `reclaimPolicy: Retain` keep underlying cloud disks safe, though PVCs still disappear.


31. **A team hits `exceeded quota` when scaling up a Deployment even though nodes are mostly idle. Why?**
* **Action:** Run `kubectl describe resourcequota -n <ns>` to see whether CPU, memory, Pod count, or PVC quotas are maxed out. | **Gotcha:** Adding a Pod with no `requests` into a namespace with a CPU/RAM `ResourceQuota` is rejected unless a `LimitRange` supplies defaults.


32. **Someone creates a `Service` with `type: NodePort` specifying port `8080`, and `kube-apiserver` rejects it. Why?**
* **Action:** Omit `nodePort` to auto-assign, or pick a value in the default NodePort range (`30000–32767`). | **Gotcha:** Use `port: 8080` / `targetPort: 8080` for app ports; `nodePort` is reserved for node exposure.


33. **A developer stores a 3 MB JSON test fixture inside a `ConfigMap` and apply fails. Why?**
* **Action:** Mount large fixtures from S3/Azure Blob, an init container download, or a PVC/image volume instead of a `ConfigMap`. | **Gotcha:** `ConfigMaps` and `Secrets` are capped at ~1 MiB in `etcd`.


34. **A Pod needs to talk to AWS RDS outside the cluster—no internal Service exists. Does it need `kube-dns`?**
* **Action:** Yes—`CoreDNS` forwards external DNS names upstream to VPC DNS (`169.254.169.253` on AWS), so verify CoreDNS health and egress rules. | **Gotcha:** Check `/etc/resolv.conf` if external lookups stall or fail.


35. **You want to run identical manifests for `orders-api` in both `qa` and `prod` namespaces without editing YAML metadata. How?**
* **Action:** Omit hardcoded `metadata.namespace` from base manifests and deploy via `kubectl apply -n <env>`, Kustomize overlays, or Helm `--namespace`. | **Gotcha:** Hardcoded namespaces in YAML override `-n` flags unexpectedly during deploys.



## C. Basic Storage, Nodes, `kubectl` & Container Fundamentals (S36–S60)

36. **A Pod mounts a `PVC` and stays `Pending` indefinitely (`persistentvolumeclaim "data" not found` or unbound). Debug?**
* **Action:** Run `kubectl get pvc -n <ns>` and `kubectl describe pvc <name>` to verify `StorageClass` existence, CSI driver Pods, and disk quota. | **Gotcha:** Typos in `storageClassName` leave PVCs sitting `Pending` with no automatic fallback.


37. **A container writes runtime uploaded PDFs to `/app/uploads` inside container storage; after a Pod restart, all PDFs vanish. Fix?**
* **Action:** Store user uploads in object storage (S3/Azure Blob) for stateless horizontal scaling, or mount a PVC (`RWX` for multi-Pod sharing). | **Gotcha:** Container writable layers are ephemeral and wiped on every restart or reschedule.


38. **A Pod uses `emptyDir` to cache 4 GB of temp files, and suddenly gets `Evicted` (`DiskPressure` or `ephemeral-storage`). Why?**
* **Action:** Set explicit `requests`/`limits` for `ephemeral-storage` and size node root/data disks appropriately, or attach a dedicated PVC. | **Gotcha:** `emptyDir` shares node disk unless `medium: Memory` is set—which then counts against container RAM limits!


39. **A developer puts `emptyDir: { medium: Memory }` to speed up caching and the Pod immediately gets `OOMKilled`. Why?**
* **Action:** Switch back to disk-backed `emptyDir` or raise `resources.limits.memory` to cover both app RSS and tmpfs cache size. | **Gotcha:** `tmpfs` files written inside memory-backed `emptyDir` count directly toward the container's cgroup memory cap.


40. **Before running OS patching on Worker Node 3, you run `kubectl drain node-3` and it hangs failing on `DaemonSet` Pods. Fix?**
* **Action:** Re-run with `kubectl drain node-3 --ignore-daemonsets --delete-emptydir-data` (after confirming no critical data lives only in `emptyDir`). | **Gotcha:** Drain does not evict `DaemonSet` Pods without `--ignore-daemonsets`, and honors active PDBs.


41. **After patching Worker Node 3, Pods still refuse to schedule on it. What step was missed?**
* **Action:** Run `kubectl uncordon node-3` to clear the `SchedulingDisabled` / `unschedulable` taint. | **Gotcha:** `drain` cordons the node automatically, so it stays cordoned until explicitly uncordoned.


42. **A `Node` reports `DiskPressure: True`, and new Pods keep getting evicted immediately. Quick node commands?**
* **Action:** Inspect host with `df -h` (space), `df -i` (inodes), `du -sh /var/lib/containerd /var/log/*`, and clear stale logs/unused images. | **Gotcha:** Exhausting Linux inodes throws `No space left on device` even when GBs look free.


43. **A developer runs `kubectl top pods` and gets `error: Metrics API not available`. Diagnosis?**
* **Action:** Check `metrics-server` Pod health in `kube-system` (`kubectl get pods -n kube-system`) and install/upgrade it if absent. | **Gotcha:** Without `metrics-server`, `HPA` CPU/memory autoscaling also stalls at `<unknown>`.


44. **A Docker build works fine on an Apple Silicon Mac (`arm64`), but deploying it to x86 EKS nodes fails with `exec format error`. Fix?**
* **Action:** Build multi-arch images via `docker buildx build --platform linux/amd64,linux/arm64 --push` (or match the node architecture). | **Gotcha:** Check vendor sidecars/base images for matching architecture support too.


45. **A container image is `1.2 GB` and takes 45 seconds to pull during traffic bursts. Quick Dockerfile fixes?**
* **Action:** Use multi-stage builds (Maven/JDK build → slim JRE runtime or distroless/Alpine), order layers by change frequency, and add `.dockerignore`. | **Gotcha:** Dropping `.git` and local caches via `.dockerignore` speeds both build context transfer and layer caching.


46. **You run `kubectl logs <pod>` on a Pod in `CrashLoopBackOff` and only see the startup banner before it crashed again. How do you see the real exception?**
* **Action:** Run `kubectl logs <pod> --previous -n <ns>` to read logs from the terminated container instance prior to restart. | **Gotcha:** Add `-c <container>` for multi-container Pods (e.g., sidecar vs app).


47. **A container runs as `root` inside Docker and writes to `/var/log/app.log`. After hardening with `runAsNonRoot: true`, startup fails with `Permission denied`. Fix?**
* **Action:** Log to `stdout`/`stderr` (preferred 12-factor pattern) or `chown` the target directory to the non-root UID (and group `0` for OpenShift random UIDs) in the Dockerfile. | **Gotcha:** Mount an `emptyDir` at `/tmp` when enabling `readOnlyRootFilesystem: true`.


48. **A teammate deletes a `PVC` bound to a database PV whose `reclaimPolicy` is `Delete`, and wants the data back. Can Kubernetes undo it?**
* **Action:** Usually no—`Delete` instructs the CSI driver to destroy the underlying cloud disk; recover from automated backups/snapshots instead. | **Gotcha:** Set `reclaimPolicy: Retain` on production database `StorageClass`es.


49. **You run `kubectl apply -f manifest.yaml` inside CI and see invalid YAML syntax errors only after touching the cluster. Better CI gate?**
* **Action:** Run `kubectl apply --dry-run=client` (offline check), `helm lint`/`kubeconform`, and `--dry-run=server` (validates RBAC/admission without persisting). | **Gotcha:** `--dry-run=client` skips CRD/webhook checks that `--dry-run=server` catches.


50. **A Pod has 2 containers, and `kubectl exec -it <pod> -- sh` drops you into the logging sidecar instead of Spring Boot. Fix?**
* **Action:** Pass `-c <spring-boot-container-name>` explicitly (`kubectl exec -it <pod> -c app -- sh`). | **Gotcha:** Omitting `-c` defaults to the first container listed in `spec.containers`.


51. **A developer tries debugging a live Prod Pod using `kubectl port-forward svc/orders 8080:8080` and loses connection every time the Pod restarts. Why?**
* **Action:** Re-run `port-forward` (it resolves the Service selector once and binds to one Pod IP behind the scenes). | **Gotcha:** Never use `port-forward` for permanent service exposure—it is strictly for ad-hoc debugging.


52. **Your `kubectl` accidentally points at `prod` when you meant to run a destructive cleanup in `dev`. Prevention?**
* **Action:** Use separate RBAC read-only Prod roles (with JIT elevation), enable prompt tools (`kubectx`/`kubens`/starship), and separate `kuberc` defaults. | **Gotcha:** Verify `kubectl config current-context` before any delete/apply command.


53. **A developer commits a `Deployment` referencing a private Docker Hub image and hits `429 Too Many Requests` during scaling. Fix?**
* **Action:** Mirror upstream public images into a private registry or enable an **ECR Pull-Through Cache** / ACR artifact cache. | **Gotcha:** Anonymous Docker Hub pulls throttle sharply per shared NAT Gateway public IP.


54. **You want to view every Pod across the entire cluster running on a specific worker node `node-a`. Command?**
* **Action:** Run `kubectl get pods -A --field-selector spec.nodeName=node-a -o wide`. | **Gotcha:** Useful right before isolating noisy-neighbor CPU or network drops on one host.


55. **A Linux node hits `PIDPressure: True` even with 60% free CPU and RAM. Cause and fix?**
* **Action:** Check forked zombie/thread counts (`ps -eLf | wc -l`, `pid_max`), locate the leaking Pod/app spawning runaway threads, and configure kubelet `podPidsLimit`. | **Gotcha:** Java apps with unbounded thread pools can hit `PIDPressure` rapidly.


56. **You run `kubectl get events` after an outage that happened 3 hours ago and see nothing. Why?**
* **Action:** Query centralized logging (Splunk, CloudWatch, ELK/Loki) where events were shipped continuously. | **Gotcha:** In-cluster Kubernetes `Events` typically expire from `etcd` after ~1 hour.


57. **A container writes 50 GB of stdout logs per day without log rotation, slowly filling worker node disk. Fix?**
* **Action:** Configure CRI log rotation (`max-size`/`max-file` in kubelet `--container-log-max-size` / `container-log-max-files`), drop debug logs, and lower app verbosity. | **Gotcha:** Unrotated `/var/log/pods` triggers `DiskPressure` evictions across unrelated Pods on that node.


58. **Why do OpenShift Routes differ from standard EKS/AKS Ingress when migrating an app?**
* **Action:** Translate OpenShift `Route` manifests (built-in HAProxy router) into Kubernetes `Ingress` (ALB/AGIC) or `Gateway API` `HTTPRoute` objects with explicit TLS/subnet annotations. | **Gotcha:** OpenShift hides the cloud LB layer behind Routes; EKS/AKS expose LB Controller annotations and SG wiring directly.


59. **An admin runs `kubectl scale deploy api --replicas=0` to stop a runaway app, and 30 seconds later it scales back up to 3. Culprit?**
* **Action:** Check for an **Argo CD `Self-Heal`** sync reverting Git state, or verify an `HPA` / custom operator isn't reconciling replicas. | **Gotcha:** Suspend Argo CD auto-sync or commit `replicas: 0` in Git during intentional emergency stops.


60. **You need a fast one-liner to check which Pods restarted most across all namespaces since morning. Command?**
* **Action:** Run `kubectl get pods -A --sort-by='.status.containerStatuses[0].restartCount'`. | **Gotcha:** High restart counts paired with `Running` often signal hidden intermittent `livenessProbe` or OOM issues.



---

# Tier 2: Intermediate Production Scenarios (S61–S135)

## D. Probes, JVM/Spring Boot Tuning, Resources & Graceful Shutdown (S61–S75)

61. **A brief 5-second RDS PostgreSQL hiccup causes ALL 12 replicas of your Spring Boot Order service to crash-loop together! Root cause?**
* **Action:** Move DB connectivity checks strictly to `readinessProbe` (`/actuator/health/readiness`) and point `livenessProbe` at `/actuator/health/liveness` (local JVM health only). | **Gotcha:** Checking downstream DBs inside `livenessProbe` turns tiny blips into full cold-start restart storms.


62. **Spring Boot takes ~90 seconds to boot in `prod`, and Kubernetes kills it every 30 seconds before it finishes loading beans. Fix?**
* **Action:** Add a `startupProbe` (e.g., `periodSeconds: 5, failureThreshold: 30` = 150s window) holding liveness/readiness off until initial boot completes. | **Gotcha:** Keep steady-state `livenessProbe` thresholds tight once `startupProbe` finishes instead of inflating `initialDelaySeconds` blindly.


63. **An ALB marks healthy Spring Boot Pods `Unhealthy` (`HTTP 401`) on `/actuator/health/readiness`. Cause?**
* **Action:** Permit `/actuator/health/liveness` and `/actuator/health/readiness` without authentication in Spring Security, or expose Actuator on a separate internal management port matched in Ingress annotations. | **Gotcha:** Global JWT/OIDC filters accidentally intercept probe endpoints if not excluded.


64. **A Spring Boot Pod crashes with `OOMKilled` (`Exit Code 137`) even though `-Xmx1024m` sits below `limits.memory: 1536Mi`. Diagnosis?**
* **Action:** Non-heap memory (Metaspace, thread stacks, GC, Netty direct ByteBuffers) pushed total RSS past the `1536Mi` cgroup cap. Switch to `-XX:MaxRAMPercentage=70.0–75.0` and raise container limits based on observed RSS. | **Gotcha:** Check Grafana/Dynatrace RSS trends—flat JVM heap with rising RSS usually signals a native/direct-buffer leak.


65. **Under load tests, a Java API shows massive p99 latency spikes while node CPU sits at only 25% and container memory is healthy. Suspect?**
* **Action:** Inspect `container_cpu_cfs_throttled_periods_total`—tight `limits.cpu` triggers Linux CFS quota throttling during burst threads! Raise or test removing CPU limits while keeping accurate `requests.cpu`. | **Gotcha:** CPU is compressible (throttles latency); memory is incompressible (kills Pods).


66. **During every rolling update behind an AWS ALB (`target-type: ip`), users observe ~10 seconds of `HTTP 502` errors per Pod swap. Fix?**
* **Action:** Add a `preStop` hook (`exec: ["sleep", "15"]`), enable Spring Boot `server.shutdown=graceful`, set `terminationGracePeriodSeconds: 45`, and shorten ALB `deregistration_delay` to ~20–30s. | **Gotcha:** `SIGTERM` fires in parallel with `EndpointSlice`/ALB target removal, so closing port `8080` instantly drops in-flight packets.


67. **A critical payment Pod gets evicted during node memory pressure ahead of a batch reporting Pod. Why?**
* **Action:** Check QoS classes (`kubectl describe pod`)—payment likely had unequal requests/limits (`Burstable`) or a missing limit on a logging sidecar downgrading it from `Guaranteed`. | **Gotcha:** All containers inside a Pod must set equal CPU and memory `requests == limits` to earn `Guaranteed` QoS.


68. **A deployment rollout marks Pods `Ready`, starts replacing the next batch, and only then do Pods crash 15 seconds later from a broken cache init. Guardrail?**
* **Action:** Add `minReadySeconds: 30` on the Deployment spec so Kubernetes waits 30 crash-free seconds before treating a new Pod as `Available` and advancing the rollout. | **Gotcha:** Also set `maxUnavailable: 0` on latency-critical production APIs.


69. **Your Deployment rollout stalls for 15 minutes with zero automatic rollback after a broken `v2` image fails readiness. Why?**
* **Action:** Check `Deployment` conditions for `ProgressDeadlineExceeded` (default `progressDeadlineSeconds: 600`), and wire CI/CD, Helm (`--rollback-on-failure` in v4 / `--atomic` in v3), or Argo Rollouts to auto-revert on deadline expiry. | **Gotcha:** Native Kubernetes `Deployment` flags failure but does not automatically roll back.


70. **After scaling a Spring Boot microservice from `4 → 40` Pods via HPA, PostgreSQL crashes with `FATAL: remaining connection slots are reserved`. Fix?**
* **Action:** Compute `maxReplicas × spring.datasource.hikari.maximum-pool-size` (`40 × 20 = 800`!). Lower HikariCP pool size (`5–8`), cap HPA `maxReplicas`, and deploy **Amazon RDS Proxy** (or PgBouncer). | **Gotcha:** Uncoordinated HPA scaling frequently turns traffic spikes into database connection storms.


71. **A Spring Boot Pod crashes on startup parsing `REDIS_PORT=tcp://10.96.4.12:6379` even though you never defined that env var! Culprit?**
* **Action:** Set `enableServiceLinks: false` in the Pod spec! Kubernetes automatically injects legacy `*_SERVICE_HOST`/`*_PORT` env vars for Services in the namespace (like a Service named `redis`). | **Gotcha:** Also speeds startup in namespaces holding hundreds of Services.


72. **A `livenessProbe` passes locally, yet under GC pressure Kubernetes restarts healthy busy Pods with `context deadline exceeded`. Fix?**
* **Action:** Increase `timeoutSeconds` from default `1s` to `3–5s`, bump `failureThreshold` to `3–5`, and tune JVM G1GC/ZGC pause times. | **Gotcha:** `1s` probe timeouts routinely misclassify brief busy pauses as deadlocks.


73. **A team wants Pod metadata (`podName`, `nodeName`, `podIP`) inside Spring Boot structured JSON logs without granting API server read permissions. How?**
* **Action:** Inject fields via the **`Downward API`** (`fieldRef`) as environment variables and reference them inside `logback-spring.xml` MDC fields. | **Gotcha:** Keeps `automountServiceAccountToken: false` safe for Pods that have no Kubernetes API need.


74. **An SRE bumps `limits.memory` on a live Pod during peak traffic hoping to avoid a restart via In-Place Pod Resize (GA v1.35), but Spring Boot still crashes on Java heap pressure. Why?**
* **Action:** In-place resize lifts the Linux cgroup cap without restarting the JVM, yet `-Xmx` / `-XX:MaxRAMPercentage` is read once at JVM startup. Schedule a rolling restart if Java itself needs larger max heap. | **Gotcha:** CPU in-place resizes apply immediately for JIT/burst relief with fewer caveats.


75. **You need a sidecar proxy (Vault Agent / Envoy) running in a batch `Job` Pod, but previously the `Job` hung forever because the sidecar never exited! Modern fix?**
* **Action:** Move the helper into `initContainers` with `restartPolicy: Always` (**Native Sidecar**, GA since v1.33). | **Gotcha:** Native sidecars boot first, shut down last, and let finite `Jobs` finish cleanly with `Succeeded`.



## E. Scheduling, Affinity, PDBs, HPA, KEDA & Autoscaling (S76–S90)

76. **You configure an `HPA` targeting 70% CPU, yet `kubectl get hpa` shows `<unknown>/70%` and replicas stay flat. Two causes?**
* **Action:** Verify `metrics-server` is running cleanly (`kubectl top pods`) and confirm the Deployment defines `resources.requests.cpu`. | **Gotcha:** Without `requests.cpu`, HPA has no denominator to compute utilization percentages.


77. **During a flash sale, `HPA` scales rapidly from `3 → 15`, then traffic dips for 20 seconds and HPA immediately drops Pods, forcing thrashing cold starts 1 minute later. Fix?**
* **Action:** Configure `behavior.scaleDown.stabilizationWindowSeconds: 300` (and rate-limit policies like max 2 Pods removed per 60s) while keeping `scaleUp` responsive. | **Gotcha:** Default stabilization handles normal noise, but spiky e-commerce/healthcare portals need tuned scale-down damping.


78. **You add a `toleration` for GPU nodes (`gpu=true:NoSchedule`) to an ML inference Pod, yet it keeps landing on cheaper CPU nodes. Why?**
* **Action:** Add a matching `nodeAffinity` (or `nodeSelector`) targeting `gpu=true`. | **Gotcha:** Tolerations *permit* scheduling onto tainted nodes; they do not *attract* Pods away from untainted nodes.


79. **You run 4 replicas across 2 AZs with strict `requiredDuringScheduling` `podAntiAffinity` by `kubernetes.io/hostname`, and scaling to 5 replicas leaves the 5th Pod `Pending` on a 4-node cluster. Fix?**
* **Action:** Switch to `preferredDuringScheduling` anti-affinity or **`TopologySpreadConstraints`** (`maxSkew: 1, whenUnsatisfiable: ScheduleAnyway` or zone-level spread). | **Gotcha:** Strict node-level anti-affinity caps replica count at total worker node count.


80. **An EKS cluster upgrade hangs during `kubectl drain` citing `Cannot evict pod as it would violate the pod's disruption budget`. Root cause?**
* **Action:** Check `kubectl get pdb -A`—likely a 1-replica Pod has `minAvailable: 1` (or `100%`), blocking all voluntary evictions! Scale to >=2 replicas or relax PDB to `maxUnavailable: 1`. | **Gotcha:** PDB rounding on percentages (e.g., `50%` on 3 replicas) can also surprise teams during drains.


81. **Your Kafka/SQS worker Pods run idle overnight, yet CPU-based HPA refuses to scale on backlog lag (CPU sits low while waiting on network I/O). Fix?**
* **Action:** Deploy **KEDA** (or core `HPAScaleToZero` Beta default in v1.37 with external metrics) scaling consumers directly on Kafka consumer lag or SQS `ApproximateAgeOfOldestMessage`. | **Gotcha:** Attach a DLQ so one poison-pill message does not pin autoscaling at `maxReplicas`.


82. **A platform team enables both CPU-based `HPA` and `VPA` in `Auto`/`Recreate` mode on the same microservice, triggering constant Pod restarts and scaling spikes. Why?**
* **Action:** Both controllers fight over the same CPU signal! Switch VPA to `Off` (recommendation-only) mode alongside CPU HPA, or drive HPA strictly on RPS/queue lag. | **Gotcha:** Check VPA `InPlaceOrRecreate` options where appropriate, still avoiding duplicate metric conflicts.


83. **On AKS, a noisy batch Deployment lands on the `System` node pool and starves CoreDNS, destabilizing cluster networking. Fix?**
* **Action:** Apply the `CriticalAddonsOnly=true:NoSchedule` taint on the `System` node pool and schedule application workloads onto dedicated `User` node pools via node selectors/tolerations. | **Gotcha:** Confirm system DaemonSets carry matching tolerations before tainting live pools.


84. **A sudden burst of 50 Spring Boot Pods goes `Pending` on EKS; Cluster Autoscaler takes 4+ minutes to launch homogeneous EC2 nodes and misses Spot deals. Upgrade?**
* **Action:** Adopt **Karpenter** (or **EKS Auto Mode**), talking straight to EC2 Fleet APIs to provision right-sized heterogeneous Graviton/Spot/On-Demand nodes in roughly ~45–60 seconds and consolidating idle nodes automatically. | **Gotcha:** On EKS Auto Mode, update inventory scripts because managed instances are hidden from default EC2 list APIs (since April 2026).


85. **Karpenter consolidates an idle node holding a Pod with a 10-minute in-flight report job, terminating it mid-process. Protection?**
* **Action:** Add annotation `karpenter.sh/do-not-disrupt: "true"` on the Pod template (or PDB protecting it) so consolidation skips active long-running jobs. | **Gotcha:** Also check `consolidationPolicy: WhenEmptyOrUnderutilized` vs `WhenEmpty` depending on workload sensitivity.


86. **When nodes run short during peak hours, batch reporting Pods fill the cluster and keep Tier-1 Checkout API Pods `Pending`. Fix?**
* **Action:** Define `PriorityClass` tiers (`tier1-critical: 10000`, `batch-low: 100`) so the scheduler preempts low-priority batch Pods to place Checkout immediately. | **Gotcha:** Ensure low-priority jobs are idempotent and checkpoint state before enabling preemption.


87. **A worker node loses connectivity briefly (`Unknown` for 60s), and all Pods keep sitting there for 5 full minutes before rescheduling. Why?**
* **Action:** Default `node.kubernetes.io/unreachable` and `not-ready` eviction `tolerationSeconds` is `300s`. Lower toleration to e.g. `60–90s` for stateless APIs that recover fast. | **Gotcha:** Too-low values risk unnecessary Pod churn during brief control-plane/network blips.


88. **A Pod stays `Pending` even though `kubectl top nodes` shows nodes at 20% CPU and 30% RAM! Culprit?**
* **Action:** Inspect `kubectl describe node` → `Allocated resources`! Scheduling evaluates **sum of `requests`**, not live utilization. Right-size bloated `requests` using Prometheus p95/VPA data. | **Gotcha:** Over-requested Java Pods routinely waste 50–70% of node capacity.


89. **A developer deploys a Pod with `nodeSelector: { env: prod }` on a cluster whose nodes are labeled `environment: prod`. Outcome?**
* **Action:** Pod remains `Pending` (`0/N nodes matched Pod's node affinity/selector`). Match the exact node label key or use node labels standardized via IaC/NodePools. | **Gotcha:** Confirm labels with `kubectl get nodes --show-labels`.


90. **Multiple Pods run on a cluster behind a shared `AWS Spot` pool and suffer sudden simultaneous 2-minute interruptions. Fix?**
* **Action:** Diversify Karpenter NodePools across multiple instance families using `price-capacity-optimized` allocation, keep a small On-Demand baseline, wire SQS interruption queues, and spread replicas across AZs. | **Gotcha:** Ensure graceful `SIGTERM` handling so active HTTP calls drain within the 2-minute notice window.



## F. Ingress, Gateway API, ALB `ip` Mode, DNS, NetworkPolicies & Cloud Wiring (S91–S110)

91. **You create an EKS `Ingress` (`ingressClassName: alb`), and `ADDRESS` stays blank indefinitely. Triage?**
* **Action:** Run `kubectl describe ingress` and `kubectl logs -n kube-system deployment/aws-load-balancer-controller`. Check subnet tags (`kubernetes.io/role/elb = "1"` public / `internal-elb = "1"` private), LBC IAM/Pod Identity permissions, and `--cluster-name` arg. | **Gotcha:** Missing subnet tags is one of the most frequent Terraform-to-EKS integration bugs.


92. **Switching an EKS ALB Ingress from `target-type: instance` to `target-type: ip` suddenly causes health checks to fail with `Request timed out`. Why?**
* **Action:** In `ip` mode, traffic goes straight from ALB ENI to Pod ENI (bypassing `NodePort`). Update the Node/Pod Security Group to allow inbound traffic on the **container port (`8080`)** strictly from `ALB-SG`. | **Gotcha:** Rules permitting only `30000–32767` silently drop `ip`-mode probes.


93. **Two microservice teams share one External ALB (`group.name: shared-api`), and Team B's Ingress accidentally hijacks `/orders/*` traffic. Fix?**
* **Action:** Set explicit unique `alb.ingress.kubernetes.io/group.order` priority integers across teams and eliminate broad overlapping wildcard `/` rules at higher priority. | **Gotcha:** Without `group.name`, each Ingress provisions a separate billable ALB.


94. **An AKS/EKS Pod intermittently experiences 5-second DNS timeouts resolving `api.stripe.com`, while CPU and memory stay normal. Cause and fix?**
* **Action:** Classic Linux `ndots:5` search-domain amplification + kernel UDP `conntrack` SNAT race. Deploy **NodeLocal DNSCache** (switches upstream queries to TCP), set `ndots: 2` in `dnsConfig`, or append trailing dots on external domains. | **Gotcha:** Verify CoreDNS replica count and CPU throttling alongside it.


95. **A Pod running with `hostNetwork: true` fails to resolve `prometheus.monitoring.svc.cluster.local`. Fix?**
* **Action:** Add `dnsPolicy: ClusterFirstWithHostNet` explicitly in the Pod spec. | **Gotcha:** `hostNetwork: true` defaults to `Default` (node OS DNS), skipping CoreDNS.


96. **You apply a Default-Deny Egress `NetworkPolicy` in `prod`, and immediately ALL microservice-to-microservice calls fail with DNS errors! Fix?**
* **Action:** Add an explicit egress rule permitting UDP and TCP **port `53`** to `kube-system` Pods matching `k8s-app: kube-dns`. | **Gotcha:** Default-deny blocks DNS unless explicitly allow-listed.


97. **A `NetworkPolicy` intended to allow only `app: billing` inside `ns: prod` to reach PostgreSQL accidentally allows *every* Pod in `ns: prod` AND every `app: billing` Pod in `dev`! Why?**
* **Action:** Remove the extra YAML list dash `-` between `namespaceSelector` and `podSelector` so both live inside **one** peer item (logical `AND` instead of `OR`). | **Gotcha:** Always verify blocked connections using a temporary test Pod (`nc -zv`).


98. **You apply strict `NetworkPolicy` YAML on a cluster running a basic overlay (like default Flannel), yet curl tests still pass between restricted namespaces! Why?**
* **Action:** Confirm the CNI actually enforces `NetworkPolicy` (enable Calico, Cilium, Azure NPM, or AWS VPC CNI NetworkPolicy Agent). | **Gotcha:** `kube-apiserver` saves NetworkPolicy objects fine even when no CNI plugin enforces them.


99. **An audit flags your cluster for still running community `kubernetes/ingress-nginx` (which reached EOL in March 2026). Migration plan?**
* **Action:** Migrate routes incrementally to **Gateway API** implementations (NGINX Gateway Fabric, Envoy Gateway/`kgateway`, Traefik, or cloud-native ALB/App Gateway), running both controllers in parallel and cutting DNS smoothly via weighted records. | **Gotcha:** Note F5's separate `nginxinc/kubernetes-ingress` stays maintained, though Gateway API is the future standard.


100. **Two teams on Gateway API need to share one `Gateway` while managing their own TLS listeners independently, without editing the platform team's YAML. Feature?**
* **Action:** Use **`ListenerSet`** (Standard in Gateway API v1.5) combined with **`ReferenceGrant`** for explicit cross-namespace Secret/Service references. | **Gotcha:** Remember cross-namespace references are blocked by default without `ReferenceGrant`.


101. **A public API behind an NLB sees only the worker node IP (`10.0.x.x`) in Spring Boot audit logs instead of the real client IP. Fix?**
* **Action:** Set `externalTrafficPolicy: Local` on the `LoadBalancer` Service (preserving source IP and removing extra SNAT hop) and check NLB health checks on `healthCheckNodePort`. | **Gotcha:** Balance Pods evenly across nodes since `Local` only forwards to Pods on the receiving node.


102. **High-volume microservices inside AZ-A constantly call backend Services hosted on nodes in AZ-B, inflating AWS inter-AZ transfer bills. Fix?**
* **Action:** Enable **Topology Aware Routing** hints on `EndpointSlices` (or `internalTrafficPolicy: Local` for node-local collectors like OpenTelemetry). | **Gotcha:** Topology Aware Routing falls back gracefully if AZ endpoint counts become heavily skewed.


103. **An AWS EKS cluster hits `InsufficientCidrBlocks` scheduling new Pods even though the VPC console reports 400 free IPs! Cause?**
* **Action:** **Subnet fragmentation under VPC CNI Prefix Delegation**—it needs contiguous `/28`-aligned (16-IP) blocks (minimum `/26` subnet). Clean orphaned ENIs, or add a dedicated secondary CGNAT CIDR (`100.64.0.0/16`) via Custom Networking for Pods. | **Gotcha:** Mixing ALBs, RDS, and Lambda ENIs into Pod subnets fragments `/28` blocks quickly.


104. **On Azure AKS, a large cluster using classic `Azure CNI` runs out of VNet subnet IPs during peak HPA scale-outs. Modern fix?**
* **Action:** Plan new clusters on **`Azure CNI Overlay`** (Pods get a massive private overlay CIDR while nodes stay on VNet IPs), or expand the Pod subnet allocation. | **Gotcha:** Classic Kubenet is deprecated/legacy compared to Azure CNI Overlay.


105. **You need F5/CloudFront/External LB health checks hitting NGINX/Envoy Ingress to skip TLS redirect (`301`) loops. How?**
* **Action:** Confirm `X-Forwarded-Proto` header trust on the Ingress/Spring Boot (`server.forward-headers-strategy=framework`) or serve an explicit HTTP health path excluding forced redirect. | **Gotcha:** TLS-terminating ALBs forwarding plain HTTP to Pods frequently trigger infinite `301` loops without `X-Forwarded-Proto`.


106. **You run a canary migration from legacy OpenShift `Routes` + F5 onto EKS/AKS using weighted DNS, and users get randomly logged out during `10%` traffic splits! Culprit?**
* **Action:** Align JWT signing keys/token issuers across both clusters, externalize sessions to Valkey/Redis, and verify CORS/cookie domain scope. | **Gotcha:** In-memory session stickiness breaks across heterogeneous clusters.


107. **A `Service` works when curled via Pod IP (`[http://10.0.10.5:8080](http://10.0.10.5:8080)`), yet curling the `ClusterIP` DNS name hangs! Isolation?**
* **Action:** Check `kube-proxy`/eBPF DaemonSet logs in `kube-system`, inspect `nftables`/`iptables` rules and `conntrack` limits, and verify `EndpointSlice` population. | **Gotcha:** Working Pod-IP curl proves the app and Pod routing are healthy, pinning the fault on `kube-proxy`/Service/DNS.


108. **Wildcard TLS certificates managed by `cert-manager` fail HTTP-01 validation on private clusters. Fix?**
* **Action:** Switch the `ClusterIssuer` solver to **DNS-01** integrated with Route 53/Azure DNS via IRSA/Pod Identity/Workload Identity. | **Gotcha:** Let's Encrypt requires DNS-01 specifically for wildcard (`*.example.com`) certificates.


109. **Deleting a `Service` leaves a lingering Route 53 record pointing at the dead Load Balancer IP, causing intermittent NXDOMAIN/timeout errors. Tool?**
* **Action:** Manage DNS records via **`external-dns`** (tracking ownership TXT records) or IaC; check `policy: sync` vs `upsert-only` carefully to avoid unintended deletions. | **Gotcha:** Stale dangling DNS CNAMEs pointing to deleted cloud LB names also pose subdomain takeover risk!


110. **After upgrading `AWS Load Balancer Controller` in EKS, new `Ingress` objects fail reconciliation with `AccessDenied`. First check?**
* **Action:** Compare release notes for newly added required IAM actions and CRD updates—update the LBC IAM policy and apply vended CRDs before upgrading controller deployments. | **Gotcha:** Skipping CRD/IAM diffs between major/minor controller bumps is a common upgrade breakage.



## G. Storage, StatefulSets, Helm v3→v4 & Argo CD / GitOps (S111–S125)

111. **A single-replica Jenkins `Deployment` mounting an AWS EBS `RWO` PVC gets stuck during rollout with `Multi-Attach error for volume`. Fix?**
* **Action:** Change Deployment `strategy.type` from `RollingUpdate` to **`Recreate`** (terminating old Pod before launching new), or switch to a `StatefulSet` / `RWX` EFS volume. | **Gotcha:** Block `RWO` volumes generally attach to only one worker node at a time.


112. **A `StatefulSet` Pod with a PVC stays `Pending` saying `volume node affinity conflict` across a Multi-AZ cluster. Fix?**
* **Action:** Recreate the `StorageClass` with `volumeBindingMode: WaitForFirstConsumer` so disk provisioning waits until the scheduler chooses the Pod's AZ. | **Gotcha:** `Immediate` mode risks placing disks in AZ-A while constrained Pods can only run in AZ-B.


113. **You edit a `ConfigMap` mounted with `subPath: application.yml`, wait 5 minutes, and the Pod never sees the change! Why?**
* **Action:** Trigger a rolling restart—or remove `subPath` and mount the entire directory so `kubelet` swaps symlinks atomically (~60s). | **Gotcha:** `subPath` binds to a static inode and disables live sync updates.


114. **A large Elasticsearch/Prometheus Pod takes 7 minutes mounting its 500 GB PVC on restart. Fix?**
* **Action:** Add `fsGroupChangePolicy: OnRootMismatch` under `securityContext` (or evaluate ID-mapped mounts with Linux User Namespaces). | **Gotcha:** Default `Always` runs recursive `chown` across every existing file before starting the container.


115. **A deleted PVC stays stuck in `Terminating` state indefinitely, blocking namespace cleanup. Cause?**
* **Action:** Find and remove any Pod (even `Completed`/`Failed` Jobs!) still mounting that PVC so the `kubernetes.io/pvc-protection` finalizer clears. | **Gotcha:** Only patch away finalizers manually after confirming no live process holds the disk.


116. **Your team runs `helm upgrade --install --atomic` inside Jenkins, and after moving to **Helm v4** (Nov 2025) the flag errors out! Fix?**
* **Action:** Replace deprecated flags with Helm v4 equivalents (`--rollback-on-failure` replaces `--atomic`, `--force-replace` replaces `--force`) and test SSA (`Server-Side Apply`) behavior ahead of Helm v3 EOL (**Feb 10, 2027**). | **Gotcha:** Check plugin compatibility too—Helm v4 adds an optional WebAssembly plugin runtime.


117. **A `helm upgrade` fails midway complaining `another operation (install/upgrade/rollback) is in progress`. Safe recovery?**
* **Action:** Confirm no active CI runner is actually executing Helm, check `helm history <release>`, then run `helm rollback <release> <last-deployed-rev>` (never blindly delete release Secrets). | **Gotcha:** Usually triggered by a killed CI agent interrupting a live upgrade.


118. **You update a value inside `values-prod.yaml` feeding a ConfigMap, run `helm upgrade`, and Pods do not restart. Fix?**
* **Action:** Add `checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}` under `spec.template.metadata.annotations` so Helm triggers a rolling restart on config diffs. | **Gotcha:** Pair with `Stakater Reloader` for secrets synced externally outside Helm.


119. **A developer accidentally commits a change removing a `StatefulSet` manifest from Git while Argo CD has `Prune: true`, nearly wiping production! Guardrail?**
* **Action:** Annotate critical PVCs, StatefulSets, and Namespaces with `argocd.argoproj.io/sync-options: Prune=false` and enforce PR CODEOWNERS reviews on deletion diffs. | **Gotcha:** Also check `pruneLast` and disable auto-prune for stateful infra apps.


120. **Argo CD shows a healthy app perpetually stuck `OutOfSync` flipping `spec.replicas` back down while HPA scales up! Fix?**
* **Action:** Remove hardcoded `replicas` from the Deployment template or add `ignoreDifferences` for `/spec/replicas` paired with `RespectIgnoreDifferences=true` in `syncOptions`. | **Gotcha:** Always verify `Self-Heal` respects ignored differences.


121. **A team refactors an Argo CD `ApplicationSet` repository path, and accidentally deletes all 20 live `Application` objects (and their running workloads!). Prevention?**
* **Action:** Set `preserveResourcesOnDeletion: true` in the `ApplicationSet` spec (and use `spec.syncPolicy` protection on critical namespaces) before refactoring generators. | **Gotcha:** Deleting an `Application` with finalizers cascades teardown to all child cluster objects.


122. **You need CRD manifests to deploy *before* custom resources inside one Argo CD sync, otherwise the first sync fails schema validation. Fix?**
* **Action:** Tag CRDs with `argocd.argoproj.io/sync-wave: "-5"` and custom resources with wave `"0"` (plus `SkipDryRunOnMissingResource=true` where needed). | **Gotcha:** `PreSync` hooks can also run prerequisite Flyway migration Jobs cleanly.


123. **A developer runs `kubectl edit deploy` directly during a P1 incident under Argo CD `Self-Heal`—and 30 seconds later the fix vanishes! Workflow?**
* **Action:** Pause Auto-Sync temporarily only during emergencies, or commit the hotfix directly via a fast-tracked Git PR/revert so Argo CD reconciles the fix durably. | **Gotcha:** Never leave Auto-Sync paused permanently—alert if apps stay un-synced past SLA.


124. **Your GitOps repository cannot store raw database passwords, yet microservices expect a native Kubernetes `Secret`. Solution?**
* **Action:** Deploy **External Secrets Operator (ESO)** pointing at AWS Secrets Manager / Azure Key Vault (with Pod Identity / Workload Identity), committing only the `ExternalSecret` YAML reference into Git. | **Gotcha:** If secrets must stay out of `etcd` altogether, use the **Secrets Store CSI Driver** `tmpfs` mount instead.


125. **You need to roll out a `StatefulSet` upgrade on a 3-node Kafka/DB cluster testing pod `2` alone before touching `1` and `0`. Feature?**
* **Action:** Set `updateStrategy.rollingUpdate.partition: 2`, validate `app-2` health in Prometheus/Dynatrace, then lower `partition` to `1` and finally `0`. | **Gotcha:** Gives safe built-in canary rollout ordering without external mesh controllers.



## H. Day-2 Troubleshooting, CI/CD & Observability (S126–S135)

126. **A developer says: "It works locally in Docker on my laptop, but fails in OpenShift/AKS/EKS." Exact checklist?**
* **Action:** Compare: (1) non-root UID / OpenShift random UID permissions, (2) missing env vars/Secrets/ConfigMaps, (3) CPU/RAM limits (OOMKill/CFS), (4) DNS/NetworkPolicy/SG egress, (5) CPU architecture (`arm64` vs `amd64`), and (6) `readOnlyRootFilesystem`. | **Gotcha:** Local Docker Desktop usually runs root with unlimited RAM and zero NetworkPolicies.


127. **An ALB returns `HTTP 502` sporadically on Spring Boot/Tomcat during peak load while CPU is 30%. Culprit?**
* **Action:** **HTTP keep-alive timeout mismatch**—if backend Tomcat closes idle sockets before ALB's 60s idle timeout, ALB writes down a half-closed socket (`502`). Set `server.tomcat.keep-alive-timeout` slightly *higher* (e.g., `65s`) than ALB's idle timeout. | **Gotcha:** Verify `HTTPCode_Target_5XX` vs `HTTPCode_ELB_5XX` in CloudWatch to separate app crashes from proxy resets.


128. **A Jenkins/Azure DevOps deploy succeeds green, yet users still hit the *previous* version of the Spring Boot API. Checks?**
* **Action:** Check whether the Deployment image tag stayed identical (mutable tag + `IfNotPresent`), Helm failed to bump Pod hash/image, or a separate Argo CD app is tracking an old branch. | **Gotcha:** Pin immutable image digests/SHA tags in Git and add post-deploy version smoke tests (`/actuator/info`).


129. **During a Kubernetes incident, Dynatrace/Splunk/Grafana shows latency spiking from 80ms to 3s—while CPU and memory stay normal! Next places to check?**
* **Action:** Trace requests via distributed tracing (Dynatrace/OTel/X-Ray): check downstream DB slow SQL/locks, pool saturation (`HikariCP` pending threads), external SaaS timeouts, DNS 5s delays, `conntrack` drops, or CFS CPU throttling. | **Gotcha:** Latency with low CPU almost always points to I/O waiting, locks, or thread-pool exhaustion.


130. **Your Prometheus server crashes repeatedly with `OOMKilled` after developers added a new custom metric. Culprit?**
* **Action:** **High-cardinality labels!** Check `prometheus_tsdb_head_series` / top series for labels like `user_id`, `order_id`, `pod_ip`, or unbounded URL paths (`/orders/12345`) multiplying time series into millions! | **Gotcha:** Put dynamic IDs in logs/traces (Splunk/Tempo/Dynatrace), never in Prometheus labels.


131. **CloudWatch/Splunk/ELK log ingestion bills doubled overnight with zero user traffic rise. Fast cut?**
* **Action:** Inspect top log-producing namespaces/Pods, drop noisy `200 OK /actuator/health` lines inside Fluent Bit/Filebeat before forwarding, enforce log retention windows, and tone down `DEBUG` logs left active in Prod. | **Gotcha:** Repetitive Java stack traces inside crash loops can burn gigabytes per hour.


132. **An incident team gets paged at 3 AM every night for 85% transient CPU spikes lasting 30 seconds with zero customer errors. Fix?**
* **Action:** Shift alerts to symptom-based **Golden Signals / SLO burn rates** (e.g., 5xx ratio > 1% or p99 > threshold sustained over 5m), routing resource utilization warnings to Slack/tickets instead of PagerDuty. | **Gotcha:** Alert fatigue trains on-call engineers to miss real P1 outages.


133. **During a release, an Azure DevOps YAML pipeline authenticates to AKS using a static downloaded kubeconfig that expires suddenly. Better auth?**
* **Action:** Switch to a least-privilege **Service Connection backed by Managed Identity / Workload Identity federation** (no static expiring tokens/kubeconfigs stored in Variable Groups!). | **Gotcha:** Apply the same OIDC/IAM Role pattern for Jenkins/GitHub Actions against AWS EKS.


134. **A Jenkins agent mounts `/var/run/docker.sock` inside a Kubernetes build Pod on a shared cluster. Security risk & replacement?**
* **Action:** Any PR Dockerfile can spawn a privileged host-mounted container, taking over the worker node and reading kubelet certs/Secrets. Replace with rootless **BuildKit**, **Kaniko**, or isolated ephemeral build runners (CodeBuild). | **Gotcha:** Separate untrusted PR build pools from Prod deploy agents.


135. **You need to capture packets on a live Distroless Pod dropping random TCP connections to an external partner API. How?**
* **Action:** Run `kubectl debug -it <pod> --image=nicolaka/netshoot --target=<app>` and capture via `tcpdump`, `curl -v`, `ss -tulnp`, or `dig` sharing the Pod's live network namespace. | **Gotcha:** Prefer read-only captures and terminate the debug session promptly afterward (note ephemeral containers stay listed in Pod status until Pod replacement).



---

# Tier 3: Advanced Senior DevOps & Platform Scenarios (S136–S200)

## I. Control Plane, `etcd`, API Machinery & Modern K8s v1.35–v1.38 Upgrades (S136–S150)

136. **An `etcd` cluster hits its 2 GB quota and flips read-only (`NOSPACE` alarm)—no Pods or Leases can update. Recovery?**
* **Action:** Confirm alarm (`etcdctl alarm list`), compact old revisions (`etcdctl compact`), run `etcdctl defrag` across members sequentially (avoiding concurrent stalls), disarm the alarm, and prune oversized Helm release Secrets/Events or raise quota (max ~8 GB recommended). | **Gotcha:** Schedule automated auto-compaction and alert at `> 75%` DB usage.


137. **A 4-node self-managed `etcd` cluster loses 2 nodes during rack maintenance and halts the entire API server! Why?**
* **Action:** Raft quorum is $\lfloor N/2 \rfloor + 1$: 4 nodes need **3** alive, so losing 2 breaks quorum (same tolerance as 3 nodes!). Always run **odd counts (3 or 5)** spread across failure domains. | **Gotcha:** Watch `etcd_disk_wal_fsync_duration_seconds` too—slow disks mimic node loss.


138. **A runaway custom operator polls `kube-apiserver` with uncached `LIST Pods` every 2 seconds, causing API timeouts across the cluster. Fix?**
* **Action:** Refactor the controller to use **SharedInformers (List-Watch)** reading from local cache; protect the control plane immediately via **API Priority and Fairness (APF)** `FlowSchema` throttling so heartbeat Leases keep flowing. | **Gotcha:** Combine with `Resilient WatchCache Initialization` (stable in v1.37) to honor `429 Retry-After` during API server restarts.


139. **You are upgrading worker nodes from Kubernetes `v1.34` → `v1.36`, and `kubelet` refuses to start on legacy CentOS/Ubuntu hosts! Two likely breaking changes?**
* **Action:** Verify hosts boot with **`cgroup v2`** (`failCgroupV1` defaults `true` since v1.35!) and **`containerd 2.0+`** (v1.35 was the final release supporting `containerd 1.x`). Also plan migrating `kube-proxy` off deprecated `ipvs` mode to **`nftables`**. | **Gotcha:** Remember `v1.34` hit upstream EOL in October 2026—audit AMIs before starting multi-minor jumps!


140. **A legacy Helm chart specifying `loadBalancerSourceRanges` with a leading zero (`010.0.0.0/8`) suddenly fails validation after upgrading to Kubernetes `v1.38`. Why?**
* **Action:** Fix to canonical CIDR/IP format (`10.0.0.0/8`)—v1.38 enforces stricter IP/CIDR validation rejecting leading zeros and IPv4-mapped IPv6 forms to eliminate parser-mismatch bugs. | **Gotcha:** Scan repos via `--dry-run=server` against a v1.38 staging cluster before upgrading Prod.


141. **Your corporate OIDC provider (Keycloak/Entra) uses a 8192-bit RSA signing key, and logins break after upgrading control plane to `v1.38`. Cause?**
* **Action:** Rotate the OIDC signing key to 2048/3072/4096-bit RSA (or ECDSA)—v1.38's JOSE validation rejects RSA keys larger than 4096 bits. | **Gotcha:** Test IdP/SSO authentication in non-prod first on every minor bump.


142. **A CI script sets `KUBECTL_REMOTE_COMMAND_WEBSOCKETS=false` to force SPDY, and breaks upon upgrading `kubectl` to `v1.38`. Fix?**
* **Action:** Remove deprecated opt-out env vars (`v1.38` tries WebSockets natively with SPDY fallback), and migrate CLI prefs from kubeconfig into `~/.kube/kuberc` (`kubectl.config.k8s.io/v1`). | **Gotcha:** Verify corporate WAFs/proxies pass WebSocket upgrades (`101 Switching Protocols`).


143. **A custom mutating admission webhook with `failurePolicy: Fail` crashes, and now even `CoreDNS` cannot restart inside `kube-system`! Recovery?**
* **Action:** Temporarily delete or patch the webhook configuration to exclude `kube-system` via `namespaceSelector` (or flip to `Ignore`), then harden webhook HA (`>=2` replicas + PDB + tight timeout). | **Gotcha:** Migrate simple defaults/validations to native CEL **`Validating`/`MutatingAdmissionPolicy`** (GA in v1.36) to remove network webhook SPOFs.


144. **An upgraded CRD drops `v1alpha1` before existing custom resources migrate to `v1`, making live objects unreadable! Safe upgrade sequence?**
* **Action:** Serve both versions concurrently, pin `v1` as `storage: true`, configure a conversion webhook if schemas diverge, migrate all stored objects in `etcd`, and only then stop serving `v1alpha1`. | **Gotcha:** Back up `etcd`/Velero before any destructive CRD edit.


145. **Terraform, HPA, and Helm v4 all update the same Deployment object, constantly reverting each other's annotations and fields. Fix?**
* **Action:** Adopt **Server-Side Apply (`--server-side`)** so each tool registers its own `metadata.managedFields` owner rather than fighting over a client-side `last-applied-configuration` annotation. | **Gotcha:** Keep clear boundary ownership (e.g., Terraform owns infra/VPC, Argo CD/Helm owns app workloads).


146. **A namespace stays stuck in `Terminating` for hours after deleting an entire monitoring stack. Diagnosis?**
* **Action:** Check `kubectl get ns <ns> -o yaml` for stuck conditions (`NamespaceContentRemaining` / `NamespaceFinalizersRemaining`)—usually an unavailable **Aggregated API Server** (like a deleted `metrics-server`/`custom.metrics` APIService) blocking discovery! | **Gotcha:** Delete the orphaned broken `APIService` first rather than blindly wiping the namespace finalizer.


147. **During a regulated financial cluster upgrade from `v1.35 → v1.37`, management rejects any risk of in-place add-on/CNI rollback failure. Strategy?**
* **Action:** Execute a **Blue-Green cluster upgrade**: spin up a parallel `v1.37` cluster via Terraform, sync workloads via Argo CD, run synthetic smoke tests, shift DNS/Route 53 weights (`1% → 10% → 50% → 100%`, TTL `60s`), and keep the old cluster warm 24–48h. | **Gotcha:** Higher temporary cloud cost (~2x compute for 48h), much lower rollback anxiety.


148. **A security team wants admission controls active right from API server boot—even before `etcd`-backed webhooks load. Modern K8s feature?**
* **Action:** Use **Manifest-Based Admission Control** (Beta in v1.37) pointing `staticManifestsDir` in `AdmissionConfiguration` to disk-backed static CEL policies. | **Gotcha:** Helps protect against privileged escapes or webhook tampering during bootstrap.


149. **An AI inference Pod wants `1 H100`, falling back gracefully to `2 A100` GPUs if H100 pools run dry. How without brittle node selectors?**
* **Action:** Use **Dynamic Resource Allocation (DRA)** (`DeviceClass`, `ResourceClaimTemplate`, prioritized lists) instead of rigid legacy Device Plugin integer counts. | **Gotcha:** Check cloud driver compatibility (e.g., EKS Auto Mode / Karpenter DRA support).


150. **A cluster upgrade causes `kube-apiserver` to return `429` briefly to custom operators during restart. Expected?**
* **Action:** Likely **Resilient WatchCache Initialization** (stable in v1.37) shedding excess uncached load while rebuilding cache. Configure operators to honor the `Retry-After` header with jittered exponential backoff. | **Gotcha:** Protects `etcd` from startup thundering-herd collapses.



## J. Advanced Networking, eBPF/Cilium, Service Mesh, `conntrack` & Cost (S151–S163)

151. **At 5,000+ Services on a busy EKS/AKS cluster, rolling updates cause multi-second latency spikes syncing `iptables` rules across every node. Upgrade?**
* **Action:** Switch `kube-proxy` to **`nftables`** (replacing linear $O(n)$ `iptables` and deprecated `ipvs`) or adopt **Cilium eBPF** kube-proxy replacement (`O(1)` hash lookups in kernel space). | **Gotcha:** Validate CNI/node kernel version compatibility before switching datapaths.


152. **Healthy worker nodes suddenly drop random outbound TCP connections during traffic spikes with normal CPU/RAM/disk. `dmesg` check?**
* **Action:** Check `dmesg | grep conntrack` for `nf_conntrack: table full, dropping packet` and inspect `node_nf_conntrack_entries` in Prometheus! Fix by enabling HTTP keep-alive connection reuse in apps and tuning `nf_conntrack_max` / hashsize via sysctl. | **Gotcha:** Short-lived unpooled client connections saturate conntrack far faster than raw RPS suggests.


153. **Your team wants zero-trust mTLS across 400 Java microservices, but adding Envoy sidecars doubles container count and adds gigabytes of RAM tax. Alternative?**
* **Action:** Evaluate **Istio Ambient Mesh** (sidecarless L4 `ztunnel` DaemonSet per node + optional shared L7 `waypoint` proxies) or Cilium eBPF mTLS. | **Gotcha:** Ambient decouples mesh proxy upgrades from application Pod restarts.


154. **PCI-DSS auditors mandate that `payments` Pods may *only* make outbound HTTPS calls to `api.stripe.com`—no arbitrary public IPs. Tool?**
* **Action:** Core `NetworkPolicy` only filters IPs/ports (L3/L4)—deploy **CiliumNetworkPolicy (`toFQDNs`)**, a Service Mesh egress gateway, or an explicit Squid/Envoy egress proxy enforcing domain allowlists. | **Gotcha:** Beware shared CDN IPs rotating behind domain names if attempting static CIDR firewall rules.


155. **A global multi-team platform wants JWT validation via Keycloak, per-tenant rate limits, and weighted canary splits (`95/5`) at the cluster edge without custom NGINX snippets. Architecture?**
* **Action:** Deploy **Envoy Gateway** implementing **Gateway API** (`Gateway`, `ListenerSet`, `HTTPRoute`, `SecurityPolicy` external auth/JWT & rate-limit filters) backed by Envoy. | **Gotcha:** Standard `HTTPRoute` avoids vendor lock-in across AWS, Azure, and on-prem clusters.


156. **You run an AWS NAT Gateway serving EKS private subnets, and peak traffic triggers `ErrorPortAllocation` drops calling one payment partner IP. Fix?**
* **Action:** Attach secondary Elastic IPs (up to 8 total per NAT GW = ~440k SNAT ports), run 1 NAT GW per AZ, enable HTTP keep-alive pooling in Spring Boot `WebClient`/`RestClient`, and add S3/ECR VPC Endpoints. | **Gotcha:** Also check `IdleTimeoutCount`—NAT GW drops idle TCP sockets after `350s`.


157. **After migrating to Istio/Linkerd sidecar mesh, an `initContainer` database migration fails saying `Network unreachable`! Cause?**
* **Action:** Sidecar proxy starts *after* legacy initContainers unless configured as a Native Sidecar, so outbound traffic fails if iptables redirection activates before Envoy boots (or hangs after job exit!). Use **Native Sidecars** (`initContainers` + `restartPolicy: Always`) or exclude the Job namespace/port. | **Gotcha:** Common trap in service-mesh migrations with Flyway/Liquibase Jobs.


158. **Two Pods in the same cluster communicate over HTTP, and an attacker who breaches `frontend` calls `POST /admin/refund` on `payments-svc`. Defense?**
* **Action:** Layer defense: L3/L4 `NetworkPolicy` restricting access to needed Services + **mTLS + L7 `AuthorizationPolicy`** validating SPIFFE ServiceAccount identity + HTTP method/path (`GET /status` only). | **Gotcha:** NetworkPolicy alone allows *any* path on allowed port `8080`.


159. **A high-PPS public edge endpoint behind Kubernetes gets hit by a SYN/UDP flood exhausting Ingress CPU before L7 rate limiting runs. Mitigation?**
* **Action:** Push volumetric filtering upstream (CloudFront + AWS Shield/WAF, Azure DDoS/Front Door), and run **Cilium XDP** eBPF on ingress nodes to drop malicious floods before kernel `sk_buff` allocation. | **Gotcha:** Never rely solely on in-cluster Pods to absorb volumetric L3/L4 DDoS floods.


160. **A company with 12,000+ short-lived Pods on EKS hits complete RFC1918 private IPv4 exhaustion across VPC peering links. Architecture fix?**
* **Action:** Migrate new clusters to **IPv6-native / dual-stack** subnets (with Egress-Only IGW + NAT64/DNS64 for legacy IPv4 SaaS) or isolate Pod ranges using non-routed secondary CGNAT CIDRs (`100.64.0.0/16`) + PrivateLink/VPC Lattice. | **Gotcha:** Also cuts AWS public IPv4 hourly charges where public IPs aren't needed.


161. **A platform team runs `istio-proxy` / `envoy` sidecars, and Pods receive `SIGTERM` losing connection to upstream before the app stops! Fix?**
* **Action:** Enable Native Sidecar termination ordering (app stops *before* proxy sidecar!) or configure mesh `holdApplicationUntilProxyStarts` / proxy drain duration matching app `preStop`. | **Gotcha:** Race conditions on shutdown cause brief 503 blips on high-RPS services.


162. **An engineer configures `externalTrafficPolicy: Local` on an NLB Service running 3 nodes where Node 1 has 0 Pods—and 33% of users fail to connect! Why?**
* **Action:** Confirm the cloud NLB uses `healthCheckNodePort` probes so it pulls Node 1 out of rotation automatically, and check `TopologySpreadConstraints` to keep Pods evenly distributed. | **Gotcha:** Older/misconfigured LB health checks forwarding to port `0`/node port without node-health awareness blackhole traffic.


163. **An app migrates from `Ingress` to `Gateway API` needing TLS passthrough for Kafka and raw UDP for VoIP. Which routes?**
* **Action:** Use **`TLSRoute`** (Standard in v1.5) for SNI-based TLS passthrough and **`TCPRoute` / `UDPRoute`** (Standard in v1.6) under `gateway.networking.k8s.io/v1`—no vendor annotations required! | **Gotcha:** Confirm your chosen Gateway controller implements v1.5/v1.6 L4 conformance profiles.



## K. Security, RBAC, OIDC, Supply Chain, Multi-Tenancy & Compliance (S164–S178)

164. **A developer gets a namespace `Role` granting `verbs: ["*"]` on `roles` and `rolebindings` in `dev`—and promptly escalates into deleting cluster-wide policies. How?**
* **Action:** Never hand out wildcard RBAC write permissions (`escalate`, `bind`, `impersonate`). Let GitOps PR pipelines manage RBAC manifests exclusively; audit existing bindings with tools like `rbac-lookup` / `krane`. | **Gotcha:** Kubernetes blocks direct escalation unless those verbs are granted—check `ClusterRoles` especially carefully.


165. **A developer in Prod asks for `get secrets` and `create pods/exec` to "debug faster." How do you satisfy velocity securely?**
* **Action:** Provide read-only access (`get/list/watch` on `pods`, `logs`, `events`, `deployments`—explicitly excluding `secrets`, `pods/exec`, and `port-forward`), dashboards in Dynatrace/Grafana/Splunk, and **time-bound JIT break-glass elevation** logged to SIEM. | **Gotcha:** Both `get secrets` and `pods/exec` (`env`) leak live credentials immediately.


166. **An external penetration test pops an RCE flaw inside a legacy vendor container that *requires* running as UID `0` (root), risking node escape. Mitigation?**
* **Action:** Enable **Linux User Namespaces** (`hostUsers: false`, GA in v1.36) mapping container UID `0` onto an unprivileged host UID range, paired with `RuntimeDefault` seccomp, dropped caps, and network isolation (or Kata/gVisor sandbox). | **Gotcha:** Verify kernel/CRI support (`containerd 2.0+` + ID-mapped mounts) before enforcing fleet-wide.


167. **A compromised CI token pushes a maliciously altered container image reusing an existing tag (`payments:v1.4.2`). How do you stop EKS/AKS from running it?**
* **Action:** Sign immutable image **digests** (not tags!) using **Cosign (Sigstore)** / AWS Signer during trusted CI, enforce ECR/ACR tag immutability, and deploy a **Kyverno** (or Gatekeeper) admission policy rejecting unsigned digests. | **Gotcha:** Pin digest (`@sha256:...`) in GitOps production manifests for full tamper resistance.


168. **After flipping a namespace label to `pod-security.kubernetes.io/enforce: restricted`, 4 legacy Deployments fail to create new Pods after a rollout! Rollout recovery?**
* **Action:** Flip the label back to `warn=restricted` and `audit=restricted` temporarily to keep releases moving, collect every warning (`runAsNonRoot`, `drop ALL`, `seccomp RuntimeDefault`, `allowPrivilegeEscalation: false`), remediate charts, and re-enforce. | **Gotcha:** Test PSA labels in `audit`/`warn` mode for 2+ weeks before turning on `enforce`.


169. **Static CVE scans (`Trivy`, `Inspector`) show zero critical flaws on a clean API image—yet an attacker compromises it at runtime and spawns `/bin/sh`. Catch?**
* **Action:** Deploy **`Falco`** (eBPF kernel syscall runtime detection) alerting SIEM/Slack the instant a Prod container opens a shell, modifies `/etc`, or calls anomalous external C2 IPs—even on zero-day exploits! | **Gotcha:** Pair static CI scanning + runtime eBPF detection; neither replaces the other.


170. **An audit discovers Kubernetes `AuditPolicy` was set to `level: RequestResponse` globally, dumping plaintext database Secrets into Splunk/CloudWatch! Fix?**
* **Action:** Change `secrets` rule to **`level: Metadata`** immediately, purge leaked records, rotate exposed Secrets/credentials, and restrict `RequestResponse` strictly to non-sensitive resource debugging. | **Gotcha:** Also set `level: None` on high-frequency read-only health/heartbeat polls to cut SIEM ingest cost.


171. **Two internal teams need to test conflicting versions of `Cert-Manager` and `Kafka Operator` CRDs on one budget-limited cluster. Solution?**
* **Action:** Deploy **`vCluster`** (virtual Kubernetes control planes isolated inside host namespaces), giving each team its own API server, RBAC, and CRD versions while sharing underlying worker nodes! | **Gotcha:** For *untrusted* external multi-tenant code execution, use separate physical clusters or Kata/gVisor microVMs rather than namespaces or soft vClusters.


172. **An engineer leaves the company, yet retains cached cluster access via an old static kubeconfig client certificate! Prevention?**
* **Action:** Replace static client certs with **OIDC / SSO federation** (Keycloak, Entra ID, AWS IAM Identity Center) issuing short-lived JWTs mapped to corporate groups; offboarding from IdP revokes cluster access quickly. | **Gotcha:** On self-managed `kubeadm` clusters, monitor X.509 expiration dates via Prometheus alerts too.


173. **A developer accidentally commits `env: [{ name: DB_PASS, value: "P@ss123" }]` inside a Helm PR. How do you block it shift-left?**
* **Action:** Run pre-commit/CI secret scanners (`gitleaks`/`trufflehog`), IaC/manifest misconfig scanners (`Checkov`/`Trivy config`), and Kyverno/CEL policies rejecting raw password literals where `ExternalSecret`/`secretKeyRef` belong. | **Gotcha:** Scrub Git history (`git filter-repo`) and rotate the credential if already pushed—deleting in a new commit leaves it exposed!


174. **An OpenShift image migrated smoothly to EKS, then fails going the opposite direction (EKS → OpenShift) with `Permission denied` writing `/var/cache`. Why?**
* **Action:** OpenShift `restricted-v2` SCC runs containers as a **random high UID in group `0` (root group)**! Update Dockerfile permissions (`chgrp -R 0` + `chmod -R g=u`) rather than requesting `anyuid` SCC exemptions. | **Gotcha:** Classic cross-platform image portability gotcha on OpenShift engagements.


175. **Compliance asks whether Kubernetes `Secrets` are encrypted on disk inside `etcd` in your self-managed cluster. Proof & remediation?**
* **Action:** Inspect `--encryption-provider-config` on `kube-apiserver`, enable **`kms` v2** envelope encryption backed by AWS KMS / Azure Key Vault / Vault, and force re-encryption of pre-existing Secrets (`kubectl get secrets -A -o json | kubectl replace -f -`). | **Gotcha:** Enabling encryption only protects *newly written* Secrets until existing ones are rewritten!


176. **A FinTech app requires secrets *never* touch `etcd` at all—even KMS-encrypted. Which secret pattern satisfies this?**
* **Action:** Use the **Secrets Store CSI Driver** mounting secrets straight into Pod memory (`tmpfs`) with syncing-to-K8s-Secret disabled—so Secrets bypass `etcd` completely. | **Gotcha:** Ensure apps re-read rotated mounted files (avoid `subPath`!) when rotation intervals trigger.


177. **A compromised `frontend` Pod tries pivoting to call `kube-apiserver` using its default mounted ServiceAccount token. Hardening?**
* **Action:** Set **`automountServiceAccountToken: false`** at the ServiceAccount/Pod spec for apps that do not call Kubernetes APIs, and rely on short-lived audience-bound projected tokens only where needed. | **Gotcha:** Also check `NodeRestriction` so a compromised node cannot impersonate other nodes or steal unrelated Secrets.


178. **An automated Kubernetes cluster runs `CIS Benchmark` (`kube-bench`) and flags `--anonymous-auth=true` and kubelet port `10255` open. Risk?**
* **Action:** Disable insecure read-only port `10255` (use authenticated `10250` with `Webhook` authorization mode) and verify RBAC blocks unauthenticated `system:anonymous` bindings completely. | **Gotcha:** Pair `kube-bench` checks with Trivy K8s scans inside scheduled compliance pipelines.



## L. Multi-Cluster GitOps, Operators, Crossplane, DR, Migrations & FinOps (S179–S200)

179. **You manage 50 microservices across 10 clusters—hand-editing 500 Argo CD `Application` YAMLs is unmaintainable. Architecture?**
* **Action:** Replace static manifests with **`ApplicationSet`** (`Matrix` generator crossing Cluster labels × Git service dirs), locked down by **`AppProjects`** (restricting repos, destination clusters, and namespaces). | **Gotcha:** Add `preserveResourcesOnDeletion: true` to guard against generator refactors accidentally deleting live apps.


180. **An Argo CD `repo-server` keeps crashing with `OOMKilled` as the monorepo grows. Fix?**
* **Action:** Split oversized monorepos (or enable shallow clone / sparse checkout), tune `--parallelism-limit`, increase `repo-server` memory & Redis cache, and disable unused manifest plugins. | **Gotcha:** Monitor `argocd_git_request_duration_seconds` to catch slow Git hosting throttles too.


181. **A company wants automated metric-gated Canary releases (`5% → 25% → 50% → 100%`) rolling back automatically if p99 latency spikes. Tool?**
* **Action:** Replace standard `Deployment` with **Argo Rollouts** (`strategy.canary`) paired with Gateway API/ALB/Istio traffic splitting and an **`AnalysisTemplate`** querying Prometheus/Dynatrace every minute. | **Gotcha:** Define baseline minimum request volume (`total_requests > 100`) so low-traffic nights don't trigger noisy false rollbacks.


182. **You deploy a major schema-breaking DB update (column rename) inside an Argo CD / Jenkins Blue-Green release and rollback crashes Blue! Prevention?**
* **Action:** Use **Expand-and-Contract**: (1) add nullable new column compatible with both Blue and Green, (2) deploy Green writing both/new, (3) backfill rows, (4) drop old column strictly in a *later* release after the rollback window closes. | **Gotcha:** Avoid bundling `DROP COLUMN` into the same deployment step as app cutover.


183. **A team wants developers to spin up compliant AWS RDS + S3 buckets via GitOps YAML alongside their Helm charts—without opening Jira tickets for Terraform. Option?**
* **Action:** Introduce **Crossplane** with `Compositions` exposing simple CRDs (e.g., `DatabaseClaim`) backed by IAM/Pod Identity, while Terraform continues owning foundational VPC/cluster plumbing. | **Gotcha:** Weigh Crossplane operational complexity (CRD sprawl, controller RBAC) before replacing mature Terraform modules.


184. **Running PostgreSQL inside Kubernetes with raw `StatefulSet` fails over awkwardly during node crashes, causing split-brain risks. Fix?**
* **Action:** Prefer managed DBs (**Multi-AZ RDS PostgreSQL / Azure Flexible Server**) unless portability/compliance forces in-cluster DBs—in which case adopt a mature Operator like **CloudNativePG** (automated leader election, WAL PITR, fencing) rather than DIY StatefulSets. | **Gotcha:** Highlight operational TCO and backup-drill ownership clearly in Senior architecture discussions.


185. **An entire AWS region hosting your primary EKS cluster experiences an outage. Walk through executing multi-region DR.**
* **Action:** Activate secondary warm/pilot-light DR cluster built identically via Terraform + Argo CD, verify **Aurora Global DB** / replicated DB promotion, flip DNS via **Route 53 ARC Routing Controls** (data-plane health check, avoiding degraded control-plane APIs!), and monitor smoke tests + Synthetic Canaries. | **Gotcha:** Run quarterly GameDays (AWS FIS / LitmusChaos) rather than trusting untested runbooks.


186. **You restore an entire `prod` namespace into a clean DR cluster via **Velero** + CSI Snapshots, and Pods fail referencing old AWS `StorageClass` names and volatile `Events`! Fix?**
* **Action:** Configure Velero restore `storageClassMapping` / `namespaceMapping` configs, exclude volatile resources (`events`, `ciliumendpoints`), and run monthly automated DR restore drills confirming app-level DB consistency. | **Gotcha:** Raw disk snapshots without DB quiesce/WAL archiving risk corrupted recovery on busy writes.


187. **Leadership demands cutting your shared EKS/AKS cluster bill by 35% next quarter *without* degrading p99 latency. Top 5 levers?**
* **Action:** (1) Right-size over-provisioned CPU/RAM `requests` via Prometheus/VPA (`OpenCost`/`Kubecost` + EKS Split Cost Allocation Data in CUR 2.0), (2) Karpenter consolidation + **Spot** (fault-tolerant pools) + **Graviton/ARM64**, (3) `Topology Aware Routing` (cut cross-AZ transfer), (4) `HPA` / KEDA scale-to-zero on idle queues/dev namespaces overnight, (5) drop noisy logs & enforce S3/ECR Gateway Endpoints. | **Gotcha:** Cutting bloated `requests.cpu` alone often yields the fastest zero-risk savings.


188. **Every open GitHub PR spawns a preview namespace (`pr-142`), and within a month 80 stale forgotten preview environments eat $4,000/mo! Fix?**
* **Action:** Use Argo CD **`ApplicationSet` PR Generator** creating isolated namespaces on PR open behind wildcard DNS/TLS and deleting them on PR close/merge—backed by a scheduled TTL sweep cleaning orphan namespaces/DB schemas older than 7 days. | **Gotcha:** Reuse one idle dev Aurora Serverless v2 schema per PR instead of launching 80 RDS instances.


189. **A large migration moves 30 Spring Boot services from PCF/OpenShift to EKS. How do you cut over zero-downtime?**
* **Action:** Stand up parallel EKS cluster via Terraform + Argo CD, map Routes → Ingress/Gateway API + Quay → ECR + SCCs → PSA/Pod Identity, keep shared DB/CDC sync + identical JWT keys, shift **F5/Route 53 weighted routing** (`1% → 10% → 50% → 100%`) gated on Dynatrace/Prometheus SLO parity, and retain legacy warm 48h. | **Gotcha:** Validate firewall rules and outbound proxy whitelists from new EKS NAT IPs weeks prior to cutover.


190. **An entire Worker Node flips to `NotReady` mid-day while EC2 status checks look healthy. Step-by-step host triage?**
* **Action:** Check `kubectl describe node` Conditions (`MemoryPressure`/`DiskPressure`/`PIDPressure`/`KubeletNotReady`) → connect via SSM Session Manager → inspect `systemctl status kubelet containerd`, `journalctl -u kubelet --since "30 min ago"`, `df -h`, `df -i`, `free -m`, and `dmesg -T | grep -i oom`. | **Gotcha:** Hung containerd shims or exhausted inodes frequently mimic healthy-VM `NotReady` states.


191. **A sudden 10x viral launch event hits your Kubernetes platform tomorrow morning. What 5 checks go on your pre-flight list?**
* **Action:** (1) Cloud quotas (EC2 vCPU, NAT GW count, Subnet/Pod IPs), (2) `HikariCP × maxReplicas` vs RDS `max_connections` (+ RDS Proxy), (3) `CoreDNS` replicas + `NodeLocal DNSCache` + `conntrack` limits, (4) warm **ECR Pull-Through Cache** / SOCI lazy image pulls + Predictive pre-scaling, (5) PDBs + rate limits / load shedding (`429`). | **Gotcha:** Validate bottlenecks via k6/Locust load tests at 2–3x projected peak beforehand.


192. **A FinOps lead asks: "Which exact microservice team owns $40k/month of our shared EKS cluster spend?" Solution?**
* **Action:** Enforce `team`/`cost-center` labels via Kyverno/CEL, enable **Amazon EKS Split Cost Allocation Data** inside **AWS CUR 2.0** (Parquet → Athena/QuickSight), activate Cost Allocation Tags in Billing Console, and overlay **OpenCost/Kubecost** dashboards for pod/namespace chargeback. | **Gotcha:** Cost Allocation Tags do *not* apply retroactively before activation.


193. **Platform engineers get overwhelmed writing bespoke Helm charts, Probes, RBAC, and CI pipelines for 40 app squads. Design?**
* **Action:** Build **Golden Paths**: one versioned **Helm library chart** (hardened `securityContext`, OTel/Dynatrace flags, probes, PDBs, NetworkPolicy defaults) + reusable Jenkins Shared Library / Azure DevOps YAML templates + self-service PR onboarding so squads ship compliant services fast. | **Gotcha:** Measure success via reduced lead-time-to-prod rather than forcing rigid ticket gates.


194. **An interviewer notices a rogue container escaped a shared worker node via misconfigured `privileged: true` + `hostPath: /`. Incident containment?**
* **Action:** Isolate immediately (`cordon` node, capture memory/process forensics via `kubectl debug`/SSM/Falco logs, rotate *all* Secrets scheduled onto that node and linked cloud IAM roles!), terminate and replace the compromised host, audit CloudTrail/Kubernetes Audit Logs, and block `privileged`/`hostPath` org-wide via PSA `restricted` / CEL admission. | **Gotcha:** Treat *every* Secret mounted on a compromised worker node as potentially exposed.


195. **A production `Deployment` using Kubernetes `Secrets` synced by ESO fails to pick up a rotated RDS password automatically! Fix?**
* **Action:** Confirm ESO `refreshInterval` updated the K8s Secret, then add **`Stakater Reloader`** (or Spring Cloud/Secrets Manager JDBC credential refresh) so apps refresh pools cleanly without manual `kubectl rollout restart`. | **Gotcha:** Prefer alternating-user DB rotation so in-flight connections survive credential swaps smoothly.


196. **Your team runs `kube-bench` + `Trivy` + `Kyverno` across 5 clusters, generating 2,000 alerts/week nobody reads. How do you make governance actionable?**
* **Action:** Enforce **tiered severity**: hard-block *only* critical exploits/unsigned Prod images/public exposures inside CI/admission, run legacy debt in `warn`/`audit` mode with auto-filed Jira remediation SLAs, and track burndown weekly per team ownership label. | **Gotcha:** Turning on blocking policies overnight without grace periods stalls delivery and encourages bypasses.


197. **A multi-container Spring Boot Pod experiences silent startup crashes only in Prod when deployed via Helm, with zero clear error in `logs --previous`. Next deep checks?**
* **Action:** Check `terminationMessagePath`, `dmesg` / node OOM events (kernel OOM killer leaves empty container logs!), inspect `helm template` rendered YAML diff against QA, verify `ExternalSecret`/ConfigMap diffs, and attach an ephemeral `netshoot` debug container. | **Gotcha:** Silent instant deaths with `Exit Code 137` almost always trace to cgroup/kernel OOM kills.


198. **A leadership VP pushes to move a 3-service greenfield startup app straight onto self-managed EKS + Istio + Kafka Operators + Crossplane. How do you push back diplomatically?**
* **Action:** Frame explicit **trade-off economics**: heavy Kubernetes/mesh/operator platforms carry high Day-2 upgrade and cognitive overhead. Recommend starting simple (**ECS Fargate / App Runner / Managed RDS & SQS**) and migrating to EKS/Istio/Operators only when scale, CRD needs, multi-cloud portability, or team size genuinely warrants it. | **Gotcha:** Senior judgment shows knowing when *not* to over-engineer.


199. **Two SREs disagree during a P1: one wants to patch the failing live Pod via `kubectl edit` + `exec`, the other insists on fixing via Git PR + Argo CD. Your call?**
* **Action:** **Stabilize first, reconcile second:** immediately restore customer SLA using the fastest reversible action (typically `git revert` / Argo CD rollback / scaling; if a quick temporary patch is strictly unavoidable, pause Auto-Sync briefly), announce clearly on the incident bridge, and codify the durable fix through GitOps PR before closing the P1. | **Gotcha:** Leaving undocumented manual fixes live guarantees a repeat outage during the next sync.


200. **Finale Scenario: The interviewer hands you a blank whiteboard and says "Walk me through the nastiest Kubernetes outage you owned, how you isolated it hop-by-hop, and what you changed permanently."**
* **Action:** Deliver a crisp 2-minute **STAR** story: **S**ituation (SLO/impact on checkout/healthcare API), **T**ask (your Senior DevOps ownership), **A**ction (exact hop-by-hop path: LB Target Health → `EndpointSlices` → `describe pod` Exit Code `137` / `logs --previous` → Dynatrace/Splunk/Grafana traces → immediate rollback/resize → root cause fix like `-XX:MaxRAMPercentage=70`, splitting `startup`/`readiness`/`liveness` probes, or `preStop` sleep), **R**esult (exact MTTR + restart drop + permanent Helm library/Kyverno/CEL admission guardrail preventing repeats across teams). | **Gotcha:** Always finish with the *systemic prevention* guardrail, not just the 2 AM firefight.



---

### Fast Spoken Framework for Any Scenario Round

For every scenario above, keep answers inside ~60–90 seconds using four beats:

1. **Isolate the hop / blast radius** *(Is it DNS/LB/Ingress, Service `EndpointSlices`, Pod, or downstream DB?)*
2. **Name the exact first command or telemetry** *(`describe`, `logs --previous`, `get endpointslices`, `dmesg`, target health, Dynatrace/Grafana traces).*
3. **Stabilize → Fix permanently** *(rollback/scale/drain first, then code/Helm/probe/admission guardrail).*
4. **State one trade-off** *(cost vs HA, simplicity vs flexibility, availability vs consistency).*

Want me to drill you live—acting as a strict Round 2 interviewer picking 5 hard scenarios matching your OpenShift → EKS/AKS, Spring Boot, and Terraform stack, scoring each answer out of 10?