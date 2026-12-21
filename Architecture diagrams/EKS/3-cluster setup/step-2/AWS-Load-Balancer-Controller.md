## 1. Why Do We Need the AWS Load Balancer Controller?

Think of it this way: **Kubernetes does not know how to talk to AWS.**

- When you run `kubectl apply -f ingress.yaml`, Kubernetes only saves that YAML text inside its database (`etcd`). **Nothing happens in AWS automatically.**
- In **OpenShift**, Red Hat pre-installed an HAProxy Router for you, so creating a Route immediately worked.
- In **AWS EKS**, you must install a pod called the **AWS Load Balancer Controller** (inside the `kube-system` namespace). It acts as the **translator (bridge)** between Kubernetes and AWS—it reads your Kubernetes Ingress YAML and calls the AWS API to automatically create and configure a real **AWS Application Load Balancer (ALB)** for you.

---

## 2. Why Do We Need Those Two Subnet Tags?

Look at your VPC from Step 2: it has **9 subnets** (3 Public, 3 Private App, 3 Private DB).

When the AWS Load Balancer Controller sees your Ingress YAML, it asks AWS: *"I need to create an ALB in this VPC, but **which subnets** should I put it in?"*

Instead of hardcoding subnet IDs inside every microservice's YAML file, the controller uses **auto-discovery via AWS Subnet Tags**:

| Tag on Subnet (Set in Terraform) | Which Subnets Get It? | What It Tells the Controller |
| :--- | :--- | :--- |
| `kubernetes.io/role/elb = 1` | **Public Subnets** (connected to Internet Gateway) | *"If an Ingress asks for `scheme: internet-facing` (public app), put the ALB in **these** subnets."* |
| `kubernetes.io/role/internal-elb = 1` | **Private Subnets** (no internet access) | *"If an Ingress asks for `scheme: internal` (internal-only admin/backend API), put the ALB in **these** subnets."* |

*(If you forget these tags, the controller throws an error in its logs: `failed to auto-discover subnets`, and no ALB is created.)*

---

## 3. What Is Exactly Going On? (2 Separate Flows)

This is the single most important concept to understand—**separate the Setup Flow (Purple) from the Live User Traffic Flow (Green)**:

### Flow A: Setup / Control Flow (Dashed Purple Arrows — Happens When You Deploy)

1. **You apply `ingress.yaml`:** You define the routing rules (`/orders`, `/payments`) and set `scheme: internet-facing`.
2. **Controller watches `kube-apiserver`:** The **AWS Load Balancer Controller Pod** (running inside EKS) immediately notices the new Ingress object.
3. **Controller discovers subnets:** Using its **IRSA IAM Role**, it calls the AWS EC2 API and looks for subnets tagged `kubernetes.io/role/elb = 1` (your Public Subnets).
4. **Controller builds the AWS ALB:** It automatically creates the **External AWS ALB** in those Public Subnets, creates **Target Groups**, and registers your **Order Pod IPs** and **Payment Pod IPs** as targets.
5. **Auto-updates forever:** Whenever Kubernetes scales pods up or down (HPA) or replaces a crashed pod, the controller automatically adds the new Pod IP and removes the dead Pod IP from the ALB Target Group.

### Flow B: Live User Traffic Flow (Solid Green Arrows — Happens When a User Visits)

- **Crucial Interview Fact:** Live user traffic **NEVER goes through the AWS Load Balancer Controller pod**.
- Once the controller finishes creating the ALB and registering Pod IPs, it steps out of the way.
- When a user opens `https://app.company.com/orders`, traffic flows:
  - **End User → External AWS ALB (Public Subnet) → directly to Order Service Pods (Private Subnet).**

---

## 4. The Exact Ingress YAML That Connects Everything

This is what you actually write in your Helm chart—notice how the annotations talk directly to the controller:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ecommerce-ingress
  namespace: prod
  annotations:
    # 1. Tells Controller: look for subnets tagged "kubernetes.io/role/elb = 1"
    alb.ingress.kubernetes.io/scheme: internet-facing

    # 2. Tells Controller: send ALB traffic directly to Pod IPs (not NodePorts)
    alb.ingress.kubernetes.io/target-type: ip

    # 3. Tells Controller: configure ALB Target Group health check path
    alb.ingress.kubernetes.io/healthcheck-path: /actuator/health
spec:
  ingressClassName: alb   # Connects this YAML to the AWS Load Balancer Controller
  rules:
    - host: app.company.com
      http:
        paths:
          - path: /orders
            pathType: Prefix
            backend:
              service:
                name: order-service
                port:
                  number: 80
          - path: /payments
            pathType: Prefix
            backend:
              service:
                name: payment-service
                port:
                  number: 80
```

---

## 5. How to Explain This in 30 Seconds in Round 2

> "In EKS, a Kubernetes Ingress YAML is just a set of rules—it can't create an AWS Load Balancer on its own. So we install the **AWS Load Balancer Controller** as a pod in `kube-system`. When we apply an Ingress with `ingressClassName: alb`, the controller reads the `scheme` annotation, discovers our Public Subnets using the `kubernetes.io/role/elb = 1` tag (or Private Subnets via `internal-elb = 1`), provisions the AWS ALB, and automatically registers our Pod IPs in the Target Groups. After that, live user traffic goes directly from the AWS ALB to our pods without passing through the controller."