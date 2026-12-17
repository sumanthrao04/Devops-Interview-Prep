### Question 1: Walk through the Kubernetes control plane and worker node components and how they interact when you run `kubectl apply`.

---

#### Spoken Interview Answer (45–60 Seconds)

"A Kubernetes cluster has two main parts: the **Control Plane**, which makes global decisions, and the **Worker Nodes**, which run the actual application pods.

When I run `kubectl apply -f deployment.yaml`, the request first hits the **API Server** (`kube-apiserver`), which authenticates, authorizes, and validates it, then saves the desired state into **etcd**, the cluster's key-value store.

Next, the **Controller Manager** notices a new Deployment object in etcd and creates a ReplicaSet and Pod definitions. The **Scheduler** (`kube-scheduler`) watches for unassigned pods, evaluates CPU, memory, and affinity rules, and binds each pod to the best Worker Node.

On that Worker Node, the **kubelet** sees the pod assigned to it, instructs the **Container Runtime** (like containerd) to pull the image and start the container, and **kube-proxy** updates the node's network rules so traffic can route to the pod. Finally, the kubelet reports the pod's `Running` status back to the API Server."

---

#### Visual Flow: What Happens on `kubectl apply`
![What Happens on `kubectl apply`](./Screenshot/kubectl%20apply.png "Kubernetes Architecture Diagram")

```text
[ You ] ──► kubectl apply -f deployment.yaml
                 │
                 ▼
┌─────────────────────────── CONTROL PLANE ───────────────────────────┐
│                                                                     │
│  1. kube-apiserver  ──(writes desired state)──►  2. etcd (Database) │
│        ▲   ▲                                                        │
│        │   │                                                        │
│  3. kube-controller-manager              4. kube-scheduler          │
│     (Creates ReplicaSet & Pods)             (Picks best Worker Node)│
└────────┼────────────────────────────────────────────────────────────┘
         │ (Assigns Pod to Node)
         ▼
┌──────────────────────────── WORKER NODE ────────────────────────────┐
│                                                                     │
│  5. kubelet  ──►  6. Container Runtime (containerd) ──► [ Pod ]     │
│      │                                                              │
│  7. kube-proxy (Updates iptables/IPVS rules for Service networking) │
└─────────────────────────────────────────────────────────────────────┘

```

---

#### Quick Component Reference (For Your Notes)

| Plane | Component | Role |
| --- | --- | --- |
| **Control Plane** | **kube-apiserver** | Front door to the cluster; handles all REST/kubectl requests, auth, and validation. |
| **Control Plane** | **etcd** | Distributed key-value store holding all cluster state and configuration. |
| **Control Plane** | **kube-scheduler** | Selects the optimal Worker Node for newly created pods based on resources and constraints. |
| **Control Plane** | **kube-controller-manager** | Runs control loops (Deployment, Node, ReplicaSet) to keep actual state = desired state. |
| **Control Plane** | **cloud-controller-manager** | Integrates with cloud APIs (AWS/Azure) to provision Load Balancers, EBS/Azure Disks, and Nodes. |
| **Worker Node** | **kubelet** | Node agent that ensures containers described in PodSpecs are running and healthy. |
| **Worker Node** | **Container Runtime** | Pulls images and runs containers (e.g., `containerd`, `CRI-O`). |
| **Worker Node** | **kube-proxy** | Maintains network rules on nodes so Services can route traffic to Pods. |



### Question 2: How does your Red Hat OpenShift experience translate to AKS and EKS?

"Red Hat OpenShift is enterprise Kubernetes under the hood, so about 85 to 90 percent of my day-to-day operational experience translates directly to both AKS and EKS.

Core Kubernetes objects—like Pods, Deployments, Services, ConfigMaps, Secrets, Horizontal Pod Autoscaling, RBAC, and troubleshooting with `oc` or `kubectl`—work identically across all three platforms.

The main differences are the cloud-specific abstractions around the cluster. For example, in OpenShift I worked with Projects, Routes, Quay, and SCCs (Security Context Constraints). On AKS, those map directly to Namespaces, Ingress Controllers (like NGINX or Application Gateway Ingress Controller), Azure Container Registry (ACR), and Azure RBAC / Workload Identity. On EKS, they map to Namespaces, AWS Load Balancer Controller, ECR, and IRSA (IAM Roles for Service Accounts).

Because I already manage multi-cluster enterprise workloads, rolling/canary releases, and pod-level troubleshooting in OpenShift—alongside hands-on AWS and Azure networking—ramping up on AKS or EKS is completely seamless."

#### Quick Mapping Table

| Concept | Red Hat OpenShift | Azure Kubernetes Service (AKS) | Amazon EKS |
| :--- | :--- | :--- | :--- |
| CLI Tool | `oc` (superset of `kubectl`) | `kubectl` + `az aks` | `kubectl` + `aws eks` / `eksctl` |
| Isolation | Projects (Namespaces + RBAC) | Namespaces | Namespaces |
| External Traffic | OpenShift Routes (HAProxy) | Ingress (NGINX / AGIC) | Ingress (AWS ALB Controller / NGINX) |
| Container Registry | Red Hat Quay / Internal Registry | Azure Container Registry (ACR) | Amazon ECR |
| Pod Identity / IAM | ServiceAccounts + SCCs | Azure Workload Identity | IRSA (IAM Roles for Service Accounts) |
| Node Management | MachineSets | System & User Node Pools | Managed Node Groups / Karpenter / Fargate |
| Control Plane | Self-managed / ROSA / ARO | Managed by Azure (Free/Standard) | Managed by AWS |


### Question 3: What is the difference between a Deployment, StatefulSet, DaemonSet, and Job?

#### Spoken Interview Answer (45–60 Seconds)
"In Kubernetes, we choose the workload controller based on whether the application is stateless, stateful, node-level, or batch-based.

A **Deployment** is for stateless applications—like our Java/Spring Boot REST APIs or React frontends. Pods are interchangeable, get random names, share the same configuration, and support rolling updates and rollbacks seamlessly.

A **StatefulSet** is for stateful workloads—like PostgreSQL, Kafka, or Elasticsearch—where each pod needs a stable, predictable network identity (like `db-0`, `db-1`), ordered startup and scaling, and its own dedicated PersistentVolumeClaim that stays attached even if the pod restarts.

A **DaemonSet** ensures that a copy of a pod runs on every (or selected) worker node in the cluster. We use it for node-level agents like Fluent Bit/Filebeat for log shipping, Prometheus Node Exporter for metrics, or CNI networking plugins.

A **Job** runs a pod to completion for one-off batch tasks—like database schema migrations or data backfills—and a **CronJob** runs those Jobs on a schedule, like nightly backups."

#### Quick Comparison Table

| Controller | Workload Type | Pod Identity & Storage | Scaling / Update Behavior | Common Use Cases |
| :--- | :--- | :--- | :--- | :--- |
| **Deployment** | Stateless | Random pod names (`app-7d8f9`), shared/ephemeral storage | Parallel scaling, rolling updates & easy rollbacks | REST APIs (Spring Boot, Node.js), web frontends |
| **StatefulSet** | Stateful | Stable DNS & ordinal names (`db-0`, `db-1`), dedicated PVC per pod | Ordered creation (`0 -> 1 -> 2`) & reverse termination (`2 -> 1 -> 0`) | Databases (PostgreSQL, MySQL), Kafka, Redis Cluster, Elasticsearch |
| **DaemonSet** | Node-level agent | 1 pod per worker node (automatically added to new nodes) | Scales automatically with cluster nodes | Log shippers (Fluent Bit, Filebeat), monitoring agents (Node Exporter, Dynatrace OneAgent) |
| **Job / CronJob** | Batch / Scheduled | Runs until exit code `0` (success), then terminates | Controlled via `completions` and `parallelism` | DB migrations, report generation, scheduled backups |


### Question 3 (Add-on): Sample Kubernetes Manifests — Deployment, StatefulSet, DaemonSet & Job

---

#### 1. Deployment (Stateless App — e.g., Spring Boot API)
**Key fields to notice:** `apiVersion: apps/v1`, `replicas`, and `strategy` (RollingUpdate).

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: springboot-api
  namespace: prod
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: springboot-api
  template:
    metadata:
      labels:
        app: springboot-api
    spec:
      containers:
        - name: api
          image: myregistry/springboot-api:1.0.0
          ports:
            - containerPort: 8080
          resources:
            requests:
              cpu: "250m"
              memory: "512Mi"
            limits:
              cpu: "500m"
              memory: "1Gi"
```

---

#### 2. StatefulSet (Stateful App — e.g., PostgreSQL)
**Key fields to notice:** `apiVersion: apps/v1`, `serviceName` (links to a Headless Service for stable DNS like `postgres-0`), and `volumeClaimTemplates` (gives every pod its own dedicated PVC).

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: prod
spec:
  serviceName: "postgres-headless"   # Required for stable pod DNS (postgres-0.postgres-headless)
  replicas: 2
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:15
          ports:
            - containerPort: 5432
          volumeMounts:
            - name: pgdata
              mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:              # Creates a dedicated PVC per pod (pgdata-postgres-0, pgdata-postgres-1)
    - metadata:
        name: pgdata
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: "managed-csi" # e.g., AKS Azure Disk / EKS gp3
        resources:
          requests:
            storage: 20Gi
```

---

#### 3. DaemonSet (Node-Level Agent — e.g., Fluent Bit Log Shipper)
**Key fields to notice:** `apiVersion: apps/v1`, **NO `replicas` field** (Kubernetes automatically schedules 1 pod per node), and `hostPath` volume to read node logs.

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: fluent-bit
  namespace: logging
spec:
  # Notice: No 'replicas' field here — runs 1 pod on every eligible worker node
  selector:
    matchLabels:
      app: fluent-bit
  template:
    metadata:
      labels:
        app: fluent-bit
    spec:
      tolerations:                   # Optional: allows running even on tainted nodes
        - operator: Exists
      containers:
        - name: fluent-bit
          image: fluent/fluent-bit:2.2
          volumeMounts:
            - name: varlog
              mountPath: /var/log
              readOnly: true
      volumes:
        - name: varlog
          hostPath:
            path: /var/log
```

---

#### 4. Job (Run-to-Completion Task — e.g., DB Migration)
**Key fields to notice:** `apiVersion: batch/v1` (NOT `apps/v1`), `completions`, `backoffLimit` (retry count), and `restartPolicy: Never` (or `OnFailure` — cannot be `Always`).

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migration-v2
  namespace: prod
spec:
  completions: 1                     # Number of successful pod runs required
  parallelism: 1                     # How many pods run at the same time
  backoffLimit: 3                    # Max retries before marking the Job as failed
  template:
    spec:
      restartPolicy: Never           # Required for Jobs: must be 'Never' or 'OnFailure'
      containers:
        - name: flyway-migrate
          image: myregistry/db-migrator:2.0
          command: ["./migrate.sh"]
```

---

#### Quick YAML Cheat Sheet (What Changes Per Workload)

| Workload | `apiVersion` | `kind` | Unique / Must-Know `spec` Fields |
| :--- | :--- | :--- | :--- |
| **Deployment** | `apps/v1` | `Deployment` | `replicas`, `strategy` (`RollingUpdate` / `Recreate`) |
| **StatefulSet** | `apps/v1` | `StatefulSet` | `serviceName`, `replicas`, `volumeClaimTemplates` |
| **DaemonSet** | `apps/v1` | `DaemonSet` | **No `replicas`**, often uses `tolerations` & `hostPath` volumes |
| **Job** | `batch/v1` | `Job` | `completions`, `parallelism`, `backoffLimit`, `restartPolicy: Never/OnFailure` |


### Question 4: Explain the difference between ClusterIP, NodePort, LoadBalancer, and Ingress.

#### Spoken Interview Answer (45–60 Seconds)
"In Kubernetes, Services provide a stable IP and DNS name for ephemeral pods, and we choose the type based on how traffic needs to reach them.

**ClusterIP** is the default Service type. It exposes the service only *inside* the cluster on an internal virtual IP—ideal for backend microservices or databases that shouldn't be exposed to the internet.

**NodePort** opens a static port (between `30000–32767`) on every worker node's IP, forwarding traffic to the ClusterIP. It’s mainly used for quick dev/testing or custom on-prem load balancers, not directly in production.

**LoadBalancer** provisions an external cloud Load Balancer—like an Azure Load Balancer on AKS or AWS NLB/ALB on EKS—and gives you a public IP. However, creating a separate LoadBalancer Service for every microservice gets expensive.

That’s why in production we use **Ingress** (which maps to OpenShift Routes). Ingress is a Layer 7 (HTTP/HTTPS) routing resource that sits in front of multiple ClusterIP services, letting us use a *single* external Load Balancer to handle host-based routing, path-based routing (like `/api` vs `/auth`), and SSL/TLS termination."

---

#### Traffic Flow Visual

```text
Internet ──► [ Ingress Controller (1 Cloud LB, L7 HTTP/HTTPS) ]
                    │
        ┌───────────┴───────────┐
   /orders                  /payments
        ▼                       ▼
[ ClusterIP: orders-svc ]   [ ClusterIP: payments-svc ]
        │                       │
        ▼                       ▼
  [ Orders Pods ]         [ Payments Pods ]

```

### Question 4 (Add-on) & Question 5: Sample Manifests + How Kubernetes Ingress Works

---

#### 1. ClusterIP Service (Internal Only — Default)
**Key fields to notice:** `apiVersion: v1`, `kind: Service`, `type: ClusterIP` (default if omitted). Only reachable inside the cluster.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: orders-svc
  namespace: prod
spec:
  type: ClusterIP               # Internal virtual IP only
  selector:
    app: orders-api             # Matches Pod labels
  ports:
    - protocol: TCP
      port: 80                  # Port other pods call (http://orders-svc:80)
      targetPort: 8080          # Port the Spring Boot container listens on
```

---

#### 2. NodePort Service (Exposes Static Port on Every Worker Node)
**Key fields to notice:** `type: NodePort` + `nodePort` (must be between `30000–32767`).

```yaml
apiVersion: v1
kind: Service
metadata:
  name: orders-nodeport
  namespace: dev
spec:
  type: NodePort
  selector:
    app: orders-api
  ports:
    - protocol: TCP
      port: 80                  # Internal ClusterIP port
      targetPort: 8080          # Container port
      nodePort: 30080           # External port on every Node (<NodeIP>:30080)
```

---

#### 3. LoadBalancer Service (Provisions 1 Dedicated Cloud LB)
**Key fields to notice:** `type: LoadBalancer`. On AKS, Azure creates an Azure Load Balancer; on EKS, AWS creates an NLB/CLB.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: orders-lb
  namespace: prod
spec:
  type: LoadBalancer            # Triggers Cloud Controller Manager to create a Cloud LB
  selector:
    app: orders-api
  ports:
    - protocol: TCP
      port: 443
      targetPort: 8080
```

---

#### 4. Ingress Resource (Layer 7 HTTP/HTTPS Routing — Production Standard)
**Key fields to notice:** `apiVersion: networking.k8s.io/v1`, `kind: Ingress` (NOT `Service`), `ingressClassName`, `tls`, and `rules` routing to **ClusterIP** services.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  namespace: prod
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx       # Tells which Ingress Controller handles this (e.g., nginx, azure-application-gateway, alb)
  tls:                          # SSL/TLS Termination at the Ingress layer
    - hosts:
        - app.example.com
      secretName: app-tls-cert  # K8s Secret holding TLS cert & private key
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /orders
            pathType: Prefix
            backend:
              service:
                name: orders-svc      # Internal ClusterIP Service
                port:
                  number: 80
          - path: /payments
            pathType: Prefix
            backend:
              service:
                name: payments-svc    # Another Internal ClusterIP Service
                port:
                  number: 80
```

---

#### Visual Flow:Kubernetes, Services
![Kubernetes Services](./Screenshot/Kubernetes-Services.png "Kubernetes Services")

### How Ingress Actually Works Under the Hood (Question 5)

Think of **Ingress** as two separate pieces—this is the #1 thing interviewers test:

1. **The Ingress Resource (The Rules — YAML file above):** Just a blueprint/rulebook saying *"send `/orders` to `orders-svc` and `/payments` to `payments-svc`."* By itself, applying an Ingress YAML **does nothing** unless an Ingress Controller is installed.
2. **The Ingress Controller (The Actual Engine/Proxy):** A reverse proxy running inside the cluster (like **NGINX Ingress Controller**, **AKS Application Gateway Ingress Controller [AGIC]**, or **AWS Load Balancer Controller**). It continuously watches the Kubernetes API Server for Ingress YAML changes and automatically updates its routing config.

#### Step-by-Step Traffic Flow
1. **DNS:** User opens `https://app.example.com/orders`. DNS points to **1 single Cloud Load Balancer** (public IP).
2. **Cloud LB → Ingress Controller:** The Cloud LB forwards traffic to the Ingress Controller pod (or directly to Azure App Gateway / AWS ALB if using cloud-native controllers).
3. **TLS Termination & Rule Matching:** The Ingress Controller decrypts HTTPS using `app-tls-cert`, reads the URL path (`/orders`), and matches it against your `Ingress` YAML rules.
4. **Forwarding to Pods:** It forwards the request to the backend `orders-svc` (ClusterIP) endpoints—and directly to a healthy **Orders Pod** on port `8080`.

*(OpenShift Note: In OpenShift, you already used this exact concept—OpenShift **Routes** are the YAML rules, and the built-in **HAProxy Router** is the Ingress Controller.)*

---

#### Spoken Interview Answer for Question 5 (45 Seconds)
"An Ingress works through two components: the **Ingress Resource**, which is the YAML defining host, path, and TLS routing rules, and the **Ingress Controller**, which is the actual reverse proxy—such as NGINX, AKS Application Gateway Ingress Controller, or AWS ALB Controller—that enforces those rules.

When external HTTPS traffic hits our single cloud load balancer, the Ingress Controller terminates TLS, inspects the Layer 7 HTTP host and path like `/orders` or `/payments`, and routes the request to the matching internal ClusterIP service's pod endpoints. If we add a new microservice, the controller watches the Kubernetes API Server and dynamically updates its routing table with zero downtime."

---

#### Quick YAML Cheat Sheet

| Resource | `apiVersion` | `kind` | Key Differentiator in `spec` |
| :--- | :--- | :--- | :--- |
| **ClusterIP** | `v1` | `Service` | `type: ClusterIP` (internal only) |
| **NodePort** | `v1` | `Service` | `type: NodePort` + `nodePort: 30000-32767` |
| **LoadBalancer** | `v1` | `Service` | `type: LoadBalancer` (creates 1 Cloud LB) |
| **Ingress** | `networking.k8s.io/v1` | `Ingress` | `ingressClassName`, `tls`, `rules` -> `paths` -> `backend.service` |

### Question 6: Explain `startupProbe`, `readinessProbe`, and `livenessProbe` — and how to configure them for a Java/Spring Boot application.

#### Spoken Interview Answer (45–60 Seconds)
"In Kubernetes, `kubelet` uses three health probes to manage container lifecycle and traffic routing, and configuring them properly is critical for Java/Spring Boot apps because the JVM can be slow to boot.

1. **`startupProbe`** checks if the application has finished initializing. While it runs, `liveness` and `readiness` probes are paused. This prevents Kubernetes from prematurely killing a slow-starting Spring Boot app during cold starts or heavy bean initialization.
2. **`readinessProbe`** checks if the pod is ready to receive user traffic. If it fails—for example, during warm-up or a temporary downstream issue—Kubernetes removes the pod's IP from the Service endpoints so no traffic hits it, *without* restarting the container.
3. **`livenessProbe`** checks if the application is still alive and not stuck in a deadlock. If it fails repeatedly, `kubelet` restarts the container.

In Spring Boot 2.3+, I enable Actuator's built-in Kubernetes probes (`management.endpoint.health.probes.enabled=true`), which automatically expose `/actuator/health/liveness` and `/actuator/health/readiness`. A key production rule I follow is keeping external database checks out of the `livenessProbe` so a temporary DB blip doesn't trigger a cascading restart storm across all pods."

---

#### Quick Comparison Table

| Probe | Question It Answers | Action on Failure | Spring Boot Actuator Endpoint |
| :--- | :--- | :--- | :--- |
| **`startupProbe`** | *"Has the JVM/app finished starting up?"* | Kills & restarts container (pauses liveness/readiness until it passes) | `/actuator/health/liveness` (or `/actuator/health`) |
| **`readinessProbe`** | *"Is this pod ready to serve live traffic?"* | Removes pod IP from Service endpoints (stops traffic; **NO restart**) | `/actuator/health/readiness` |
| **`livenessProbe`** | *"Is the app still alive or deadlocked?"* | Kills & **restarts** the container | `/actuator/health/liveness` |

---

### Step-by-Step Tutorial: Configuring Probes in Spring Boot + Kubernetes

#### Step 1: Add Spring Boot Actuator Dependency (`pom.xml`)
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

#### Step 2: Enable Kubernetes Probe Endpoints (`application.yml`)
Spring Boot automatically activates these when running inside Kubernetes, or you can explicitly enable them:
```yaml
management:
  endpoint:
    health:
      probes:
        enabled: true              # Exposes /actuator/health/liveness & /actuator/health/readiness
      show-details: never          # Keep details hidden in prod for security
  endpoints:
    web:
      exposure:
        include: health,info,prometheus
```
* `/actuator/health/liveness` → Returns `200 OK` (`LivenessState.CORRECT`) if the internal app state is healthy.
* `/actuator/health/readiness` → Returns `200 OK` (`ReadinessState.ACCEPTING_TRAFFIC`) only when the app is ready to serve requests.

#### Step 3: Configure All 3 Probes in Kubernetes Deployment (`deployment.yaml`)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: springboot-api
  namespace: prod
spec:
  replicas: 3
  selector:
    matchLabels:
      app: springboot-api
  template:
    metadata:
      labels:
        app: springboot-api
    spec:
      containers:
        - name: api
          image: myregistry/springboot-api:1.0.0
          ports:
            - containerPort: 8080

          # 1. STARTUP PROBE: Gives Spring Boot up to 150s (30 * 5s) to boot JVM
          startupProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            failureThreshold: 30       # Max failed attempts before killing container
            periodSeconds: 5           # Check every 5 seconds

          # 2. READINESS PROBE: Controls when Service sends traffic to this Pod
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            periodSeconds: 10          # Check every 10 seconds
            timeoutSeconds: 3          # Wait max 3s for HTTP 200 response
            failureThreshold: 3        # Remove from Service after 3 failures (30s)

          # 3. LIVENESS PROBE: Restarts Pod if JVM hangs or deadlocks
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            periodSeconds: 15          # Check every 15 seconds
            timeoutSeconds: 3
            failureThreshold: 3        # Restart container after 3 failures (45s)
```

---
#### Visual Flow:startupProbe , readinessProbe , and livenessProbe
![startupProbe`, `readinessProbe`, and `livenessProbe`](./Screenshot/Probes-HealthCheck.png)

#### Key Probe Parameters & Interview Traps
* **`initialDelaySeconds`:** Seconds to wait before the first check (largely replaced by `startupProbe` for slow apps).
* **`periodSeconds`:** How often `kubelet` runs the probe (default: 10s).
* **`timeoutSeconds`:** How long to wait for a response before marking it failed (default: 1s).
* **`failureThreshold`:** Consecutive failures before taking action (default: 3).
* **Probe Methods:** Kubernetes supports `httpGet` (most common for REST/Spring Boot), `tcpSocket` (for DBs/non-HTTP ports), `exec` (running a shell command inside the container), and `grpc`.
* **Production Trap to Mention:** *Never* point `livenessProbe` to an endpoint that checks external dependencies (like RDS/PostgreSQL). If the DB blips for 10 seconds, Kubernetes would restart all your healthy Spring Boot pods simultaneously—causing a **cascading outage**. Put dependency checks only in `readinessProbe` if needed.

#### Troubleshooting Failed Probes
```bash
kubectl describe pod <pod-name> -n prod   # Look at Events: "Liveness probe failed: HTTP probe failed with statuscode: 503"
kubectl logs <pod-name> --previous -n prod
```


### Question 7: A pod is stuck in `CrashLoopBackOff`. Walk through your exact troubleshooting steps.

#### Spoken Interview Answer (45–60 Seconds)
"`CrashLoopBackOff` isn't a root cause itself—it means the container inside the pod keeps starting, crashing, and Kubernetes is applying an exponential backoff delay (10s, 20s, 40s, up to 5 minutes) before restarting it again.

My troubleshooting follows a structured 4-step workflow:
1. **Check Pod Status & Events:** I run `kubectl get pods` and `kubectl describe pod <pod-name>` to inspect the `Last State`, the **Exit Code** (for example, `137` for `OOMKilled` vs `1` for an application error), and any failing `livenessProbe` events.
2. **Inspect Previous Crash Logs:** Because the current container is restarting, I run `kubectl logs <pod-name> --previous` to see the exact stack trace or error printed right before it died.
3. **Verify Configs & Dependencies:** I check mounted ConfigMaps, Secrets, environment variables, and database/service connectivity—and if needed, I use `kubectl debug` with an ephemeral container to inspect the pod without changing the image.
4. **Fix, Redeploy & Verify:** Once I identify the root cause—like tuning JVM memory limits, fixing a missing Secret key, or adding a `startupProbe`—I update the manifest/Helm chart, roll it out, and verify the pod stays `Running` and `READY 1/1`."

---

### Step-by-Step Troubleshooting Commands

```bash
# Step 1: Identify the crashing pod and check RESTARTS count
kubectl get pods -n prod

# Step 2: Check Events, Last State, Reason (OOMKilled / Error), and Exit Code
kubectl describe pod <pod-name> -n prod

# Step 3: Read logs from the PREVIOUS crashed container instance (CRITICAL flag: --previous)
kubectl logs <pod-name> -n prod --previous

# (If the pod has multiple containers, specify -c <container-name>)
kubectl logs <pod-name> -c <container-name> -n prod --previous

# Step 4: Check recent cluster-level events sorted by time
kubectl get events -n prod --sort-by='.lastTimestamp'

# Step 5: Verify ConfigMaps / Secrets referenced by the pod
kubectl get cm,secret -n prod

# Step 6: Deep debug if the container crashes too fast for kubectl exec
kubectl debug -it <pod-name> -n prod --image=busybox --target=<container-name>
```

---

### Real-World Production Scenario Walkthrough (Java / Spring Boot)

**The Alert:** After a new release of `orders-api` in EKS/AKS/OpenShift, pods enter `CrashLoopBackOff` with `RESTARTS: 4`.

1. **Run `kubectl describe pod orders-api-7d9f9-xk29b -n prod`:**
   * Under `Containers -> Last State`, you see:
     ```text
     Last State:     Terminated
       Reason:       Error
       Exit Code:    1
     ```
   * *(If it had said `Reason: OOMKilled` and `Exit Code: 137`, you would immediately know it's a memory limit issue.)*

2. **Run `kubectl logs orders-api-7d9f9-xk29b -n prod --previous`:**
   * At the bottom of the Spring Boot stack trace, you see:
     ```text
     org.springframework.beans.factory.BeanCreationException:
     Could not resolve placeholder 'DB_PASSWORD' in value "${DB_PASSWORD}"
     ```
   * **Root Cause Found:** A new environment variable or Kubernetes Secret key (`DB_PASSWORD`) was missing or misspelled in the Deployment/Helm `values-prod.yaml`.

3. **Fix & Verify:**
   * Update the Secret (or External Secret / Azure Key Vault / AWS Secrets Manager mapping) and fix the key name in the Deployment/Helm chart.
   * Trigger a clean rollout: `kubectl rollout restart deployment/orders-api -n prod` (or `helm upgrade`).
   * Watch until healthy: `kubectl get pods -n prod -w` → `STATUS: Running`, `READY: 1/1`.

---

#### Visual Flow:CrashLoopBackOff
![CrashLoopBackOff](./Screenshot/CrashLoopBackOff.png "Kubernetes Services")
### Common Scenarios That Cause `CrashLoopBackOff` (Cheat Sheet)

| Scenario / Root Cause | Typical Exit Code / Event | How to Fix |
| :--- | :--- | :--- |
| **Out of Memory (OOMKilled)** | **Exit Code `137`** (`Reason: OOMKilled`) | Increase `resources.limits.memory`; for Java apps, add `-XX:MaxRAMPercentage=75` so the JVM respects container cgroups. |
| **Application Bug / Unhandled Exception** | **Exit Code `1`** (`Reason: Error`) | Check `kubectl logs --previous` for stack traces; roll back to previous image tag (`kubectl rollout undo`) while devs fix code. |
| **Missing Env Var / ConfigMap / Secret** | **Exit Code `1`** (App fails on startup) | Verify `envFrom` / `secretKeyRef` names and keys match actual ConfigMaps/Secrets in that namespace. |
| **Database / Dependency Unreachable** | **Exit Code `1`** (Connection refused / timeout) | Check Service DNS, Security Groups / NSGs, NetworkPolicies, or DB credentials. |
| **Aggressive `livenessProbe`** | **Exit Code `137` / `143`** (`Liveness probe failed` in Events) | Add a `startupProbe` or increase `initialDelaySeconds` / `failureThreshold` so slow JVM apps finish booting. |
| **Bad Command / Entrypoint / Permissions** | **Exit Code `126` or `127`** (Permission denied / Command not found) | Fix `command`/`args` in YAML, `ENTRYPOINT` in Dockerfile, or `securityContext` (`runAsNonRoot` / file permissions). |
| **Port Already in Use / Misconfigured** | **Exit Code `1`** (`Address already in use`) | Ensure two containers in the same pod don't bind to the same port. |

https://www.youtube.com/watch?v=1q7VwfApOLY


### Question 8: A pod is killed with `OOMKilled` (Exit Code 137). How do you diagnose and fix it, especially for JVM workloads?

#### Spoken Interview Answer (45–60 Seconds)
"`OOMKilled` with **Exit Code 137** (`128 + 9`, meaning `SIGKILL`) occurs when a container exceeds its configured Kubernetes `resources.limits.memory`—or when the worker node itself runs out of RAM—and the Linux kernel's cgroup OOM killer abruptly terminates the process.

My troubleshooting follows a 4-step workflow:
1. **Confirm OOM & Inspect Limits:** I run `kubectl describe pod <pod-name>` to verify `Last State: Terminated`, `Reason: OOMKilled`, and `Exit Code: 137`, then check the pod's `requests` and `limits` alongside live memory usage via `kubectl top pod` or Grafana/Prometheus.
2. **Identify the Root Cause:** I look at the memory trend—a sudden spike usually means the limit is too low for peak traffic, a steady upward sawtooth indicates an application memory leak, and for Java/Spring Boot pods it's very often a **JVM cgroup mismatch** where heap + off-heap memory (Metaspace, thread stacks, native buffers) exceeds the container limit.
3. **Apply the Right Fix:** For JVM workloads, I never set heap equal to the container limit. Instead, I use `-XX:MaxRAMPercentage=75.0` via `JAVA_TOOL_OPTIONS`—leaving 20–25% headroom for Metaspace and OS overhead—and tune `resources.limits.memory` accordingly. If a memory leak is suspected, I enable `-XX:+HeapDumpOnOutOfMemoryError` or capture a heap dump with `jmap` for the dev team.
4. **Redeploy & Verify:** I roll out the updated Deployment or Helm chart and monitor memory utilization and restart counts over 24–48 hours to confirm zero OOM restarts."

---

### Step-by-Step Troubleshooting Commands

```bash
# Step 1: Confirm OOMKilled status, Exit Code 137, and current memory limits
kubectl describe pod <pod-name> -n prod
# Verification: Look under 'Last State' for 'Reason: OOMKilled' and 'Exit Code: 137', and check 'Limits: memory'.

# Step 2: Check real-time CPU & memory consumption of pods and nodes
kubectl top pod <pod-name> -n prod --containers
kubectl top nodes
# Verification: Compare container memory usage (Mi/Gi) against its limit, and check if the node itself is under MemoryPressure.

# Step 3: Check cluster events for OOM or node eviction warnings
kubectl get events -n prod --sort-by='.lastTimestamp' | grep -i -E "oom|evict|kill"
# Verification: Confirm whether the kill was container-limit OOM or node-level eviction.

# Step 4: Check previous logs (Note: OOMKilled often leaves NO app stack trace because SIGKILL is instant)
kubectl logs <pod-name> -n prod --previous --tail=100
# Verification: Look for 'java.lang.OutOfMemoryError' (JVM heap OOM) vs. abrupt silence (Linux kernel cgroup OOM kill).

# Step 5: Inspect JVM flags & memory settings inside a running pod
kubectl exec -it <pod-name> -n prod -- java -XX:+PrintFlagsFinal -version | grep -iE "MaxHeapSize|MaxRAMPercentage"
# Verification: Confirm MaxHeapSize is ~70-75% of the container's memory limit, NOT 100% or based on the host node's RAM.
```

---

### Real-World Production Scenario Walkthrough (Java / Spring Boot)

**The Incident:** During peak traffic on AKS/EKS/OpenShift, your `payments-api` Spring Boot pods repeatedly restart with `OOMKilled (Exit Code 137)`. Developers insist: *"Our Grafana JVM heap graph was only at 650Mi, and the container limit is 1Gi—why did Kubernetes kill it?"*

1. **Diagnose with `kubectl describe pod payments-api-6c8f9-abc12 -n prod`:**
   * You see:
     ```text
     Limits:
       memory:  1Gi
     Last State:     Terminated
       Reason:       OOMKilled
       Exit Code:    137
     ```
2. **Find the Hidden Culprit (Heap vs. Total Container Memory):**
   * The Dockerfile had hardcoded `-Xmx850m` on a `1Gi` (`1024Mi`) container limit.
   * **Why it crashed:** A Java process uses memory *beyond* the Heap—including **Metaspace**, **Thread Stacks** (1MB per thread × 200 threads = 200MB), **JIT Code Cache**, and **Direct/Native Buffers**.
   * `850Mi (Heap) + 250Mi (Off-Heap/Native) = 1100Mi > 1024Mi Limit` → Linux cgroup OOM killer immediately sends `SIGKILL` (Exit Code 137).
3. **Fix in Kubernetes Deployment / Helm Chart:**
   * Remove hardcoded `-Xmx` from the Dockerfile/entrypoint.
   * Increase container memory limit to `1536Mi` (1.5Gi) and set `JAVA_TOOL_OPTIONS` with `-XX:MaxRAMPercentage=75.0` so the JVM dynamically caps Heap at ~75% and leaves 25% headroom for off-heap memory.
4. **Deploy & Verify:**
   * Apply the manifest (`kubectl apply -f deployment.yaml` or `helm upgrade`) and watch `kubectl get pods -n prod -w` and Grafana memory graphs.
   * **Success Criteria:** `RESTARTS` stays `0`, pod remains `1/1 READY`, and container RSS memory plateaus comfortably below 80% of `limits.memory`.

---

### Production-Ready Kubernetes Manifest Fix (Spring Boot JVM)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payments-api
  namespace: prod
spec:
  replicas: 3
  selector:
    matchLabels:
      app: payments-api
  template:
    metadata:
      labels:
        app: payments-api
    spec:
      containers:
        - name: api
          image: myregistry/payments-api:1.2.0
          ports:
            - containerPort: 8080
          env:
            - name: JAVA_TOOL_OPTIONS
              value: >-
                -XX:MaxRAMPercentage=75.0
                -XX:InitialRAMPercentage=50.0
                -XX:+UseG1GC
                -XX:+ExitOnOutOfMemoryError
          resources:
            requests:
              cpu: "250m"
              memory: "1Gi"          # Guaranteed baseline memory for scheduling
            limits:
              cpu: "1000m"
              memory: "1536Mi"       # Hard cgroup ceiling (leaves ~25% headroom for non-heap JVM memory)
```

---
#### Visual Flow:OOMKilled
![OOMKilled](./Screenshot/OOMKilled.png "OOMKilled")

### Common Root Causes & Fixes Cheat Sheet

| Root Cause | How to Spot It | Permanent Fix |
| :--- | :--- | :--- |
| **JVM Cgroup / Off-Heap Mismatch** | JVM Heap looks normal, but container RSS hits `limits.memory` and gets Exit Code `137` | Use `-XX:MaxRAMPercentage=75.0` (never set `-Xmx` close to container limit); leave 20–25% for Metaspace & threads. |
| **Memory Limit Too Low / Traffic Spike** | Memory spikes cleanly during load tests or peak hours and hits the ceiling | Right-size `resources.limits.memory` using Prometheus/Grafana P99 usage + configure **HPA** to scale out pods. |
| **Application Memory Leak** | Memory graph climbs steadily like a staircase/sawtooth over hours until crash | Add `-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/tmp` (to a mounted volume) or run `jmap` and analyze in Eclipse MAT. |
| **Node-Level OOM (`MemoryPressure`)** | Multiple pods on the same worker node get evicted or killed simultaneously | Check `kubectl describe node`, set proper `requests`/`limits` (avoid `BestEffort` pods), and enable Cluster Autoscaler. |
| **Unbounded Caching / Large Payloads** | Sudden spike right when processing large files/reports or caching objects | Stream large files instead of loading fully into RAM; enforce TTL/max-size on in-memory caches. |

https://www.youtube.com/watch?v=f74bJBgPqZY

https://www.youtube.com/watch?v=wkevk6kYmQY



### Question 9: What causes `ImagePullBackOff` and how do you resolve it on AKS (ACR) or EKS (ECR)?

#### Spoken Interview Answer (45–60 Seconds)
"`ImagePullBackOff` means `kubelet` tried to pull the container image from the registry, failed with `ErrImagePull`, and is now retrying with an exponential backoff delay.

My first step is always `kubectl describe pod <pod-name>` and reading the exact error under **Events**—because the HTTP status code immediately points to the root cause:
1. **`404 Not Found / manifest unknown`:** A typo in the registry URL, repository name, or image tag (or the CI pipeline never pushed that tag). I verify the exact tag exists in ACR, ECR, or Quay.
2. **`401 Unauthorized / 403 Forbidden`:** Authentication or IAM permission failure.
   * On **AKS (with ACR)**, the AKS kubelet managed identity is missing the **`AcrPull`** role on the Azure Container Registry—fixed cleanly by running `az aks update -n <cluster> -g <rg> --attach-acr <acrName>`.
   * On **EKS (with ECR)**, the EKS worker node IAM Role is missing the **`AmazonEC2ContainerRegistryReadOnly`** policy (or the ECR repository policy blocks cross-account pulls).
   * For third-party private registries (like **Quay** or Docker Hub), the `imagePullSecrets` Kubernetes secret is missing, expired, or in the wrong namespace.
3. **Timeout / Rate Limit:** Worker nodes in private subnets lack outbound access to the registry (missing NAT Gateway, VPC Endpoint for ECR, or blocked by NSG/Firewall), or Docker Hub anonymous pull rate limits were hit."

---

### Step-by-Step Troubleshooting Commands

```bash
# Step 1: Identify the pod stuck in ErrImagePull / ImagePullBackOff
kubectl get pods -n prod

# Step 2: Read the exact pull error under Events (CRITICAL: look for 404 vs 401/403 vs timeout)
kubectl describe pod <pod-name> -n prod | grep -A 15 "Events:"

# Step 3: Verify the exact image string and imagePullSecrets configured in the pod spec
kubectl get pod <pod-name> -n prod -o jsonpath='{.spec.containers[*].image}{"\n"}{.spec.imagePullSecrets}'

# Step 4: Check if the image tag actually exists in the registry
# On AKS (Azure Container Registry):
az acr repository show-tags --name <acrName> --repository <repo-name> --output table

# On EKS (Amazon ECR):
aws ecr describe-images --repository-name <repo-name> --region <region>

# Step 5: Verify or fix Registry Authentication
# Fix AKS <-> ACR integration (assigns AcrPull role to AKS kubelet identity):
az aks update -n <aks-cluster> -g <resource-group> --attach-acr <acrName>

# Verify AKS <-> ACR health check built into Azure CLI:
az aks check-acr --name <aks-cluster> --resource-group <resource-group> --acr <acrName>.azurecr.io

# Fix Private Registry (Quay / Docker Hub / Private ACR) via imagePullSecret:
kubectl create secret docker-registry regcred \
  --docker-server=<registry-url> \
  --docker-username=<user> \
  --docker-password=<token> \
  -n prod
```

---

### Real-World Production Scenario Walkthrough (AKS + ACR & EKS + ECR)

**Scenario A — AKS + ACR (`401 Unauthorized`):**
* **The Issue:** A newly provisioned AKS cluster tries to deploy `orders-api` from a private Azure Container Registry (`mycorp.azurecr.io/orders-api:v1.4`), and pods immediately enter `ImagePullBackOff`.
* **Diagnosis:** `kubectl describe pod` shows `Failed to pull image ... unauthorized: authentication required`.
* **Fix:** Instead of managing static admin passwords in Kubernetes secrets, attach the ACR directly to AKS using Azure Managed Identity:
  ```bash
  az aks update -n prod-aks -g prod-rg --attach-acr mycorp
  ```
  This grants the AKS kubelet identity the least-privilege **`AcrPull`** RBAC role on `mycorp.azurecr.io`. Pods pull the image immediately on retry and reach `Running (1/1 READY)`.

**Scenario B — EKS + ECR (Private Subnet Timeout or `403 Forbidden`):**
* **The Issue:** EKS worker nodes in private subnets fail to pull `123456789012.dkr.ecr.us-east-1.amazonaws.com/payments-api:v2.1`.
* **Diagnosis & Fix:**
  * If `403 Forbidden`: Attach `AmazonEC2ContainerRegistryReadOnly` to the EKS Node Group's IAM Role (and check ECR repository policy if pulling cross-account).
  * If `i/o timeout`: Verify the private subnet's Route Table has a route to a **NAT Gateway**, or configure **VPC Interface Endpoints** (`com.amazonaws.<region>.ecr.api`, `ecr.dkr`, plus an **S3 Gateway Endpoint** since ECR stores image layers in S3).

---

### Sample Manifest Using `imagePullSecrets` (For Private Registries like Quay / Docker Hub)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders-api
  namespace: prod
spec:
  replicas: 2
  selector:
    matchLabels:
      app: orders-api
  template:
    metadata:
      labels:
        app: orders-api
    spec:
      imagePullSecrets:
        - name: regcred                  # Must exist in the SAME namespace ('prod')
      containers:
        - name: api
          image: quay.io/myorg/orders-api:1.4.0
          imagePullPolicy: IfNotPresent  # Avoids unnecessary pulls on restarts
          ports:
            - containerPort: 8080
```

---
#### Visual Flow:ImagePullBackOff
![ImagePullBackOff](./Screenshot/ImagePullBackOff.png "ImagePullBackOff")

### Common Root Causes & Fixes Cheat Sheet

| Error in `kubectl describe pod` | Root Cause | Fix |
| :--- | :--- | :--- |
| **`manifest unknown` / `404 Not Found`** | Wrong image name, typo in registry URL, or tag doesn't exist | Check CI build/push logs; fix image repo/tag in Deployment or Helm `values.yaml`. |
| **`401 Unauthorized` / `403 Forbidden` (AKS)** | AKS kubelet identity lacks `AcrPull` role on ACR | Run `az aks update --attach-acr <acr>` or assign `AcrPull` via Terraform (`azurerm_role_assignment`). |
| **`401 Unauthorized` / `403 Forbidden` (EKS)** | Worker Node IAM Role missing ECR read permissions | Attach `AmazonEC2ContainerRegistryReadOnly` to the EKS Node Group IAM Role. |
| **`401 Unauthorized` (Quay / Private Registry)** | Missing, expired, or wrong-namespace `imagePullSecrets` | Recreate `docker-registry` secret in the target namespace and attach it to the PodSpec or ServiceAccount. |
| **`i/o timeout` / `dial tcp`** | Private node cannot reach registry (missing NAT GW / Firewall / NSG) | Check NAT Gateway, NSG/Security Group egress (`443`), or add Private Endpoints (ACR Private Link / ECR + S3 VPC Endpoints). |
| **`429 Too Many Requests`** | Docker Hub anonymous pull rate limit exceeded | Authenticate with a Docker Hub token via `imagePullSecrets`, or mirror/cache base images in ACR/ECR. |


### Question 10: A pod is stuck in `Pending` state. What are the top 5 reasons and how do you check them?

#### Spoken Interview Answer (45–60 Seconds)
"When a pod is stuck in `Pending`, it means the API Server accepted the pod, but `kube-scheduler` cannot find a suitable worker node to place it on. Because no container has started yet, `kubectl logs` will be empty—so my first command is always `kubectl describe pod <pod-name>` to read the `FailedScheduling` message under **Events**.

The top 5 reasons a pod stays `Pending` in production are:
1. **Insufficient CPU or Memory:** The pod's resource `requests` exceed the available *allocatable* capacity on every node. A classic trap here is that `kubectl top nodes` can look low, while `kubectl describe node` shows 98% of CPU/memory is already reserved by existing pod requests.
2. **Unbound PersistentVolumeClaim (PVC):** The pod mounts a volume whose PVC is still `Pending` due to a misconfigured StorageClass, exhausted disk quota, or Availability Zone mismatch.
3. **Node Taints without Matching Tolerations:** Worker nodes have a `NoSchedule` taint (for example, dedicated GPU/system node pools or a cordoned node) that the pod doesn't tolerate.
4. **NodeSelector, Node Affinity, or Pod Anti-Affinity Mismatch:** No node has the required label, or strict anti-affinity prevents scheduling two replicas on the same node/AZ.
5. **Max Pods / IP Exhaustion or Namespace ResourceQuota:** On AKS (Azure CNI) or EKS (VPC CNI), the subnet or node ENI ran out of IP addresses, or the namespace hit its `ResourceQuota` limit.

Once `describe pod` pinpoints the exact blocker, I either scale the node pool / check Cluster Autoscaler, fix the PVC or scheduling rules, or right-size the resource requests, then verify with `kubectl get pods -o wide`."

---

### Step-by-Step Troubleshooting Commands

```bash
# Step 1: Confirm the pod is Pending and has no assigned node (<none>)
kubectl get pods -n prod -o wide
# Verification: STATUS shows 'Pending' and NODE column shows '<none>'.

# Step 2: Read the exact FailedScheduling reason under Events (MOST IMPORTANT STEP)
kubectl describe pod <pod-name> -n prod | grep -A 15 "Events:"
# Verification: Look for 'Warning  FailedScheduling  0/3 nodes are available: ...'

# Step 3: Check node status (Ready vs SchedulingDisabled) and reserved requests (NOT just kubectl top!)
kubectl get nodes
kubectl describe nodes | grep -A 8 "Allocated resources"
# Verification: Check if nodes are cordoned or if Allocated CPU/Memory Requests are near 100%.

# Step 4: Check for unbound PVCs (if the pod uses persistent storage)
kubectl get pvc -n prod
kubectl describe pvc <pvc-name> -n prod
# Verification: Every required PVC should show STATUS 'Bound'; if 'Pending', read PVC Events.

# Step 5: Check node taints, node labels, and namespace ResourceQuotas
kubectl get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints
kubectl get nodes --show-labels
kubectl describe resourcequota -n prod
# Verification: Confirm pod tolerations/nodeSelector match at least one node and namespace quota isn't exceeded.
```

---

### Real-World Production Scenario Walkthrough (The `kubectl top` Trap)

**The Incident:** After scaling `orders-api` from 3 to 6 replicas on AKS/EKS, 2 new pods stay stuck in `Pending`. An engineer checks `kubectl top nodes` and sees nodes are only using **25% actual CPU**, so they are confused why pods won't schedule.

1. **Run `kubectl describe pod orders-api-5f8b9-m2k9p -n prod`:**
   * Under **Events**, you see:
     ```text
     Warning  FailedScheduling  2m  default-scheduler
     0/3 nodes are available: 3 Insufficient cpu.
     ```
2. **Run `kubectl describe node <node-name>` and check `Allocated resources`:**
   * Even though actual usage is 25%, **Requested CPU is at 94%** (`3760m / 4000m`) because developers over-provisioned `requests.cpu: "1000m"` on microservices that only use `150m`.
   * Remember: **`kube-scheduler` schedules based on `requests`, NOT live usage (`kubectl top`) or `limits`.**
3. **Fix & Verify:**
   * Short-term: Scale up the AKS User Node Pool / EKS Managed Node Group (or verify Cluster Autoscaler / Karpenter isn't hitting its max node limit).
   * Long-term: Right-size `resources.requests.cpu` based on Prometheus/Grafana P95 actual usage so nodes aren't artificially full.
   * Run `kubectl get pods -n prod -o wide` → **Success Criteria:** The 2 pending pods immediately bind to a worker node and transition to `Running (1/1 READY)`.

---
#### Visual Flow:Pending State
![Pending State](./Screenshot/Pending.jpeg "Pending State")

### Top 5 Causes & Fixes Cheat Sheet

| # | Cause | Event Message in `kubectl describe pod` | How to Fix |
| :--- | :--- | :--- | :--- |
| **1** | **Insufficient CPU / Memory** | `0/3 nodes are available: 3 Insufficient cpu` (or `memory`) | Lower over-provisioned `requests`, add worker nodes, or increase Cluster Autoscaler max nodes. |
| **2** | **Unbound PVC / Storage** | `pod has unbound immediate PersistentVolumeClaims` or `volume node affinity conflict` | Check `kubectl describe pvc`; fix `storageClassName`, CSI driver permissions, or AZ mismatch. |
| **3** | **Taints & Tolerations** | `3 node(s) had untolerated taint {role: gpu}` or `node.kubernetes.io/unschedulable` | Add matching `tolerations` to the PodSpec, or uncordon a cordoned node (`kubectl uncordon <node>`). |
| **4** | **NodeSelector / Affinity Mismatch** | `3 node(s) didn't match Pod's node affinity/selector` or `didn't match pod anti-affinity` | Verify node labels (`kubectl get nodes --show-labels`) or relax `requiredDuringScheduling` to `preferredDuringScheduling`. |
| **5** | **Pod IP Exhaustion / ResourceQuota** | `Too many pods` / `exceeded quota` | Expand subnet/max-pods per node (Azure CNI / AWS VPC CNI prefix delegation) or increase namespace `ResourceQuota`. |

https://www.youtube.com/watch?v=TAfFLwNXUTI



### Question 11: Explain CPU and memory `requests` vs. `limits` and Kubernetes QoS classes (Guaranteed, Burstable, BestEffort).

#### Spoken Interview Answer (45–60 Seconds)
"In Kubernetes, **`requests`** and **`limits`** control both scheduling and runtime enforcement for every container.

**`requests`** define the guaranteed minimum CPU and memory a container needs. `kube-scheduler` uses *only* `requests` to decide which worker node has enough allocatable capacity to place the pod.

**`limits`** define the hard maximum ceiling enforced by Linux cgroups at runtime, and CPU and memory behave very differently when they hit their limit:
* **CPU is compressible:** If a container exceeds its CPU limit, Kubernetes **throttles** it—the app gets slower, but it is *not* killed.
* **Memory is incompressible:** If a container exceeds its memory limit, the Linux OOM killer immediately terminates it with **`OOMKilled` (Exit Code 137)**.

Based on how `requests` and `limits` are configured, Kubernetes automatically assigns every pod a **Quality of Service (QoS) class**, which determines eviction order when a worker node runs out of memory:
1. **`Guaranteed`** (Highest priority — evicted **last**): Every container in the pod has `requests == limits` for *both* CPU and memory. Best for critical production APIs and stateful databases.
2. **`Burstable`** (Medium priority — evicted **second**): At least one container has a request or limit set, and `requests < limits`. Most common default for apps that need to burst during traffic spikes.
3. **`BestEffort`** (Lowest priority — evicted **first**): No requests and no limits are set on any container. Only suitable for non-critical dev/batch jobs."

---

### Requests vs. Limits Comparison

| Aspect | `requests` (Guaranteed Baseline) | `limits` (Hard Ceiling) |
| :--- | :--- | :--- |
| **Who uses it?** | `kube-scheduler` (at scheduling time) | `kubelet` & Linux `cgroups` (at runtime) |
| **Purpose** | Reserves guaranteed CPU/RAM on the node | Prevents a noisy neighbor from starving the node |
| **Units** | CPU: millicores (`250m` = 0.25 vCPU, `1` = 1 vCPU)<br>Memory: `Mi` / `Gi` (`512Mi`, `1Gi`) | Same (`500m`, `1Gi`) |
| **If Exceeded (CPU)** | Pod can burst above request if node has idle CPU | **CPU Throttled** (latency spikes, pod stays alive) |
| **If Exceeded (Memory)** | Pod can use extra RAM if node has free memory | **`OOMKilled` (Exit Code 137)** — container restarted |

---

### Kubernetes QoS Classes & Eviction Priority

When a worker node experiences **`MemoryPressure`**, `kubelet` evicts pods in strict order: **`BestEffort` → `Burstable` → `Guaranteed`**.

| QoS Class | How Kubernetes Assigns It | Eviction Order | Recommended Use Case |
| :--- | :--- | :--- | :--- |
| **`Guaranteed`** | **Every** container has BOTH CPU & Memory `requests == limits` *(Note: if you only set `limits` for both, K8s auto-sets `requests = limits`)* | **3rd (Evicted LAST)** | Tier-1 production APIs (Java/Spring Boot), databases, Kafka, ingress controllers |
| **`Burstable`** | At least one container specifies a CPU or memory request/limit, and does not meet `Guaranteed` criteria | **2nd (Evicted SECOND)** | Standard microservices with bursty traffic (e.g., request `512Mi`, limit `1Gi`) |
| **`BestEffort`** | **No** container in the pod specifies any CPU or memory `requests` or `limits` | **1st (Evicted FIRST)** | Disposable dev/test pods, non-critical background jobs |

---

### Sample YAML Manifests for All 3 QoS Classes

#### 1. Guaranteed QoS (`requests == limits` for both CPU & Memory)
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: payments-api-guaranteed
  namespace: prod
spec:
  containers:
    - name: api
      image: myregistry/payments-api:1.0.0
      resources:
        requests:
          cpu: "500m"
          memory: "1Gi"
        limits:
          cpu: "500m"       # Equals request
          memory: "1Gi"     # Equals request
```

#### 2. Burstable QoS (`requests < limits`)
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: orders-api-burstable
  namespace: prod
spec:
  containers:
    - name: api
      image: myregistry/orders-api:1.0.0
      resources:
        requests:
          cpu: "250m"
          memory: "512Mi"
        limits:
          cpu: "1000m"      # Can burst up to 1 vCPU
          memory: "1Gi"     # Hard OOM ceiling at 1Gi
```

#### 3. BestEffort QoS (No `requests` or `limits` specified)
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: temp-debug-besteffort
  namespace: dev
spec:
  containers:
    - name: debug
      image: busybox
      command: ["sleep", "3600"]
      # No 'resources' block -> Automatically assigned BestEffort QoS
```

---

### Useful `kubectl` Commands

```bash
# Check the QoS class assigned to a specific pod
kubectl get pod <pod-name> -n prod -o jsonpath='{.status.qosClass}{"\n"}'

# List all pods in a namespace alongside their QoS class
kubectl get pods -n prod -o custom-columns=NAME:.metadata.name,QOS:.status.qosClass,STATUS:.status.phase

# Enforce default requests/limits per container in a namespace (prevents BestEffort pods)
kubectl get limitrange -n prod

# Enforce total CPU/Memory cap for an entire namespace
kubectl get resourcequota -n prod
```

---


#### Visual Flow: Kubernetes QoS classes
![Kubernetes QoS classes](./Screenshot/Kubernetes%20QoS%20classes.png "Kubernetes QoS classes")

### Production Best Practices & Interview Traps
* **Trap 1 — Setting CPU Limits Too Low on Java/Spring Boot:** Spring Boot needs a burst of CPU during JVM startup and Garbage Collection. An overly tight CPU limit causes severe **CFS CPU throttling** and slow startup/P99 latency spikes. Many SRE teams set accurate CPU `requests` and either give generous CPU `limits` (or rely on `requests` + HPA) while **always** setting strict Memory `limits`.
* **Trap 2 — Preventing `BestEffort` Pods in Production:** Use a namespace **`LimitRange`** (injects default requests/limits automatically) and **`ResourceQuota`** (requires every pod to specify requests/limits) so no developer accidentally deploys an unbounded pod.
* **Trap 3 — Multi-Container Pods (Sidecars):** If your app container has `requests == limits`, **but** your logging/service-mesh sidecar (like Fluent Bit or Istio) does not, the entire pod drops from `Guaranteed` to **`Burstable`**.

https://www.youtube.com/watch?v=kSFZYbrr3q0

https://www.youtube.com/watch?v=DLVmhu1lFmI

https://www.youtube.com/watch?v=wi5nYorv6jw