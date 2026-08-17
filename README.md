# Secure Multi-AZ VPC on AWS

> A production-style Amazon Web Services (AWS) network lab built from scratch with **network isolation**, **defense-in-depth**, and **full traffic auditing** — with isolation that is *proven through real system logs*, not just configured.

![Secure Multi-AZ VPC architecture](images/architecture.png)

---

## Overview

This project builds a secure Virtual Private Cloud (VPC) — an isolated private network inside AWS — that separates a public-facing web tier from a protected private database tier across two Availability Zones (physically separate data centres in one region). The database tier is represented here by an **EC2 instance (not Amazon RDS)** — the focus of this lab is network isolation, not the database engine itself.

The goal was to go beyond the usual "public vs private subnet" tutorial and demonstrate a **security engineer's reasoning**: every design choice is a deliberate decision about what each tier should and should not be allowed to do — and each is backed by evidence.

**What this demonstrates**
- Network segmentation and least-privilege access between tiers
- Defense-in-depth (two independent security layers, not one)
- Verifiable isolation (proof, not assumption)
- Traffic observability for auditing and forensics
- Cost-aware design trade-offs

---

## Architecture

The full topology — public and private subnets across two Availability Zones, with an Internet Gateway for the web tier and a NAT Gateway for outbound-only access from the database tier.

![Resource map](images/resource-map.png)

**The public web tier was deployed with internet reachability, exactly as intended:**

![Web tier access](images/web-tier-access.png)

| Component | Value / Role |
|---|---|
| VPC CIDR | `10.0.0.0/16` (the private address range for the whole network) |
| Availability Zones | `us-east-1a`, `us-east-1b` (multi-AZ for resilience) |
| Public subnets | `10.0.1.0/24`, `10.0.2.0/24` — web tier, internet-facing |
| Private subnets | `10.0.3.0/24`, `10.0.4.0/24` — database tier, isolated |
| Internet Gateway (IGW) | Two-way internet access for the public subnets |
| NAT Gateway | Outbound-only internet for the private subnets |
| Route tables | Public -> IGW, Private -> NAT Gateway |
| Security Groups | `web-sg` (stateful, instance-level firewall), `db-sg` (SG-referencing) |
| Network ACL (NACL) | `private-nacl` (stateless, subnet-level firewall) |
| VPC Flow Logs | All traffic (ACCEPT + REJECT) delivered to Amazon S3 |

**A note on resilience:** the workload subnets span two Availability Zones, but the outbound NAT Gateway is intentionally **single-AZ** to control lab cost. So this design is **Multi-AZ for subnet placement, but not fully NAT-resilient** — see [Scope and Trade-offs](#scope-and-deliberate-trade-offs).

---

## Security design — threat -> protection -> trade-off

Security here is layered. Each control is documented by the threat it addresses, how it protects against it, and the trade-off accepted.

### 1. Public vs private tiers — reducing the attack surface
- **Threat:** a database directly reachable from the internet is a primary attack target.
- **Protection:** the database instances live in **private subnets with no public IP address**. Nothing on the internet has an address to reach them. A subnet is only "public" because its **route table points to the Internet Gateway** — the private route table points to the NAT Gateway instead, giving outbound-only access.
- **Trade-off:** the private tier cannot be reached directly for administration; access must go through the internal network (in production, via a bastion host or AWS Systems Manager Session Manager).

### 2. Security Group referencing — least privilege that survives scaling
- **Threat:** allowing database access by IP range is brittle — IP addresses change whenever Auto Scaling launches new instances, and broad ranges over-expose the database.
- **Protection:** `db-sg` allows MySQL/Aurora (port 3306) **only from `web-sg`** — it trusts a *security group*, not an IP. Only instances that carry the web tier's security group can reach the database.
- **Trade-off:** security-group referencing removes the IP-management burden, but it still requires careful security-group and application design.

![Security Group referencing](images/security-group-chaining.png)

### 3. Network ACL — a stateless second layer (defense-in-depth)
- **Threat:** a single misconfigured security group would otherwise be a single point of failure.
- **Protection:** `private-nacl` adds a **subnet-level** control beneath the security group. Because a NACL is **stateless** (it does not track connections), both inbound *and* outbound rules — including the ephemeral return ports `1024-65535` — are defined explicitly.
- **Trade-off:** stateless rules are easy to get wrong; forgetting the return ports silently breaks connectivity. Note for the technically curious: **this NACL is correct on the private/database subnet, but would block web traffic if applied to a public subnet — NACLs are subnet-specific.**

![Network ACL rules](images/network-acl.png)

### 4. VPC Flow Logs — visibility and audit trail
- **Threat:** without logs, blocked or suspicious traffic leaves no evidence.
- **Protection:** VPC Flow Logs capture **all** traffic — accepted and rejected — and deliver it to Amazon S3 for auditing and forensics.
- **Trade-off / key distinction:** Flow Logs **observe**, they do not **enforce**. Security Groups and the NACL block the threat; Flow Logs prove it happened.

![VPC Flow Logs to S3](images/flow-logs.png)

### 5. IAM Least-Privilege — no hardcoded credentials
- **Threat:** storing permanent AWS access keys on an EC2 instance is a serious risk — if the instance is compromised, those static keys can be stolen and reused elsewhere.
- **Protection:** the EC2 instances are assigned an **IAM Role** through an Instance Profile. This gives them temporary, automatically rotated credentials to call other AWS services (such as AWS Systems Manager) — with no static access keys ever stored on the instance.
- **Trade-off:** requires upfront IAM role setup and an understanding of role-based access, but it drastically reduces the blast radius of a credential leak.

![IAM role attached to the instance](images/isolation-no-public-ip.png)
*The instance summary shows the attached IAM role (`ec2-ssm-role`) — and, as a bonus, confirms the instance has no public IPv4 address.*

---

## Proof of isolation

Isolation is only meaningful if it is verified. The private database instance was launched with **no public IP**, then tested for outbound connectivity through the NAT Gateway.

**No public IP — nothing on the internet has an address to reach it.** The instance summary shown in the IAM section above confirms an empty Public IPv4 field.

**Yet it still reaches the internet outbound through the NAT Gateway (`HTTP 200`):**

![Outbound via NAT - HTTP 200 in the system log](images/outbound-nat-proof.png)

```
===== PRIVATE TIER TEST =====
This instance is in a PRIVATE subnet with NO public IP.
Outbound-via-NAT -> HTTP 200
===== END TEST =====
```

**Reachable outward, unreachable inward.** Isolation is not a single toggle — it is the combination of *no public IP* + *NAT-only routing* + *a security group that trusts only the web tier*.

---

## Key lessons (the troubleshooting)

1. **"Public" isn't a setting — it's a route.** Naming a subnet "public" does nothing; it becomes public only when its route table points to the Internet Gateway.

   ![Private route table](images/private-route-table.png)
   *Proof: the private subnet routes internet-bound traffic (`0.0.0.0/0`) through the NAT Gateway — never the Internet Gateway — keeping the tier isolated.*
2. **A NACL is stateless — you must allow the return traffic yourself.** Unlike a security group (stateful, auto-allows replies), the private tier could not reach the internet until the ephemeral return ports were explicitly opened.
3. **The NAT Gateway must live in a public subnet.** It needs its own path to the Internet Gateway; placing it in a private subnet leaves the database with no outbound access at all.
4. **Trust a security group, not an IP.** IP addresses change when instances scale; security-group membership does not.

---

## Scope and Deliberate Trade-offs

This is a hands-on learning lab with a deliberately bounded scope. The following limitations and trade-offs are stated explicitly:

- **Single NAT Gateway:** One NAT Gateway was used to control lab costs. As a result, outbound NAT is not fully Multi-AZ resilient. A production deployment would use one NAT Gateway per Availability Zone and route each private subnet through its local NAT Gateway.
- **EC2 database-tier simulation:** The private database tier is represented by an EC2 instance rather than Amazon RDS. The purpose is to demonstrate network isolation, security-group referencing and controlled outbound access — not managed database operations.
- **No Application Load Balancer or Auto Scaling Group:** These components are outside this lab's scope and are covered in a separate project.
- **No bastion host:** Production administration of the private tier would use AWS Systems Manager Session Manager instead of exposing SSH through a bastion host. Session Manager can provide secure instance access without opening inbound SSH ports, deploying a bastion host or managing SSH keys — provided the required IAM permissions, SSM Agent and network connectivity are in place.
- **No HTTPS/TLS termination:** HTTPS termination and certificate management were not included in this lab and would be addressed in a production web-tier design.

Stating these boundaries and trade-offs is deliberate: a real engineer should understand not only what a design covers, but also what it does not cover.

---

## Cost discipline

- The main billable components are the **NAT Gateway**, the **EC2 instances**, and the **Elastic IP**. Core VPC building blocks — the VPC, subnets, route tables, Internet Gateway, security groups and NACL — carry no separate hourly charge. (**VPC Flow Logs are not free**: log delivery and Amazon S3 storage incur cost, as can data processing and transfer.)
- A single **Zonal** NAT Gateway was used to control lab cost — documented as a **cost-vs-resilience trade-off**: a production deployment would run **one NAT Gateway per Availability Zone**, so a single-AZ failure never cuts off the other zone's outbound traffic.
- The full environment was built, tested, evidenced, and then **torn down the same session** — total cost kept minimal.

---

## Skills demonstrated

`Amazon VPC` · `Subnetting & CIDR planning` · `Route tables & Internet/NAT Gateways` · `Security Groups & Network ACLs` · `Defense-in-depth` · `Least-privilege access` · `VPC Flow Logs` · `Multi-AZ design` · `Cost optimisation` · `AWS Solutions Architect fundamentals`

---

*Built as part of my AWS Solutions Architect - Associate (SAA-C03) journey, with a focus on cloud security.*
*Khairul Aizat · [in/aizat-linux](https://linkedin.com/in/aizat-linux)*
