## 1. Check the Load Balancer / Ingress Layer First

Confirm whether the **503** is coming from the **AWS ALB** or the **NGINX Ingress Controller**:

- **If using AWS ALB Controller:**
  - **Where to check:** AWS Console → EC2 → Target Groups → **Targets** tab.
  - **What you look for:** Are all targets showing `Unhealthy`, `Unused`, or empty (`0` targets)?
  - Also check **ALB Access Logs (S3)** or **CloudWatch Metrics** (`HTTPCode_ELB_503_Count`) to confirm the ALB itself generated the 503.
- **If using NGINX Ingress Controller:**
  - **Where to check:** Terminal (`kubectl`).
  - **Command:**
    ```bash
    kubectl logs -n ingress-nginx deployment/ingress-nginx-controller --tail=100
    ```
  - **What you look for:** Error messages like `no live upstreams` or `service "orders-svc" does not have any active Endpoint`.

---

## 2. Check Kubernetes Service Endpoints *(The #1 Fastest Check)*

This single command tells you immediately whether Kubernetes has any healthy pods ready to receive traffic:

```bash
kubectl get endpoints <service-name> -n prod
```

- **What you look for:**
  - **Healthy:** Shows a list of Pod IPs (e.g., `10.0.11.24:8080, 10.0.12.19:8080`).
  - **Broken (`<none>`):** Root cause found for 503. When Endpoints are empty, only two things can cause it:
    1. **Label / Selector Mismatch:** The Service's `spec.selector` (e.g., `app: orders-api`) does not match the Pod's `metadata.labels` (e.g., `app: order-service`).
       - Verify with: `kubectl describe svc <service-name> -n prod` and `kubectl get pods --show-labels -n prod`.
    2. **Pods are NOT Ready:** The pods are running, crashing, or failing their `readinessProbe`, so Kubernetes pulled their IPs out of the Service Endpoints.

---

## 3. Check Ingress Rules & Service Port Mapping

If Endpoints **do** have Pod IPs, check that the Ingress is pointing to the right Service name and port:

```bash
kubectl describe ingress <ingress-name> -n prod
```

- **What you look for:**
  - Under **Rules → Backends**, does it say `<error: service "orders-svc" not found>` or show the wrong port?
  - Verify the Ingress `service.port.number` matches the Service `port`, and the Service `targetPort` matches the port your Spring Boot container actually listens on (e.g., `8080`).

---

## 4. Check Pod Status, Readiness Probes & Logs

If Endpoints were empty (`<none>`), inspect the pods:

```bash
kubectl get pods -n prod
kubectl describe pod <pod-name> -n prod
kubectl logs <pod-name> -n prod --previous
```

- **What you look for:**
  - **0 Replicas / Crashing Pods:** Pods are in `CrashLoopBackOff`, `OOMKilled` (Exit Code `137`), `ImagePullBackOff`, or scaled down to `0`.
  - **Failing `readinessProbe`:** Pod shows `STATUS: Running` but **`READY: 0/1`**. Check the **Events** section in `kubectl describe pod` for `Readiness probe failed: HTTP probe failed with statuscode: 500` (e.g., `/actuator/health` failing because the DB connection dropped or JVM is still booting).

---

## 5. Check Security Groups & Health Check Path *(AWS ALB Specific)*

What if `kubectl get pods` shows **Running (`1/1`)** and `kubectl get endpoints` shows valid Pod IPs, **yet the AWS ALB Target Group still marks every pod `Unhealthy` (causing 503)?**

Check these two AWS-specific blockers:

1. **Security Group Blocked:** The **EKS Worker Node / Pod Security Group** is missing an inbound rule allowing traffic on the app port (e.g., `8080`) **from the ALB Security Group**.
2. **Wrong ALB Health Check Path:** The ALB Target Group is pinging `/` (which returns `404`), instead of `/actuator/health` (which returns `200`). Fix the annotation `alb.ingress.kubernetes.io/healthcheck-path: /actuator/health` in your Ingress YAML.

---

## Spoken Round 2 Interview Answer *(45 Seconds)*

> "A `503 Service Unavailable` means the Load Balancer or Ingress has zero healthy backend targets. I troubleshoot it top-down in four steps:
>
> First, I check the **AWS ALB Target Group** (or **NGINX Ingress logs**) to confirm whether targets are empty or marked `Unhealthy`.
>
> Second, I run `kubectl get endpoints <service-name>`—if Endpoints show `<none>`, I immediately check for a **Service selector-to-Pod label mismatch** or pods failing their `readinessProbe` (`0/1 Ready`).
>
> Third, I run `kubectl describe pod` and `kubectl logs --previous` to see if pods are in `CrashLoopBackOff`, `OOMKilled`, or failing `/actuator/health` due to a database or config issue.
>
> Finally, if pods are healthy inside Kubernetes (`1/1 Ready`) but the ALB still shows them `Unhealthy`, I check the **EKS Node Security Group** to ensure it allows the ALB's port, and verify the **ALB health-check path** matches our app's health endpoint."