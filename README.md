# Resilient Multi-AZ VPC Architecture on AWS

> **AWS Certified Cloud Practitioner (CLF-C02) Capstone Project** — A production-style VPC architecture demonstrating high availability, network isolation, and secure outbound connectivity using Multi-AZ deployment, public/private subnet segmentation, and NAT Gateway redundancy.

![AWS](https://img.shields.io/badge/AWS-VPC-orange)
![Cloud](https://img.shields.io/badge/Cloud-CCP-blue)
![Region](https://img.shields.io/badge/Region-us--east--1-green)
![Status](https://img.shields.io/badge/Status-Completed-success)

---

## 📋 Project Overview

This project moves beyond the basic AWS Console "Create VPC" wizard to design and build a **production-style network architecture** suitable for hosting real-world workloads. The design addresses three core infrastructure concerns:

1. **High Availability** — Resources distributed across multiple Availability Zones to survive AZ-level failure
2. **Network Isolation** — Strict separation between internet-facing and backend resources via subnet design
3. **Secure Outbound Access** — Private resources can reach the internet for updates, but cannot be reached from it

The architecture follows AWS Well-Architected Framework principles for the **Reliability** and **Security** pillars.

---

## 🎯 Cloud Concepts Demonstrated

| Domain | Concepts Applied |
|--------|------------------|
| Network Design | VPC, CIDR planning, subnet segmentation |
| High Availability | Multi-AZ deployment across us-east-1a and us-east-1b |
| Internet Access | Internet Gateway (IGW), public route tables |
| Private Connectivity | NAT Gateway (per-AZ redundancy), private route tables |
| Routing | Route table associations, default routes (0.0.0.0/0) |
| Security | Public/private subnet isolation, principle of least exposure |
| Naming Convention | Production-grade resource naming for traceability |

---

## 🏗️ Architecture Diagram

![VPC Architecture](aws-vpc-architecture.png)

---

## 📊 CIDR Planning

**VPC CIDR:** `10.0.0.0/16` — Provides 65,536 addresses, allowing room for growth

| Subnet Purpose | Availability Zone | CIDR Block | Available IPs | Type |
|----------------|-------------------|------------|---------------|------|
| Public Subnet 1 | us-east-1a | 10.0.0.0/20 | 4,096 | Public |
| Private Subnet 1 | us-east-1a | 10.0.128.0/20 | 4,096 | Private |
| Public Subnet 2 | us-east-1b | 10.0.16.0/20 | 4,096 | Public |
| Private Subnet 2 | us-east-1b | 10.0.144.0/20 | 4,096 | Private |

**Design rationale:** `/20` subnets provide ample IP space for scaling EC2 fleets, RDS instances, and ENI-attached resources without requiring future re-architecture.

---

## 🌐 Routing Logic

### Public Route Tables (1)

Associated with both Public Subnet 1 and Public Subnet 2.

| Destination | Target |
|-------------|--------|
| 10.0.0.0/16 | local |
| 0.0.0.0/0 | Internet Gateway (IGW) |

### Private Route Tables (2 — one per AZ)

Each private subnet has its own route table pointing to its AZ-local NAT Gateway. This prevents cross-AZ data transfer charges and isolates failure domains.

| Destination | Target |
|-------------|--------|
| 10.0.0.0/16 | local |
| 0.0.0.0/0 | NAT Gateway (same AZ) |

---

## ⚙️ Build Steps

### 1. Create the VPC

- **Name:** Production-Project-Aizat-vpc
- **CIDR:** 10.0.0.0/16
- **Tenancy:** Default

### 2. Create Subnets

Created 4 subnets across us-east-1a and us-east-1b following the CIDR plan above.

### 3. Attach Internet Gateway

- **Name:** Production-Project-Aizat-igw
- Attached to the VPC

### 4. Deploy NAT Gateways

Two NAT Gateways — one per AZ for redundancy.

- **Production-Project-Aizat-nat-public1** (us-east-1a, with Elastic IP)
- **Production-Project-Aizat-nat-public2** (us-east-1b, with Elastic IP)

### 5. Configure Route Tables

- **Production-Project-Aizat-rtb-public** — routes 0.0.0.0/0 to IGW
- **Production-Project-Aizat-rtb-private1** — routes 0.0.0.0/0 to NAT Gateway in us-east-1a
- **Production-Project-Aizat-rtb-private2** — routes 0.0.0.0/0 to NAT Gateway in us-east-1b

### 6. Associate Subnets with Route Tables

Public subnets associate with the public route table. Each private subnet associates with the AZ-matching private route table.

---

## ✅ Verification

VPC Resource Map confirms all components deployed correctly:

- **VPC:** 1 (10.0.0.0/16)
- **Subnets:** 4 (across 2 AZs)
- **Route Tables:** 3 (1 public, 2 private)
- **Network Connections:** 1 IGW + 2 NAT Gateways
- **IGW Status:** "Internet routes to 2 public subnets, 2 private subnets route to the Internet"

---

## 💡 Lessons Learned

- **Internet Gateway vs NAT Gateway is a fundamental distinction.** The IGW provides bidirectional internet access for public resources. The NAT Gateway provides one-way outbound access for private resources — they cannot be reached from the internet.
- **CIDR planning matters early.** Cramped subnets force painful re-architecture later. /20 blocks provide breathing room without wasting address space.
- **Per-AZ NAT Gateways prevent cascading failures.** Routing private traffic to a NAT Gateway in another AZ creates cross-AZ data transfer charges *and* a single point of failure.
- **Public ≠ Internet-Facing automatically.** A subnet is "public" only when its route table has a 0.0.0.0/0 route to the IGW — naming alone doesn't determine behavior.
- **Resource naming becomes critical at scale.** Production-style prefixes (e.g., `Production-Project-Aizat-rtb-private1`) make troubleshooting and cost allocation tractable.

---

## 🔮 Future Improvements

- Add VPC Flow Logs to CloudWatch for network traffic auditing
- Deploy a bastion host in the public subnet for secure private resource access
- Implement Network ACLs (NACLs) as a defense-in-depth layer beyond Security Groups
- Add VPC Endpoints for S3 and DynamoDB to reduce NAT Gateway data transfer costs
- Convert the build to Infrastructure as Code using Terraform

---

## 👤 Author

**Khairul Aizat**
Aspiring Cloud & Linux Operations Engineer | KL / Selangor, Malaysia

- LinkedIn: [linkedin.com/in/aizat-linux](https://www.linkedin.com/in/aizat-linux)
- AWS Certified Cloud Practitioner (CLF-C02)
- LPI Linux Essentials — High Distinction (750/800)

---

> *"The best architecture isn't the one that works on day one — it's the one that survives the day a component fails."*
