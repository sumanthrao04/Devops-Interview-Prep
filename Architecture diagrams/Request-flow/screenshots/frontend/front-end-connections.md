
Perfect Front-End Walk Through 

### Step-by-Step Frontend Handshake (Interview Guide)

1. **Browser Checks Cache & Asks Recursive DNS (Finding Route 53)**
* You type `[https://app.company.com](https://app.company.com)` in the browser.
* The browser checks its own cache and your OS cache. On a miss, it asks your ISP's **Recursive DNS Resolver** (e.g., `8.8.8.8`).
* The resolver walks the DNS hierarchy: **Root Server** → **`.com` TLD Server** → your domain's **Authoritative Name Servers (Amazon Route 53)**.


2. **Route 53 Resolves the IP of CloudFront (Not in the Data Path)**
* Route 53 looks up the **Alias (`A`) record** for `app.company.com`, which points to your CloudFront distribution (`d1234abcd.cloudfront.net`).
* Route 53 returns the **IP address of the nearest CloudFront Edge Location** back to the resolver, which hands it to your browser.
* *Key interview point:* Route 53 **does not** forward your traffic to CloudFront; its job ends the moment it hands back the IP.


3. **Browser Connects to CloudFront + TLS Handshake + AWS WAF**
* Using that IP, your browser opens a TCP connection directly to the **CloudFront Edge Location** and performs a **TLS/HTTPS handshake** using your **ACM SSL certificate** (note: for CloudFront, this certificate *must* be created in `us-east-1`).
* Before CloudFront processes the request, **AWS WAF** inspects the HTTP headers, IP, and payload at the edge to block bots, rate-limit abuse, or drop malicious requests.


4. **CloudFront Checks Its Edge Cache (Hit vs. Miss)**
* **Cache Hit:** If `index.html` and the React JS/CSS bundles are already cached at that edge location, CloudFront immediately sends them back to the browser with **`200 OK`**. S3 is never even touched.
* **Cache Miss:** If the file isn't in cache (or its TTL expired), CloudFront moves to Step 5.


5. **CloudFront Fetches from Private S3 via OAC**
* CloudFront sends a signed HTTPS request to your **Private Amazon S3 bucket** (using the S3 REST endpoint, *not* the public website endpoint) authenticated via **Origin Access Control (OAC)**.
* S3 checks its **Bucket Policy**, verifies that the request is signed by `cloudfront.amazonaws.com` and matches your exact CloudFront Distribution ARN (`AWS:SourceArn`), and grants `s3:GetObject` access.


6. **Response Returns to Browser (`200 OK`)**
* S3 returns the React static files (`index.html`, JS, CSS) to CloudFront.
* CloudFront caches a copy at the edge for future users and returns the files over HTTPS to your browser with **`200 OK`**.
* *React SPA bonus point:* If a user refreshes a client-side route like `/orders`, S3 returns a `403/404` because no `/orders` file exists. CloudFront's **Custom Error Response** catches that `403/404` and returns `/index.html` with **`200 OK`** so React Router renders the page cleanly.



---

### Ready-to-Speak Interview Script (45 Seconds)

> *"When a user types `app.company.com` into their browser, the browser's DNS resolver queries **Amazon Route 53**, which uses an Alias record to return the IP address of the nearest **CloudFront** edge location—Route 53 is strictly out-of-band for DNS.*
> *The browser then establishes an HTTPS connection directly to **CloudFront**, where TLS is terminated using an **ACM certificate in `us-east-1`**, and **AWS WAF** inspects the request at the edge. If it's a cache hit, CloudFront serves the React bundle immediately with a `200 OK`.*
> *On a cache miss, CloudFront fetches the static files from our **private S3 bucket** using **Origin Access Control (OAC)**—the bucket has public access completely blocked and only trusts our specific CloudFront ARN via its bucket policy. CloudFront caches the response at the edge and sends it back to the browser with `200 OK`. For React client-side routes, we also map S3 `403/404` errors to `/index.html` with `200 OK` in CloudFront."*

---

### 2 Quick Follow-Ups Interviewers Love to Ask Here

* **"When you deploy a new React build to S3, how do users see the new version?"** → *"Our CI/CD pipeline runs `aws s3 sync` to upload the new build, followed by a **CloudFront cache invalidation** (`/*` or `/index.html`) so edge locations fetch the fresh bundle."*
* **"Why did you put the ACM certificate in `us-east-1` if your EKS cluster is in another region?"** → *"Because CloudFront is a global service, AWS requires its viewer SSL/TLS certificates to be provisioned in `us-east-1`."*





--------------------------------------------------------------------------------------




Think of this frontend flow like a **secured warehouse with a global front desk**.

When you build a React Single Page Application (`npm run build`), it compiles into plain static files (`index.html`, JS bundles, CSS). Because there is no server-side code to execute, you don't need EKS pods just to serve these files.

### How the 4 Pieces Connect (Step by Step)

1. **Private Amazon S3 Bucket (The Locked Warehouse)**
You upload your React build files (`index.html`, `assets/`) into an S3 bucket and keep **Block All Public Access** turned ON. Nobody on the internet can access the S3 bucket URL directly.
2. **Amazon CloudFront + OAC (The Global Front Desk & VIP Pass)**
* CloudFront is AWS's CDN. It caches your React files at edge locations close to your users and serves them over HTTPS (using an ACM SSL certificate created in `us-east-1`).
* Because S3 is private, how does CloudFront read the files? Through **Origin Access Control (OAC)**.
* OAC signs every request CloudFront sends to S3, and you attach a **Bucket Policy** on S3 that says: *"Only allow `cloudfront.amazonaws.com` from my exact CloudFront Distribution ARN to read (`s3:GetObject`) these files"*.


3. **AWS WAF (The Security Guard at the Door)**
AWS WAF attaches directly to your CloudFront distribution. Before a request is served by CloudFront, WAF inspects it at the edge to block bad bots, rate-limit floods, or drop malicious payloads.
4. **Amazon Route 53 (The Phonebook)**
CloudFront gives you a random domain like `d1234abcd.cloudfront.net`. In Route 53, you create an **Alias (`A`) record** that maps your custom domain (`app.company.com`) to that CloudFront distribution. When a user types `app.company.com`, Route 53 hands back CloudFront's IP, and the browser connects directly to CloudFront.

### The 1 React SPA "Gotcha" to Know for Interviews

In a React SPA, routes like `[app.company.com/orders](https://app.company.com/orders)` don't exist as actual files in S3—React handles them in the browser. If a user refreshes `/orders`, CloudFront asks S3 for a file named `/orders`, S3 says **`403 Forbidden`** (or `404`), and the page breaks.

To fix this, you configure **Custom Error Responses** in CloudFront:

* Catch **403** and **404** errors from S3 → return **`/index.html`** with HTTP status **`200 OK`**.
* React loads `index.html`, reads `/orders` from the browser URL bar, and renders the right page.

---

### YouTube Videos to Watch for This Exact Flow

* **Full Setup (Private S3 + CloudFront + Route 53 + HTTPS):** [Host a Static Website on AWS S3 + CloudFront | Custom Domain & HTTPS (2026) — ProgramGuru](http://www.youtube.com/watch?v=Vp-syRWrvAg) (11 mins) — Walks through keeping the S3 bucket private, connecting CloudFront, fixing the `AccessDenied` root object issue, and linking Route 53 with HTTPS.
* **Understanding OAC & Private Bucket Policy:** [CloudFront Origin Access Control (OAC) — Cybr](http://www.youtube.com/watch?v=lN_2g0w4p40) (10 mins) — Clear breakdown of how CloudFront authenticates to a private S3 bucket using OAC and the `AWS:SourceArn` bucket policy condition.
* **Attaching AWS WAF to CloudFront:** [How to Enable AWS WAF on CloudFront – Bot Protection & Cloud Security — Saurabh Bhargav](http://www.youtube.com/watch?v=pQcb3JWVVI4) (6 mins) — Short, practical demo of enabling WAF and bot protection on a CloudFront distribution.
* **Classic End-to-End Walkthrough:** [S3 Static website hosting with Cloudfront, Route53 and ACM — Aviz Academy](http://www.youtube.com/watch?v=YEIuuVKIy8U) (12 mins) — Great visual walkthrough of how Route 53, ACM certificates, and CloudFront tie together.

Once you watch these or digest this part, let me know if any piece of the S3/CloudFront/Route 53 handshake still feels fuzzy, or if you're ready to practice the full interview walkthrough!


