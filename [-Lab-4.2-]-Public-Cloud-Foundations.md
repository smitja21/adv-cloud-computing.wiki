# Lab 4.2: Public Cloud Foundations

## Part A – Launch Your First VM with the Console

### Task 1: Walk the launch wizard, reading every field

<img width="611" height="792" alt="image" src="https://github.com/user-attachments/assets/c8af1ca0-3def-4b7d-82c3-39c95135fef9" />

AMI ID: Amazon Linux 2023 AMI 2023.12.20260803.3 x86_64 HVM kernel-6.18

#### t3.micro

vCPU: 2
Memory : 1GB
VPC: vpc-05d5b4da56db2b790


### Task 2: Record the key attributes of your instance

<img width="1647" height="794" alt="image" src="https://github.com/user-attachments/assets/b862033e-546c-44d3-857c-c5e2aaa67495" />

| Attribute | Where | Value |
|---|---|---|
| Instance ID | Details | `i-003ab150e2f44a972` |
| Instance state | Details | running |
| Instance type | Details | t3.micro |
| AMI ID / AMI name | Details | `ami-0bdc7d025135d7b49` / `al2023-ami-2023.12.20260803.3-kernel-6.18-x86_64` |
| Architecture | Details | x86_64 |
| Platform details | Details | Linux/UNIX |
| Availability Zone | Details | us-east-1d |
| VPC ID / Subnet ID | Networking | `vpc-05d5b4da56db2b790` / `subnet-03595e566b8263b72` |
| Public IPv4 address | Networking | 13.217.229.115 |
| Private IPv4 address | Networking | 172.31.20.15 |
| Public IPv4 DNS | Networking | ec2-13-217-229-115.compute-1.amazonaws.com |
| Key pair name | Details | JS-console-key |
| Security groups | Security | `sg-049e0cc8317b7d124` (JS-console-sg) — inbound: TCP 22 from `203.118.xxx.xxx/32` (my IP, masked); outbound: all traffic to `0.0.0.0/0` |
| IAM role | Security | – *(none attached — see Part D)* |
| Root device name / type | Storage | `/dev/xvda`, type EBS |
| EBS volume ID | Storage | `vol-0e22cc66dcbbdc1b3` (8 GiB, in-use, delete-on-termination: Yes) |
| Network interface (ENI) | Networking | `eni-06c0e7289b9288dad` (device index 0, attached, delete-on-terminate enabled) |
| Launch time | Details | Fri Aug 14 2026 20:28:07 GMT+1200 |
| Tags | Tags | Name = JS-console-web |
 
Elastic IP: – *(none allocated)*. IPv6: – *(none)*. Monitoring: disabled. IMDSv2: required. Instance ARN: `arn:aws:ec2:us-east-1:913086234043:instance/i-003ab150e2f44a972`.

### A3 – From console fields to CLI parameters (Reflection)
 
**1. What defaults did the wizard fill in for you (VPC, subnet, AZ, root volume size, public IP), and what could go wrong accepting each blindly in production?**
 
- **VPC** (default VPC) — no real network segmentation; everything shares one flat network.
- **Subnet/AZ** (`us-east-1d`) — single AZ, no redundancy if that AZ goes down.
- **Root volume** (8 GiB gp3) — could be too small or wrong performance tier for a real workload.
- **Public IP** (auto-assigned) — puts the instance directly on the internet, larger attack surface than needed.
**2. Which IP (public or private) stays correct after a stop/start, and why does that matter?**
 
The **private IP** (`172.31.20.15`) stays the same; the **public IP** changes on every stop/start unless you use an Elastic IP. Anything hard-coding the public IP (scripts, DNS) breaks after a restart.
 
**3. The console lists the root volume as a separate `vol-` resource with its own ID. What does this indicate about the relationship between an instance and its storage? Relate your answer to how storage persistence was configured in your Xen setup.**

The instance and its disk are separate, independently-managed resources — the EBS volume (`vol-0e22cc66dcbbdc1b3`) has its own lifecycle and can outlive or be detached from the instance. Same idea as the Xen labs, where each guest's disk was a separate LVM volume on dom0, not part of the VM itself.

---
 
## Part B – Connect to Your VM
 
### Step 1/2: Connect over SSH (.pem or PuTTY)

<img width="775" height="340" alt="image" src="https://github.com/user-attachments/assets/56760297-391c-4be8-bfe3-22ef6518e3c2" />

### Step 3: Query the instance metadata service

<img width="912" height="776" alt="image" src="https://github.com/user-attachments/assets/a8f99d21-c21a-4c90-99df-9a1fa6731795" />

<img width="926" height="343" alt="image" src="https://github.com/user-attachments/assets/9f13e7f2-1c43-42a7-ad79-0ddca48c2722" />

---

## Part C – Configure the AWS CLI on Your VM

### Step 4: Install the AWS CLI

<img width="902" height="89" alt="image" src="https://github.com/user-attachments/assets/43268763-c784-47c1-a033-885a71b4b555" />

Was preinstalled

### Step 5: Give the CLI your credentials

<img width="1124" height="171" alt="image" src="https://github.com/user-attachments/assets/3a170c80-4587-4f81-be68-2b5cd94e83b5" />

<img width="1105" height="116" alt="image" src="https://github.com/user-attachments/assets/a216d920-3666-4642-8d04-667b19f1a88a" />

### Step 6: Inspect the config/credentials files, then verify

<img width="" height="" alt="" src="" />



### Step 7: Read your instance's attributes back a third way (CLI)

<img width="" height="" alt="" src="" />



---

## Part D – Identity: IAM in the Console and the CLI

### Task 3: Observe IAM configuration in the console

<img width="" height="" alt="" src="" />

**Q1. What does the policy allow, and what does it explicitly deny?**



### Task 4: See the same identity information from the CLI

<img width="" height="" alt="" src="" />

**Q2. Does it match the console? Note any differences or refusals.**



### Challenge Task: Retrieve a policy document with the CLI

<img width="" height="" alt="" src="" />



---

## Part E – Launching a Second Instance from the CLI

### Step 8: Create a key pair

<img width="" height="" alt="" src="" />



### Step 9: Find a current Amazon Linux AMI ID

<img width="" height="" alt="" src="" />



### Step 10: Launch the instance via the CLI

<img width="" height="" alt="" src="" />



### Step 11: Check instance status and get its public IP

<img width="" height="" alt="" src="" />



### Challenge Task: Match your console instance exactly

<img width="" height="" alt="" src="" />



---

## Part F – Security Groups: Your First Network Boundary

### Step 12: Find your public IP and create a scoped security group

<img width="" height="" alt="" src="" />



### Step 13: Attach the security group to your instance

<img width="" height="" alt="" src="" />



### Step 14: Connect over SSH

<img width="" height="" alt="" src="" />



---

## Part G – Tagging, Cost Hygiene, and Cleanup

### Task 5: Tag your resources consistently

<img width="" height="" alt="" src="" />



### Step 15: Tear everything down

<img width="" height="" alt="" src="" />



---

## Wrap-up and Reflection

### 1. Security groups

**What would have gone wrong opening port 22 to `0.0.0.0/0` instead of your own IP?**



### 2. The default VPC

**What might a "default" VPC be hiding or deciding for you?**



### 3. Console vs CLI

**Which took longer the first time, which would take longer the tenth time, and what does that tell you?**



### 4. CLI on the instance vs on your laptop

**One security advantage, one practical disadvantage.**