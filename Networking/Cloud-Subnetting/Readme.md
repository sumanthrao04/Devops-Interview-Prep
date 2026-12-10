**Subnetting** is the process of slicing one large IP network into smaller, isolated sub-networks (**subnets**).

In the cloud (like AWS VPC, Azure VNet, or Google Cloud VPC), you never dump all your servers into one giant network. Instead, you claim one big block of private IPs for your cloud environment and carve it into smaller subnets to separate public-facing apps from private databases.

In the diagram above:

* **The VPC (`10.0.0.0/16`)** is your entire private cloud network.
* **Public Subnet (`10.0.1.0/24`)** connects to the Internet Gateway — this is where web servers or load balancers live.
* **Private Subnet (`10.0.2.0/24`)** has no direct internet access — this is where databases and backend services stay protected.

---

## Step-by-Step: How to Calculate Subnets (CIDR)

Cloud networking does **not** use Class A, B, or C. It uses **CIDR (Classless Inter-Domain Routing)**, written as a slash followed by a number (like `/16`, `/24`, or `/26`).

Follow these 4 steps to calculate any subnet:

1. **Find the Host Bits ($h$):**
An IPv4 address always has **32 bits** total. The CIDR number tells you how many bits are locked for the **Network**. Subtract it from 32 to get the **Host bits**:

$$h = 32 - \text{CIDR}$$


2. **Calculate Total IP Addresses:**

$$\text{Total IPs} = 2^h$$


3. **Calculate Usable IPs (Standard vs. Cloud):**
* **Standard Networking:** $\text{Total IPs} - 2$ (reserves Network ID and Broadcast).
* **Cloud Networking (AWS / Azure):** $\text{Total IPs} - 5$ (cloud providers reserve **5 IPs** in every subnet for the Network ID, internal router, DNS server, future use, and Broadcast).


4. **Find the IP Range:**
Start at the Subnet's Network ID and count up by the **Total IPs** (minus 1) to find the last IP in that subnet.

---

## Worked Cloud Example: Splitting `10.0.0.0/16`

Let's walk through the exact numbers from the diagram above, line by line.

### Step 1: Size the Main VPC (`10.0.0.0/16`)

* **CIDR:** `/16` means the first 2 octets (`10.0`) are locked.
* **Host bits:** $32 - 16 = 16$ bits.
* **Total IPs:** $2^{16} = \mathbf{65,536}$ IPs.
* **VPC Range:** `10.0.0.0` to `10.0.255.255`.

### Step 2: Carve Out Public Subnet 1 (`10.0.1.0/24`)

We lock the 3rd octet to `1` (`10.0.1`) so this subnet only controls the last octet.

* **Host bits:** $32 - 24 = 8$ bits.
* **Total IPs:** $2^8 = \mathbf{256}$ IPs.
* **Full Range:** `10.0.1.0` to `10.0.1.255`.
* **Cloud Usable IPs:** $256 - 5 = \mathbf{251}$ usable IPs (typically `10.0.1.4` to `10.0.1.254` in AWS).

### Step 3: Carve Out Private Subnet 1 (`10.0.2.0/24`)

We lock the 3rd octet to `2` (`10.0.2`) so it does not overlap with the public subnet.

* **Host bits:** $32 - 24 = 8$ bits.
* **Total IPs:** $2^8 = \mathbf{256}$ IPs.
* **Full Range:** `10.0.2.0` to `10.0.2.255`.
* **Cloud Usable IPs:** $256 - 5 = \mathbf{251}$ usable IPs (`10.0.2.4` to `10.0.2.254`).

---

## Cloud Subnetting Cheat Sheet

In real cloud projects, you will see these 5 CIDR sizes almost every day:

| CIDR | Host Bits ($32 - \text{CIDR}$) | Total IPs ($2^h$) | Cloud Usable IPs ($-5$) | Common Cloud Use Case |
| --- | --- | --- | --- | --- |
| **`/16`** | 16 | 65,536 | 65,531 | Main VPC / VNet size |
| **`/20`** | 12 | 4,096 | 4,091 | Large production subnet (e.g., Kubernetes/EKS nodes) |
| **`/24`** | 8 | 256 | 251 | Standard app or database subnet |
| **`/26`** | 6 | 64 | 59 | Small microservice or test subnet |
| **`/28`** | 4 | 16 | 11 | Smallest allowed AWS subnet (e.g., for a NAT Gateway or Bastion) |


## reserve IP For AWS and Azure

Both AWS and Azure reserve the **first 4 IP addresses** and the **last 1 IP address** in every subnet. You cannot assign these 5 IPs to any server, container, or load balancer.

Using **`10.0.1.0/24`** (range `10.0.1.0` – `10.0.1.255`) as an example, here is what each reserved IP does:

| Offset | Example IP | AWS Purpose | Azure Purpose |
| --- | --- | --- | --- |
| **1st (`.0`)** | `10.0.1.0` | **Network Address:** Identifies the subnet itself. | **Network Address:** Identifies the subnet itself. |
| **2nd (`.1`)** | `10.0.1.1` | **VPC Router:** Handles routing traffic in and out of the subnet. | **Default Gateway:** Handles routing traffic in and out of the subnet. |
| **3rd (`.2`)** | `10.0.1.2` | **Amazon DNS Server:** Resolves internal and external domain names. | **Azure DNS Mapping (Primary):** Maps Azure DNS IPs to the VNet space. |
| **4th (`.3`)** | `10.0.1.3` | **Future Use:** Reserved by AWS for upcoming features. | **Azure DNS Mapping (Secondary):** Second IP reserved for Azure DNS mapping. |
| **Last (`.255`)** | `10.0.1.255` | **Broadcast Address:** Reserved by standard IPv4 rules (though AWS does not support broadcast). | **Broadcast Address:** Reserved by standard IPv4 rules (though Azure does not support broadcast). |

---

## Practical Impact in Cloud Architecture

* **Usable range for `10.0.1.0/24`:** Your first assignable IP is **`10.0.1.4`** and your last is **`10.0.1.254`** (**251 usable IPs**).
* **Smallest subnet trap:** In AWS, the smallest allowed subnet is a `/28` (16 total IPs $\rightarrow$ **11 usable**). In Azure, the smallest is a `/29` (8 total IPs $\rightarrow$ **3 usable**). Always factor in those 5 lost IPs when sizing subnets for auto-scaling groups or Kubernetes pods.

## Confuse What I have
First, there is one critical CIDR catch in your numbers: **`10.0.0.0/16` and `10.0.1.0/16` overlap**, so you cannot connect them.

* Because `/16` locks the **first 2 octets** (`10.0`), the range of `10.0.0.0/16` is `10.0.0.0` to `10.0.255.255`.
* `10.0.1.0` is already **inside** that first VPC.
* To create a second, non-overlapping `/16` VPC, you must change the **second octet**: use **`10.1.0.0/16`** (range `10.1.0.0` – `10.1.255.255`).

---

## 1. Are the Components Inside the Second VPC the Same?

Yes. Every VPC (AWS) or VNet (Azure) is a completely isolated virtual network with its own independent building blocks. When you create VPC 2, you build the same structure inside it, just using its own IP range:

| Component | VPC 1 (`10.0.0.0/16`) | VPC 2 (`10.1.0.0/16`) |
| --- | --- | --- |
| **Public Subnet** | `10.0.1.0/24` | `10.1.1.0/24` |
| **Private Subnet** | `10.0.2.0/24` | `10.1.2.0/24` |
| **Route Table** | Controls traffic for `10.0.x.x` | Controls traffic for `10.1.x.x` |
| **Firewall** | Security Groups / NACLs (AWS) or NSGs (Azure) | Separate Security Groups / NSGs |

By default, resources in `10.0.0.0/16` and `10.1.0.0/16` **cannot** talk to each other.

---

## 2. How to Make Them Communicate: Peering

To connect two VPCs or VNets privately (without traffic ever touching the public internet), you use **VPC Peering** in AWS or **VNet Peering** in Azure.

### In AWS (VPC Peering)

1. **Create the Peering Connection:** In the VPC console, request a peering connection from **VPC 1** (`10.0.0.0/16`) to **VPC 2** (`10.1.0.0/16`).
2. **Accept the Connection:** Go to the peering connection and click **Accept** so its status changes from *Pending* to *Active*.
3. **Update Route Tables (Both Sides):** Traffic will not flow until you tell each VPC where to send packets:
* In **VPC 1's Route Table**, add a route: Destination `10.1.0.0/16` $\$rightarrow Target `pcx-xxxx` (your peering connection).
* In **VPC 2's Route Table**, add a route: Destination `10.0.0.0/16` $\rightarrow$ Target `pcx-xxxx`.


4. **Update Security Groups:** Allow inbound traffic from the other VPC's CIDR (or its Security Group ID) on the required ports (e.g., port `5432` for PostgreSQL or `80`/`443` for web traffic).

### In Azure (VNet Peering)

1. **Create the Peering:** Open **VNet 1** (`10.0.0.0/16`), go to **Peerings**, click **Add**, and select **VNet 2** (`10.1.0.0/16`) as the remote virtual network.
2. **Bidirectional Link:** Azure lets you configure both directions (VNet 1 $\rightarrow$ VNet 2 and VNet 2 $\rightarrow$ VNet 1) on the same screen.
3. **Routing (Automatic):** Unlike AWS, Azure **automatically updates system routes** in both VNets as soon as peering is active—you do not need to manually edit route tables.
4. **Update NSGs:** If you have custom Network Security Group (NSG) rules restricting traffic, allow the other VNet's CIDR range.

---

## 3. When You Have More Than 2–3 VPCs

Peering is a **1-to-1, non-transitive** link: if VPC A peers with VPC B, and VPC B peers with VPC C, **VPC A still cannot talk to VPC C**.

Once you have many VPCs or VNets to connect, cloud architects switch to a central hub instead of managing dozens of peering links:

* **AWS:** **AWS Transit Gateway**
* **Azure:** **Azure Virtual WAN** (or a Hub-and-Spoke VNet topology)

## How Cloud Engineers used to give IP address for Subnets for Public Subnets , Private App Subnets , Private DB Subnets

Think of a **VPC** as a large apartment complex and **Subnets** as individual floors inside it. You are simply handing out room numbers (IP addresses) in a neat, organized pattern so you never run out of rooms and never give two apartments the same address.

---

## 1. How IP Addresses & CIDR (`/16` vs `/24`) Work — Without the Math

Every private IPv4 address has **4 numbers** separated by dots (`A.B.C.D`), where each number can be anything from **0 to 255**.

* **Private IP ranges (RFC 1918):** In AWS VPCs, you always pick from private ranges that aren't routed on the public internet. Most companies use the `10.x.x.x` range because it is the largest and cleanest to read.
* **What the `/16` and `/24` (CIDR) mean:** The slash number tells you **how many of the 4 numbers are locked** (fixed) and how many are free to assign to your servers:
* **`10.0.0.0/16` (Your VPC):** The first **2 numbers (`10.0`) are locked**. The last 2 numbers can be anything from `0.0` to `255.255`. That gives you **65,536 IP addresses** (the maximum size AWS allows for a VPC).
* **`10.0.10.0/24` (One Subnet):** The first **3 numbers (`10.0.10`) are locked**. Only the last number can change (`0` to `255`). That gives you **256 IP addresses** per subnet.



> **Interview Bonus Fact:** In AWS, you never get all 256 IPs in a `/24` subnet—**AWS reserves 5 IP addresses** in every subnet (the network address, VPC router, AWS DNS, future use, and broadcast address). So a `/24` subnet gives you **251 usable IPs**.

---

## 2. How We Came Up With Those Exact Subnet Numbers

AWS does not force you to use `10`, `20`, `100`, or `200`. Cloud engineers invent a **human-readable numbering pattern** using the **3rd number** of the IP address so that if you see an IP in a log file (like `10.0.10.45`), you immediately know which tier and Availability Zone it belongs to.

Here is the pattern used in your diagram (inside VPC `10.0.0.0/16`):

| Tier | AZ-1 (`us-east-1a`) | AZ-2 (`us-east-1b`) | How to Read the Pattern |
| --- | --- | --- | --- |
| **Public Subnets** (ALB, NAT) | `10.0.1.0/24` | `10.0.2.0/24` | Single digits (`1`, `2`) = Public tier |
| **Private App Subnets** (EC2) | `10.0.10.0/24` | `10.0.20.0/24` | Tens (`10`, `20`) = App tier |
| **Private DB Subnets** (RDS) | `10.0.100.0/24` | `10.0.200.0/24` | Hundreds (`100`, `200`) = Database tier |

*Quick clarification:* `10.0.200.0/24` is not the replication itself—it is simply the **Private DB Subnet in AZ-2** where the **RDS Standby database** sits (while the Primary sits in `10.0.100.0/24` in AZ-1).

*(Note: Because IP octets stop at `255`, if you ever plan to use **3 Availability Zones**, engineers shift the pattern slightly—for example: `1, 2, 3` for Public, `11, 12, 13` for App, and `21, 22, 23` for DB.)*

---

## 3. What Happens If You Create a Second VPC (`10.1.0.0/16`)?

Creating a second VPC with **`10.1.0.0/16`** is actually **textbook AWS best practice**. Here is what happens:

1. **Zero IP overlap:**
* **VPC 1 (e.g., Prod):** `10.0.0.0/16` owns `10.0.0.0` → `10.0.255.255`.
* **VPC 2 (e.g., Dev/QA or Shared Services):** `10.1.0.0/16` owns `10.1.0.0` → `10.1.255.255`.
* Notice how the **2nd number** (`0` vs `1`) cleanly separates your environments!


2. **Isolated by default:** Even inside the same AWS account, `10.0.0.0/16` and `10.1.0.0/16` **cannot talk to each other** until you explicitly connect them.
3. **Easy to connect later:** If one day you need a Jenkins server in `10.1.0.0/16` to deploy to EC2 servers in `10.0.0.0/16`, you can connect them using **VPC Peering** or **AWS Transit Gateway**. Because their IP ranges do **not** overlap, routing works seamlessly.
4. **What if you accidentally gave both VPCs `10.0.0.0/16`?** AWS will let you create both, *but* you will **never be able to peer them together**, because the router won't know which VPC `10.0.10.5` belongs to.

---

## 4. The 4 Golden Rules of VPC Design (For Interviews)

If an interviewer asks *"How do you plan CIDR blocks when designing a VPC?"*, give these 4 points:

1. **Plan non-overlapping CIDRs upfront:** Assign different `/16` blocks to each environment (`10.0.0.0/16` for Prod, `10.1.0.0/16` for QA, `10.2.0.0/16` for Dev) and make sure none of them clash with your company's on-premises network (if connected via VPN or Direct Connect).
2. **Leave plenty of unused space inside the VPC:** Using six `/24` subnets inside a `/16` VPC only uses about **2%** of your VPC's IP space. That leaves massive room to add new tiers (like an EKS cluster or caching tier) later without rebuilding the VPC.
3. **Size subnets appropriately:** Use `/24` (251 usable IPs) for standard web/app/DB subnets so you don't run out of IPs during Auto Scaling spikes.
4. **Keep the numbering consistent across environments:** If Prod App AZ-1 is `10.0.10.0/24`, make Dev App AZ-1 `10.2.10.0/24`. Consistency prevents human mistakes during troubleshooting.

Would you like to practice a couple of quick CIDR/VPC scenario questions (the kind interviewers ask to test basic cloud networking), or move on to seeing how this VPC is written in Terraform?