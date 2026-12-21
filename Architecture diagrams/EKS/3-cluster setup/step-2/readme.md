# Step 2: AWS VPC & Networking Setup for EKS Using Terraform

## Overview

Before creating an Amazon EKS cluster, we need to build the networking infrastructure where the cluster will run.

We will create a production-ready AWS VPC using Terraform with:

- 1 VPC
- 3 Availability Zones
- 3 Public Subnets
- 3 Private Application Subnets
- 3 Private Database Subnets
- 1 Internet Gateway
- 3 NAT Gateways
- Route Tables
- EKS Subnet Tags
- Multi-AZ High Availability

---

# 1. Understanding the VPC Architecture

## VPC Configuration

| Component | Configuration |
|-----------|---------------|
| AWS Region | ap-south-1 (Mumbai) |
| VPC CIDR | 10.0.0.0/16 |
| Availability Zones | ap-south-1a, ap-south-1b, ap-south-1c |
| Public Subnets | 3 |
| Private App Subnets | 3 |
| Private DB Subnets | 3 |
| Internet Gateway | 1 |
| NAT Gateways | 3 |
| Database | Amazon RDS PostgreSQL (Multi-AZ) |

The VPC is divided into three logical networking tiers:

1. Public Subnets
2. Private Application Subnets
3. Private Database Subnets

Each tier spans three Availability Zones for high availability.

---

# 2. Public Subnets

## CIDR Blocks

| Availability Zone | Public Subnet |
|-------------------|---------------|
| ap-south-1a | 10.0.1.0/24 |
| ap-south-1b | 10.0.2.0/24 |
| ap-south-1c | 10.0.3.0/24 |

## What Runs Here?

- Internet-facing Application Load Balancer (ALB)
- NAT Gateway in each Availability Zone

These subnets provide internet connectivity for public-facing resources.

## Route Table

```text
Destination     Target
-----------------------------
10.0.0.0/16     Local
0.0.0.0/0       Internet Gateway
```

### Explanation

- Local routing enables communication within the VPC.
- The Internet Gateway enables internet connectivity.
- The Application Load Balancer receives external traffic.
- NAT Gateways provide outbound internet connectivity to private workloads.

## EKS Subnet Tag

```hcl
"kubernetes.io/role/elb" = "1"
```

This tag helps the AWS Load Balancer Controller discover public subnets for internet-facing load balancers.

---

# 3. Private Application Subnets

## CIDR Blocks

| Availability Zone | Private App Subnet |
|-------------------|--------------------|
| ap-south-1a | 10.0.11.0/24 |
| ap-south-1b | 10.0.12.0/24 |
| ap-south-1c | 10.0.13.0/24 |

## What Runs Here?

- Amazon EKS Worker Nodes
- Kubernetes Microservice Pods
- Internal Application Services

### Security

EKS Worker Nodes and Pods do not require public IP addresses.

Application workloads communicate internally through private IP addresses.

## Route Table

```text
Destination     Target
-----------------------------
10.0.0.0/16     Local
0.0.0.0/0       NAT Gateway
```

Each private application subnet uses a NAT Gateway in the same Availability Zone.

### Example

```text
Private Subnet AZ-A --> NAT Gateway AZ-A
Private Subnet AZ-B --> NAT Gateway AZ-B
Private Subnet AZ-C --> NAT Gateway AZ-C
```

### Why?

If Availability Zone A fails:

- Availability Zone B can continue using NAT Gateway B.
- Availability Zone C can continue using NAT Gateway C.
- Healthy workloads can continue accessing external services.

This improves high availability.

## EKS Subnet Tag

```hcl
"kubernetes.io/role/internal-elb" = "1"
```

This tag helps the AWS Load Balancer Controller discover private subnets for internal load balancers.

---

# 4. Private Database Subnets

## CIDR Blocks

| Availability Zone | Private DB Subnet |
|-------------------|-------------------|
| ap-south-1a | 10.0.21.0/24 |
| ap-south-1b | 10.0.22.0/24 |
| ap-south-1c | 10.0.23.0/24 |

## What Runs Here?

Amazon RDS PostgreSQL (Multi-AZ)

The database is deployed in private database subnets.

## Route Table

```text
Destination     Target
-----------------------------
10.0.0.0/16     Local
```

There is no default route to:

- Internet Gateway
- NAT Gateway

### Security Configuration

The database security group allows PostgreSQL connections only from authorized application resources.

Example:

```text
Protocol: TCP
Port: 5432
Source: EKS Worker Node Security Group
```

The exact source security group depends on the EKS pod networking and security group configuration.

### Benefits

- Database is not publicly accessible.
- Internet exposure is minimized.
- Application-to-database communication remains private.
- Database access is controlled using security groups.

---

# 5. Terraform VPC Implementation

## File Location

```text
environments/
└── prod/
    └── vpc.tf
```

We use the Terraform AWS VPC community module:

```text
terraform-aws-modules/vpc/aws
```

This module simplifies:

- VPC Creation
- Subnet Creation
- Internet Gateway Configuration
- NAT Gateway Configuration
- Route Table Management
- Subnet Tagging

## Terraform Code

File: `environments/prod/vpc.tf`

```hcl
module "vpc" {

  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"

  name = "prod-eks-vpc"
  cidr = "10.0.0.0/16"

  # Availability Zones
  azs = [
    "ap-south-1a",
    "ap-south-1b",
    "ap-south-1c"
  ]

  # Public Subnets
  public_subnets = [
    "10.0.1.0/24",
    "10.0.2.0/24",
    "10.0.3.0/24"
  ]

  # Private Application Subnets
  private_subnets = [
    "10.0.11.0/24",
    "10.0.12.0/24",
    "10.0.13.0/24"
  ]

  # Private Database Subnets
  database_subnets = [
    "10.0.21.0/24",
    "10.0.22.0/24",
    "10.0.23.0/24"
  ]

  # NAT Gateway Configuration
  # One NAT Gateway per Availability Zone

  enable_nat_gateway     = true
  single_nat_gateway     = false
  one_nat_gateway_per_az = true

  # DNS Configuration
  enable_dns_hostnames = true
  enable_dns_support   = true

  # EKS Public Subnet Tags
  public_subnet_tags = {

    "kubernetes.io/role/elb" = "1"

    "kubernetes.io/cluster/prod-eks-cluster" = "shared"
  }

  # EKS Private Subnet Tags
  private_subnet_tags = {

    "kubernetes.io/role/internal-elb" = "1"

    "kubernetes.io/cluster/prod-eks-cluster" = "shared"
  }

}
```

### Important Note

The `database_subnets` configuration creates database subnets and their subnet group.

Including database subnet CIDRs alone does not deploy an RDS instance.

The RDS instance must be configured separately.

---

# 6. NAT Gateway Strategy: Production vs Development

NAT Gateways allow workloads in private subnets to access external services without exposing those workloads directly to the internet.

## Production Environment

```hcl
enable_nat_gateway     = true
single_nat_gateway     = false
one_nat_gateway_per_az = true
```

### Configuration

- NAT Gateway A in AZ-A
- NAT Gateway B in AZ-B
- NAT Gateway C in AZ-C

### Advantages

- High availability
- Availability Zone isolation
- Reduced cross-AZ dependency
- Better fault tolerance

## Development / QA Environment

```hcl
enable_nat_gateway = true
single_nat_gateway = true
```

### Configuration

Only one NAT Gateway is created.

All private application subnets use the same NAT Gateway.

### Advantage

Lower NAT Gateway infrastructure costs.

### Disadvantage

The single NAT Gateway creates an availability dependency for outbound internet access.

## Production vs Development Comparison

| Feature | Production | Dev / QA |
|---------|------------|----------|
| NAT Gateways | 3 | 1 |
| NAT per AZ | Yes | No |
| High Availability | Higher | Lower |
| Cost | Higher | Lower |
| Cross-AZ Dependency | Reduced | Possible |
| Recommended Usage | Production | Development / Testing |

### Interview Answer

"In production, we configure one NAT Gateway per Availability Zone to improve high availability.

For development and QA environments, we can configure a single NAT Gateway to optimize infrastructure costs.

Using one NAT Gateway instead of three reduces the number of provisioned NAT Gateways by approximately 66.7%, although actual cost savings depend on data processing and transfer charges."

---

# 7. EKS Subnet Tags Explained

Subnet tags help the AWS Load Balancer Controller identify suitable subnets.

## Public Subnet Tag

```hcl
"kubernetes.io/role/elb" = "1"
```

### Purpose

Helps identify public subnets for internet-facing AWS load balancers.

## Private Subnet Tag

```hcl
"kubernetes.io/role/internal-elb" = "1"
```

### Purpose

Helps identify private subnets for internal AWS load balancers.

## Cluster Tag

```hcl
"kubernetes.io/cluster/prod-eks-cluster" = "shared"
```

### Purpose

Identifies subnets associated with the EKS cluster.

### Important

Subnet role tags are recommended for reliable AWS Load Balancer Controller subnet discovery.

Cluster tags are not mandatory for every modern controller version and configuration.

Subnet selection can also be controlled explicitly through annotations.

---

# 8. Round 2 Interview Troubleshooting Questions

## Question 1: Kubernetes Ingress Created, but AWS ALB Is Missing

### Interview Question

"You deployed a Kubernetes Ingress resource, but the AWS Application Load Balancer was not created. How would you troubleshoot?"

### Answer

I would investigate the issue step by step.

### Step 1: Check Ingress Resource

```bash
kubectl get ingress -A
```

### Step 2: Describe Ingress

```bash
kubectl describe ingress <ingress-name> -n <namespace>
```

Check the Events section for errors.

### Step 3: Check AWS Load Balancer Controller

```bash
kubectl get pods -n kube-system
```

Check controller logs:

```bash
kubectl logs -n kube-system \
deployment/aws-load-balancer-controller
```

### Step 4: Verify Subnet Tags

Public subnets should have:

```hcl
"kubernetes.io/role/elb" = "1"
```

Private subnets should have:

```hcl
"kubernetes.io/role/internal-elb" = "1"
```

### Step 5: Verify Availability Zones

For a typical ALB deployment, subnets must span at least two Availability Zones.

### Step 6: Verify IAM Permissions

Check whether the AWS Load Balancer Controller has the required IAM permissions.

### Additional Checks

- IngressClass configuration
- ALB scheme annotation
- Subnet IP availability
- Controller installation
- AWS API errors

### Possible Root Causes

1. Missing subnet tags
2. Incorrect subnet selection
3. Insufficient Availability Zones
4. Missing IAM permissions
5. Incorrect IngressClass
6. AWS Load Balancer Controller errors

### Final Interview Answer

"I would first check the Ingress events using kubectl describe ingress and review the AWS Load Balancer Controller logs.

Then I would verify subnet discovery tags, Availability Zone requirements, IAM permissions, and Ingress configuration."

---

# 9. Question 2: Pods Stuck in ImagePullBackOff

## Interview Question

"Your EKS Pods running in private subnets are stuck in ImagePullBackOff while pulling container images from ECR or Docker Hub. How would you troubleshoot?"

## Answer

### Step 1: Check Pod Status

```bash
kubectl get pods -A
```

### Step 2: Describe Pod

```bash
kubectl describe pod <pod-name> -n <namespace>
```

Look for errors such as:

```text
ImagePullBackOff
ErrImagePull
Connection timed out
AccessDenied
```

### Step 3: Check Private Subnet Route Table

Verify that the private subnet has:

```text
0.0.0.0/0 --> NAT Gateway
```

### Step 4: Check Public Subnet Route Table

Verify that the public subnet has:

```text
0.0.0.0/0 --> Internet Gateway
```

### Step 5: Verify NAT Gateway

Check:

- NAT Gateway status
- NAT Gateway subnet
- Elastic IP configuration
- Route table associations

### Step 6: Verify Security and DNS

Check:

- Security Group outbound rules
- Network ACL rules
- VPC DNS support
- Registry connectivity
- Image name and tag
- ECR IAM permissions

## Production Optimization

For private Amazon ECR image pulls, configure:

- ECR API Interface Endpoint
- ECR Docker Interface Endpoint
- S3 Gateway Endpoint

These endpoints can allow ECR image pulls without routing the corresponding traffic through NAT Gateways.

External image registries, such as Docker Hub, still require suitable external connectivity.

## Final Interview Answer

"I would first check the Pod events to identify whether the failure is related to network connectivity or authentication.

For networking issues, I would verify private subnet routes, NAT Gateway status, Internet Gateway connectivity, security rules, and DNS resolution.

For Amazon ECR, I would additionally verify IAM permissions and VPC endpoints."

---

# 10. Question 3: Pods Pending Due to IP Address Exhaustion

## Interview Question

"During a traffic spike, your EKS cluster scales up, but new Pods fail to start with IP allocation errors. What is the root cause?"

## Answer

Amazon EKS commonly uses the AWS VPC CNI plugin.

With standard VPC CNI networking, Pods receive private IP addresses from the VPC.

If the available subnet IP address capacity is exhausted, new Pods may fail to receive IP addresses.

## Step 1: Check Pod Events

```bash
kubectl describe pod <pod-name> -n <namespace>
```

Look for IP allocation errors.

## Step 2: Check AWS VPC CNI

```bash
kubectl get pods -n kube-system
```

Check the aws-node logs:

```bash
kubectl logs -n kube-system \
daemonset/aws-node
```

## Step 3: Verify Available Subnet IPs

```bash
aws ec2 describe-subnets \
  --subnet-ids <subnet-id> \
  --query "Subnets[*].{SubnetId:SubnetId,AvailableIPs:AvailableIpAddressCount}"
```

## Step 4: Check Subnet Sizing

Example:

```text
10.0.11.0/26
```

A `/26` subnet contains 64 total IPv4 addresses.

AWS reserves five addresses per subnet.

Therefore:

```text
64 - 5 = 59 usable IPv4 addresses
```

These addresses must accommodate relevant infrastructure and workload networking requirements.

## Step 5: Possible Solutions

### Solution 1: Use Larger Subnets

For example:

```text
10.0.16.0/20
```

A `/20` subnet provides substantially more address capacity than a `/26`.

Subnet sizing should be based on expected node counts, Pod density, IP allocation behavior, and future growth.

### Solution 2: Enable VPC CNI Prefix Delegation

Prefix delegation allows the VPC CNI to allocate IPv4 prefixes to supported node network interfaces.

This can improve Pod IP allocation efficiency and supported Pod density.

### Solution 3: Review Pod Density

Check:

- Maximum Pods per node
- EC2 instance type
- ENI limits
- Available subnet IP addresses
- VPC CNI configuration

## Final Interview Answer

"The issue may be caused by private subnet IP address exhaustion.

Since the AWS VPC CNI allocates VPC IP addresses to Pods, the available address capacity and node networking limits directly affect Pod scheduling and startup.

I would inspect Pod events, aws-node logs, subnet IP availability, and node networking limits.

Depending on the findings, I would increase subnet capacity, optimize VPC CNI configuration, or enable prefix delegation."

---

# 11. Key Interview Takeaways

## VPC

A VPC provides a logically isolated network for AWS workloads.

## Public Subnets

Public subnets provide networking for internet-facing resources such as Application Load Balancers and public NAT Gateways.

## Private Application Subnets

Private application subnets host EKS Worker Nodes and application Pods without requiring public IP addresses.

## Private Database Subnets

Private database subnets host databases without direct internet access.

## Internet Gateway

Provides internet connectivity for resources with appropriate routes and public addressing.

## NAT Gateway

Enables outbound internet connectivity for private workloads