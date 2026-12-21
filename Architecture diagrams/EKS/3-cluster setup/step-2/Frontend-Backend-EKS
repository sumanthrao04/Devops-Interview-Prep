Hosting **React inside EKS** is actually very common in enterprise environments—especially for **internal-only apps** (behind a corporate VPN where CloudFront isn't allowed), **multi-cloud setups** (where the same Helm chart must run on EKS, AKS, and OpenShift), or teams that want **one single CI/CD workflow** for both frontend and backend.

Here is exactly how it works from build time to live user traffic.

---

## 1. How React Runs Inside a Container *(Multi-Stage Dockerfile)*

A common beginner mistake is running `npm start` inside a Docker container. In production, you **never** run the Node.js dev server—it is slow, heavy, and insecure. Instead, you use a **2-stage Docker build**:

1. **Stage 1 (Builder):** Uses `node:20-alpine` to run `npm run build`, which compiles your React code into static HTML, CSS, and JS files inside a `build/` (or `dist/`) folder.
2. **Stage 2 (Runtime):** Throws away Node.js completely and copies only that `build/` folder into a tiny `nginx:alpine` image (~25 MB). NGINX simply serves those static files on port `80` (or `8080` for non-root).

```dockerfile
# Stage 1: Build the React static files
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: Serve static files with lightweight NGINX
FROM nginx:alpine

# Copy custom nginx config (CRITICAL for React Router — see below!)
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Copy ONLY the compiled static files from Stage 1
COPY --from=builder /app/build /usr/share/nginx/html

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### The #1 Real-World Detail Interviewers Love: `nginx.conf`

React is a **Single Page Application (SPA)**. If a user visits `https://app.company.com/orders/123` and hits **Refresh**, NGINX looks for a physical file called `/orders/123`, doesn't find it, and returns **`404 Not Found`** unless you add `try_files`:

```nginx
server {
    listen 80;
    root /usr/share/nginx/html;
    index index.html;

    location / {
        # If the file doesn't exist, fall back to index.html so React Router handles the URL
        try_files $uri $uri/ /index.html;
    }
}
```

---

## 2. How Both Apps Share One Ingress & One ALB

Once your React NGINX image is pushed to ECR, you deploy it inside EKS right next to Spring Boot. Both services are internal `ClusterIP` services, and **one single Ingress** splits the traffic by URL path:

```text
[ End User Browser ]  ──►  [https://app.company.com](https://app.company.com)
         │
         ▼
[ AWS ALB (Single Load Balancer, Single Domain, Port 443) ]
         │
         ├── Request: GET /  or  /dashboard  (No "/api" prefix)
         │        ▼
         │   [ ClusterIP: react-frontend-svc (Port 80) ]
         │        ▼
         │   [ React NGINX Pods ]  ──► Returns index.html + JS/CSS bundle
         │
         └── Request: GET /api/orders  (Starts with "/api")
                  ▼
             [ ClusterIP: springboot-backend-svc (Port 8080) ]
                  ▼
             [ Spring Boot Pods ]  ──► Queries Amazon RDS (Port 5432) ──► Returns JSON
```

**Why this is clean:** Because both `/` and `/api/*` live under the exact same domain (`https://app.company.com`), the browser treats them as the **same origin**—meaning **zero CORS errors** between React and Spring Boot.

---

## 3. The Kubernetes YAML *(Frontend Service + Single Ingress)*

Notice how the Ingress lists `/api` **first** (more specific path) and `/` **second** (catch-all path):

```yaml
# 1. Internal ClusterIP Service for React NGINX Pods
apiVersion: v1
kind: Service
metadata:
  name: react-frontend-svc
  namespace: prod
spec:
  type: ClusterIP
  selector:
    app: react-frontend
  ports:
    - port: 80
      targetPort: 80
---
# 2. Single Ingress handling BOTH React UI and Spring Boot APIs
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: fullstack-ingress
  namespace: prod
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
spec:
  ingressClassName: alb
  rules:
    - host: app.company.com
      http:
        paths:
          # Specific path FIRST: API calls go to Spring Boot
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: springboot-backend-svc
                port:
                  number: 8080

          # Catch-all path SECOND: Everything else loads React UI
          - path: /
            pathType: Prefix
            backend:
              service:
                name: react-frontend-svc
                port:
                  number: 80
```

*(**Note:** When the AWS Load Balancer Controller reads this Ingress, it automatically creates **two Target Groups** on the same ALB—one pointing to your React NGINX Pod IPs, and one pointing to your Spring Boot Pod IPs—and adds a Listener Rule: `IF path is /api* -> Spring Boot TG, ELSE -> React TG`.)*

---

## 4. Trade-Off Cheat Sheet: S3 + CloudFront vs. React in EKS

If an interviewer asks *"Which approach do you prefer and why?"*, compare them directly:

| Factor | React on S3 + CloudFront (AWS Native) | React as NGINX Pod in EKS (Containerized) |
| :--- | :--- | :--- |
| **Cost** | Very cheap (pennies for storage + CDN) | Uses EKS worker node CPU/memory |
| **Global Speed** | Fastest (cached at CloudFront edge locations worldwide) | Served from your single AWS region (unless CloudFront is added in front) |
| **Cloud Portability** | AWS-specific | 100% portable across EKS, AKS, and OpenShift using the exact same Helm chart |
| **Internal / Private Apps** | Harder (CloudFront is public edge) | Ideal (just switch ALB to `scheme: internal` for VPN-only corporate apps) |
| **CI/CD & Rollbacks** | `aws s3 sync` + CloudFront invalidation | Standard `helm rollback` / `kubectl rollout undo` in seconds |

---

## 5. Two Quick Troubleshooting Traps to Mention in Round 2

- **"User loads the homepage fine, clicks to `/orders`, hits browser Refresh, and gets a 404."**
  → Missing `try_files $uri$uri/ /index.html;` in the React container's `nginx.conf`.
- **"API calls to `/api/orders` return HTML (`index.html`) instead of JSON."**
  → The `/` catch-all rule in the Ingress matched before `/api` because the path order or `pathType` was misconfigured, sending API traffic to the React NGINX pod instead of Spring Boot.