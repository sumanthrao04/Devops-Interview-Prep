## Step-by-Step Backend Flow *(Interview Guide)*

### 1. DNS Lookup via Route 53 *(Out-of-Band)*

- The React app in the browser makes an HTTPS API call to `https://api.company.com/orders` or `https://api.company.com/checkout`.
- The browser resolves `api.company.com` through DNS (`browser cache → OS cache → ISP resolver → Route 53`).
- **Route 53** has an **Alias (A) record** pointing `api.company.com` to the **External Application Load Balancer (ALB)** in the VPC's Public Subnets. Route 53 returns the ALB's IP and its job is done.

### 2. Browser Connects to External ALB + TLS Termination + AWS WAF

- The browser opens an HTTPS connection directly to the **External ALB** on port `443`.
- **TLS Termination** happens at the ALB using an **ACM SSL certificate** created in the **same AWS region** as your EKS cluster *(unlike CloudFront, which requires `us-east-1`)*.
- **AWS WAF** attached to the ALB inspects the request (SQL injection, XSS, rate limiting, IP blocks) before forwarding it.

### 3. Path-Based Routing at the ALB *(via AWS Load Balancer Controller)*

- Inside EKS, the **AWS Load Balancer Controller** watches our Kubernetes `Ingress` manifest and automatically configures **ALB Listener Rules** and **Target Groups**.
- The ALB reads the URL path:
  - `/orders` → forwards to the **Order Service Target Group**
  - `/checkout` → forwards to the **Checkout Service Target Group**

### 4. Direct Routing to Pod IP *(IP Target Mode)*

- Because we configured the Ingress with `alb.ingress.kubernetes.io/target-type: ip`, the ALB sends traffic **directly to the healthy Spring Boot Pod's VPC IP** (assigned by the Amazon VPC CNI plugin) inside the Private App Subnets, skipping extra `kube-proxy` hops.
- Only pods passing their **Readiness Probe** (e.g., `/actuator/health/readiness`) are registered as healthy targets in the ALB.

### 5. Database Query on Amazon RDS PostgreSQL *(Multi-AZ)*

- The Spring Boot pod queries **Amazon RDS PostgreSQL** in the Private DB Subnets over port `5432`.
- Access is restricted using a **Chained Security Group** (RDS only accepts port `5432` from the EKS Worker Node Security Group), and DB credentials are injected via **External Secrets Operator** from **AWS Secrets Manager**.

### 6. Stateful Return Path *(200 OK JSON Response)*

- PostgreSQL returns the result set to the Spring Boot pod, which serializes it into JSON.
- Because TCP is stateful, the response travels back through the exact same path: **Pod → External ALB (re-encrypted over HTTPS) → User Browser** with `200 OK`.
- **Key interview point:** The **NAT Gateway** is never used for inbound or return user traffic—it is strictly for **outbound-only** calls initiated by pods (like pulling images or calling external third-party APIs).

---

## How You Configured It *(Ingress YAML to Mention)*

If the interviewer asks *"How did you configure path-based routing for `/orders` and `/checkout` in EKS?"*, you can reference these exact Ingress settings:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: backend-api-ingress
  namespace: prod
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/group.name: company-shared-alb
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTPS":443}]'
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:ap-south-1:123456789012:certificate/xxxx
    alb.ingress.kubernetes.io/healthcheck-path: /actuator/health/readiness
spec:
  ingressClassName: alb
  rules:
    - host: api.company.com
      http:
        paths:
          - path: /orders
            pathType: Prefix
            backend:
              service:
                name: order-service
                port:
                  number: 8080
          - path: /checkout
            pathType: Prefix
            backend:
              service:
                name: checkout-service
                port:
                  number: 8080
```

**Why `group.name` matters in interviews:** It lets multiple microservices share **one single ALB** instead of spinning up a separate billable ALB for every service.

---

## Ready-to-Speak Interview Script *(45 Seconds)*

> "When the React app calls `https://api.company.com/orders` or `/checkout`, DNS resolves via a **Route 53 Alias record** to our **External ALB** in the public subnets. The browser connects directly to the ALB on port `443`, where **TLS termination** happens using a regional **ACM certificate**, and **AWS WAF** inspects the request for malicious payloads.
>
> Our **AWS Load Balancer Controller** in EKS configures path-based routing rules on the ALB from our Kubernetes Ingress manifest. Based on the path—`/orders` or `/checkout`—the ALB routes traffic in **IP target mode** directly to healthy Spring Boot Pod IPs in the private app subnets, bypassing `kube-proxy`.
>
> The pods query our **Multi-AZ PostgreSQL RDS** instance in the private DB subnets over port `5432` using **chained security groups**, serialize the result to JSON, and return the `200 OK` response back through the ALB to the browser."


--------------------------------------------------------------------


## 1. First, Route 53 Holds Two Separate Records

Inside the same `company.com` Hosted Zone in **Route 53**, you create two different **Alias (A) records**:

- `www.company.com` → points to **CloudFront** (serves the React HTML/JS/CSS files)
- `api.company.com` → points to your **External ALB** (routes to your EKS pods)

---

## 2. How the React Frontend "Knows" to Call `api.company.com`

When your frontend code is built (`npm run build`) and uploaded to S3, the backend URL is baked right into the JavaScript files using an environment variable—for example:

```javascript
// Built into your React app bundle (e.g., from VITE_API_URL or REACT_APP_API_URL)
const API_BASE_URL = "[https://api.company.com](https://api.company.com)";

// When the user clicks "Orders"
function loadOrders() {
  return fetch(`${API_BASE_URL}/orders`);
}

// When the user clicks "Checkout"
function submitCheckout(cartData) {
  return fetch(`${API_BASE_URL}/checkout`, {
    method: "POST",
    body: JSON.stringify(cartData),
  });
}
```

---

## 3. What Actually Happens When the User Clicks "Orders" or "Checkout"

1. **Frontend UI opens:** The user types `https://www.company.com`. Route 53 resolves `www.company.com` to CloudFront, and the browser downloads that React JS bundle (which already contains `https://api.company.com` inside its code).
2. **User clicks "Orders":** Two things happen inside the browser:
   - The URL bar changes to `www.company.com/orders` via **React Router** *(this stays local in the browser—it does not call S3 or EKS for HTML)*.
   - JavaScript fires `fetch("https://api.company.com/orders")` in the background to get the order data as JSON.
3. **Second DNS lookup happens:** Because the hostname in `fetch()` is `api.company.com` (not `www.company.com`), the browser does a separate DNS lookup in Route 53 for `api.company.com`.
4. **Route 53 returns the ALB IP:** Route 53 checks the second Alias record and hands back the IP of your External ALB.
5. **Browser sends the HTTP request to the ALB:** Over HTTPS on port `443`, the browser sends a raw Layer 7 HTTP request that looks like this:

```http
GET /orders HTTP/1.1
Host: api.company.com
Authorization: Bearer <token>
```

---

## 4. How the ALB Performs Path-Based Routing

An **ALB** works at **Layer 7 (HTTP/HTTPS)**, so after it terminates TLS, it can read inside that HTTP request—specifically the `Host` header (`api.company.com`) and the path (`/orders` or `/checkout`).

When you deployed your Kubernetes `Ingress` YAML into EKS, the **AWS Load Balancer Controller** read those rules and automatically created **ALB Listener Rules** matching them:

- **Rule 1:** `IF Host == api.company.com AND Path == /orders*` → forward to `order-service` target group (healthy Order Pod IPs)
- **Rule 2:** `IF Host == api.company.com AND Path == /checkout*` → forward to `checkout-service` target group (healthy Checkout Pod IPs)

That is how clicking a button in the React UI loaded from CloudFront triggers an API call straight to the right microservice pod inside EKS.

---

## 2 Round 2 Bonus Points This Unlocks

- **CORS (Cross-Origin Resource Sharing):** Because the UI runs on `www.company.com` and calls `api.company.com`, the browser treats them as two different origins. Your Spring Boot backend (or ALB/API layer) typically needs **CORS headers** allowing `https://www.company.com`—otherwise the browser blocks the JavaScript from reading the JSON response.
- **The Single-Domain Alternative *(don't mix the two up!)*:** Some teams instead put **one** Route 53 record (`www.company.com` → CloudFront) and configure **two origins** inside CloudFront (default `/*` → S3 bucket, `/api/*` → ALB). In that design, React just calls `/api/orders` on the same domain and avoids CORS—whereas in your **two-domain diagram** (`www.company.com` + `api.company.com`), the browser resolves them separately via two Route 53 records and talks directly to the ALB for API calls.