# Cloud Security Labs ☁️🔒

Hands-on labs covering Linux infrastructure hardening, networking fundamentals, cloud Identity & Access Management (IAM), VPC segmentation, and misconfiguration remediation.

---

### 🗺️ Lab Roadmap
| # | Lab | Focus Area | Status |
| :--- | :--- | :--- | :--- |
| **01** | [`01-linux-hardening`](./01-linux-hardening) | SSH config, firewall rules (`ufw`/`nftables`), permissions, and open port auditing | 🟡 In Progress |
| **02** | `02-network-traffic-analysis` | Packet inspection (`tcpdump`/Wireshark), DNS/HTTP/TLS traffic & firewall filtering | ⬜ Planned |
| **03** | `03-cloud-iam-least-privilege` | Users, roles, policies, MFA enforcement, and privilege-escalation prevention | ⬜ Planned |
| **04** | `04-vpc-network-segmentation` | Public/private subnets, security groups, NACLs, and bastion/SSH access | ⬜ Planned |
| **05** | `05-storage-misconfig-audit` | Bucket/blob permissions, encryption at rest/transit, and public exposure fixes | ⬜ Planned |

---

### 📋 Lab Documentation Standard
Every lab folder includes:
- **Objective & Threat Model** — What is being secured and what attack vector it mitigates
- **Setup & Commands** — Reproducible steps and configuration files
- **Verification & Audit** — Proof that the hardening or policy works as intended
