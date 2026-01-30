# 🛠️ AWS Cloud-Shield: Deployment Step-by-Step Guide

This guide outlines the manual deployment of the Cloud-Shield infrastructure via the AWS Management Console. 

## Phase 1: Virtual Private Cloud (VPC) Setup
1. **Navigate to VPC Dashboard:** Select the region closest to your target market (e.g., `eu-west-1` for Europe).
2. **Create VPC:** - Name: `Cloud-Shield-VPC`
   - IPv4 CIDR: `10.0.0.0/16`
3. **Create Internet Gateway (IGW):**
   - Name: `Shield-IGW`
   - Action: Attach to `Cloud-Shield-VPC`.
4. **Configure Subnet:**
   - Name: `Public-Subnet-01`
   - CIDR: `10.0.1.0/24`
5. **Update Route Table:**
   - Edit Routes -> Add Route: `0.0.0.0/0` targeting `Shield-IGW`.



---

## Phase 2: Security Configuration
1. **Create Security Group:**
   - Name: `Web-SSH-Access`
   - Description: Allow SSH from MyIP and HTTP from anywhere.
2. **Inbound Rules:**
   - **Type:** SSH | **Port:** 22 | **Source:** `My IP` (Protects against global brute-force)
   - **Type:** HTTP | **Port:** 80 | **Source:** `0.0.0.0/0`
3. **Outbound Rules:**
   - Leave as default (All traffic) to allow the OS to download security updates.



---

## Phase 3: Launching the EC2 Instance
1. **Navigate to EC2 Dashboard:** Click **Launch Instance**.
2. **AMI (Amazon Machine Image):** Select `Ubuntu Server 22.04 LTS` (64-bit x86).
3. **Instance Type:** Select `t2.micro` (Free Tier eligible).
4. **Key Pair:** Create a new key pair `.pem` file and store it securely (This is your primary IAM credential).
5. **Network Settings:**
   - VPC: `Cloud-Shield-VPC`
   - Subnet: `Public-Subnet-01`
   - Auto-assign Public IP: `Enable`
   - Select Existing Security Group: `Web-SSH-Access`

---

## Phase 4: OS Hardening & Script Integration
Once the instance is "Running," connect via SSH from your terminal:

```bash
ssh -i "your-key.pem" ubuntu@your-ec2-public-ip
