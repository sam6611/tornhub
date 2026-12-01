# AWS Networking & VPC – DevOps Study Guide

> A concise, hands-on guide focused on AWS networking: IP addressing, CIDR, VPC design, subnets, gateways, routing, security controls, endpoints, CLI practice and production troubleshooting.

**Study order:** Networking fundamentals → VPC → Subnets → Internet Gateway → NAT Gateway → Route Tables → Security Groups → Network ACLs → VPC Endpoints → Complete architecture → CLI lab → Troubleshooting.

## Table of Contents

1. [Networking Fundamentals](#6-networking-fundamentals)
2. [VPC Deep Dive](#7-vpc-deep-dive)
3. [Subnets](#8-subnets)
4. [Internet Gateway](#9-internet-gateway)
5. [NAT Gateway](#10-nat-gateway)
6. [Route Tables](#11-route-tables)
7. [Security Groups](#12-security-groups)
8. [Network ACLs](#13-network-acls)
9. [VPC Endpoints](#14-vpc-endpoints)
10. [Complete VPC Architecture](#15-complete-vpc-architecture)
11. [AWS CLI Practical Guide](#16-aws-cli-practical-guide)
12. [Production Troubleshooting](#17-production-troubleshooting)
13. [Networking Interview Questions](#18-networking-interview-questions)
14. [Networking Quick Revision](#19-networking-quick-revision)
15. [Hands-on Exercises](#21-hands-on-exercises)
16. [Final Revision Checklist](#22-final-revision-checklist)
17. [Official Documentation](#23-official-documentation-references)

---

## AWS context you still need

- **Region:** geographic AWS area. A VPC is regional.
- **Availability Zone (AZ):** isolated location inside a Region. A subnet belongs to exactly one AZ.
- **IAM:** controls who can create or modify networking resources; it does not route packets.
- **Security of the cloud vs in the cloud:** AWS secures the underlying infrastructure; you configure VPC networking, access rules and workload security.

---



---

## 6. Networking Fundamentals

### 6.1 What is a network?

A **network** is a set of devices (computers, servers, routers) connected so they can exchange data. Devices talk using agreed rules called **protocols** (IP, TCP, UDP, HTTP, DNS…). A **router** forwards traffic between different networks; a **switch** connects devices inside one network.

### 6.2 What is an IP address?

An **IP address** is a numeric label that identifies a network interface and tells routers where to deliver packets (like a postal address). Each EC2 instance's network interface (ENI) gets IP address(es) from its subnet.

### 6.3 IPv4 vs IPv6

| Aspect | IPv4 | IPv6 |
|---|---|---|
| Size | 32 bits | 128 bits |
| Notation | Dotted decimal `10.0.1.25` | Hex groups `2600:1f18:abcd:1200::1` |
| Total addresses | ~4.3 billion | ~3.4 × 10³⁸ |
| NAT needed? | Commonly (private ranges) | Not required (addresses are globally unique) |
| In AWS VPC | Mandatory primary addressing (VPC CIDR /16–/28) | Optional; Amazon-provided /56 per VPC, **/64 per subnet** |
| Internet reachability | Needs public IP + IGW route | Addresses are globally routable; reachability controlled by routes/SG/NACL. Use an **Egress-only Internet Gateway** for outbound-only |
| Dual-stack | Supported (both) | Supported |

💰 AWS charges for **all public IPv4 addresses** (in use or idle, including Elastic IPs). This is a reason to use private subnets, load balancers, and IPv6 where possible.

### 6.4 Public IP vs Private IP

| Aspect | Private IP | Public IP |
|---|---|---|
| Routable on the internet | No | Yes |
| Range | RFC 1918 ranges | Everything else |
| Assigned by | You/VPC (from subnet CIDR) | AWS (auto-assign) or Elastic IP |
| Persistence | Stays with the ENI (until released) | Auto-assigned public IPv4 changes on stop/start; **Elastic IP** stays until released |
| Used for | VPC-internal communication | Internet communication |

⚠️ **Misconception:** the public IP is *not* configured inside the instance OS. The OS only sees its private IP; the **Internet Gateway** performs a 1:1 translation between public and private IP.

### 6.5 Private IPv4 address ranges (RFC 1918)

| Range | CIDR | Addresses | Common use |
|---|---|---|---|
| 10.0.0.0 – 10.255.255.255 | `10.0.0.0/8` | 16,777,216 | Large networks / VPCs |
| 172.16.0.0 – 172.31.255.255 | `172.16.0.0/12` | 1,048,576 | Medium networks (default VPC uses `172.31.0.0/16`) |
| 192.168.0.0 – 192.168.255.255 | `192.168.0.0/16` | 65,536 | Small networks |

Other special ranges: `127.0.0.0/8` (loopback), `169.254.0.0/16` (link-local; EC2 metadata `169.254.169.254`, Amazon DNS `169.254.169.253`), `100.64.0.0/10` (carrier-grade NAT; usable as a VPC secondary CIDR, e.g. for EKS pod networking).

💡 Plan VPC CIDRs so that they **do not overlap** with other VPCs or on-premises networks if you will ever peer or connect them.

### 6.6 Network address and host address

An IPv4 address has a **network portion** (identifies the network) and a **host portion** (identifies the device inside it). The **subnet mask** or CIDR prefix says where the split is.

For `10.0.1.25/24`:

```
IP address   : 10.0.1.25    = 00001010.00000000.00000001.00011001
Subnet mask  : 255.255.255.0 = 11111111.11111111.11111111.00000000
               |---- network bits (24) ----|-- host bits (8) --|
Network addr : 10.0.1.0     (all host bits 0)
Broadcast    : 10.0.1.255   (all host bits 1)
```

### 6.7 Subnet masks

A subnet mask is a 32-bit pattern: 1s for network bits, 0s for host bits.

| Prefix | Mask | Prefix | Mask |
|---|---|---|---|
| /8 | 255.0.0.0 | /24 | 255.255.255.0 |
| /16 | 255.255.0.0 | /25 | 255.255.255.128 |
| /20 | 255.255.240.0 | /26 | 255.255.255.192 |
| /22 | 255.255.252.0 | /27 | 255.255.255.224 |
| /23 | 255.255.254.0 | /28 | 255.255.255.240 |

### 6.8 CIDR notation

**CIDR (Classless Inter-Domain Routing)** writes an address block as `address/prefix-length`, e.g. `10.0.0.0/16` = the first 16 bits are the network; the remaining 16 are hosts.

### 6.9 CIDR calculations

**Formulas**

- Host bits = 32 − prefix
- Total addresses = 2^(host bits)
- Usable on a normal network = total − 2 (network + broadcast)
- **Usable in an AWS subnet = total − 5**
- Block size in the "interesting octet" = 256 − mask value in that octet
- Splitting a block: each extra prefix bit **halves** the size (doubles the number of subnets)

**Quick trick:** /24 = 256; every +1 in prefix halves it (/25 = 128, /26 = 64, /27 = 32, /28 = 16); every −1 doubles it (/23 = 512, /22 = 1024, /21 = 2048, /20 = 4096).

| CIDR | Host bits | Total IPs | AWS usable (−5) | Example range | Mask |
|---|---|---|---|---|---|
| `/16` | 16 | 65,536 | 65,531 | 10.0.0.0 – 10.0.255.255 | 255.255.0.0 |
| `/20` | 12 | 4,096 | 4,091 | 10.0.0.0 – 10.0.15.255 | 255.255.240.0 |
| `/24` | 8 | 256 | 251 | 10.0.1.0 – 10.0.1.255 | 255.255.255.0 |
| `/25` | 7 | 128 | 123 | 10.0.1.0 – 10.0.1.127 | 255.255.255.128 |
| `/26` | 6 | 64 | 59 | 10.0.1.0 – 10.0.1.63 | 255.255.255.192 |
| `/28` | 4 | 16 | 11 | 10.0.1.0 – 10.0.1.15 | 255.255.255.240 |

**Worked examples**

1. **`10.0.0.0/16`** – host bits 16 → 2¹⁶ = 65,536. Range 10.0.0.0–10.0.255.255. Contains 256 possible /24 subnets (10.0.0.0/24 … 10.0.255.0/24).
2. **`10.0.16.0/20`** – host bits 12 → 4,096. Block size in the 3rd octet = 256 − 240 = **16**, so it spans 10.0.16.0 – 10.0.31.255. Next /20 starts at 10.0.32.0.
3. **`10.0.1.0/24`** – 256 addresses: 10.0.1.0 – 10.0.1.255.
4. **`10.0.1.128/25`** – 128 addresses: 10.0.1.128 – 10.0.1.255 (the upper half of 10.0.1.0/24). The lower half is `10.0.1.0/25` (.0–.127).
5. **`10.0.1.64/26`** – 64 addresses: .64 – .127. The four /26s of 10.0.1.0/24 start at .0, .64, .128, .192.
6. **`10.0.1.32/28`** – 16 addresses: .32 – .47. Sixteen /28s fit in one /24, starting at .0, .16, .32 … .240.

**Is an IP in a CIDR?** Is `10.0.5.200` in `10.0.4.0/22`? /22 → block size 4 in 3rd octet → 10.0.4.0 – 10.0.7.255 → **yes**.

**Do two CIDRs overlap?** `10.0.0.0/16` and `10.0.5.0/24` → the /24 sits inside the /16 → overlap (cannot peer two VPCs like this).

**AWS reserved IP addresses in each subnet (5)** – example for `10.0.1.0/24`:

| Address | Purpose |
|---|---|
| `10.0.1.0` | Network address |
| `10.0.1.1` | VPC router (implicit router) |
| `10.0.1.2` | Amazon-provided DNS (VPC base address + 2) |
| `10.0.1.3` | Reserved for future use |
| `10.0.1.255` | Network broadcast (broadcast is not supported in a VPC, but the address is reserved) |

Note: the DNS resolver is at the VPC CIDR's *base* + 2 (e.g. `10.0.0.2` for `10.0.0.0/16`) and also at `169.254.169.253`.

⚠️ **Mistakes:** forgetting the 5 reserved addresses (a /28 has only 11 usable, not 14); choosing a VPC CIDR too small (/24) which later blocks growth; overlapping CIDRs; EKS/ENI-heavy workloads exhausting small subnets.

**VPC/subnet size limits:** VPC CIDR and subnet CIDR must be between **/16 (largest) and /28 (smallest)** for IPv4. You can add up to 5 IPv4 CIDR blocks per VPC by default (adjustable).

### 6.10 Default route and 0.0.0.0/0

- `0.0.0.0/0` means **"every IPv4 address"** – the shortest possible prefix (length 0), thus the **least specific** route.
- It acts as the **default route**: used only if no more specific route matches.
- Route `0.0.0.0/0 → igw-xxxx` sends all non-local traffic to the internet; `0.0.0.0/0 → nat-xxxx` sends it through NAT.
- `::/0` is the IPv6 equivalent.
- In Security Group/NACL rules, `0.0.0.0/0` as source means "anywhere" – ⚠️ dangerous for SSH/DB ports.

---

---

## 7. VPC Deep Dive

### 7.1 What is a VPC?

An **Amazon Virtual Private Cloud (VPC)** is your **logically isolated virtual network** in AWS, where you define the IP range, subnets, routing and security. It is conceptually like having your own data-centre network – but software-defined.

### 7.2 Why do we need a VPC?

- **Isolation:** your resources are isolated from other customers' networks.
- **Control:** you choose IP ranges, route traffic, expose or hide resources.
- **Security layers:** Security Groups, NACLs, private subnets, endpoints.
- **Connectivity options:** internet, VPN, Direct Connect, peering, Transit Gateway.
- **Required:** almost every compute/DB service (EC2, RDS, EKS, ECS on awsvpc, Lambda-in-VPC) runs in or attaches to a VPC.

### 7.3 How a VPC works

1. You create a VPC with a primary IPv4 CIDR (e.g. `10.0.0.0/16`).
2. A **main route table** is created automatically with a **local route** (`10.0.0.0/16 → local`) so all subnets can talk to each other.
3. You carve the CIDR into **subnets**, each in **one AZ**.
4. You attach gateways (IGW, NAT, VPN, endpoints) and edit **route tables** to decide where traffic goes.
5. **Security Groups** (instance/ENI level) and **NACLs** (subnet level) filter traffic.
6. Resources get ENIs with private IPs from the subnet; AWS's **implicit router** (at subnet base +1) handles routing.

### 7.4 VPC CIDR blocks

- Primary IPv4 CIDR required, /16 – /28; recommended `10.x.0.0/16` family for room to grow.
- You can **add secondary CIDR blocks** later; you **cannot change/resize the primary** CIDR.
- IPv6 CIDR optional (Amazon-provided /56 or BYOIP).
- Avoid CIDRs overlapping with peers/on-premises.

### 7.5 Default VPC vs Custom VPC

| Aspect | Default VPC | Custom VPC |
|---|---|---|
| Created | Automatically in each Region (accounts created after the EC2-VPC change) | By you |
| CIDR | `172.31.0.0/16` | Your choice |
| Subnets | One **public** `/20` subnet per AZ | You design |
| IGW | Attached | You attach |
| Route table | Main RT with `0.0.0.0/0 → IGW` | You define |
| Public IPs | Auto-assigned on launch | Controlled by subnet setting / launch config |
| Use | Quick tests | **Production** |

⚠️ Do not run production in the default VPC; instances there are public by default. You can delete it (and recreate with `aws ec2 create-default-vpc`).

### 7.6 VPC is regional; subnets are zonal

- A **VPC spans all AZs of one Region**; it cannot span Regions.
- A **subnet belongs to exactly one AZ**.
- A VPC can only contain resources from its Region.

### 7.7 VPC components

| Component | Role |
|---|---|
| CIDR block | IP address space |
| Subnet | AZ-scoped slice of the CIDR |
| Route table | Rules for where traffic goes |
| Internet Gateway | Internet access for public resources |
| NAT Gateway | Outbound-only internet for private resources |
| Security Group | Stateful instance-level firewall |
| Network ACL | Stateless subnet-level firewall |
| ENI | Virtual network card with IPs, SGs, MAC |
| Elastic IP | Static public IPv4 |
| VPC Endpoints | Private connectivity to AWS services |
| Peering / Transit Gateway | VPC-to-VPC / hub-and-spoke connectivity |
| VPN / Direct Connect (Virtual Private Gateway) | On-premises connectivity |
| DHCP options set | DNS server/domain settings for instances |
| VPC Flow Logs | Network traffic metadata logging |
| Route 53 Resolver | DNS inside VPC (VPC+2) |

### 7.8 Basic VPC architecture (Diagram 1)

```mermaid
flowchart TB
    Internet(("Internet"))
    IGW["Internet Gateway"]
    subgraph VPC["VPC 10.0.0.0/16 - Region ap-south-1"]
        RT["Route tables"]
        subgraph AZa["Availability Zone a"]
            SubA["Subnet 10.0.1.0/24"]
            EC2a["EC2 instance<br/>10.0.1.25"]
        end
        subgraph AZb["Availability Zone b"]
            SubB["Subnet 10.0.2.0/24"]
            EC2b["EC2 instance<br/>10.0.2.40"]
        end
        SG["Security Groups and NACLs<br/>control traffic"]
    end
    Internet <--> IGW
    IGW <--> VPC
    SubA --- EC2a
    SubB --- EC2b
```

---

---

## 8. Subnets

### 8.1 What is a subnet?

A **subnet** is a range of IP addresses (a slice of the VPC CIDR) located in a **single AZ**. Subnets are how you segment a VPC and decide which resources can reach – or be reached from – the internet. **Subnet type is determined by routing, not by a checkbox.**

### 8.2 Public, private and isolated subnets

| Type | Route table has `0.0.0.0/0 →` | Resources have public IPs? | Inbound from internet | Outbound to internet | Typical contents |
|---|---|---|---|---|---|
| **Public** | Internet Gateway | Yes (public IPv4/EIP) | Possible (if SG/NACL allow) | Yes (via IGW) | ALB, NAT Gateway, bastion |
| **Private** (with egress) | NAT Gateway (in a public subnet) | No | No | Yes, via NAT | App servers, EKS nodes, ECS tasks |
| **Isolated** | **No default route** (only `local`, maybe endpoints) | No | No | No | Databases, sensitive data stores |

```mermaid
flowchart LR
    I(("Internet")) <--> IGW["IGW"]
    subgraph VPC["VPC"]
        subgraph PUB["Public subnet<br/>RT: 0.0.0.0/0 to IGW"]
            ALB["ALB / NAT GW / bastion"]
        end
        subgraph PRIV["Private subnet<br/>RT: 0.0.0.0/0 to NAT"]
            APP["Application servers"]
        end
        subgraph ISO["Isolated subnet<br/>RT: local only"]
            DB[("Database")]
        end
    end
    IGW <--> ALB
    ALB --> APP
    APP --> DB
    APP -. "outbound via NAT" .-> ALB
```

### 8.3 How routing determines whether a subnet is public

🎯 A subnet is **public** if its associated route table contains a route to an **Internet Gateway** (typically `0.0.0.0/0 → igw-…`). A resource in it is internet-reachable only if **also** it has a public IPv4/Elastic IP (or IPv6 address) and SG/NACL allow the traffic. A subnet is **private** if it has no IGW route. The setting "auto-assign public IPv4" is just a convenience – not what makes the subnet public.

### 8.4 Subnet CIDR allocation

Plan with room for growth. Example from `10.0.0.0/16` (2 AZs, 3 tiers, /24 each; leaving large unused space):

| Subnet | AZ | CIDR | Usable IPs |
|---|---|---|---|
| public-a | a | 10.0.0.0/24 | 251 |
| public-b | b | 10.0.1.0/24 | 251 |
| private-app-a | a | 10.0.10.0/24 | 251 |
| private-app-b | b | 10.0.11.0/24 | 251 |
| isolated-db-a | a | 10.0.20.0/24 | 251 |
| isolated-db-b | b | 10.0.21.0/24 | 251 |

For container-heavy platforms (EKS with VPC CNI gives each pod a VPC IP) use larger private subnets (e.g. /20 → 4,091 IPs).

### 8.5 Multi-AZ subnet architecture

Create one subnet per tier **per AZ**, spread resources across them, and put a load balancer across the public subnets. If AZ-a fails, AZ-b keeps serving. See the complete diagram in [Section 15](#15-complete-vpc-architecture).

---

---

## 9. Internet Gateway

### 9.1 What is an IGW?

An **Internet Gateway (IGW)** is a horizontally scaled, redundant, highly available VPC component that enables communication between resources in a VPC and the internet.

### 9.2 Why is it needed?

A VPC is isolated by default. Without an IGW, no traffic enters or leaves to the public internet, even if an instance has a public IP.

### 9.3 How does it work?

Two jobs:
1. **Target in route tables** for internet-bound traffic.
2. **Performs NAT (1:1) for instances with public IPv4 addresses:** outbound – translates private source IP → public IP; inbound – translates public destination IP → private IP.

Properties: one IGW per VPC (1:1 attachment); no bandwidth limit or availability risk for you to manage; **no hourly charge** for the IGW itself (public IPv4 and data transfer are charged); IPv6 uses the IGW without NAT.

### 9.4 Attach an IGW and route traffic

```bash
# Create IGW
aws ec2 create-internet-gateway \
  --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=demo-igw}]'

# Attach to VPC
aws ec2 attach-internet-gateway --internet-gateway-id igw-0abc123 --vpc-id vpc-0abc123

# Create route in the public route table
aws ec2 create-route --route-table-id rtb-0public123 \
  --destination-cidr-block 0.0.0.0/0 --gateway-id igw-0abc123

# Associate the public subnet with that route table
aws ec2 associate-route-table --route-table-id rtb-0public123 --subnet-id subnet-0pub123
```

Checklist for an instance to be internet-reachable:
1. IGW attached to VPC ✔
2. Subnet's route table has `0.0.0.0/0 → IGW` ✔
3. Instance has public IPv4/EIP (or IPv6) ✔
4. Security Group allows traffic ✔
5. NACL allows traffic **both directions** ✔
6. OS firewall / app listening ✔

### 9.5 Internet traffic flow (Diagram 3)

Example: public instance `10.0.0.10` (public IP `203.0.113.25`) browses `198.51.100.20`.

```mermaid
sequenceDiagram
    participant I as EC2 10.0.0.10 (public IP 203.0.113.25)
    participant R as VPC router / route table
    participant G as Internet Gateway
    participant S as Internet server 198.51.100.20
    I->>R: Packet src 10.0.0.10 dst 198.51.100.20
    R->>R: Longest-prefix match: 0.0.0.0/0 to IGW
    R->>G: Forward packet
    G->>G: 1:1 NAT: src 10.0.0.10 becomes 203.0.113.25
    G->>S: Packet src 203.0.113.25 dst 198.51.100.20
    S-->>G: Reply dst 203.0.113.25
    G->>G: 1:1 NAT: dst becomes 10.0.0.10
    G-->>I: Reply delivered (SG is stateful: allowed)
```

---

---

## 10. NAT Gateway

### 10.1 What is NAT?

**Network Address Translation (NAT)** rewrites IP addresses in packet headers. **Source NAT / PAT (port address translation)** lets many private hosts share one public IP by tracking each connection with a unique source port.

### 10.2 What is a NAT Gateway?

A **NAT Gateway** is an AWS-managed NAT service that lets resources in **private subnets initiate outbound** connections to the internet (or other networks) while **blocking unsolicited inbound** connections from the internet.

| Type | Purpose |
|---|---|
| **Public NAT Gateway** | Outbound internet; lives in a **public subnet**, has an **Elastic IP**, routes via the IGW |
| **Private NAT Gateway** | Connect to other VPCs/on-premises via Transit Gateway/VGW; **no internet**; no EIP |

### 10.3 Why is it needed?

Private instances need to download OS patches, pull container images, or call external APIs but must not be directly reachable from the internet.

### 10.4 How NAT translation works (Diagram 4)

Example: private instance `10.0.10.25` → external API `203.0.113.10:443`. NAT GW private IP `10.0.0.50` in public subnet, Elastic IP `198.51.100.7`.

```mermaid
sequenceDiagram
    participant P as Private EC2 10.0.10.25
    participant N as NAT Gateway 10.0.0.50 / EIP 198.51.100.7
    participant G as Internet Gateway
    participant X as Internet 203.0.113.10:443
    P->>N: src 10.0.10.25:40000 dst 203.0.113.10:443 (private RT: 0.0.0.0/0 to NAT)
    N->>N: SNAT: src becomes 198.51.100.7:1024, stores mapping
    N->>G: public subnet RT: 0.0.0.0/0 to IGW
    G->>X: src 198.51.100.7:1024
    X-->>G: reply to 198.51.100.7:1024
    G-->>N: forwarded
    N->>N: lookup mapping, dst becomes 10.0.10.25:40000
    N-->>P: reply delivered
```

```mermaid
flowchart TB
    Internet(("Internet")) <--> IGW["Internet Gateway"]
    subgraph VPC["VPC 10.0.0.0/16"]
        subgraph PUB["Public subnet 10.0.0.0/24 - RT: 0.0.0.0/0 to IGW"]
            NAT["NAT Gateway + Elastic IP"]
        end
        subgraph PRIV["Private subnet 10.0.10.0/24 - RT: 0.0.0.0/0 to NAT"]
            EC2["Private EC2 10.0.10.25"]
        end
    end
    EC2 -->|"1. outbound request"| NAT
    NAT -->|"2. translated, sent via IGW"| IGW
    IGW --> Internet
```

### 10.5 NAT Gateway placement

- A public NAT Gateway **must be in a public subnet** (route to IGW) and have an Elastic IP.
- ⚠️ The private subnet's route table points to the NAT Gateway; the **NAT's own subnet** route table must point to the IGW. A NAT in a private subnet cannot reach the internet.
- Create **one NAT Gateway per AZ** and route each AZ's private subnets to the NAT in the same AZ.
- AWS has also introduced a **regional** NAT Gateway availability mode in addition to the classic zonal model – verify details in current documentation before relying on it for design answers.

### 10.6 NAT Gateway vs Internet Gateway

🎯

| Aspect | Internet Gateway | NAT Gateway |
|---|---|---|
| Direction | Two-way | Outbound-initiated only |
| Serves | Resources with public IPs | Resources with only private IPs |
| Placement | Attached to VPC | Lives in a (public) subnet |
| Needs EIP | No (instances need public IP) | Yes (public NAT) |
| Cost | No hourly charge | Hourly + per-GB processed 💰 |
| Availability | Managed, VPC-wide | Zonal – needs one per AZ for HA |
| Typical route | Public RT: `0.0.0.0/0 → igw` | Private RT: `0.0.0.0/0 → nat` |

### 10.7 NAT Gateway vs NAT Instance

| Aspect | NAT Gateway | NAT Instance |
|---|---|---|
| Management | Fully managed | You manage EC2, patching, scripts |
| Availability | Redundant within an AZ | You build failover |
| Bandwidth | Scales automatically (up to 100 Gbps) | Depends on instance type |
| Security Groups | Cannot be associated | Can |
| Port forwarding / bastion use | No | Possible |
| Source/dest check | N/A | Must be **disabled** |
| Cost | Hourly + data processing | Instance cost (can be cheaper at low volume) |
| Recommendation | Default choice | Special cases only |

### 10.8 High availability, cross-AZ traffic and cost

- A zonal NAT GW survives hardware failure within its AZ, but if the **AZ fails**, private subnets routed to it lose egress. → **One NAT per AZ**, each AZ's route table → its own NAT.
- 💰 Costs: hourly charge per NAT GW + **per-GB data processing** (on all traffic through it) + public IPv4 charge + normal data transfer. **Cross-AZ** data between an instance and a NAT GW in another AZ incurs cross-AZ transfer charges too.
- Cost reduction: use **VPC Gateway endpoints** for S3/DynamoDB (free), **Interface endpoints** for ECR/CloudWatch/STS heavy traffic, cache images, and consider fewer NATs in non-production.

### 10.9 NAT Gateway troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Private instance has no internet | Private RT lacks `0.0.0.0/0 → nat-…` | `describe-route-tables` |
| NAT exists but traffic fails | NAT in a subnet whose RT has no IGW route | RT of NAT's subnet |
| NAT state `failed`/`deleted` | EIP issues or capacity/permission error | `describe-nat-gateways` → `FailureMessage` |
| Intermittent failures, `ErrorPortAllocation` | Too many connections to the same destination (limit ~55,000 simultaneous per unique destination IP/port/protocol) | CloudWatch `ErrorPortAllocation` metric |
| Works for some AZs only | A subnet associated with wrong RT / NAT in failed AZ | Associations per subnet |
| Blocked at NACL | Missing ephemeral port return rule | NACL rules |
| Can't reach on-prem via NAT | Private NAT needs different routes | Routes to TGW/VGW |

```bash
aws ec2 describe-nat-gateways --nat-gateway-ids nat-0abc123 \
  --query 'NatGateways[].{Id:NatGatewayId,State:State,Subnet:SubnetId,Type:ConnectivityType,Fail:FailureMessage}'
```

---

---

## 11. Route Tables

### 11.1 What is a route table?

A **route table** is a set of rules (**routes**) that decide where network traffic from a subnet (or gateway) is sent. Each route has a **Destination** (CIDR) and a **Target** (where to send matching packets).

### 11.2 Main vs Custom route tables

| Aspect | Main route table | Custom route table |
|---|---|---|
| Created | Automatically with the VPC | By you |
| Association | Used by any subnet **without an explicit association** (implicit) | Used only by subnets explicitly associated |
| Best practice | Keep it **private/minimal** (local route only) so new subnets are not accidentally public | Create dedicated RTs per subnet type/AZ |

Each subnet is associated with **exactly one** route table; one route table can serve many subnets. There are also **gateway route tables** (associated with an IGW/VGW for ingress routing) – advanced.

### 11.3 Local route, default route, destination and target

| Concept | Meaning |
|---|---|
| **Local route** | `VPC CIDR → local`; present in every RT; **cannot be deleted**; allows all subnets in the VPC to reach each other |
| **Default route** | `0.0.0.0/0` (IPv4) / `::/0` (IPv6) – matches everything not matched by a more specific route |
| **Destination** | CIDR the packet is going to |
| **Target** | IGW, NAT GW, VPC endpoint (`vpce-`), peering (`pcx-`), Transit Gateway (`tgw-`), VGW, network interface, egress-only IGW, etc. |

### 11.4 Longest Prefix Match

🎯 When multiple routes match a destination, the **most specific route (longest prefix)** wins.

Example route table:

| Destination | Target |
|---|---|
| `10.0.0.0/16` | local |
| `172.16.0.0/16` | pcx-0aaa (peering) |
| `172.16.5.0/24` | tgw-0bbb |
| `0.0.0.0/0` | nat-0ccc |

| Packet destination | Matching routes | Winner |
|---|---|---|
| `10.0.3.7` | local, default | `10.0.0.0/16 → local` |
| `172.16.5.9` | /24, /16, default | `172.16.5.0/24 → tgw` (/24 most specific) |
| `172.16.9.9` | /16, default | `172.16.0.0/16 → pcx` |
| `8.8.8.8` | default only | `0.0.0.0/0 → nat` |

### 11.5 Public and private route table examples

| Public RT (`rtb-public`) |  |
|---|---|
| `10.0.0.0/16` | local |
| `0.0.0.0/0` | igw-0abc |

| Private RT AZ-a (`rtb-private-a`) |  |
|---|---|
| `10.0.0.0/16` | local |
| `0.0.0.0/0` | nat-0aaa (NAT in AZ-a) |
| `pl-xxxxxxxx` (S3 prefix list) | vpce-0s3 (optional gateway endpoint) |

| Isolated RT (`rtb-db`) |  |
|---|---|
| `10.0.0.0/16` | local |

### 11.6 Troubleshooting routing issues

1. Identify the subnet of the source → find its **associated** route table (explicit, else main).
2. Check there is a route matching the destination; check the **target state** (`active` vs `blackhole` – e.g. deleted NAT/IGW).
3. For return traffic, check the *destination's* route table too (asymmetric routing).
4. Look for a **more specific route** overriding the default.
5. Check overlapping CIDRs for peering/TGW.

```bash
aws ec2 describe-route-tables \
  --filters Name=association.subnet-id,Values=subnet-0abc123 \
  --query 'RouteTables[].Routes[].{Dest:DestinationCidrBlock,Target:GatewayId||NatGatewayId||VpcEndpointId,State:State}'
```

⚠️ If the subnet has no explicit association, that query returns nothing – look at the **main** route table (`association.main=true`).

---

---

## 12. Security Groups

### 12.1 What is a Security Group?

A **Security Group (SG)** is a **stateful virtual firewall** applied at the **ENI (instance) level** that controls inbound and outbound traffic. SGs belong to a VPC.

### 12.2 Key characteristics

| Feature | Detail |
|---|---|
| Rules | **Allow rules only** – no deny rules |
| Default for a new SG | **No inbound** rules (all inbound denied); **all outbound allowed** |
| Default SG of a VPC | Allows inbound from members of itself; allows all outbound |
| Stateful | If a request is allowed in, the response is automatically allowed out (and vice versa) regardless of rules for the return direction |
| Evaluation | All rules are evaluated together; if **any** rule allows, traffic is allowed (no ordering) |
| Applied to | ENIs (EC2, RDS, ALB, Lambda-in-VPC, interface endpoints…) |
| Changes | Take effect immediately; existing tracked connections may continue |
| Multiple SGs | Many SGs per ENI (default quota 5, adjustable); permissions are the **union** |

### 12.3 Inbound and outbound rules

A rule = **Type/Protocol + Port range + Source (inbound) or Destination (outbound)**.

Source/destination can be: a CIDR, a **prefix list**, or **another Security Group**.

| Direction | Example | Meaning |
|---|---|---|
| Inbound | TCP 443 from `0.0.0.0/0` | Anyone can reach HTTPS |
| Inbound | TCP 22 from `203.0.113.0/24` | SSH only from the office range |
| Inbound | TCP 8080 from `sg-alb` | Only ALB members can reach the app |
| Outbound | All traffic to `0.0.0.0/0` (default) | Instance may call anywhere |
| Outbound | TCP 5432 to `sg-db` | Restricted egress to database |

### 12.4 Security Group references

Instead of IP ranges, reference an SG ID as source: *"allow traffic from any ENI associated with `sg-alb`"*. Benefits: auto-adapts when instances scale/change IPs; expresses tiers clearly. It matches the **private IPs of members**, not the SG itself. ⚠️ Referencing an SG does not copy the other SG's rules.

```mermaid
flowchart LR
    I(("Internet")) -->|"443 from 0.0.0.0/0"| ALB["ALB<br/>sg-alb"]
    ALB -->|"8080 from sg-alb"| APP["App servers<br/>sg-app"]
    APP -->|"5432 from sg-app"| DB[("PostgreSQL<br/>sg-db")]
```

### 12.5 CLI examples

```bash
# Create SG
aws ec2 create-security-group --group-name app-sg \
  --description "App tier" --vpc-id vpc-0abc123

# Allow 8080 from the ALB's SG
aws ec2 authorize-security-group-ingress --group-id sg-0app123 \
  --protocol tcp --port 8080 --source-group sg-0alb123

# Allow HTTPS from anywhere
aws ec2 authorize-security-group-ingress --group-id sg-0alb123 \
  --protocol tcp --port 443 --cidr 0.0.0.0/0

# Remove a rule
aws ec2 revoke-security-group-ingress --group-id sg-0alb123 \
  --protocol tcp --port 443 --cidr 0.0.0.0/0

# Inspect
aws ec2 describe-security-groups --group-ids sg-0app123
```

### 12.6 Security Group troubleshooting

| Symptom | Check |
|---|---|
| Connection **times out** | Often an SG (or NACL/route) drop – SGs drop silently |
| Works from one host not another | Source CIDR/SG reference mismatch |
| ALB → app health check fails | App SG must allow **health check port** from ALB SG |
| App → DB fails | DB SG inbound must allow DB port from app SG; app SG outbound must allow it |
| Rule exists but still fails | Wrong SG attached to the ENI; wrong VPC; OS firewall; app not listening |

💡 **Timeout vs refused:** timeout ≈ filtered (SG/NACL/route); **connection refused** ≈ packet arrived but nothing is listening (app/port issue).

---

---

## 13. Network ACLs

### 13.1 What is a NACL?

A **Network ACL** is a **stateless** firewall at the **subnet boundary**. It is evaluated for traffic entering and leaving the subnet. It is an optional extra layer of defence.

### 13.2 Key characteristics

| Feature | Detail |
|---|---|
| Scope | Subnet level (a subnet has exactly one NACL; a NACL can serve many subnets) |
| Stateless | Return traffic must be **explicitly allowed** by a rule in the other direction |
| Rules | **Allow and Deny** |
| Rule numbers | 1–32766; evaluated in **ascending order**; processing stops at the first match |
| Final rule | `*` – implicit **deny all** (cannot be modified) |
| Inbound and outbound | Separate rule sets |
| Protocols | TCP, UDP, ICMP, all, or protocol number; port ranges |

### 13.3 Default vs custom NACL

| | Default NACL | Custom NACL |
|---|---|---|
| Created | With the VPC | By you |
| Rules | Allows **all** inbound and outbound (rule 100 + `*`) | **Denies all** inbound and outbound until you add rules |
| Association | Subnets with no explicit association | Explicit |

### 13.4 Rule numbering and evaluation

Leave gaps (100, 200, 300…) so you can insert rules later. Place specific **Deny** rules at lower numbers than broad Allows.

Example inbound NACL for a public web subnet:

| Rule # | Type | Protocol | Port | Source | Action |
|---|---|---|---|---|---|
| 90 | All | All | All | `198.51.100.0/24` (bad actor) | **DENY** |
| 100 | HTTP | TCP | 80 | 0.0.0.0/0 | ALLOW |
| 110 | HTTPS | TCP | 443 | 0.0.0.0/0 | ALLOW |
| 120 | SSH | TCP | 22 | 203.0.113.0/24 | ALLOW |
| 140 | Custom TCP | TCP | 1024-65535 | 0.0.0.0/0 | ALLOW (**return traffic** for outbound connections) |
| * | All | All | All | 0.0.0.0/0 | DENY |

Matching outbound rules: allow TCP 80/443 to `0.0.0.0/0`, **and** TCP `1024-65535` to `0.0.0.0/0` (responses to inbound requests).

### 13.5 Ephemeral ports

When a client opens a connection to port 443, its OS picks a temporary **ephemeral source port**. The server's reply goes **to that ephemeral port**. Because NACLs are stateless, you must allow the ephemeral range on the return path.

| OS | Typical ephemeral range |
|---|---|
| Linux | 32768–60999 |
| Windows (Server 2008+) | 49152–65535 |
| NAT Gateway | 1024–65535 |
| ELB | 1024–65535 |

**Safe practice:** allow `1024–65535` for return traffic.

### 13.6 NACL troubleshooting

- Symptom: outbound request leaves but no response → check **inbound ephemeral** rule.
- Symptom: inbound works for SYN but handshake never completes → check **outbound ephemeral** rule.
- Check rule **order** (a lower-numbered Deny overrides a later Allow).
- Check **both** subnets' NACLs when two subnets communicate (each has inbound + outbound → 4 rule checks).
- Confirm which NACL is associated with the subnet.
- Use **VPC Flow Logs**: `REJECT` entries with no SG explanation often point to NACLs (flow logs do not say which control rejected).

```bash
aws ec2 describe-network-acls \
  --filters Name=association.subnet-id,Values=subnet-0abc123 \
  --query 'NetworkAcls[].Entries[].{Rule:RuleNumber,Egress:Egress,Proto:Protocol,Action:RuleAction,Cidr:CidrBlock,Ports:PortRange}' \
  --output table
```

Protocol numbers in output: `6` = TCP, `17` = UDP, `1` = ICMP, `-1` = all.

### 13.7 Security Group vs NACL

🎯

| Aspect | Security Group | Network ACL |
|---|---|---|
| Level | ENI / instance | Subnet |
| State | **Stateful** | **Stateless** |
| Rule types | Allow only | Allow and **Deny** |
| Rule evaluation | All rules together | Ordered by rule number; first match wins |
| Default (new) | Deny all in, allow all out | Custom: deny all both ways; Default NACL: allow all |
| Return traffic | Automatic | Must be explicitly allowed (ephemeral ports) |
| Applies to | Only instances with that SG | All resources in the subnet |
| Source/destination reference | CIDR, prefix list, other SGs | CIDR only |
| Association | Many SGs per ENI | One NACL per subnet |
| Use case | Primary, fine-grained control | Coarse subnet guardrail, explicit blocks of IP ranges |
| Troubleshooting hint | Silent drops → timeouts | Silent drops → timeouts; check numbering |

```mermaid
flowchart LR
    Pkt["Inbound packet"] --> NACL{"Subnet NACL<br/>inbound rules"}
    NACL -->|"Allow"| SG{"Security Group<br/>inbound rules"}
    NACL -->|"Deny"| X1["Dropped"]
    SG -->|"Allow"| I["Instance"]
    SG -->|"No allow rule"| X2["Dropped"]
    I -->|"Response"| SG2["SG: stateful, auto-allowed"]
    SG2 --> NACL2{"Subnet NACL<br/>outbound rules (stateless!)"}
    NACL2 -->|"Allow"| Out["Leaves subnet"]
    NACL2 -->|"No allow"| X3["Dropped"]
```

---

---

## 14. VPC Endpoints

### 14.1 What is a VPC endpoint and why is it needed?

A **VPC endpoint** lets resources in your VPC reach supported AWS services (and endpoint services powered by PrivateLink) **privately, without an Internet Gateway, NAT device, VPN or public IPs**. Traffic stays on the AWS network.

Why:
- 🔒 **Security:** no internet exposure; restrict with endpoint policies.
- 💰 **Cost:** avoids NAT Gateway per-GB charges for heavy AWS traffic (e.g. S3, ECR).
- **Architecture:** truly isolated subnets can still use AWS services.
- **Compliance:** keep traffic off the public internet.

### 14.2 Types of endpoints

| Type | How it works | Services | Cost |
|---|---|---|---|
| **Gateway endpoint** | A **route table target**: AWS adds a route for the service's **prefix list** → `vpce-…` | **Amazon S3 and Amazon DynamoDB only** | **No charge** |
| **Interface endpoint** (AWS PrivateLink) | Creates **ENIs with private IPs** in your subnets; private DNS maps service name to those IPs | Many services (ECR, STS, CloudWatch Logs, SSM, SQS, SNS, Secrets Manager, KMS, …, and S3 too) | Hourly per endpoint per AZ + per-GB 💰 |
| Gateway Load Balancer endpoint | Routes to security appliances | Inspection architectures | Hourly + per-GB |
| Resource / service-network endpoints | Access specific resources / VPC Lattice services | Advanced | – |

### 14.3 Gateway vs Interface endpoint

🎯

| Aspect | Gateway endpoint | Interface endpoint |
|---|---|---|
| Mechanism | Route table entry (prefix list) | ENI(s) with private IP in subnet(s) |
| Supported services | S3, DynamoDB | Most AWS services + PrivateLink services |
| Cost | Free | Hourly + data processing |
| Security Group | **No** SG attached | **SG attached** to the ENIs |
| Reachable from on-premises / peered VPC / TGW | **No** | **Yes** (over VPN/DX/peering, with proper DNS) |
| DNS | Public service DNS name resolves to public IPs; routing is diverted by prefix-list route | Private DNS names resolve to endpoint ENI IPs |
| Endpoint policy | Yes | Yes |
| HA | Regional, managed | Place ENIs in multiple AZs |

### 14.4 S3 Gateway endpoint and DynamoDB Gateway endpoint

```bash
# S3 gateway endpoint: attach to the private route tables
aws ec2 create-vpc-endpoint \
  --vpc-id vpc-0abc123 \
  --vpc-endpoint-type Gateway \
  --service-name com.amazonaws.ap-south-1.s3 \
  --route-table-ids rtb-0private1 rtb-0private2

# DynamoDB gateway endpoint
aws ec2 create-vpc-endpoint \
  --vpc-id vpc-0abc123 \
  --vpc-endpoint-type Gateway \
  --service-name com.amazonaws.ap-south-1.dynamodb \
  --route-table-ids rtb-0private1 rtb-0private2
```

Result: each listed route table gets `pl-xxxxxxxx (com.amazonaws.ap-south-1.s3) → vpce-0abc…`. Because of longest prefix match, S3 traffic uses the endpoint instead of the NAT default route.

Limits: only for the **same Region** as the VPC; not usable from on-premises or via peering/TGW.

### 14.5 Interface endpoint examples

```bash
# Interface endpoint for ECR API (also create ecr.dkr and logs endpoints)
aws ec2 create-vpc-endpoint \
  --vpc-id vpc-0abc123 \
  --vpc-endpoint-type Interface \
  --service-name com.amazonaws.ap-south-1.ecr.api \
  --subnet-ids subnet-0privA subnet-0privB \
  --security-group-ids sg-0endpoint123 \
  --private-dns-enabled
```

Requirements:
- VPC must have **`enableDnsSupport` and `enableDnsHostnames`** = true for private DNS.
- Endpoint SG must allow **inbound 443 from clients** (VPC CIDR or app SG).
- Create endpoints in each AZ where clients run (avoid cross-AZ charges).

**Private ECR pulls (a classic interview scenario)** – a workload in a private subnet with no NAT needs:
1. Interface endpoint `com.amazonaws.<region>.ecr.api`
2. Interface endpoint `com.amazonaws.<region>.ecr.dkr`
3. **S3 Gateway endpoint** (image layers are stored in S3)
4. For Fargate/logging: interface endpoint `logs` (CloudWatch Logs); for secrets/SSM, their endpoints.

### 14.6 Endpoint policies

An **endpoint policy** is a resource-based policy on the endpoint that controls which principals can use it to access which resources. Default: full access. It **does not replace** IAM/bucket policies – it is one more layer (all must allow).

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "AllowReadOneBucketOnly",
    "Effect": "Allow",
    "Principal": "*",
    "Action": ["s3:GetObject", "s3:ListBucket"],
    "Resource": [
      "arn:aws:s3:::example-bucket",
      "arn:aws:s3:::example-bucket/*"
    ]
  }]
}
```

Apply: `aws ec2 modify-vpc-endpoint --vpc-endpoint-id vpce-0abc --policy-document file://policy.json`

Complement with a bucket policy that **only allows traffic via the endpoint**:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "DenyUnlessFromVpce",
    "Effect": "Deny",
    "Principal": "*",
    "Action": "s3:*",
    "Resource": ["arn:aws:s3:::example-bucket", "arn:aws:s3:::example-bucket/*"],
    "Condition": { "StringNotEquals": { "aws:SourceVpce": "vpce-0abc123" } }
  }]
}
```

⚠️ This bucket policy can lock out administrators and console access – test carefully.

### 14.7 VPC Endpoint vs NAT Gateway

| Aspect | VPC Endpoint | NAT Gateway |
|---|---|---|
| Reaches | Specific AWS services (and PrivateLink services) | Any internet destination |
| Path | Private AWS network | Via IGW over public internet path |
| Public IP needed | No | EIP on the NAT |
| Cost | Gateway: free; Interface: hourly + per GB | Hourly + per-GB 💰 |
| Security | Endpoint policy, SG (interface) | No inspection; all egress allowed unless SG/NACL |
| Use when | Private access to AWS services | Need third-party/internet egress |

They are **complementary**: typical private subnets use the S3 gateway endpoint (free) **and** NAT for everything else.

### 14.8 VPC Endpoint architecture (Diagram 7)

```mermaid
flowchart TB
    subgraph VPC["VPC 10.0.0.0/16"]
        subgraph PRIV["Private subnets"]
            APP["App / EKS nodes"]
        end
        RT["Private route table<br/>pl-s3 to vpce-gateway"]
        GWE["S3 Gateway endpoint"]
        subgraph EP["Interface endpoint ENIs (SG: allow 443 from app)"]
            ENI1["ecr.api ENI 10.0.10.101"]
            ENI2["ecr.dkr ENI 10.0.10.102"]
        end
    end
    S3[("Amazon S3")]
    ECR["Amazon ECR service"]
    APP -->|"S3 traffic"| RT --> GWE --> S3
    APP -->|"private DNS resolves to ENI IPs"| ENI1 --> ECR
    APP --> ENI2 --> ECR
    NOIGW["No NAT / IGW needed"] -.- VPC
```

---

---

## 15. Complete VPC Architecture

### 15.1 Design overview

- 1 VPC `10.0.0.0/16`, 2 AZs.
- Per AZ: public subnet (ALB nodes, NAT GW), private app subnet, isolated DB subnet.
- 1 IGW; 1 NAT GW per AZ; 1 public RT; 1 private RT per AZ; 1 isolated RT.
- SGs chained: `alb-sg → app-sg → db-sg`.
- Gateway endpoint for S3; optional interface endpoints for ECR/logs.

### 15.2 Multi-AZ VPC architecture (Diagram 5)

![AWS VPC Architecture – Simplified](aws-vpc-architecture-simplified.webp)

```mermaid
flowchart TB
    Internet(("Internet")) <--> IGW["Internet Gateway"]
    subgraph VPC["VPC 10.0.0.0/16"]
        subgraph AZA["AZ a"]
            subgraph PUBA["Public 10.0.0.0/24"]
                NATA["NAT GW a"]
            end
            subgraph PRIVA["Private app 10.0.10.0/24"]
                APPA["App a"]
            end
            subgraph DBA["Isolated DB 10.0.20.0/24"]
                DBPA[("DB primary")]
            end
        end
        subgraph AZB["AZ b"]
            subgraph PUBB["Public 10.0.1.0/24"]
                NATB["NAT GW b"]
            end
            subgraph PRIVB["Private app 10.0.11.0/24"]
                APPB["App b"]
            end
            subgraph DBB["Isolated DB 10.0.21.0/24"]
                DBSB[("DB standby")]
            end
        end
    end
    IGW <--> NATA
    IGW <--> NATB
    APPA --> NATA
    APPB --> NATB
    APPA --> DBPA
    APPB --> DBPA
    DBPA -. "replication" .-> DBSB
```

### 15.3 Three-tier architecture with ALB, application servers and database (Diagram 6)

```mermaid
flowchart TB
    U(("Users")) -->|"HTTPS 443"| ALB
    subgraph VPC["VPC 10.0.0.0/16"]
        subgraph PUB["Public subnets (a and b) - RT to IGW"]
            ALB["Application Load Balancer<br/>sg-alb: 443 from 0.0.0.0/0"]
        end
        subgraph APP["Private app subnets (a and b) - RT to NAT"]
            A1["App server a<br/>sg-app: 8080 from sg-alb"]
            A2["App server b<br/>sg-app: 8080 from sg-alb"]
        end
        subgraph DB["Isolated DB subnets (a and b) - RT local only"]
            P[("PostgreSQL primary<br/>sg-db: 5432 from sg-app")]
            S[("Standby")]
        end
    end
    ALB --> A1
    ALB --> A2
    A1 -->|"5432"| P
    A2 -->|"5432"| P
    P -. "Multi-AZ replication" .-> S
```

**Security Group matrix**

| SG | Inbound | Outbound |
|---|---|---|
| `sg-alb` | TCP 443 (and 80 redirect) from `0.0.0.0/0` | TCP 8080 to `sg-app` |
| `sg-app` | TCP 8080 from `sg-alb` | TCP 5432 to `sg-db`; TCP 443 to `0.0.0.0/0` (via NAT/endpoints) |
| `sg-db` | TCP 5432 from `sg-app` | None needed (stateful replies) |

### 15.4 Request flow step by step

**A. User → ALB → app → DB → response**

1. Browser resolves the app DNS name (Route 53) → ALB's public IPs (ALB nodes in public subnets).
2. TCP/TLS handshake with the ALB over the internet → **IGW** (1:1 NAT to ALB node's private IP) → public subnet NACL (allow 443 in) → `sg-alb` (allow 443).
3. ALB picks a healthy target (round-robin/least outstanding requests) and opens a connection to `10.0.10.x:8080`; **local route** carries it within the VPC; private-subnet NACL allows; `sg-app` allows from `sg-alb`.
4. App queries PostgreSQL `10.0.20.x:5432`; local route; DB NACL; `sg-db` allows from `sg-app`.
5. DB replies (stateful SG) → app → ALB → IGW → user; NACL ephemeral rules must permit the return path.

**B. App → internet API (e.g. package download)**

1. App sends to a public IP; private RT: `0.0.0.0/0 → NAT GW` (same AZ).
2. NAT translates source to its EIP; public RT sends via IGW; response returns along the reverse path.

**C. App → S3 via Gateway endpoint**

1. App calls S3; RT has `pl-s3 → vpce`; more specific than `0.0.0.0/0`, so traffic goes via the endpoint (private AWS network), not NAT.
2. Optionally enforce with bucket policy `aws:SourceVpce`.

---

---

## 16. AWS CLI Practical Guide

> **These are learning exercises.** The commands are presented for you to run yourself in a sandbox account; nothing here has been executed or verified against a live account by the author of this document. Sample outputs are **illustrative** (shape and field names), with fictitious IDs.

### 16.1 Setup and conventions

```bash
aws --version                      # AWS CLI v2 recommended
aws configure                      # or: aws configure sso
export AWS_REGION=ap-south-1       # or pass --region on each command
export AWS_PAGER=""                # stop the CLI opening a pager
```

Useful global options:

| Option | Purpose |
|---|---|
| `--region` | Region to query (VPC resources are regional) |
| `--profile` | Named profile from `~/.aws/config` |
| `--output json\|table\|text\|yaml` | Output format |
| `--query '<JMESPath>'` | Client-side filtering/reshaping of the JSON result |
| `--filters Name=…,Values=…` | **Server-side** filtering (EC2 `describe-*`) |
| `--dry-run` | EC2: check permissions without performing the action |
| `--max-items`, `--no-paginate` | Control pagination |

💡 **Read-only rule of thumb:** `describe-*`, `list-*`, `get-*` do not change infrastructure. `create-*`, `delete-*`, `attach-*`, `modify-*`, `authorize-*`, `run-*` do.

### 16.2 Exploring existing infrastructure (all read-only)

#### 1. Check AWS identity (STS)

```bash
aws sts get-caller-identity
```

- **Does:** returns the account, user/role ARN and unique ID for the credentials in use. Requires no IAM permission.
- **Parameters:** none required (`--profile` to test another profile).
- **Expected output:**

```json
{
  "UserId": "AROAEXAMPLEID:session-name",
  "Account": "111122223333",
  "Arn": "arn:aws:sts::111122223333:assumed-role/ReadOnlyRole/session-name"
}
```

- **Interpret:** `Account` = which account you are touching (check before any change!). `Arn` containing `assumed-role` means temporary role credentials; `user/` means an IAM user; `:root` means root.
- **Type:** read-only.

#### 2. List VPCs

```bash
aws ec2 describe-vpcs \
  --query 'Vpcs[].{VpcId:VpcId,Cidr:CidrBlock,Default:IsDefault,Name:Tags[?Key==`Name`]|[0].Value}' \
  --output table
```

- **Does:** lists VPCs in the current Region.
- **Params:** `--vpc-ids` (specific VPCs), `--filters Name=isDefault,Values=true`, `--query` (shape the output).
- **Output (table):** columns Cidr, Default, Name, VpcId.
- **Interpret:** `Default=True` and `172.31.0.0/16` = default VPC. Note CIDRs to detect overlaps.
- **Type:** read-only.

#### 3. Describe VPC CIDR(s)

```bash
aws ec2 describe-vpcs --vpc-ids vpc-0abc123 \
  --query 'Vpcs[0].{Primary:CidrBlock,Associations:CidrBlockAssociationSet[].CidrBlock,IPv6:Ipv6CidrBlockAssociationSet[].Ipv6CidrBlock,Tenancy:InstanceTenancy}'
aws ec2 describe-vpc-attribute --vpc-id vpc-0abc123 --attribute enableDnsSupport
aws ec2 describe-vpc-attribute --vpc-id vpc-0abc123 --attribute enableDnsHostnames
```

- **Does:** shows primary and secondary CIDR blocks; DNS attributes.
- **Output:** `{"Primary":"10.0.0.0/16","Associations":["10.0.0.0/16"],...}` and `{"VpcId":"vpc-0abc123","EnableDnsSupport":{"Value":true}}`.
- **Interpret:** multiple associations = secondary CIDRs added. DNS attributes must be `true` for interface-endpoint private DNS and instance hostnames.
- **Type:** read-only.

#### 4. List subnets

```bash
aws ec2 describe-subnets --filters Name=vpc-id,Values=vpc-0abc123 \
  --query 'Subnets[].{Id:SubnetId,Cidr:CidrBlock,AZ:AvailabilityZone,FreeIPs:AvailableIpAddressCount,PublicIP:MapPublicIpOnLaunch,Name:Tags[?Key==`Name`]|[0].Value}' \
  --output table
```

- **Params:** `--filters Name=vpc-id|availabilityZone|cidr-block,Values=…`, `--subnet-ids`.
- **Interpret:** `FreeIPs` shows remaining usable addresses (already net of the 5 reserved). `PublicIP=True` only means *auto-assign public IP on launch* – it does **not** prove the subnet is public (check its route table).
- **Type:** read-only.

#### 5. List route tables

```bash
aws ec2 describe-route-tables --filters Name=vpc-id,Values=vpc-0abc123 \
  --query 'RouteTables[].{Id:RouteTableId,Main:Associations[?Main==`true`]|[0].Main,Subnets:Associations[].SubnetId,Routes:Routes[].[DestinationCidrBlock,GatewayId||NatGatewayId||VpcEndpointId||TransitGatewayId,State]}'
```

- **Params:** filters `association.subnet-id`, `association.main`, `route.destination-cidr-block`, `route.gateway-id`.
- **Interpret:** a route to `igw-…` → public RT; `nat-…` → private with egress; only `local` → isolated; `State: blackhole` → the target was deleted (fix immediately). A subnet missing from every `Subnets` list uses the **main** RT.
- **Type:** read-only.

#### 6. List Internet Gateways

```bash
aws ec2 describe-internet-gateways \
  --filters Name=attachment.vpc-id,Values=vpc-0abc123 \
  --query 'InternetGateways[].{Igw:InternetGatewayId,State:Attachments[0].State,Vpc:Attachments[0].VpcId}'
```

- **Interpret:** `State: available` = attached. Empty result = VPC has no IGW (no internet possible).
- **Type:** read-only.

#### 7. List NAT Gateways

```bash
aws ec2 describe-nat-gateways --filter Name=vpc-id,Values=vpc-0abc123 \
  --query 'NatGateways[].{Id:NatGatewayId,State:State,Subnet:SubnetId,Type:ConnectivityType,PublicIp:NatGatewayAddresses[0].PublicIp,PrivateIp:NatGatewayAddresses[0].PrivateIp}'
```

- Note the singular flag: **`--filter`** (not `--filters`) for this command.
- **Interpret:** states `pending`, `available`, `failed`, `deleting`, `deleted`. Only `available` routes traffic. `Type: public` has an EIP. Check each AZ has one.
- **Type:** read-only.

#### 8. List Security Groups

```bash
aws ec2 describe-security-groups --filters Name=vpc-id,Values=vpc-0abc123 \
  --query 'SecurityGroups[].{Id:GroupId,Name:GroupName,Inbound:IpPermissions[].{Proto:IpProtocol,From:FromPort,To:ToPort,Cidrs:IpRanges[].CidrIp,SGs:UserIdGroupPairs[].GroupId}}'
```

- **Interpret:** `IpProtocol: "-1"` = all protocols. `Cidrs: ["0.0.0.0/0"]` on port 22 or a DB port is a red flag. `SGs` entries are SG references. Use `IpPermissionsEgress` to view outbound rules.
- **Type:** read-only.

#### 9. List Network ACLs

```bash
aws ec2 describe-network-acls --filters Name=vpc-id,Values=vpc-0abc123 \
  --query 'NetworkAcls[].{Id:NetworkAclId,Default:IsDefault,Subnets:Associations[].SubnetId,Entries:Entries[].[RuleNumber,Egress,Protocol,RuleAction,CidrBlock]}'
```

- **Interpret:** `Egress=false` rows = inbound; rule number `32767` is the final `*` deny; `Protocol "-1"` = all. `Default: true` NACLs typically allow all.
- **Type:** read-only.

#### 10. List VPC Endpoints

```bash
aws ec2 describe-vpc-endpoints --filters Name=vpc-id,Values=vpc-0abc123 \
  --query 'VpcEndpoints[].{Id:VpcEndpointId,Service:ServiceName,Type:VpcEndpointType,State:State,RTs:RouteTableIds,Subnets:SubnetIds,PrivateDns:PrivateDnsEnabled}'
```

- **Interpret:** `Type: Gateway` → check `RTs`; `Interface` → check `Subnets`, SGs, `PrivateDns`. State should be `available`; `pendingAcceptance` applies to PrivateLink services you consume that need approval.
- **Type:** read-only.

#### 11. Describe EC2 instances

```bash
aws ec2 describe-instances \
  --filters Name=vpc-id,Values=vpc-0abc123 Name=instance-state-name,Values=running \
  --query 'Reservations[].Instances[].{Id:InstanceId,Type:InstanceType,Az:Placement.AvailabilityZone,Subnet:SubnetId,PrivateIp:PrivateIpAddress,PublicIp:PublicIpAddress,SGs:SecurityGroups[].GroupId,Profile:IamInstanceProfile.Arn}' \
  --output table
```

- **Interpret:** `PublicIp: None` = no public IPv4 (private); `Profile` shows attached instance profile (missing = no role). Match `SGs` and `Subnet` to your earlier lookups to reason about connectivity.
- **Type:** read-only.

#### 12–14. IAM listings

```bash
aws iam list-users --query 'Users[].{Name:UserName,Created:CreateDate,LastUsed:PasswordLastUsed}' --output table
aws iam list-roles --query 'Roles[].{Name:RoleName,Arn:Arn,Path:Path}' --output table
aws iam list-policies --scope Local --only-attached \
  --query 'Policies[].{Name:PolicyName,Arn:Arn,Attachments:AttachmentCount}' --output table
```

- **Params:** `--scope Local|AWS|All` (customer-managed vs AWS-managed), `--only-attached`, `--path-prefix`.
- **Interpret:** Roles with path `/aws-service-role/` are service-linked roles. `Attachments: 0` policies are candidates for cleanup. Old users with no recent `PasswordLastUsed` deserve review.
- **Type:** read-only. (IAM is global; Region does not matter.)

Deeper IAM inspection:

```bash
aws iam get-role --role-name ec2-s3-read-role --query 'Role.AssumeRolePolicyDocument'   # trust policy
aws iam list-attached-role-policies --role-name ec2-s3-read-role                       # managed permission policies
aws iam list-role-policies --role-name ec2-s3-read-role                                # inline policy names
aws iam get-policy --policy-arn arn:aws:iam::111122223333:policy/my-policy
aws iam get-policy-version --policy-arn arn:aws:iam::111122223333:policy/my-policy --version-id v1
aws iam simulate-principal-policy --policy-source-arn arn:aws:iam::111122223333:role/ec2-s3-read-role \
  --action-names s3:GetObject --resource-arns arn:aws:s3:::example-bucket/file.txt
aws iam get-account-authorization-details > iam-snapshot.json   # large snapshot of all IAM entities
```

All of these are **read-only** (`simulate-principal-policy` evaluates; it does not call S3).

### 16.3 Practical exercise: build the VPC (modifies infrastructure)

**Target design**

| Item | Value |
|---|---|
| VPC | `10.0.0.0/16` |
| AZs | `${AWS_REGION}a`, `${AWS_REGION}b` |
| Public subnets | `10.0.0.0/24` (a), `10.0.1.0/24` (b) |
| Private app subnets | `10.0.10.0/24` (a), `10.0.11.0/24` (b) |
| Isolated DB subnets | `10.0.20.0/24` (a), `10.0.21.0/24` (b) |
| Gateways | 1 IGW, 2 NAT Gateways (one per AZ) |
| Route tables | 1 public, 2 private (per AZ), 1 isolated |
| Security Groups | `alb-sg`, `app-sg`, `db-sg` |

💰 **Cost warning:** NAT Gateways and Elastic IPs are billed while they exist. Run this only in a sandbox account and **run the cleanup in 16.4 immediately afterwards**.

⚠️ The script assumes the AZ names `<region>a` and `<region>b` exist in your account; verify with `describe-availability-zones`.

```bash
#!/usr/bin/env bash
set -euo pipefail

export AWS_REGION=ap-south-1
export AWS_PAGER=""
AZ_A="${AWS_REGION}a"; AZ_B="${AWS_REGION}b"
tag() { echo "ResourceType=$1,Tags=[{Key=Name,Value=$2},{Key=Project,Value=study-vpc}]"; }

# 1. VPC
VPC_ID=$(aws ec2 create-vpc --cidr-block 10.0.0.0/16 \
  --tag-specifications "$(tag vpc study-vpc)" --query 'Vpc.VpcId' --output text)
aws ec2 modify-vpc-attribute --vpc-id "$VPC_ID" --enable-dns-support  '{"Value":true}'
aws ec2 modify-vpc-attribute --vpc-id "$VPC_ID" --enable-dns-hostnames '{"Value":true}'

# 2. Subnets
mk_subnet() { aws ec2 create-subnet --vpc-id "$VPC_ID" --cidr-block "$1" --availability-zone "$2" \
  --tag-specifications "$(tag subnet "$3")" --query 'Subnet.SubnetId' --output text; }
PUB_A=$(mk_subnet 10.0.0.0/24  "$AZ_A" public-a)
PUB_B=$(mk_subnet 10.0.1.0/24  "$AZ_B" public-b)
APP_A=$(mk_subnet 10.0.10.0/24 "$AZ_A" private-app-a)
APP_B=$(mk_subnet 10.0.11.0/24 "$AZ_B" private-app-b)
DB_A=$(mk_subnet  10.0.20.0/24 "$AZ_A" isolated-db-a)
DB_B=$(mk_subnet  10.0.21.0/24 "$AZ_B" isolated-db-b)
# Convenience only: auto-assign public IPs in public subnets
aws ec2 modify-subnet-attribute --subnet-id "$PUB_A" --map-public-ip-on-launch
aws ec2 modify-subnet-attribute --subnet-id "$PUB_B" --map-public-ip-on-launch

# 3. Internet Gateway
IGW_ID=$(aws ec2 create-internet-gateway --tag-specifications "$(tag internet-gateway study-igw)" \
  --query 'InternetGateway.InternetGatewayId' --output text)
aws ec2 attach-internet-gateway --internet-gateway-id "$IGW_ID" --vpc-id "$VPC_ID"

# 4. Public route table -> IGW
RT_PUB=$(aws ec2 create-route-table --vpc-id "$VPC_ID" --tag-specifications "$(tag route-table rt-public)" \
  --query 'RouteTable.RouteTableId' --output text)
aws ec2 create-route --route-table-id "$RT_PUB" --destination-cidr-block 0.0.0.0/0 --gateway-id "$IGW_ID"
aws ec2 associate-route-table --route-table-id "$RT_PUB" --subnet-id "$PUB_A"
aws ec2 associate-route-table --route-table-id "$RT_PUB" --subnet-id "$PUB_B"

# 5. Elastic IPs + NAT Gateways (one per AZ, in the PUBLIC subnets)
EIP_A=$(aws ec2 allocate-address --domain vpc --query 'AllocationId' --output text)
EIP_B=$(aws ec2 allocate-address --domain vpc --query 'AllocationId' --output text)
NAT_A=$(aws ec2 create-nat-gateway --subnet-id "$PUB_A" --allocation-id "$EIP_A" \
  --tag-specifications "$(tag natgateway study-nat-a)" --query 'NatGateway.NatGatewayId' --output text)
NAT_B=$(aws ec2 create-nat-gateway --subnet-id "$PUB_B" --allocation-id "$EIP_B" \
  --tag-specifications "$(tag natgateway study-nat-b)" --query 'NatGateway.NatGatewayId' --output text)
aws ec2 wait nat-gateway-available --nat-gateway-ids "$NAT_A" "$NAT_B"

# 6. Private route tables (one per AZ) -> same-AZ NAT
RT_PRIV_A=$(aws ec2 create-route-table --vpc-id "$VPC_ID" --tag-specifications "$(tag route-table rt-private-a)" \
  --query 'RouteTable.RouteTableId' --output text)
RT_PRIV_B=$(aws ec2 create-route-table --vpc-id "$VPC_ID" --tag-specifications "$(tag route-table rt-private-b)" \
  --query 'RouteTable.RouteTableId' --output text)
aws ec2 create-route --route-table-id "$RT_PRIV_A" --destination-cidr-block 0.0.0.0/0 --nat-gateway-id "$NAT_A"
aws ec2 create-route --route-table-id "$RT_PRIV_B" --destination-cidr-block 0.0.0.0/0 --nat-gateway-id "$NAT_B"
aws ec2 associate-route-table --route-table-id "$RT_PRIV_A" --subnet-id "$APP_A"
aws ec2 associate-route-table --route-table-id "$RT_PRIV_B" --subnet-id "$APP_B"

# 7. Isolated route table: local route only (no default route)
RT_DB=$(aws ec2 create-route-table --vpc-id "$VPC_ID" --tag-specifications "$(tag route-table rt-isolated-db)" \
  --query 'RouteTable.RouteTableId' --output text)
aws ec2 associate-route-table --route-table-id "$RT_DB" --subnet-id "$DB_A"
aws ec2 associate-route-table --route-table-id "$RT_DB" --subnet-id "$DB_B"

# 8. Security Groups
ALB_SG=$(aws ec2 create-security-group --group-name alb-sg --description "ALB" --vpc-id "$VPC_ID" \
  --query 'GroupId' --output text)
APP_SG=$(aws ec2 create-security-group --group-name app-sg --description "App tier" --vpc-id "$VPC_ID" \
  --query 'GroupId' --output text)
DB_SG=$(aws ec2 create-security-group --group-name db-sg --description "Database tier" --vpc-id "$VPC_ID" \
  --query 'GroupId' --output text)
aws ec2 authorize-security-group-ingress --group-id "$ALB_SG" --protocol tcp --port 443 --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-id "$APP_SG" --protocol tcp --port 8080 --source-group "$ALB_SG"
aws ec2 authorize-security-group-ingress --group-id "$DB_SG"  --protocol tcp --port 5432 --source-group "$APP_SG"

# Save IDs for cleanup
cat > study-vpc-ids.env <<EOF
VPC_ID=$VPC_ID
IGW_ID=$IGW_ID
PUB_A=$PUB_A
PUB_B=$PUB_B
APP_A=$APP_A
APP_B=$APP_B
DB_A=$DB_A
DB_B=$DB_B
RT_PUB=$RT_PUB
RT_PRIV_A=$RT_PRIV_A
RT_PRIV_B=$RT_PRIV_B
RT_DB=$RT_DB
NAT_A=$NAT_A
NAT_B=$NAT_B
EIP_A=$EIP_A
EIP_B=$EIP_B
ALB_SG=$ALB_SG
APP_SG=$APP_SG
DB_SG=$DB_SG
EOF
echo "Done. VPC: $VPC_ID"
```

Notes on the script:
- A newly created subnet with no explicit association uses the **main** route table (local only) – that is why the isolated route table here is explicit and has no default route.
- `aws ec2 wait nat-gateway-available` blocks until the NAT Gateways are `available` (typically a minute or two).
- Security Group `app-sg` and `db-sg` use **SG references**, not CIDRs.
- Outbound rules are left at the default (allow all). Tighten them for production.

**Verify (read-only):** re-run the Section 16.2 describe commands against `$VPC_ID` and check: IGW attached, public RT has an IGW route, private RTs point to the NAT in the **same AZ**, DB RT has only `local`, NATs are `available`.

### 16.4 Cleanup (reverse order – modifies/deletes)

```bash
source study-vpc-ids.env
aws ec2 delete-nat-gateway --nat-gateway-id "$NAT_A"
aws ec2 delete-nat-gateway --nat-gateway-id "$NAT_B"
aws ec2 wait nat-gateway-deleted --nat-gateway-ids "$NAT_A" "$NAT_B"
aws ec2 release-address --allocation-id "$EIP_A"
aws ec2 release-address --allocation-id "$EIP_B"
aws ec2 detach-internet-gateway --internet-gateway-id "$IGW_ID" --vpc-id "$VPC_ID"
aws ec2 delete-internet-gateway --internet-gateway-id "$IGW_ID"
for SG in "$DB_SG" "$APP_SG" "$ALB_SG"; do aws ec2 delete-security-group --group-id "$SG"; done
for S in "$PUB_A" "$PUB_B" "$APP_A" "$APP_B" "$DB_A" "$DB_B"; do aws ec2 delete-subnet --subnet-id "$S"; done
for RT in "$RT_PUB" "$RT_PRIV_A" "$RT_PRIV_B" "$RT_DB"; do aws ec2 delete-route-table --route-table-id "$RT"; done
aws ec2 delete-vpc --vpc-id "$VPC_ID"
```

⚠️ Deleting a route table fails while subnet associations exist; with this order, deleting subnets first removes their associations. `db-sg` is deleted before `app-sg` because it references `app-sg` in a rule.

### 16.5 Other useful read-only/diagnostic commands

```bash
# VPC Flow Logs (modifies: creates logging) - to a CloudWatch Logs group
aws ec2 create-flow-logs --resource-type VPC --resource-ids vpc-0abc123 --traffic-type ALL \
  --log-destination-type cloud-watch-logs --log-group-name /vpc/flowlogs \
  --deliver-logs-permission-arn arn:aws:iam::111122223333:role/flowlogs-role

# Reachability Analyzer (creates analysis objects; does not send real packets)
aws ec2 create-network-insights-path --source i-0src123 --destination i-0dst123 \
  --protocol tcp --destination-port 5432
aws ec2 start-network-insights-analysis --network-insights-path-id nip-0abc123
aws ec2 describe-network-insights-analyses --network-insights-analysis-ids nia-0abc123 \
  --query 'NetworkInsightsAnalyses[].{Reachable:NetworkPathFound,Explanations:Explanations}'

# Prefix lists (what does the S3 prefix list contain?)
aws ec2 describe-managed-prefix-lists --filters Name=prefix-list-name,Values=com.amazonaws.ap-south-1.s3
aws ec2 describe-vpc-endpoint-services --query 'ServiceNames' | head
```

Flow log record format (default version 2): `version account-id interface-id srcaddr dstaddr srcport dstport protocol packets bytes start end action log-status`. `action` is `ACCEPT` or `REJECT`.

---

---

## 17. Production Troubleshooting

### 17.1 A systematic method

```mermaid
flowchart TD
    A["Define precisely: source, destination, protocol, port, error"] --> B{"Error type?"}
    B -->|"DNS error / name not resolved"| DNS["Check DNS: resolv.conf, VPC DNS attrs, Route 53 Resolver"]
    B -->|"Timeout"| C["Filtered or routing: check route tables, SG, NACL, NAT/IGW"]
    B -->|"Connection refused"| D["Reached host but nothing listening: app, port, bind address, OS firewall"]
    B -->|"AccessDenied / 403"| E["IAM / bucket / endpoint policy"]
    C --> F["Walk the path hop by hop, both directions"]
    F --> G["Confirm with Reachability Analyzer + VPC Flow Logs"]
```

**Layered checklist (source → destination and back):**
1. Source OS: DNS resolves? route? local firewall?
2. Source ENI SG outbound → source subnet NACL outbound.
3. Source route table → target (IGW/NAT/endpoint/peering).
4. Destination subnet NACL inbound → destination SG inbound.
5. Destination OS firewall → application listening on the right interface/port.
6. Return path: destination SG (stateful), destination NACL outbound, route back, source NACL inbound (ephemeral ports).

### 17.2 Diagnostic commands – what they check and their limitations

| Command | What it checks | Example | Limitations |
|---|---|---|---|
| `ping` | ICMP echo reachability and RTT (Layer 3) | `ping -c 4 10.0.20.15` | ICMP is often blocked (SG/NACL/OS), so **no reply ≠ down**; success doesn't prove TCP ports are open |
| `curl` | Full HTTP(S) request: DNS + TCP + TLS + HTTP | `curl -v --connect-timeout 5 https://example.com` ; `curl -I http://localhost:8080/health` | Tests one URL/port; app-level errors (4xx/5xx) differ from network errors; proxy env vars can interfere |
| `nslookup` | DNS resolution via configured resolver | `nslookup example.com` ; `nslookup example.com 10.0.0.2` | Less detail than `dig`; behaviour varies across implementations |
| `dig` | Detailed DNS query (record type, TTL, server, status) | `dig +short example.com` ; `dig @10.0.0.2 mydb.internal A` | Needs `dnsutils`/`bind-utils`; shows DNS only, not connectivity |
| `ip addr` | Local interface IPs, state, MAC | `ip addr show` | Shows only the **private** IP (not the public IP, which is NAT'd by IGW) |
| `ip route` | Local routing table & default gateway | `ip route` → `default via 10.0.10.1 dev eth0` | OS-level only; VPC route tables are separate |
| `ss -tulnp` | Listening sockets with owning process (`-t` TCP, `-u` UDP, `-l` listening, `-n` numeric, `-p` process) | `sudo ss -tulnp \| grep 8080` | Shows **local** state only; need `sudo` for process names; a listener on `127.0.0.1` is not reachable remotely |
| `nc -zv` | TCP port test (`-z` scan, `-v` verbose) | `nc -zv 10.0.20.15 5432` ; `nc -zvu` for UDP (unreliable) | Succeeds only for open TCP ports; flags vary between nc variants; timeout vs refused tells you filtered vs closed |
| `traceroute` | Hop-by-hop path (TTL expiry) | `traceroute -n 8.8.8.8` ; `traceroute -T -p 443 host` | AWS virtual routers/NAT/IGW often **don't appear as hops**; ICMP/UDP often blocked; `*` doesn't always mean failure |

**Reading `nc -zv` results**

| Result | Meaning |
|---|---|
| `Connection to X port 5432 [tcp/postgresql] succeeded!` | Path + listener OK |
| `Connection refused` | Packet reached host, no listener (or host firewall rejecting) |
| Hangs then `timed out` | Packet dropped: SG, NACL, route, or host down |
| `No route to host` | Local routing/ARP problem or ICMP unreachable from network |

**AWS-side tools:** VPC Reachability Analyzer (config analysis, no packets), VPC Flow Logs (`ACCEPT`/`REJECT`), CloudWatch metrics (NAT `ErrorPortAllocation`, ALB `UnHealthyHostCount`, `HTTPCode_ELB_5XX_Count`), CloudTrail (API denials), Systems Manager Session Manager (shell without SSH/bastion).

---

### Scenario 1: Private EC2 cannot access the internet

**Symptoms:** `curl https://example.com` times out; `yum/apt` update hangs.

**Root causes (most to least common):**
1. Private route table lacks `0.0.0.0/0 → NAT`.
2. NAT Gateway is in a private subnet or its subnet has no IGW route.
3. NAT GW not `available`/no EIP.
4. Subnet associated with the wrong (or main) route table.
5. SG outbound restricted; NACL missing outbound or ephemeral inbound rule.
6. DNS not resolving (see Scenario 6).

**Investigate:**

```bash
curl -v --connect-timeout 5 https://example.com        # on the instance
aws ec2 describe-instances --instance-ids i-0abc --query 'Reservations[].Instances[].[SubnetId,SecurityGroups[].GroupId]'
aws ec2 describe-route-tables --filters Name=association.subnet-id,Values=subnet-0priv
aws ec2 describe-nat-gateways --filter Name=state,Values=available
aws ec2 describe-route-tables --filters Name=association.subnet-id,Values=<NAT's subnet>   # IGW route?
aws ec2 describe-network-acls --filters Name=association.subnet-id,Values=subnet-0priv
```

**Fix:** add `0.0.0.0/0 → nat-…` to the private RT; move/recreate the NAT in a public subnet; correct associations; open outbound 443/80 and ephemeral inbound.
**Prevent:** IaC, one NAT per AZ, alarms on NAT `ErrorPortAllocation` and `ActiveConnectionCount`.

### Scenario 2: EC2 with a public IP cannot access the internet

**Symptoms:** Instance has a public IP but outbound traffic fails.

**Causes:** no IGW attached; RT lacks `0.0.0.0/0 → igw`; subnet associated with a private RT; the "public IP" is actually absent (check with `describe-instances`, not `ip addr`); SG outbound/NACL blocks; OS firewall; IGW route was set to a deleted target (blackhole).

**Investigate:**

```bash
aws ec2 describe-internet-gateways --filters Name=attachment.vpc-id,Values=vpc-0abc
aws ec2 describe-route-tables --filters Name=association.subnet-id,Values=subnet-0pub
aws ec2 describe-instances --instance-ids i-0abc --query 'Reservations[].Instances[].[PublicIpAddress,NetworkInterfaces[].Association.PublicIp]'
curl -s https://checkip.amazonaws.com     # on the instance: shows the public IP seen from outside
```

**Fix:** attach IGW, add default route, assign Elastic IP, fix SG/NACL.
⚠️ A public IP **without** an IGW route is useless; an IGW route **without** a public IP also cannot reach the internet.

### Scenario 3: ALB cannot reach application servers

**Symptoms:** target group shows `unhealthy`; users get 502/503/504.

**Causes:** app SG doesn't allow the target/health-check port from the ALB SG; wrong health-check path/port/protocol or app returns non-2xx; app not listening / bound to `127.0.0.1`; ALB in different VPC/AZ without subnets enabled for the target's AZ; NACL blocks; targets not registered/deregistered; app slow (504 = timeout).

**Investigate:**

```bash
aws elbv2 describe-target-health --target-group-arn <tg-arn>
aws elbv2 describe-target-groups --target-group-arns <tg-arn> \
  --query 'TargetGroups[].{Port:Port,HC:HealthCheckPath,HCPort:HealthCheckPort,Matcher:Matcher}'
aws ec2 describe-security-groups --group-ids <app-sg>
# on the app server
sudo ss -tulnp | grep 8080
curl -i http://localhost:8080/health
```

`describe-target-health` returns `Reason` (e.g. `Target.Timeout`, `Target.FailedHealthChecks`, `Target.ResponseCodeMismatch`). **Timeout** → network/SG; **ResponseCodeMismatch** → app returns wrong status.
**Fix:** allow `app-sg` inbound from `alb-sg` on traffic and health-check ports; fix path/matcher; bind the app to `0.0.0.0`.

### Scenario 4: Application cannot connect to PostgreSQL

**Symptoms:** `connection timed out` or `could not connect to server`, or `password authentication failed`.

**Causes:** `db-sg` doesn't allow 5432 from app SG; wrong endpoint/port; DB in a different VPC (no peering/routes); NACL; app using public endpoint from private subnet; DB paused/failing over; wrong credentials/`pg_hba.conf` (self-managed); TLS requirement mismatch; max connections exhausted (`too many connections`).

**Investigate:**

```bash
nslookup mydb.abc123xyz.ap-south-1.rds.amazonaws.com     # resolves to private IP inside VPC
nc -zv mydb.abc123xyz.ap-south-1.rds.amazonaws.com 5432
psql "host=mydb.abc123xyz.ap-south-1.rds.amazonaws.com port=5432 dbname=app user=appuser sslmode=require"
aws rds describe-db-instances --db-instance-identifier mydb \
  --query 'DBInstances[].{Status:DBInstanceStatus,Endpoint:Endpoint,SGs:VpcSecurityGroups,Public:PubliclyAccessible,AZ:AvailabilityZone}'
aws ec2 describe-security-groups --group-ids <db-sg>
```

**Decide:** timeout → network (SG/NACL/route); `refused` → wrong port/DB down; auth failure → credentials/DB config.
**Fix:** `db-sg` inbound TCP 5432 **source = app SG**; confirm same VPC or valid peering routes; use connection pooling.

### Scenario 5: Two EC2 instances cannot communicate

**Causes:** SG on destination lacks rule for source (SG or CIDR) and port; different VPCs with no peering/TGW or missing routes in **both** directions; overlapping CIDRs; NACL differences between subnets; OS firewall (`iptables`/`firewalld`); app bound to localhost; ICMP not allowed (ping fails but TCP works).

**Investigate:**

```bash
# From source
nc -zv <dest-private-ip> <port>
ip route
# AWS side
aws ec2 describe-instances --instance-ids i-src i-dst --query 'Reservations[].Instances[].[InstanceId,SubnetId,VpcId,PrivateIpAddress,SecurityGroups[].GroupId]'
aws ec2 describe-security-groups --group-ids <dst-sg> --query 'SecurityGroups[].IpPermissions'
# Reachability Analyzer for a definitive path analysis
```

**Fix:** add SG ingress from the source SG; add peering/TGW routes both sides; allow ICMP (type 8/0) if you need ping.
💡 Same subnet traffic still passes SGs (but not NACLs, since traffic never leaves the subnet).

### Scenario 6: DNS resolution fails

**Symptoms:** `Temporary failure in name resolution`, `NXDOMAIN`, `could not resolve host`, only for some names.

**Causes:** VPC `enableDnsSupport=false`; custom DHCP options pointing to unreachable DNS servers; `/etc/resolv.conf` overwritten; SG/NACL blocks **UDP/TCP 53** to a custom resolver (traffic to the Amazon resolver at VPC+2 is not filtered by SGs, but custom DNS servers are); private hosted zone not associated with the VPC; interface endpoint private DNS disabled; trying to resolve a private DNS name from outside the VPC; the Route 53 Resolver per-ENI packet limit is exceeded.

**Investigate:**

```bash
cat /etc/resolv.conf                         # nameserver should be VPC base+2 (e.g. 10.0.0.2) or 169.254.169.253
dig example.com                              # status: NOERROR vs NXDOMAIN vs SERVFAIL
dig @169.254.169.253 example.com             # query Amazon resolver explicitly
nslookup ecr.ap-south-1.amazonaws.com        # endpoint private DNS check - should return private IPs
aws ec2 describe-vpc-attribute --vpc-id vpc-0abc --attribute enableDnsSupport
aws ec2 describe-dhcp-options
```

**Interpret:** `NXDOMAIN` = name doesn't exist (typo/wrong zone); `SERVFAIL`/timeout = resolver problem; resolves but connect fails → not a DNS problem.
**Fix:** enable DNS attributes; restore DHCP options; associate the private hosted zone with the VPC; enable private DNS on endpoints.

### Scenario 7: NAT Gateway is unavailable

**Symptoms:** all private subnets in an AZ lose egress; RT shows `blackhole`; NAT state `failed`/`deleted`.

**Causes:** NAT deleted manually/by IaC drift; EIP released/not available; AZ impairment; NAT creation failed (insufficient permissions, EIP quota); port exhaustion (`ErrorPortAllocation`); route references deleted NAT.

**Investigate:**

```bash
aws ec2 describe-nat-gateways --nat-gateway-ids nat-0abc --query 'NatGateways[].[State,FailureCode,FailureMessage]'
aws ec2 describe-route-tables --filters Name=route.nat-gateway-id,Values=nat-0abc
aws cloudwatch get-metric-statistics --namespace AWS/NATGateway --metric-name ErrorPortAllocation \
  --dimensions Name=NatGatewayId,Value=nat-0abc --start-time 2026-01-01T00:00:00Z --end-time 2026-01-01T01:00:00Z \
  --period 300 --statistics Sum
```

**Fix:** create a new NAT (new EIP) in a public subnet and `replace-route`:

```bash
aws ec2 replace-route --route-table-id rtb-0priv --destination-cidr-block 0.0.0.0/0 --nat-gateway-id nat-0new
```

For port exhaustion: spread connections across multiple NAT IPs/NATs, reuse connections, use endpoints for AWS traffic. **Prevent:** one NAT per AZ, alarms, IaC.

### Scenario 8: Incorrect route table association

**Symptoms:** "private" subnet is reachable from the internet, or a "public" subnet has no internet; a new subnet behaves unexpectedly.

**Causes:** subnet implicitly uses the **main RT** (which someone made public, or is local-only); wrong explicit association; routes added to the wrong RT; AZ-mismatched NAT.

**Investigate:**

```bash
aws ec2 describe-route-tables --filters Name=vpc-id,Values=vpc-0abc \
  --query 'RouteTables[].{RT:RouteTableId,Main:Associations[?Main==`true`]|[0].Main,Subnets:Associations[].SubnetId}'
# Which RT does this subnet use? (if empty -> main RT)
aws ec2 describe-route-tables --filters Name=association.subnet-id,Values=subnet-0abc
```

**Fix:**

```bash
aws ec2 replace-route-table-association --association-id rtbassoc-0abc --route-table-id rtb-0correct
```

**Prevent:** keep the main RT minimal (local only), explicitly associate every subnet.

### Scenario 9: Security Group blocks application traffic

**Symptoms:** `timeout` from a specific client; works from elsewhere.

**Causes:** missing inbound rule/port; source CIDR too narrow (client behind NAT/different IP); referencing the wrong SG; SG attached to the wrong ENI; rule added to a different SG than the one attached; restricted **outbound** rules on the client.

**Investigate:**

```bash
aws ec2 describe-network-interfaces --filters Name=addr.private-ip-address,Values=10.0.10.25 \
  --query 'NetworkInterfaces[].Groups'
aws ec2 describe-security-groups --group-ids sg-0abc --query 'SecurityGroups[].[IpPermissions,IpPermissionsEgress]'
aws ec2 describe-security-group-rules --filters Name=group-id,Values=sg-0abc
```

Use Flow Logs: `REJECT` from client IP to the destination ENI/port confirms a drop. **Fix:** add a precise rule (source SG preferred). ⚠️ Avoid "temporarily opening 0.0.0.0/0" and forgetting.

### Scenario 10: NACL blocks return traffic

**Symptoms:** SYN arrives (visible in logs/tcpdump), but the client never gets SYN-ACK; connections hang; works after replacing NACL with the default.

**Causes:** outbound NACL doesn't allow ephemeral ports `1024–65535`; inbound NACL on the client subnet doesn't allow ephemeral return; a lower-numbered **Deny** rule matches first; custom NACL with default deny and no return rules.

**Investigate:**

```bash
aws ec2 describe-network-acls --filters Name=association.subnet-id,Values=subnet-0abc \
  --query 'NetworkAcls[].Entries[].[RuleNumber,Egress,Protocol,RuleAction,CidrBlock,PortRange]' --output table
# On server: sudo tcpdump -ni eth0 port 443   (see SYN arrive, no reply leaving?)
```

Flow logs show `ACCEPT` for inbound and `REJECT` for the reply direction (a hallmark of stateless NACL issues).
**Fix:** add outbound allow for the ephemeral range to the client CIDR and inbound ephemeral allow on the client side; reorder rules.

### Scenario 11: Application is reachable internally but not externally

**Symptoms:** `curl http://10.0.10.25:8080` works from inside the VPC; the public URL times out or 5xx.

**Causes:** instance in a private subnet with no public path (needs ALB/public IP); no IGW/route; no public IP; SG/NACL block inbound from internet; DNS record points to the private IP; ALB is `internal` not `internet-facing`; ALB in private subnets; listener/target group misconfigured; app bound to private interface only; upstream firewall/WAF; wrong port.

**Investigate:**

```bash
aws elbv2 describe-load-balancers --query 'LoadBalancers[].{Name:LoadBalancerName,Scheme:Scheme,Subnets:AvailabilityZones[].SubnetId,DNS:DNSName}'
aws elbv2 describe-listeners --load-balancer-arn <alb-arn>
aws elbv2 describe-target-health --target-group-arn <tg-arn>
dig +short app.example.com            # does it resolve to the ALB / public IPs?
curl -v https://app.example.com       # from outside
```

**Fix:** use an **internet-facing** ALB in **public subnets** (route to IGW), allow `sg-alb` 443 from `0.0.0.0/0`, correct DNS to the ALB alias, keep app instances private behind it.

---

---

## 18. Networking Interview Questions

### 18.2 VPC and Networking Questions

**V1. What is a VPC and why do we need it?** 🎯
- **Answer:** A logically isolated virtual network in your account where you control CIDR, subnets, routing and firewalls. It isolates and secures workloads and defines connectivity.
- **Example:** Separate VPCs for prod and dev.
- **Misconception:** A VPC is a physical network or a single server.

**V2. Is a VPC regional or zonal? What about a subnet?** 🎯
- **Answer:** VPC = regional (spans all AZs in a Region); subnet = zonal (exactly one AZ).
- **Example:** For Multi-AZ create at least two subnets per tier.
- **Misconception:** One subnet can span AZs.

**V3. Default VPC vs custom VPC?**
- **Answer:** Default: `172.31.0.0/16`, one public /20 subnet per AZ, IGW attached, ready to use. Custom: you design everything; recommended for production.
- **Example:** Delete default VPC resources in hardened accounts.
- **Misconception:** The default VPC is suitable for production.

**V4. What CIDR sizes are allowed for a VPC and a subnet?**
- **Answer:** IPv4 between /16 and /28 for both.
- **Example:** `10.0.0.0/16` VPC; `10.0.1.0/24` subnet.
- **Misconception:** You can use /8 for a VPC.

**V5. Which IP addresses are reserved in every subnet?** 🎯
- **Answer:** Five: network address (.0), VPC router (.1), DNS (.2), future use (.3), broadcast (last).
- **Example:** `10.0.1.0/24` → usable `10.0.1.4`–`10.0.1.254`.
- **Misconception:** Only network and broadcast are reserved (that is traditional networking, not AWS).

**V6. How many usable IPs does a /28 subnet have in AWS?**
- **Answer:** 16 − 5 = **11**.
- **Example:** Too small for EKS nodes with pod IPs per ENI.
- **Misconception:** 14.

**V7. Can you resize a VPC's primary CIDR?**
- **Answer:** No, but you can add secondary CIDR blocks.
- **Example:** Add `100.64.0.0/16` for pod networking.
- **Misconception:** You can edit the primary CIDR in place.

**V8. What are the private IPv4 ranges?**
- **Answer:** `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` (RFC 1918).
- **Example:** Default VPC uses `172.31.0.0/16`.
- **Misconception:** `172.0.0.0/8` is private (only 172.16–172.31).

**V9. What makes a subnet public?** 🎯
- **Answer:** Its route table has a route to an Internet Gateway (`0.0.0.0/0 → igw`). Instances still need a public/Elastic IP and permissive SG/NACL to be reachable.
- **Example:** ALB nodes live in subnets with an IGW route.
- **Misconception:** Public subnet = "auto-assign public IP" checkbox.

**V10. Public vs private vs isolated subnets?** 🎯
- **Answer:** Public: IGW route. Private: no IGW route; outbound through NAT. Isolated: no default route at all (local/endpoints only).
- **Example:** ALB public, app private, DB isolated.
- **Misconception:** Private subnets can never reach the internet.

**V11. If a subnet has "auto-assign public IPv4" enabled but no IGW route, can instances be reached from the internet?**
- **Answer:** No. They get public IPs but have no route to the IGW, so traffic cannot flow.
- **Example:** Debug by checking the route table, not the subnet attribute.
- **Misconception:** The flag creates internet access.

**V12. What is an Internet Gateway and what does it do?** 🎯
- **Answer:** A horizontally scaled, redundant VPC component that provides a route target for internet traffic and performs 1:1 NAT for instances with public IPv4 addresses.
- **Example:** Web server reachable at its public IP.
- **Misconception:** The IGW is a firewall or a single point of failure.

**V13. How can an instance use a public IP if the OS only sees a private IP?**
- **Answer:** The IGW translates between the instance's private IP and its public IP in both directions; the public IP is mapped to the ENI, not configured inside the OS.
- **Example:** `ip addr` shows only `10.0.0.10` while the instance is reachable at `203.0.113.25`.
- **Misconception:** You must configure the public IP in the OS.

**V14. Public IPv4 vs Elastic IP?**
- **Answer:** Auto-assigned public IPv4 is released on stop/terminate (changes on restart); an Elastic IP is a static address owned by your account until released and can be remapped. All public IPv4s are charged.
- **Example:** Use an EIP on NAT Gateways.
- **Misconception:** Auto-assigned public IPs persist across stop/start.

**V15. List what is required for an instance to reach the internet.** 🎯
- **Answer:** IGW attached; route `0.0.0.0/0 → IGW`; public/Elastic IP (or NAT for private instances); SG outbound allow; NACL allow both ways; working DNS.
- **Example:** Missing any one produces a timeout.
- **Misconception:** A public IP alone is enough.

**V16. What is a NAT Gateway and why is it needed?** 🎯
- **Answer:** Managed service allowing private-subnet resources to initiate outbound connections to the internet without being reachable inbound.
- **Example:** Private app servers download updates.
- **Misconception:** NAT allows internet users to reach private hosts.

**V17. Where must a (public) NAT Gateway be placed?**
- **Answer:** In a public subnet with an Elastic IP; the private route table points `0.0.0.0/0` at it; the NAT's own subnet routes to the IGW.
- **Example:** NAT in `public-a`, route from `private-app-a`.
- **Misconception:** NAT goes in the private subnet.

**V18. How do you make NAT highly available?** 🎯
- **Answer:** One NAT Gateway per AZ; each AZ's private route table targets its local NAT. This also avoids cross-AZ charges. (Check current docs for the newer regional NAT mode.)
- **Example:** AZ a failure leaves AZ b's egress intact.
- **Misconception:** One NAT Gateway is HA across AZs (zonal NAT is not).

**V19. NAT Gateway vs Internet Gateway?** 🎯
- **Answer:** IGW is two-way and used by resources with public IPs; NAT is outbound-initiated for private IPs and sits behind the IGW. NAT costs hourly + per GB; IGW has no charge.
- **Example:** Public RT → IGW; private RT → NAT.
- **Misconception:** They are interchangeable.

**V20. NAT Gateway vs NAT instance?**
- **Answer:** Gateway is managed, scales, no SG, no bastion use; instance is self-managed, can use SGs/port forwarding, requires source/dest check disabled, and failover scripting.
- **Example:** NAT instance for cheap lab environments.
- **Misconception:** NAT instance is deprecated/unusable (it works but is rarely recommended).

**V21. How do you reduce NAT Gateway costs?** 🎯
- **Answer:** Use S3/DynamoDB gateway endpoints (free), interface endpoints for heavy AWS API/ECR traffic, keep traffic in the same AZ, remove unnecessary NATs in non-prod, use caching/mirrors.
- **Example:** Moving S3 backups to an endpoint cut NAT data processing charges.
- **Misconception:** NAT cost is only the hourly fee.

**V22. Can the internet initiate a connection to an instance through a NAT Gateway?**
- **Answer:** No. NAT only forwards responses to connections initiated from inside.
- **Example:** Use ALB/NLB to expose private services.
- **Misconception:** Port-forward via NAT Gateway is possible.

**V23. What is a private NAT Gateway?**
- **Answer:** A NAT Gateway with private connectivity (no EIP/internet) used for translating addresses between VPCs/on-premises via TGW/VGW, e.g., overlapping CIDRs.
- **Example:** Reach on-premises through a Transit Gateway with a translated source IP.
- **Misconception:** It provides internet access.

**V24. What is a route table and what does each route contain?**
- **Answer:** A set of routes (destination CIDR + target) that decides where subnet traffic is sent.
- **Example:** `0.0.0.0/0 → igw-0abc`.
- **Misconception:** Route tables filter traffic (that's SG/NACL).

**V25. Main vs custom route table?** 🎯
- **Answer:** Main is the default for subnets without explicit association; custom are explicitly associated. Best practice: keep the main RT local-only and associate every subnet explicitly.
- **Example:** A new subnet accidentally public because the main RT had an IGW route.
- **Misconception:** The main RT is "the public one".

**V26. What is the local route?**
- **Answer:** The route `VPC CIDR → local` in every RT, allowing intra-VPC traffic; it cannot be deleted.
- **Example:** App subnet reaches DB subnet via local.
- **Misconception:** You must add routes for subnet-to-subnet traffic.

**V27. Explain longest prefix match.** 🎯
- **Answer:** When several routes match a destination, the route with the longest prefix (most specific CIDR) wins.
- **Example:** `172.16.5.0/24 → tgw` beats `172.16.0.0/16 → pcx` and `0.0.0.0/0 → nat` for `172.16.5.9`.
- **Misconception:** Route order or route table position decides.

**V28. What happens if a subnet has no explicit route table association?**
- **Answer:** It uses the VPC's main route table.
- **Example:** `describe-route-tables --filters Name=association.subnet-id` returns nothing → check main RT.
- **Misconception:** It has no routing.

**V29. What is a blackhole route?**
- **Answer:** A route whose target no longer exists (deleted NAT/IGW/peering) – traffic matching it is dropped.
- **Example:** Deleted NAT leaves `0.0.0.0/0 → nat-… (blackhole)`.
- **Misconception:** Blackhole routes fall back to the next route.

**V30. What is a Security Group and what does stateful mean?** 🎯
- **Answer:** Instance/ENI-level firewall with allow rules; stateful means return traffic for allowed connections is automatically allowed.
- **Example:** Allow inbound 443; no outbound ephemeral rule needed for replies.
- **Misconception:** You must write matching outbound rules for responses.

**V31. Default behavior of a new Security Group?**
- **Answer:** No inbound rules (deny all inbound), allow-all outbound. The VPC default SG allows inbound from itself.
- **Example:** SSH fails until you add a rule.
- **Misconception:** New SGs allow inbound within the VPC.

**V32. What is an SG reference and why use it?**
- **Answer:** Using another SG ID as a source/destination so any ENI in that SG is matched, independent of IPs.
- **Example:** `db-sg` allows 5432 from `app-sg`.
- **Misconception:** It merges both SGs' rules.

**V33. What happens when multiple SGs are attached to an ENI?**
- **Answer:** The union of allow rules applies.
- **Example:** `common-sg` (SSM/monitoring) + `app-sg`.
- **Misconception:** The most restrictive SG wins.

**V34. Can a Security Group deny traffic?**
- **Answer:** No – allow only. Use NACLs for explicit denies.
- **Example:** Block a malicious CIDR with a NACL deny rule.
- **Misconception:** You can add a "deny" SG rule.

**V35. What is a NACL and what does stateless mean?** 🎯
- **Answer:** Subnet-level ACL with allow/deny and numbered rules; stateless means responses need explicit rules in the opposite direction.
- **Example:** Allow inbound 443 and outbound 1024–65535.
- **Misconception:** NACLs track connections.

**V36. Default vs custom NACL?**
- **Answer:** Default allows all in/out; a new custom NACL denies all until rules are added.
- **Example:** Associate a new custom NACL and traffic stops until you add allows.
- **Misconception:** Custom NACLs inherit allow rules.

**V37. How are NACL rules evaluated?**
- **Answer:** In ascending rule-number order; first match wins; the `*` rule denies everything else.
- **Example:** Rule 90 deny `198.51.100.0/24` before rule 100 allow all.
- **Misconception:** All rules are evaluated and "allow wins".

**V38. What are ephemeral ports and why do they matter for NACLs?**
- **Answer:** Temporary client-side source ports (e.g. 1024–65535); replies come back to them, so stateless NACLs must permit that range.
- **Example:** Outbound HTTPS works, response dropped because inbound 1024–65535 isn't allowed.
- **Misconception:** Only port 443 needs to be open.

**V39. Security Group vs NACL?** 🎯
- **Answer:** SG: ENI level, stateful, allow-only, unordered, SG references. NACL: subnet level, stateless, allow+deny, ordered. Use SGs primarily; NACLs as an optional coarse layer.
- **Example:** SG for tier rules; NACL to block a hostile CIDR.
- **Misconception:** NACLs replace SGs.

**V40. In which order are NACL and SG evaluated for inbound and outbound traffic?**
- **Answer:** Inbound: NACL (subnet boundary) then SG (ENI). Outbound: SG then NACL.
- **Example:** Blocked by NACL → SG never sees it.
- **Misconception:** SG is always first.

**V41. What is a VPC endpoint and why use it?** 🎯
- **Answer:** Private connectivity from the VPC to AWS services without IGW/NAT/public IPs – improving security and reducing NAT cost.
- **Example:** Isolated subnets accessing S3.
- **Misconception:** Endpoints are only for S3.

**V42. Gateway vs Interface endpoints?** 🎯
- **Answer:** Gateway: S3/DynamoDB only, route-table target, free, no SG, not reachable from on-premises/peered VPCs. Interface: ENIs in subnets via PrivateLink, many services, SG-protected, cost applies, reachable from on-premises via VPN/DX.
- **Example:** S3 gateway endpoint + ECR interface endpoints.
- **Misconception:** Both appear as ENIs.

**V43. How does an S3 gateway endpoint steer traffic?**
- **Answer:** AWS adds a route for the S3 managed prefix list pointing to the endpoint in selected route tables; more specific than `0.0.0.0/0`, so S3 traffic avoids NAT.
- **Example:** `pl-… → vpce-…` in private RT.
- **Misconception:** You change application endpoints/URLs.

**V44. How does private DNS work for interface endpoints?**
- **Answer:** With private DNS enabled, the service's regular DNS name resolves inside the VPC to the endpoint ENI private IPs. Requires `enableDnsSupport` and `enableDnsHostnames`.
- **Example:** `ecr.api.<region>.amazonaws.com` resolves to `10.0.x.x`.
- **Misconception:** You must use special endpoint hostnames.

**V45. What is an endpoint policy?**
- **Answer:** A resource policy on the endpoint limiting which principals/actions/resources may be used through it; default is full access; it works together with IAM and resource policies.
- **Example:** Allow only your bucket via the endpoint.
- **Misconception:** It replaces IAM.

**V46. VPC endpoint vs NAT Gateway?**
- **Answer:** Endpoint = private access to specific AWS services (policy-controlled, cheap/free for gateway); NAT = general outbound internet (3rd-party APIs, patches). Use both.
- **Example:** S3 via endpoint, GitHub-like external APIs via NAT.
- **Misconception:** Endpoints replace NAT completely.

**V47. What does a private subnet with no NAT need to pull images from ECR?** 🎯
- **Answer:** Interface endpoints for `ecr.api` and `ecr.dkr`, an S3 gateway endpoint (layers in S3), plus `logs` if using CloudWatch logging (and others like STS/Secrets Manager as needed). Endpoint SGs must allow 443.
- **Example:** Fargate tasks in isolated subnets.
- **Misconception:** Only `ecr.dkr` is needed.

**V48. What is VPC peering? Is it transitive?**
- **Answer:** A private 1:1 connection between two VPCs (same/different account/Region). Not transitive; CIDRs must not overlap; routes needed on both sides.
- **Example:** A↔B and B↔C does not connect A↔C.
- **Misconception:** Peering is automatically routable everywhere.

**V49. Peering vs Transit Gateway?**
- **Answer:** Peering is simple, point-to-point and non-transitive. Transit Gateway is a regional hub supporting many VPCs/VPNs with transitive routing and route tables (hourly + per-GB cost).
- **Example:** 20 VPCs → TGW hub instead of a mesh.
- **Misconception:** TGW is just a bigger peering.

**V50. Explain VPC DNS support attributes.**
- **Answer:** `enableDnsSupport` enables the Amazon resolver (VPC+2); `enableDnsHostnames` gives instances public DNS names and is needed for interface endpoint private DNS.
- **Example:** Both true in a standard VPC build.
- **Misconception:** DNS works regardless of those settings.

**V51. What are VPC Flow Logs? What can't they tell you?**
- **Answer:** Metadata logs of IP traffic (src/dst, ports, action ACCEPT/REJECT) at VPC/subnet/ENI level to CloudWatch Logs, S3 or Firehose. They do not contain payloads and do not say *which* control rejected a packet; they exclude some traffic (e.g. DNS to Amazon resolver, metadata).
- **Example:** Use them to prove a NACL return-path drop.
- **Misconception:** Flow logs capture packet contents.

**V52. How do you provide outbound-only internet for IPv6?**
- **Answer:** Egress-only Internet Gateway with route `::/0 → eigw-…`; IPv6 addresses are globally unique so NAT isn't used.
- **Example:** Private IPv6 subnets reaching package repos.
- **Misconception:** NAT Gateway is required for IPv6 egress (NAT64 is a separate DNS64 feature).

**V53. (Bonus) Bastion host vs Systems Manager Session Manager?**
- **Answer:** A bastion is a public-subnet host used to SSH to private instances (needs hardening and port 22 exposure). Session Manager gives shell access via IAM and SSM endpoints with no inbound ports, with audit logs.
- **Example:** Private instances managed with SSM, no key pairs.
- **Misconception:** Bastions are the most secure approach.

---

---

## 19. Networking Quick Revision

### 19.1 One-page quick revision

- **Cloud:** on-demand, pay-as-you-go, elastic. **IaaS** (EC2) → **PaaS** (RDS/Beanstalk) → **SaaS**.
- **Shared responsibility:** AWS = security **of** the cloud; you = security **in** the cloud (data, IAM, OS on EC2, SG/NACL, encryption config).
- **Region** (geography, independent) ⊃ **AZ** (isolated data centres; subnet lives in one) ; **Edge** = CDN/DNS points of presence.
- **HA** = low downtime via redundancy; **FT** = no interruption; **DR** = recover from disaster (RTO time / RPO data loss).
- **IAM:** user (long-term) / group / **role (temporary via STS)** / policy. Default deny → explicit deny always wins. Trust policy = who can assume; permission policy = what they can do. EC2 → instance profile; ECS → task role (app) vs execution role (platform); EKS → IRSA/Pod Identity; external → OIDC with `sub`/`aud` conditions.
- **CIDR:** total = 2^(32−prefix); **AWS usable = total − 5**; VPC/subnet /16–/28.
- **VPC** = regional; **subnet** = one AZ. Public subnet = route to **IGW**. Private = route to **NAT**. Isolated = **local only**.
- **IGW** two-way (1:1 NAT for public IPs). **NAT GW** outbound-only, in **public** subnet, needs EIP, **one per AZ**, billed per hour + per GB.
- **Route tables:** local route, longest-prefix match, main vs custom, explicit association, watch for blackholes.
- **SG:** stateful, allow-only, ENI-level, SG references. **NACL:** stateless, allow+deny, ordered, subnet-level, needs ephemeral ports (1024–65535).
- **Endpoints:** Gateway (S3, DynamoDB; route entry; free) vs Interface (PrivateLink ENIs; SG; hourly + GB). Private ECR: `ecr.api` + `ecr.dkr` + S3 gateway (+ logs).
- **Troubleshoot:** timeout = filtered/route; refused = no listener; DNS error = resolver; AccessDenied = IAM/policy. Walk the path both directions; use Flow Logs + Reachability Analyzer.

### 19.2 Important definitions

| Term | Definition |
|---|---|
| Elasticity | Ability to scale resources up/down with demand |
| Scalability | Ability to handle growing load by adding resources |
| ARN | Amazon Resource Name uniquely identifying a resource |
| Principal | Entity that can make a request (user, role, service, account) |
| ENI | Elastic Network Interface – virtual NIC with IPs, SGs and MAC |
| CIDR | Notation for IP address blocks `address/prefix` |
| NAT | Rewriting source/destination IPs |
| Prefix list | Named set of CIDRs (managed lists for AWS services) |
| Ephemeral port | Temporary client port for a connection |
| PrivateLink | Technology behind interface endpoints for private service access |
| IMDS | Instance Metadata Service at `169.254.169.254` |
| Zone of trust | Account/organization boundary used by Access Analyzer |

### 19.3 Important AWS services

| Service | One-liner |
|---|---|
| EC2 | Virtual servers |
| S3 | Object storage |
| VPC | Private virtual network |
| IAM | Identity and access management |
| EKS | Managed Kubernetes control plane |
| ECS | AWS container orchestration |
| ECR | Container registry |
| ALB | Layer 7 load balancer |
| NLB | Layer 4 load balancer |
| CloudWatch | Metrics, logs, alarms |
| CloudTrail | API activity audit log |
| Lambda | Serverless functions |
| SQS | Message queue |
| SNS | Pub/sub notifications |
| RDS | Managed relational databases |
| Route 53 | DNS |
| CloudFront | CDN |
| KMS | Encryption key management |
| Systems Manager | Operations: Session Manager, Patch Manager, Parameter Store |
| Secrets Manager | Secret storage/rotation |

### 19.4 Important ports

| Port | Protocol | Service |
|---|---|---|
| 22 | TCP | SSH |
| 80 | TCP | HTTP |
| 443 | TCP | HTTPS |
| 3389 | TCP | RDP |
| 53 | UDP/TCP | DNS |
| 123 | UDP | NTP |
| 25 / 587 | TCP | SMTP / SMTP submission |
| 3306 | TCP | MySQL / MariaDB |
| 5432 | TCP | PostgreSQL |
| 1433 | TCP | SQL Server |
| 1521 | TCP | Oracle |
| 27017 | TCP | MongoDB |
| 6379 | TCP | Redis |
| 11211 | TCP | Memcached |
| 2049 | TCP | NFS (EFS) |
| 6443 | TCP | Kubernetes API (self-managed; EKS endpoint is on 443) |
| 10250 | TCP | kubelet |
| 1024–65535 | TCP/UDP | Ephemeral (NACL return traffic) |

### 19.5 CIDR cheat sheet

| Prefix | Mask | Total IPs | AWS usable | Notes |
|---|---|---|---|---|
| /16 | 255.255.0.0 | 65,536 | 65,531 | Largest VPC/subnet |
| /17 | 255.255.128.0 | 32,768 | 32,763 | |
| /18 | 255.255.192.0 | 16,384 | 16,379 | |
| /19 | 255.255.224.0 | 8,192 | 8,187 | |
| /20 | 255.255.240.0 | 4,096 | 4,091 | Default VPC subnet size |
| /21 | 255.255.248.0 | 2,048 | 2,043 | |
| /22 | 255.255.252.0 | 1,024 | 1,019 | |
| /23 | 255.255.254.0 | 512 | 507 | |
| /24 | 255.255.255.0 | 256 | 251 | Common subnet |
| /25 | 255.255.255.128 | 128 | 123 | |
| /26 | 255.255.255.192 | 64 | 59 | |
| /27 | 255.255.255.224 | 32 | 27 | |
| /28 | 255.255.255.240 | 16 | 11 | Smallest allowed |

**Tricks:** each −1 in prefix doubles size; block size = 256 − mask octet value; AWS usable = total − 5; /32 = single host, /0 = everything.

### 19.6 Security Group vs NACL

| | Security Group | NACL |
|---|---|---|
| Level | ENI | Subnet |
| State | Stateful | Stateless |
| Rules | Allow only | Allow + Deny |
| Order | None (all evaluated) | Lowest number first |
| Default | In: deny; Out: allow | Default NACL: allow all; custom: deny all |
| Return traffic | Automatic | Explicit (ephemeral ports) |

### 19.7 IGW vs NAT Gateway

| | IGW | NAT Gateway |
|---|---|---|
| Direction | In + out | Out only (initiated from inside) |
| For | Public IP resources | Private resources |
| Lives | Attached to VPC | In a public subnet (with EIP) |
| Route | `0.0.0.0/0 → igw` | `0.0.0.0/0 → nat` |
| Cost | Free | Hourly + per GB |
| HA | Built-in | One per AZ |

### 19.8 Public vs Private vs Isolated subnet

| | Public | Private | Isolated |
|---|---|---|---|
| Default route | IGW | NAT | None |
| Public IPs | Yes | No | No |
| Inbound from internet | Possible | No | No |
| Outbound internet | Yes | Via NAT | No |
| Typical | ALB, NAT, bastion | App, nodes | DB |

---

## 21. Hands-on Exercises

> Do these in a sandbox/free-tier-safe account, one at a time. Clean up resources after each exercise. Keep a note of any failure and the root cause – that is interview material.

| # | Exercise | Goal | How to verify |
|---|---|---|---|
| 1 | **Identity check** – configure CLI, run `aws sts get-caller-identity`, assume a role with `aws sts assume-role`, switch to a profile using `role_arn` | Understand STS and temporary credentials | ARN changes to `assumed-role/…` |
| 2 | **Policy authoring** – write the S3 read-only policy, attach to a test role, test with `simulate-principal-policy`, then add an explicit Deny and re-test | Learn evaluation logic | Simulator shows `explicitDeny` |
| 3 | **EC2 role** – create role + instance profile, attach to an instance, read a bucket without keys; check IMDSv2 credentials | Roles vs keys | `aws s3 ls` works with no configured keys |
| 4 | **CIDR drills** – plan a VPC `10.20.0.0/16` with 3 tiers × 3 AZs using /24s; compute reserved IPs for each | CIDR skills | Written plan with ranges, no overlaps |
| 5 | **Build the VPC** – run the Section 16.3 script, then verify with the 16.2 read-only commands | Subnets, routes, IGW, NAT, SGs | Public RT has IGW; private RTs have same-AZ NAT; DB RT local only |
| 6 | **Break and fix** – (a) delete the private default route, (b) remove the IGW route, (c) add a NACL rule order mistake, (d) remove SG reference; for each, predict symptom, diagnose with CLI + `curl/nc` | Troubleshooting | Match symptoms to Section 17 |
| 7 | **Endpoints** – add an S3 gateway endpoint, confirm route table gets a prefix-list route; add an endpoint policy restricting a bucket | Private connectivity | `describe-route-tables` shows `pl-… → vpce-…` |
| 8 | **Reachability & Flow Logs** – enable flow logs on the VPC; create a Reachability Analyzer path from an instance to a DB port; read `REJECT` records after breaking an SG | Observability | Analyzer reports the blocking component |
| 9 | **Draw it** – from memory, draw the three-tier diagram with CIDRs, route tables, SG rules and packet flow for user → ALB → app → DB | Retention | Compare with Section 15 |
| 10 | **Explain aloud** – 2-minute explanation of "what happens when a private instance runs `curl https://example.com`" | Interview delivery | Mentions DNS, route, NAT, IGW, translation, return path |

---

---

## 22. Final Revision Checklist

### 22.1 Common interview mistakes

1. Saying "AWS handles security" (ignoring shared responsibility).
2. Calling Multi-AZ a DR solution.
3. Forgetting AWS reserves **5** IPs per subnet (saying /28 gives 14).
4. Defining a public subnet by name or auto-assign-IP flag instead of the **IGW route**.
5. Placing a NAT Gateway in a private subnet or using one NAT for all AZs without noting AZ risk.
6. Claiming SGs have deny rules, or that NACLs are stateful.
7. Forgetting **ephemeral ports** with NACLs.
8. Confusing trust policy with permission policy, and instance profile with role.
9. Confusing ECS task role with execution role.
10. Saying endpoints replace NAT in all cases, or that Gateway endpoints work from on-premises.
11. Mixing `s3:ListBucket` (bucket ARN) with `s3:GetObject` (object ARN `/*`).
12. Forgetting that an explicit deny overrides allow, and that SCPs/boundaries don't grant permissions.
13. Using ping as the only connectivity test.
14. Saying VPC peering is transitive.
15. Inventing numbers or features – if unsure, say "I'd verify in the AWS documentation."
16. Jumping to fixes before narrowing the failure type (timeout vs refused vs DNS vs AccessDenied).

### 22.2 Final knowledge checklist

Tick when you can explain **and** demonstrate each item without notes.

**AWS fundamentals**
- [ ] Cloud computing, AWS, why AWS, traditional vs cloud
- [ ] IaaS / PaaS / SaaS with AWS examples
- [ ] Shared Responsibility Model by service type
- [ ] Region vs AZ vs Edge Location
- [ ] HA vs Fault Tolerance vs DR; RTO/RPO; DR strategies
- [ ] Service categories and the 12 core services (EC2, S3, VPC, IAM, EKS, ECS, ECR, ALB, CloudWatch, Lambda, SQS, RDS)

**IAM**
- [ ] Users, groups, roles, policies; managed vs inline; AWS vs customer-managed
- [ ] Identity-based vs resource-based; trust vs permission (with diagram)
- [ ] Policy JSON elements; Allow vs Deny; evaluation logic
- [ ] Least privilege; temporary vs long-term credentials
- [ ] STS and AssumeRole; instance profiles; EC2 / ECS / EKS roles
- [ ] OIDC federation and trust conditions; Access Analyzer; best practices
- [ ] Wrote the five example policies from memory

**Networking & VPC**
- [ ] IPv4/IPv6, public/private IPs, RFC 1918, masks, CIDR maths
- [ ] /16, /20, /24, /25, /26, /28 calculations and 5 reserved IPs
- [ ] VPC basics, default vs custom, regional VPC vs zonal subnet
- [ ] Public / private / isolated subnets and routing
- [ ] IGW, NAT Gateway (HA, cost, vs instance, vs IGW)
- [ ] Route tables: main/custom, local, default, LPM
- [ ] Security Groups, NACLs, ephemeral ports, SG vs NACL
- [ ] Gateway vs Interface endpoints, policies, endpoint vs NAT
- [ ] All seven architecture diagrams drawable from memory
- [ ] Explained packet flow for IGW, NAT, ALB → app → DB, and endpoint

**Practical & troubleshooting**
- [ ] Ran every read-only CLI command and can interpret output
- [ ] Built and cleaned up the two-AZ VPC
- [ ] Can diagnose all 11 troubleshooting scenarios methodically
- [ ] Know what ping, curl, nslookup, dig, ip addr, ip route, ss, nc, traceroute do and their limits

**Interview readiness**
- [ ] Answered the 42 + 53 Q&As aloud
- [ ] Scored well on MCQs; reviewed flashcards
- [ ] Can state when I don't know something and how I'd verify it

---

---

## 23. Official Documentation References

> AWS pages are reorganized from time to time; if a link has moved, search the page title on `docs.aws.amazon.com`. Always prefer these official sources over memory for limits, prices and newer features.

| Topic | Reference |
|---|---|
| Amazon VPC User Guide | https://docs.aws.amazon.com/vpc/latest/userguide/ |
| VPC subnets, CIDR blocks and reserved IPs | https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html |
| Route tables | https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html |
| Internet gateways | https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html |
| NAT gateways | https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html |
| Security groups | https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html |
| Network ACLs | https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html |
| VPC endpoints / AWS PrivateLink | https://docs.aws.amazon.com/vpc/latest/privatelink/ |
| VPC Flow Logs | https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html |
| VPC Reachability Analyzer | https://docs.aws.amazon.com/vpc/latest/reachability/ |
| IAM User Guide | https://docs.aws.amazon.com/IAM/latest/UserGuide/ |
| IAM policy evaluation logic | https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html |
| IAM best practices | https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html |
| IAM Access Analyzer | https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html |
| AWS STS | https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html |
| IAM roles for EC2 | https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html |
| ECS IAM roles | https://docs.aws.amazon.com/AmazonECS/latest/developerguide/security-iam-roles.html |
| EKS IAM roles for service accounts | https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html |
| EKS Pod Identity | https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html |
| Shared Responsibility Model | https://aws.amazon.com/compliance/shared-responsibility-model/ |
| AWS Global Infrastructure | https://aws.amazon.com/about-aws/global-infrastructure/ |
| Disaster recovery of workloads on AWS | https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/ |
| AWS Well-Architected Framework | https://docs.aws.amazon.com/wellarchitected/latest/framework/ |
| AWS CLI v2 command reference (EC2) | https://docs.aws.amazon.com/cli/latest/reference/ec2/ |
| AWS CLI v2 command reference (IAM) | https://docs.aws.amazon.com/cli/latest/reference/iam/ |

---

*End of guide. Revise in this order: Section 19 → Section 18 (aloud) → Section 20 → Section 17 → rebuild Section 16.3 once more.*

---

## Appendix: Other original architecture and concept diagrams

These diagrams are retained from the longer guide for reference.

### Reference diagram 1: Study roadmap

```mermaid
flowchart LR
    A["AWS basics<br/>Cloud, Regions, AZs"] --> B["IAM<br/>Who can do what"]
    B --> C["Networking basics<br/>IP, CIDR"]
    C --> D["VPC building blocks<br/>Subnets, IGW, NAT, Routes"]
    D --> E["Traffic control<br/>SG, NACL, Endpoints"]
    E --> F["CLI practice"]
    F --> G["Troubleshooting"]
    G --> H["Interview revision"]
```

### Reference diagram 2: 3.1 IaaS, PaaS and SaaS

```mermaid
flowchart TB
    subgraph SaaS["SaaS - you only use the software"]
        subgraph PaaS["PaaS - you manage app + data"]
            subgraph IaaS["IaaS - you manage OS, runtime, app, data"]
                HW["Physical servers, storage, networking, virtualization<br/>(always provider-managed)"]
            end
        end
    end
```

### Reference diagram 3: 3.2 Shared Responsibility Model

```mermaid
flowchart TB
    subgraph Customer["CUSTOMER: Security IN the cloud"]
        C1["Customer data"]
        C2["Identity and access management: users, roles, policies, MFA"]
        C3["Application, OS patches on EC2, runtime"]
        C4["Network config: Security Groups, NACLs, route tables"]
        C5["Encryption choices: client-side, server-side, key policies"]
    end
    subgraph AWS["AWS: Security OF the cloud"]
        A1["Compute, storage, database, networking services"]
        A2["Hypervisor / virtualization layer"]
        A3["Physical hosts, network, data centres, power, cooling"]
        A4["Regions, AZs, Edge Locations"]
    end
    Customer --> AWS
```

### Reference diagram 4: 3.3 High Availability, Fault Tolerance and Disaster Recovery

```mermaid
flowchart LR
    U["Users"] --> LB["Load balancer"]
    LB --> A1["App - AZ a"]
    LB --> A2["App - AZ b"]
    A1 --> DB1[("DB primary - AZ a")]
    A2 --> DB1
    DB1 -. "synchronous replication" .-> DB2[("DB standby - AZ b")]
```

### Reference diagram 5: 4. AWS Global Infrastructure

```mermaid
flowchart TB
    subgraph Global["AWS Global Infrastructure"]
        subgraph R1["Region: e.g. ap-south-1"]
            subgraph AZ1["AZ ap-south-1a: one or more data centres"]
                D1["Data centre(s)"]
            end
            subgraph AZ2["AZ ap-south-1b"]
                D2["Data centre(s)"]
            end
            subgraph AZ3["AZ ap-south-1c"]
                D3["Data centre(s)"]
            end
        end
        R2["Region: another geography"]
        EL["Edge Locations: CloudFront, Route 53, Global Accelerator, WAF"]
    end
```

### Reference diagram 6: 5.1 What is IAM and why is it required?

```mermaid
flowchart LR
    P["Principal<br/>user / role / service"] -->|"1. signs request with credentials"| API["AWS API endpoint"]
    API -->|"2. authenticate"| IAM["IAM"]
    IAM -->|"3. authorize: evaluate policies"| D{"Allowed?"}
    D -->|Yes| R["Action performed on resource"]
    D -->|No| X["AccessDenied"]
```

### Reference diagram 7: Identity-based vs Resource-based policies

```mermaid
flowchart LR
    subgraph IB["Identity-based"]
        U["IAM role / user"] --- P1["Policy: can s3:GetObject on bucket"]
    end
    subgraph RB["Resource-based"]
        B["S3 bucket"] --- P2["Bucket policy: Principal X can s3:GetObject"]
    end
```

### Reference diagram 8: Trust policy vs Permission policy

```mermaid
flowchart LR
    W["Entity wanting access<br/>EC2 service / user / external IdP"] -->|"1. AssumeRole request"| T{"Role TRUST policy<br/>Is this principal allowed to assume?"}
    T -->|No| Deny["Denied"]
    T -->|Yes| STS["STS issues temporary credentials"]
    STS --> Role["Role session"]
    Role -->|"2. API call e.g. s3:GetObject"| PP{"Role PERMISSION policy<br/>Is this action allowed?"}
    PP -->|Yes| OK["Success"]
    PP -->|No| Deny2["AccessDenied"]
```

### Reference diagram 9: 5.5 IAM policy evaluation logic

```mermaid
flowchart TD
    S["Request"] --> E1{"Any explicit Deny<br/>in any applicable policy?"}
    E1 -->|Yes| DENY["DENY"]
    E1 -->|No| E2{"Organizations SCP<br/>allows?"}
    E2 -->|No| DENY
    E2 -->|Yes| E3{"Resource-based policy<br/>allows principal?"}
    E3 -->|"Yes (same account)"| ALLOW["ALLOW"]
    E3 -->|No| E4{"Permissions boundary<br/>allows? (if set)"}
    E4 -->|No| DENY
    E4 -->|Yes| E5{"Session policy<br/>allows? (if used)"}
    E5 -->|No| DENY
    E5 -->|Yes| E6{"Identity-based policy<br/>allows?"}
    E6 -->|Yes| ALLOW
    E6 -->|No| DENY2["DENY (implicit)"]
```

### Reference diagram 10: ~/.aws/config

```mermaid
sequenceDiagram
    participant U as IAM user / role
    participant STS as AWS STS
    participant R as Target role
    participant S as AWS service (e.g. S3)
    U->>STS: AssumeRole(role-arn, session-name)
    STS->>R: Check trust policy: is caller allowed?
    R-->>STS: Yes
    STS-->>U: Temporary credentials (key, secret, token, expiry)
    U->>S: API call signed with temporary credentials
    S-->>U: Result (checked against role's permission policies)
```

### Reference diagram 11: 5.12 IAM OIDC Federation

```mermaid
sequenceDiagram
    participant W as External workload (CI job, pod)
    participant IdP as External OIDC IdP
    participant STS as AWS STS
    participant S as AWS service
    W->>IdP: Request identity token (JWT)
    IdP-->>W: Signed JWT (iss, aud, sub claims)
    W->>STS: AssumeRoleWithWebIdentity(role-arn, JWT)
    STS->>STS: Validate signature + evaluate role trust policy conditions
    STS-->>W: Temporary credentials
    W->>S: Call AWS APIs
```


---

**Image file:** `aws-vpc-architecture-simplified.webp` (keep this image in the same folder as the README for GitHub rendering).
