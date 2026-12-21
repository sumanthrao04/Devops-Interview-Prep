## The 2 Ingress Patterns in AWS EKS (This Clears Up Everything)

### Pattern 1: NGINX Ingress Controller *(This is what you were picturing!)*

If you install **NGINX Ingress Controller** inside your EKS cluster:

- **Who creates the AWS Load Balancer?** When you install NGINX (via Helm), it creates one Kubernetes Service of `type: LoadBalancer`, which automatically creates one **AWS NLB (Layer 4)**.
- **What does your Ingress YAML do?** It configures routing rules inside the **NGINX Pod** (`/orders`, `/payments`).
- **Live User Traffic Flow:**

```text
User ──► Route 53 ──► AWS NLB (L4) ──► NGINX Ingress Pod (in EKS) ──► Service/Endpoints ──► App Pods
```

Here, the AWS Load Balancer **does** forward traffic to the Ingress (the NGINX pod), and NGINX reads the URL path and sends it to your pods. *(This works just like OpenShift's HAProxy Router!)*

---

### Pattern 2: AWS Load Balancer Controller *(What we showed in the previous diagram)*

If you install the **AWS Load Balancer Controller** instead of NGINX:

- **Who creates the AWS Load Balancer?** Your **Ingress YAML itself!** You do not create an ALB in Terraform or the AWS Console. When you run `kubectl apply -f ingress.yaml`, the AWS Load Balancer Controller reads that YAML and creates and configures the **AWS ALB** for you (listeners, `/orders` & `/payments` rules, and Target Groups).
- **There is NO NGINX pod in the middle:** The AWS ALB itself acts as the Layer 7 Ingress.
- **Live User Traffic Flow:**

```text
User ──► Route 53 ──► AWS ALB (L7 — already has /orders & /payments rules) ──► App Pods directly
```

---

### Side-by-Side Comparison

| Question | Pattern 1: NGINX Ingress Controller | Pattern 2: AWS Load Balancer Controller (ALB) |
| :--- | :--- | :--- |
| **Do I manually create the AWS LB?** | No. Installing NGINX auto-creates 1 AWS NLB. | No. Applying your Ingress YAML auto-creates 1 AWS ALB. |
| **Where do `/orders` & `/payments` rules live?** | Inside the NGINX Pod running in EKS. | Directly on the AWS ALB (as Listener Rules). |
| **Does AWS LB call an Ingress Pod?** | Yes (`AWS NLB → NGINX Pod → App Pods`). | No (`AWS ALB → App Pods` directly). |
| **Which one should you choose?** | Choose **NGINX** if you want the exact same setup across AWS, Azure, and OpenShift. | Choose **AWS ALB Controller** if you are all-in on AWS and want native AWS WAF & ACM SSL integration with fewer hops. |

---

### One Tiny Round 2 Terminology Fix *(Will Save You Points!)*


---

### Your Clean 30-Second Interview Answer *(Now 100% Accurate)*

> "When a user hits our domain, Route 53 resolves it to our AWS Load Balancer. We don't create that Load Balancer manually—we manage it through Kubernetes Ingress. If we use the **AWS Load Balancer Controller**, our Ingress YAML automatically provisions and configures an AWS ALB with our `/orders` and `/payments` path rules, and the ALB routes traffic directly to the healthy Pod IPs matched by the Kubernetes Service's **selector**. Alternatively, if we use **NGINX Ingress Controller**, an AWS NLB forwards traffic to the NGINX pods inside EKS, which then route to the backend pods."