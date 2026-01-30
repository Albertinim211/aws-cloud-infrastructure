### ☁️ AWS Cloud-Shield: Hardened IaaS Infrastructure
A production-ready Virtual Private Cloud (VPC) deployment featuring automated Linux hardening and multi-layered network security.

### 📌 Project Overview
This repository documents the architecture and deployment of a secure Infrastructure as a Service (IaaS) environment on Amazon Web Services (AWS). This project bridges the gap between traditional System Administration and Cloud Security, demonstrating how to maintain a "Security-First" posture in a cloud-native environment.

### 🎯 Business Value
Attack Surface Reduction: Utilizes AWS Security Groups to enforce the Principle of Least Privilege.

Automated Compliance: Integrates custom Bash scripts for immediate post-provisioning OS hardening.

Cost-Efficiency: Architected using Free-Tier eligible components (t2.micro) while maintaining enterprise security standards.

### 🏗️ Architectural Design & Resource Mapping
The infrastructure follows a Defense-in-Depth strategy, where security is applied at both the Network and Instance levels.


| AWS Component | Configuration | Security/Operational Purpose |
| :--- | :--- | :--- |
| **VPC** | `10.0.0.0/16` | **Isolation:** Creates a private, logical boundary for all cloud assets. |
| **Public Subnet** | `10.0.1.0/24` | **Segmentation:** Hosts the EC2 instance while separating public-facing traffic. |
| **Internet Gateway** | `IGW_Shield` | **Egress/Ingress:** Provides a controlled gateway for internet communication. |
| **Route Table** | `0.0.0.0/0 -> IGW` | **Routing:** Directs external-bound traffic safely to the Internet Gateway. |
| **Security Group** | Stateful Firewall | **L4 Filtering:** Restricts access to specific ports (22, 80) and IPs. |
| **EC2 Instance** | `t2.micro` (Ubuntu) | **Compute:** Serves as the primary node for running admin & security scripts. |
| **SSH Key Pair** | RSA 2048-bit | **IAM:** Ensures only authorized private key holders can access the CLI. |

### 🛠️ Integrated Tooling
This project acts as the "Home" for tools developed in my other repositories:

Bash-Admin-Toolkit: Used for OS-level hardening (harden.sh) and resource monitoring (health_check.sh).

Network-Security-Tools: Used to perform external audits of the Security Group rules.


### 🚀 Key Learning Outcomes
VPC Configuration: Successfully mapped CIDR blocks and managed route table entries for internet egress.

Cloud Security: Implemented IP-restricted SSH access to mitigate brute-force attacks.

Key Management: Managed .pem credentials and IAM best practices for secure remote access.
