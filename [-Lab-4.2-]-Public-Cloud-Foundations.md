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

<img width="1115" height="290" alt="image" src="https://github.com/user-attachments/assets/75166afa-0125-4ec3-9632-04808c1655a7" />


### Step 7: Read your instance's attributes back a third way (CLI)

<img width="1048" height="185" alt="image" src="https://github.com/user-attachments/assets/680cd7a3-74d6-4df7-8eca-d0d3102b5fa4" />

The root device name, such as /dev/xvda, is the virtual disk containing the guest's root filesystem. It matches the xvda device used in the Xen guest configuration.

---

## Part D – Identity: IAM in the Console and the CLI

### Task 3: Observe IAM configuration in the console

<img width="" height="" alt="" src="" />

**Q1. What does the policy allow, and what does it explicitly deny?**

Allows the EC2 actions used throughout this lab — launching instances, creating/attaching security groups, describing instances. Explicitly **denies** `iam:GetPolicy` — trying to open `VocLabPolicy1` (`Pvoclabs1`) itself returned an AccessDenied error citing an explicit deny, so my role can't even read its own attached policy documents. Likely there to stop students from inspecting or tampering with the account's guardrail policies.

### Task 4: See the same identity information from the CLI
 
```
$ aws iam list-users
{
    "Users": []
}
 
$ aws sts get-caller-identity
{
    "UserId": "AROA5JGBOHW5THEOS4DCL:user4376798=Joshua_Smith",
    "Account": "913086234043",
    "Arn": "arn:aws:sts::913086234043:assumed-role/voclabs/user4376798=Joshua_Smith"
}
```
 
**Q2. Does it match the console? Note any differences or refusals.**
 
Empty list from `list-users` — matches the console, which also shows no IAM users. `get-caller-identity` confirms why: the ARN ends in `assumed-role/voclabs/...`, not `user/...`, so I'm operating as an assumed role (`LabRole`, via `voclabs`), not a classic IAM user. That's also why there's no username to run `list-attached-user-policies` against — `get-caller-identity` is the correct way to see the identity I actually hold.

---

## Part E – Launching a Second Instance from the CLI

### Step 8: Create a key pair

<img width="554" height="126" alt="image" src="https://github.com/user-attachments/assets/e9d9c522-2854-4a3e-b613-c1eea9cec513" />

### Step 9: Find a current Amazon Linux AMI ID

<img width="557" height="166" alt="image" src="https://github.com/user-attachments/assets/a010470f-0028-492a-9e34-1d56f96787ba" />

ami-0bdc7d025135d7b49

### Step 10: Launch the instance via the CLI

```
[ec2-user@ip-172-31-20-15 ~]$ aws ec2 run-instances \
  --image-id ami-0bdc7d025135d7b49 \
  --instance-type t3.micro \
  --key-name ab12-labkey \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=ab12-cli-web}]' \
  --query 'Instances[0].InstanceId' \
  --output text
i-06f707a6a745d1f6c
```



### Step 11: Check instance status and get its public IP

```
[ec2-user@ip-172-31-20-15 ~]$ aws ec2 describe-instances \
  --instance-ids i-06f707a6a745d1f6c \
  --query 'Reservations[0].Instances[0].[State.Name,PublicIpAddress]' \
  --output text
running 54.160.176.79
```

### Challenge Task: Match your console instance exactly

```
aws ec2 run-instances \
  --image-id ami-0bdc7d025135d7b49 \
  --instance-type t3.micro \
  --key-name JS-console-key \
  --subnet-id subnet-03595e566b8263b72 \
  --security-group-ids sg-049e0cc8317b7d124 \
  --associate-public-ip-address \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=JS-console-web}]' \
  --block-device-mappings 'DeviceName=/dev/xvda,Ebs={VolumeSize=8,VolumeType=gp3,DeleteOnTermination=true}' \
  --query 'Instances[0].InstanceId' \
  --output text
```

---

## Part F – Security Groups: Your First Network Boundary

### Step 12: Find your public IP and create a scoped security group

```
[ec2-user@ip-172-31-20-15 ~]$ curl -s https://checkip.amazonaws.com
13.217.229.115

[ec2-user@ip-172-31-20-15 ~]$ aws ec2 create-security-group \
  --group-name ab12-cli-sg \
  --description "Lab - SSH from my IP only" \
  --query 'GroupId' \
  --output text
sg-0200681824e290479
[ec2-user@ip-172-31-20-15 ~]$
```

```
[ec2-user@ip-172-31-20-15 ~]$ aws ec2 authorize-security-group-ingress \
  --group-id sg-0200681824e290479 \
  --protocol tcp \
  --port 22 \
  --cidr 13.217.229.115/32
{
    "Return": true,
    "SecurityGroupRules": [
        {
            "SecurityGroupRuleId": "sgr-0c28c85eedb95b2d0",
            "GroupId": "sg-0200681824e290479",
            "GroupOwnerId": "913086234043",
            "IsEgress": false,
            "IpProtocol": "tcp",
            "FromPort": 22,
            "ToPort": 22,
            "CidrIpv4": "13.217.229.115/32",
            "SecurityGroupRuleArn": "arn:aws:ec2:us-east-1:913086234043:security-group-rule/sgr-0c28c85eedb95b2d0"
        }
    ]
}
[ec2-user@ip-172-31-20-15 ~]$
```


### Step 13: Attach the security group to your instance

```
[ec2-user@ip-172-31-20-15 ~]$ aws ec2 modify-instance-attribute \
  --instance-id i-06f707a6a745d1f6c \
  --groups sg-0200681824e290479
[ec2-user@ip-172-31-20-15 ~]$
```

### Step 14: Connect over SSH

```
[ec2-user@ip-172-31-20-15 ~]$ ssh -i ab12-labkey.pem ec2-user@54.160.176.79
The authenticity of host '54.160.176.79 (54.160.176.79)' can't be established.
ED25519 key fingerprint is SHA256:0bwzlyz0nyDqpdBbSYEl88bzPEW3qprXdhvVviOW4Rk.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '54.160.176.79' (ED25519) to the list of known hosts.
   ,     #_
   ~\_  ####_        Amazon Linux 2023
  ~~  \_#####\
  ~~     \###|
  ~~       \#/ ___   https://aws.amazon.com/linux/amazon-linux-2023
   ~~       V~' '->
    ~~~         /
      ~~._.   _/
         _/ _/
       _/m/'
[ec2-user@ip-172-31-25-183 ~]$
```



---

## Part G – Tagging, Cost Hygiene, and Cleanup

### Task 5: Tag your resources consistently

```
[ec2-user@ip-172-31-20-15 ~]$ aws ec2 create-tags \
  --resources i-003ab150e2f44a972 i-06f707a6a745d1f6c \
  --tags Key=Name,Value=JS-web Key=Owner,Value=JS Key=Lab,Value=lab4-foundations
[ec2-user@ip-172-31-20-15 ~]$ aws ec2 create-tags \
  --resources sg-049e0cc8317b7d124 sg-0200681824e290479 \
  --tags Key=Name,Value=JS-sg Key=Owner,Value=JS Key=Lab,Value=lab4-foundations
[ec2-user@ip-172-31-20-15 ~]$
```


### Step 15: Tear everything down

```
[ec2-user@ip-172-31-20-15 ~]$ aws ec2 terminate-instances \
  --instance-ids i-06f707a6a745d1f6c i-003ab150e2f44a972
{
    "TerminatingInstances": [
        {
            "InstanceId": "i-06f707a6a745d1f6c",
            "CurrentState": {
                "Code": 32,
                "Name": "shutting-down"
            },
            "PreviousState": {
                "Code": 16,
                "Name": "running"
            }
        },
        {
            "InstanceId": "i-003ab150e2f44a972",
            "CurrentState": {
                "Code": 32,
                "Name": "shutting-down"
            },
            "PreviousState": {
                "Code": 16,
                "Name": "running"
            }
        }
    ]
}
[ec2-user@ip-172-31-20-15 ~]$ client_loop: send disconnect: Connection reset

C:\Users\smith\Downloads>
```
But I couldn't run anything more inside the VM since it was shut down

<img width="989" height="433" alt="image" src="https://github.com/user-attachments/assets/d88fc97f-2b88-458c-bfc9-70699d575804" />

<img width="1633" height="543" alt="image" src="https://github.com/user-attachments/assets/9b15a6b3-b597-44dc-8954-68c48814bf2f" />

---

## Wrap-up and Reflection

### 1. Security groups

**What would have gone wrong opening port 22 to `0.0.0.0/0` instead of your own IP?**

Opening port 22 to `0.0.0.0/0` would allow anyone on the internet to attempt an SSH connection to the instance. This increases the risk of brute-force attacks and exploitation of SSH vulnerabilities. Restricting it to my own IP means only my connection can reach SSH.

### 2. The default VPC

**What might a "default" VPC be hiding or deciding for you?**

A default VPC hides decisions such as the VPC, subnet, Availability Zone, routing, internet gateway and IP addressing. This is convenient for testing, but in production blindly accepting these defaults could lead to poor network segmentation, unnecessary public access and a lack of redundancy.

### 3. Console vs CLI

**Which took longer the first time, which would take longer the tenth time, and what does that tell you?**

The console took longer the first time because there were many settings to understand and configure. The CLI was more efficient once I knew the required parameters. By the tenth time, the CLI would be much faster because the commands can be reused and scripted. This shows that the console is useful for learning and exploring, while the CLI is better for repeatable and automated work.

### 4. CLI on the instance vs on your laptop

**One security advantage, one practical disadvantage.**

A security advantage is that the AWS CLI and credentials can be kept within the controlled cloud environment rather than stored on my personal laptop. A practical disadvantage is that if the instance is terminated or becomes unavailable, I lose the environment I was using to run the CLI commands.