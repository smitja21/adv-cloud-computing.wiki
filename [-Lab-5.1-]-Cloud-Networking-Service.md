# Lab 5.1- Cloud Networking Service

## Task 1: Design before you click

1. VPC CIDR: 10.0.0.0/16. Works out to be 65,536 addresses (2¹⁶)
2. Subnets:

| Name       | CIDR           | AZ         | Tier    |
|------------|----------------|------------|---------|
| public-a   | 10.0.1.0/24    | us-east-1a | public  |
| public-b   | 10.0.2.0/24    | us-east-1b | public  |
| private-a  | 10.0.11.0/24   | us-east-1a | private |
| private-b  | 10.0.12.0/24   | us-east-1b | private |

3.Target Diagram:
<img alt="vpc_target_architecture" src="https://github.com/user-attachments/assets/8538b791-c69e-4b53-87de-0d3b7d6b5c9d" />

## Step 1: Create the VPC and capture its ID

```
eee_W_6503089@runweb241046:~$ VPC_ID=$(aws ec2 create-vpc \
>   --cidr-block 10.0.0.0/16 \
>   --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=lab5-vpc}]' \
>   --query 'Vpc.VpcId' \
>   --output text)
eee_W_6503089@runweb241046:~$ echo $VPC_ID
vpc-0333fab3a97fab0c1
eee_W_6503089@runweb241046:~$ aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-hostnames`
```

## Step 2: Create the four subnets (2 Public and 2 Private Subnets)

```
eee_W_6503089@runweb241046:~$ aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-hostnames
eee_W_6503089@runweb241046:~$ AZ_A=us-east-1a ; AZ_B=us-east-1b
eee_W_6503089@runweb241046:~$ PUB_A=$(aws ec2 create-subnet \
>   --vpc-id $VPC_ID \
>   --cidr-block 10.0.1.0/24 \
>   --availability-zone $AZ_A \
>   --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=lab5-public-a}]' \
>   --query 'Subnet.SubnetId' \
>   --output text)
eee_W_6503089@runweb241046:~$ PUB_B=$(aws ec2 create-subnet \
>   --vpc-id $VPC_ID \
>   --cidr-block 10.0.2.0/24 \
>   --availability-zone $AZ_B \
>   --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=lab5-public-b}]' \
>   --query 'Subnet.SubnetId' \
>   --output text)
eee_W_6503089@runweb241046:~$ PRIV_A=$(aws ec2 create-subnet \
>   --vpc-id $VPC_ID \
>   --cidr-block 10.0.11.0/24 \
>   --availability-zone $AZ_A \
>   --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=lab5-private-a}]' \
>   --query 'Subnet.SubnetId' \
>   --output text)
eee_W_6503089@runweb241046:~$ PRIV_B=$(aws ec2 create-subnet \
>   --vpc-id $VPC_ID \
>   --cidr-block 10.0.12.0/24 \
>   --availability-zone $AZ_B \
>   --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=lab5-private-b}]' \
>   --query 'Subnet.SubnetId' \
>   --output text)
eee_W_6503089@runweb241046:~$ # Enable automatic public IPv4 address assignment for both public subnets:
eee_W_6503089@runweb241046:~$ aws ec2 modify-subnet-attribute --subnet-id $PUB_A --map-public-ip-on-launch

eee_W_6503089@runweb241046:~$ aws ec2 modify-subnet-attribute --subnet-id $PUB_B --map-public-ip-on-launch
eee_W_6503089@runweb241046:~$ 
```

## Step 3: Internet gateway and the public route table
```
eee_W_6503089@runweb241046:~$ IGW_ID=$(aws ec2 create-internet-gateway \
>   --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=lab5-igw}]' \
>   --query 'InternetGateway.InternetGatewayId' \
>   --output text)
eee_W_6503089@runweb241046:~$ 
eee_W_6503089@runweb241046:~$ # Attach the Internet Gateway (IGW) to your VPC.
eee_W_6503089@runweb241046:~$ aws ec2 attach-internet-gateway \
>   --vpc-id $VPC_ID \
>   --internet-gateway-id $IGW_ID
eee_W_6503089@runweb241046:~$ 
eee_W_6503089@runweb241046:~$ # Create your public route table.
eee_W_6503089@runweb241046:~$ PUB_RT=$(aws ec2 create-route-table \
>   --vpc-id $VPC_ID \
>   --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=lab5-public-rt}]' \
>   --query 'RouteTable.RouteTableId' \
>   --output text)
eee_W_6503089@runweb241046:~$ 
eee_W_6503089@runweb241046:~$ # Add a default route to the public subnet's route table.
eee_W_6503089@runweb241046:~$ aws ec2 create-route \
>   --route-table-id $PUB_RT \
>   --destination-cidr-block 0.0.0.0/0 \
>   --gateway-id $IGW_ID
{
    "Return": true
}
eee_W_6503089@runweb241046:~$ 
eee_W_6503089@runweb241046:~$ aws ec2 associate-route-table \
>   --route-table-id $PUB_RT \
>   --subnet-id $PUB_A
{
    "AssociationId": "rtbassoc-0722040d8ff405f26",
    "AssociationState": {
        "State": "associated"
    }
}
eee_W_6503089@runweb241046:~$ 
eee_W_6503089@runweb241046:~$ aws ec2 associate-route-table \
>   --route-table-id $PUB_RT \
>   --subnet-id $PUB_B
```

## Step 4: Security groups, including the group-as-source rule

```
eee_W_6503089@runweb241046:~$ # Get the public IP address of this computer.
eee_W_6503089@runweb241046:~$ MY_IP=$(curl -s https://checkip.amazonaws.com)
eee_W_6503089@runweb241046:~$ 
eee_W_6503089@runweb241046:~$ # Create a security group for the web/db EC2 instances.
eee_W_6503089@runweb241046:~$ WEB_SG=$(aws ec2 create-security-group \
>   --vpc-id $VPC_ID \
>   --group-name lab5-web-sg \
>   --description "Web tier" \
>   --query 'GroupId' \
>   --output text)
eee_W_6503089@runweb241046:~$ 
eee_W_6503089@runweb241046:~$ DB_SG=$(aws ec2 create-security-group \
>   --vpc-id $VPC_ID \
>   --group-name lab5-db-sg \
>   --description "DB tier" \
>   --query 'GroupId' \
>   --output text)
eee_W_6503089@runweb241046:~$ 
eee_W_6503089@runweb241046:~$ # Allow HTTP traffic from anywhere on the Internet to the web tier.
eee_W_6503089@runweb241046:~$ aws ec2 authorize-security-group-ingress \
>   --group-id $WEB_SG \
>   --protocol tcp \
>   --port 80 \
>   --cidr 0.0.0.0/0
eee_W_6503089@runweb241046:~$ 
eee_W_6503089@runweb241046:~$ # Allow SSH access only from this computer's public IP address.
eee_W_6503089@runweb241046:~$ aws ec2 authorize-security-group-ingress \
>   --group-id $WEB_SG \
>   --protocol tcp \
>   --port 22 \
>   --cidr ${MY_IP}/32
eee_W_6503089@runweb241046:~$ 
eee_W_6503089@runweb241046:~$ # Allow MySQL traffic to the database tier only from instances
eee_W_6503089@runweb241046:~$ # that belong to the web security group.
eee_W_6503089@runweb241046:~$ aws ec2 authorize-security-group-ingress \
>   --group-id $DB_SG \
>   --protocol tcp \
>   --port 3306 \
>   --source-group $WEB_SG
eee_W_6503089@runweb241046:~$ 
eee_W_6503089@runweb241046:~$ # Allow SSH access to the database tier only from instances
eee_W_6503089@runweb241046:~$ # that belong to the web security group.
eee_W_6503089@runweb241046:~$ aws ec2 authorize-security-group-ingress \
>   --group-id $DB_SG \
>   --protocol tcp \
>   --port 22 \
>   --source-group $WEB_SG
```
## Step 5: NAT gateway and the private route table

```
eee_W_6503089@runweb241046:~$ # Allocate an Elastic IP (EIP) for use with a VPC.
eee_W_6503089@runweb241046:~$ # The EIP provides a persistent public IPv4 address.
eee_W_6503089@runweb241046:~$ EIP_ALLOC=$(aws ec2 allocate-address \
>   --domain vpc \
>   --query 'AllocationId' \
>   --output text)
eee_W_6503089@runweb241046:~$ 
eee_W_6503089@runweb241046:~$ NAT_ID=$(aws ec2 create-nat-gateway \
>   --subnet-id $PUB_A \
>   --allocation-id $EIP_ALLOC \
>   --query 'NatGateway.NatGatewayId' \
>   --output text)
eee_W_6503089@runweb241046:~$ 
eee_W_6503089@runweb241046:~$ # A NAT gateway takes a couple of minutes to become available - wait for it.
eee_W_6503089@runweb241046:~$ aws ec2 wait nat-gateway-available \
>   --nat-gateway-ids $NAT_ID

eee_W_6503089@runweb241046:~$ 
eee_W_6503089@runweb241046:~$ PRIV_RT=$(aws ec2 create-route-table \
>   --vpc-id $VPC_ID \
>   --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=lab5-private-rt}]' \
>   --query 'RouteTable.RouteTableId' \
>   --output text)
eee_W_6503089@runweb241046:~$ 
eee_W_6503089@runweb241046:~$ aws ec2 create-route \
>   --route-table-id $PRIV_RT \
>   --destination-cidr-block 0.0.0.0/0 \
>   --nat-gateway-id $NAT_ID
{
    "Return": true
}
eee_W_6503089@runweb241046:~$ 
eee_W_6503089@runweb241046:~$ aws ec2 associate-route-table \
>   --route-table-id $PRIV_RT \
>   --subnet-id $PRIV_A
{
    "AssociationId": "rtbassoc-0689c702e0136c289",
    "AssociationState": {
        "State": "associated"
    }
}
eee_W_6503089@runweb241046:~$ 
eee_W_6503089@runweb241046:~$ aws ec2 associate-route-table \
>   --route-table-id $PRIV_RT \
>   --subnet-id $PRIV_B
{
    "AssociationId": "rtbassoc-06553e8a649b6a7a8",
    "AssociationState": {
        "State": "associated"
    }
}
eee_W_6503089@runweb241046:~$ 
```
## Step 6: Launch both tiers

```
eee_W_6503089@runweb241046:~$ AMI_ID=$(aws ec2 describe-images \
>   --owners amazon \
>   --filters "Name=name,Values=al2023-ami-2023.*-x86_64" \
>             "Name=state,Values=available" \
>   --query 'sort_by(Images, &CreationDate)[-1].ImageId' \
>   --output text)
eee_W_6503089@runweb241046:~$ 
eee_W_6503089@runweb241046:~$ WEB_ID=$(aws ec2 run-instances \
>   --image-id $AMI_ID \
>   --instance-type t2.micro \
>   --subnet-id $PUB_A \
>   --security-group-ids $WEB_SG \
>   --key-name lab5_key \
>   --user-data file://web-userdata.sh \
>   --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=lab5-web}]' \
>   --query 'Instances[0].InstanceId' \
>   --output text)
eee_W_6503089@runweb241046:~$ 
eee_W_6503089@runweb241046:~$ DB_ID=$(aws ec2 run-instances \
>   --image-id $AMI_ID \
>   --instance-type t2.micro \
>   --subnet-id $PRIV_A \
>   --security-group-ids $DB_SG \
>   --key-name lab5_key \
>   --user-data file://db-userdata.sh \
>   --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=lab5-db}]' \
>   --query 'Instances[0].InstanceId' \
>   --output text)
eee_W_6503089@runweb241046:~$ 
eee_W_6503089@runweb241046:~$ aws ec2 wait instance-running \
>   --instance-ids $WEB_ID $DB_ID
eee_W_6503089@runweb241046:~$ 
eee_W_6503089@runweb241046:~$ aws ec2 describe-instances \
>   --instance-ids $WEB_ID \
>   --query 'Reservations[0].Instances[0].PublicIpAddress' \
>   --output text
98.83.144.206
eee_W_6503089@runweb241046:~$ 
```

<img width="370" height="51" alt="Screenshot 2026-08-18 141223" src="https://github.com/user-attachments/assets/6830aa6f-f0a8-490f-9479-5b6f066eb2cd" />

## Task 2: Write deploy-vpc.sh

```
#!/bin/bash
# deploy-vpc.sh - build a two-tier VPC (public web tier + private db tier) unattended
#
# Usage:
#   ./deploy-vpc.sh [prefix] [vpc-cidr] [key-name]
#
# Examples:
#   ./deploy-vpc.sh                          # prefix=cli, cidr=10.1.0.0/16, key=lab5_key
#   ./deploy-vpc.sh app1 10.2.0.0/16 my-key   # run again with a different prefix/CIDR, no collisions
#
# Prereqs:
#   - AWS credentials must already be exported/sourced in this shell, e.g.
#       export AWS_ACCESS_KEY_ID=...
#       export AWS_SECRET_ACCESS_KEY=...
#       export AWS_SESSION_TOKEN=...      # if using temporary creds
#       export AWS_DEFAULT_REGION=us-east-1
#   - web-userdata.sh and db-userdata.sh must exist in the current directory.
#   - An EC2 key pair named $KEY_NAME must already exist in the target region.

set -euo pipefail

# ---------------------------------------------------------------------------
# 1. Parameters (override via CLI args so this can run more than once
#    without colliding with a previous stack)
# ---------------------------------------------------------------------------
PREFIX="${1:-cli}"
CIDR="${2:-10.1.0.0/16}"
KEY_NAME="${3:-lab5_key}"

AZ_A="us-east-1a"
AZ_B="us-east-1b"
INSTANCE_TYPE="t2.micro"
ENV_FILE="${PREFIX}-ids.env"

# Derive the four /24 subnet CIDRs from the VPC CIDR's first two octets,
# e.g. 10.1.0.0/16 -> 10.1.1.0/24, 10.1.2.0/24, 10.1.11.0/24, 10.1.12.0/24
BASE="$(echo "$CIDR" | cut -d. -f1-2)"
PUB_A_CIDR="${BASE}.1.0/24"
PUB_B_CIDR="${BASE}.2.0/24"
PRIV_A_CIDR="${BASE}.11.0/24"
PRIV_B_CIDR="${BASE}.12.0/24"

echo "==> Deploying stack '${PREFIX}' in ${CIDR}"
echo "    public:  ${PUB_A_CIDR} (${AZ_A}), ${PUB_B_CIDR} (${AZ_B})"
echo "    private: ${PRIV_A_CIDR} (${AZ_A}), ${PRIV_B_CIDR} (${AZ_B})"
echo "    env file: ${ENV_FILE}"

# ---------------------------------------------------------------------------
# 2. VPC
# ---------------------------------------------------------------------------
echo "==> Creating VPC"
VPC_ID=$(aws ec2 create-vpc \
  --cidr-block "$CIDR" \
  --tag-specifications "ResourceType=vpc,Tags=[{Key=Name,Value=${PREFIX}-vpc}]" \
  --query 'Vpc.VpcId' \
  --output text)
echo "    VPC_ID=$VPC_ID"

aws ec2 wait vpc-available --vpc-ids "$VPC_ID"
aws ec2 modify-vpc-attribute --vpc-id "$VPC_ID" --enable-dns-hostnames

# ---------------------------------------------------------------------------
# 3. Subnets (2 public, 2 private)
# ---------------------------------------------------------------------------
echo "==> Creating subnets"
PUB_A=$(aws ec2 create-subnet --vpc-id "$VPC_ID" --cidr-block "$PUB_A_CIDR" \
  --availability-zone "$AZ_A" \
  --tag-specifications "ResourceType=subnet,Tags=[{Key=Name,Value=${PREFIX}-public-a}]" \
  --query 'Subnet.SubnetId' --output text)
echo "    PUB_A=$PUB_A"

PUB_B=$(aws ec2 create-subnet --vpc-id "$VPC_ID" --cidr-block "$PUB_B_CIDR" \
  --availability-zone "$AZ_B" \
  --tag-specifications "ResourceType=subnet,Tags=[{Key=Name,Value=${PREFIX}-public-b}]" \
  --query 'Subnet.SubnetId' --output text)
echo "    PUB_B=$PUB_B"

PRIV_A=$(aws ec2 create-subnet --vpc-id "$VPC_ID" --cidr-block "$PRIV_A_CIDR" \
  --availability-zone "$AZ_A" \
  --tag-specifications "ResourceType=subnet,Tags=[{Key=Name,Value=${PREFIX}-private-a}]" \
  --query 'Subnet.SubnetId' --output text)
echo "    PRIV_A=$PRIV_A"

PRIV_B=$(aws ec2 create-subnet --vpc-id "$VPC_ID" --cidr-block "$PRIV_B_CIDR" \
  --availability-zone "$AZ_B" \
  --tag-specifications "ResourceType=subnet,Tags=[{Key=Name,Value=${PREFIX}-private-b}]" \
  --query 'Subnet.SubnetId' --output text)
echo "    PRIV_B=$PRIV_B"

for sn in "$PUB_A" "$PUB_B" "$PRIV_A" "$PRIV_B"; do
  aws ec2 wait subnet-available --subnet-ids "$sn"
done

aws ec2 modify-subnet-attribute --subnet-id "$PUB_A" --map-public-ip-on-launch
aws ec2 modify-subnet-attribute --subnet-id "$PUB_B" --map-public-ip-on-launch

# ---------------------------------------------------------------------------
# 4. Internet gateway + public route table
# ---------------------------------------------------------------------------
echo "==> Creating Internet Gateway"
IGW_ID=$(aws ec2 create-internet-gateway \
  --tag-specifications "ResourceType=internet-gateway,Tags=[{Key=Name,Value=${PREFIX}-igw}]" \
  --query 'InternetGateway.InternetGatewayId' --output text)
echo "    IGW_ID=$IGW_ID"

aws ec2 attach-internet-gateway --vpc-id "$VPC_ID" --internet-gateway-id "$IGW_ID"

echo "==> Creating public route table"
PUB_RT=$(aws ec2 create-route-table --vpc-id "$VPC_ID" \
  --tag-specifications "ResourceType=route-table,Tags=[{Key=Name,Value=${PREFIX}-public-rt}]" \
  --query 'RouteTable.RouteTableId' --output text)
echo "    PUB_RT=$PUB_RT"

aws ec2 create-route --route-table-id "$PUB_RT" \
  --destination-cidr-block 0.0.0.0/0 --gateway-id "$IGW_ID" >/dev/null

aws ec2 associate-route-table --route-table-id "$PUB_RT" --subnet-id "$PUB_A" >/dev/null
aws ec2 associate-route-table --route-table-id "$PUB_RT" --subnet-id "$PUB_B" >/dev/null

# ---------------------------------------------------------------------------
# 5. Security groups (web-sg open on 80/22-from-me, db-sg locked to web-sg)
# ---------------------------------------------------------------------------
echo "==> Creating security groups"
MY_IP=$(curl -s https://checkip.amazonaws.com)
echo "    MY_IP=${MY_IP}"

WEB_SG=$(aws ec2 create-security-group --vpc-id "$VPC_ID" \
  --group-name "${PREFIX}-web-sg" --description "Web tier" \
  --query 'GroupId' --output text)
echo "    WEB_SG=$WEB_SG"

DB_SG=$(aws ec2 create-security-group --vpc-id "$VPC_ID" \
  --group-name "${PREFIX}-db-sg" --description "DB tier" \
  --query 'GroupId' --output text)
echo "    DB_SG=$DB_SG"

aws ec2 authorize-security-group-ingress --group-id "$WEB_SG" \
  --protocol tcp --port 80 --cidr 0.0.0.0/0 >/dev/null

aws ec2 authorize-security-group-ingress --group-id "$WEB_SG" \
  --protocol tcp --port 22 --cidr "${MY_IP}/32" >/dev/null

aws ec2 authorize-security-group-ingress --group-id "$DB_SG" \
  --protocol tcp --port 3306 --source-group "$WEB_SG" >/dev/null

aws ec2 authorize-security-group-ingress --group-id "$DB_SG" \
  --protocol tcp --port 22 --source-group "$WEB_SG" >/dev/null

# ---------------------------------------------------------------------------
# 6. NAT gateway + private route table
# ---------------------------------------------------------------------------
echo "==> Allocating EIP and creating NAT gateway"
EIP_ALLOC=$(aws ec2 allocate-address --domain vpc --query 'AllocationId' --output text)
echo "    EIP_ALLOC=$EIP_ALLOC"

NAT_ID=$(aws ec2 create-nat-gateway --subnet-id "$PUB_A" --allocation-id "$EIP_ALLOC" \
  --tag-specifications "ResourceType=natgateway,Tags=[{Key=Name,Value=${PREFIX}-nat}]" \
  --query 'NatGateway.NatGatewayId' --output text)
echo "    NAT_ID=$NAT_ID"

echo "    ...waiting for NAT gateway (usually a couple of minutes)"
aws ec2 wait nat-gateway-available --nat-gateway-ids "$NAT_ID"

echo "==> Creating private route table"
PRIV_RT=$(aws ec2 create-route-table --vpc-id "$VPC_ID" \
  --tag-specifications "ResourceType=route-table,Tags=[{Key=Name,Value=${PREFIX}-private-rt}]" \
  --query 'RouteTable.RouteTableId' --output text)
echo "    PRIV_RT=$PRIV_RT"

aws ec2 create-route --route-table-id "$PRIV_RT" \
  --destination-cidr-block 0.0.0.0/0 --nat-gateway-id "$NAT_ID" >/dev/null

aws ec2 associate-route-table --route-table-id "$PRIV_RT" --subnet-id "$PRIV_A" >/dev/null
aws ec2 associate-route-table --route-table-id "$PRIV_RT" --subnet-id "$PRIV_B" >/dev/null

# ---------------------------------------------------------------------------
# 7. Launch both tiers
# ---------------------------------------------------------------------------
echo "==> Looking up latest Amazon Linux 2023 AMI"
AMI_ID=$(aws ec2 describe-images --owners amazon \
  --filters "Name=name,Values=al2023-ami-2023.*-x86_64" "Name=state,Values=available" \
  --query 'sort_by(Images, &CreationDate)[-1].ImageId' --output text)
echo "    AMI_ID=$AMI_ID"

echo "==> Launching web instance"
WEB_ID=$(aws ec2 run-instances --image-id "$AMI_ID" --instance-type "$INSTANCE_TYPE" \
  --subnet-id "$PUB_A" --security-group-ids "$WEB_SG" --key-name "$KEY_NAME" \
  --user-data file://web-userdata.sh \
  --tag-specifications "ResourceType=instance,Tags=[{Key=Name,Value=${PREFIX}-web}]" \
  --query 'Instances[0].InstanceId' --output text)
echo "    WEB_ID=$WEB_ID"

echo "==> Launching db instance"
DB_ID=$(aws ec2 run-instances --image-id "$AMI_ID" --instance-type "$INSTANCE_TYPE" \
  --subnet-id "$PRIV_A" --security-group-ids "$DB_SG" --key-name "$KEY_NAME" \
  --user-data file://db-userdata.sh \
  --tag-specifications "ResourceType=instance,Tags=[{Key=Name,Value=${PREFIX}-db}]" \
  --query 'Instances[0].InstanceId' --output text)
echo "    DB_ID=$DB_ID"

aws ec2 wait instance-running --instance-ids "$WEB_ID" "$DB_ID"
aws ec2 wait instance-status-ok --instance-ids "$WEB_ID" "$DB_ID"

WEB_IP=$(aws ec2 describe-instances --instance-ids "$WEB_ID" \
  --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
echo "    WEB_IP=$WEB_IP"

# ---------------------------------------------------------------------------
# 8. Persist every resource ID for the teardown script
# ---------------------------------------------------------------------------
{
  echo "PREFIX=$PREFIX"
  echo "CIDR=$CIDR"
  echo "VPC_ID=$VPC_ID"
  echo "PUB_A=$PUB_A"
  echo "PUB_B=$PUB_B"
  echo "PRIV_A=$PRIV_A"
  echo "PRIV_B=$PRIV_B"
  echo "IGW_ID=$IGW_ID"
  echo "PUB_RT=$PUB_RT"
  echo "PRIV_RT=$PRIV_RT"
  echo "WEB_SG=$WEB_SG"
  echo "DB_SG=$DB_SG"
  echo "EIP_ALLOC=$EIP_ALLOC"
  echo "NAT_ID=$NAT_ID"
  echo "AMI_ID=$AMI_ID"
  echo "WEB_ID=$WEB_ID"
  echo "DB_ID=$DB_ID"
  echo "WEB_IP=$WEB_IP"
} > "$ENV_FILE"

echo "==> Resource IDs written to ${ENV_FILE}"
echo "==> Done. Web tier: http://${WEB_IP}"

```
<img width="583" height="475" alt="image" src="https://github.com/user-attachments/assets/5cda2b1a-7320-4773-8dde-4cd9c7601971" />

Script confirmed working

## Task 3: Write destroy-vpc.sh

```
#!/bin/bash
# destroy-vpc.sh - tear down what deploy-vpc.sh built
#
# Usage:
#   ./destroy-vpc.sh [prefix]
#
# Reads back <prefix>-ids.env (written by deploy-vpc.sh) and deletes every
# resource in dependency-safe order. Same credential/region prerequisites
# as deploy-vpc.sh apply here.

set -euo pipefail

PREFIX="${1:-cli}"
ENV_FILE="${PREFIX}-ids.env"

if [[ ! -f "$ENV_FILE" ]]; then
  echo "ERROR: ${ENV_FILE} not found. Pass the same prefix you deployed with." >&2
  exit 1
fi

echo "==> Tearing down stack '${PREFIX}' using ${ENV_FILE}"
source "$ENV_FILE"

# ---------------------------------------------------------------------------
# 1. Instances (must be gone before subnets/security groups can be deleted)
# ---------------------------------------------------------------------------
echo "==> Terminating instances: $WEB_ID $DB_ID"
aws ec2 terminate-instances --instance-ids "$WEB_ID" "$DB_ID" >/dev/null
aws ec2 wait instance-terminated --instance-ids "$WEB_ID" "$DB_ID"

# ---------------------------------------------------------------------------
# 2. NAT gateway, then the EIP it was using
#    (NAT deletion is asynchronous - wait for it to fully clear before the
#    EIP can be released and before the public subnet can be deleted)
# ---------------------------------------------------------------------------
echo "==> Deleting NAT gateway: $NAT_ID"
NAT_STATE=$(aws ec2 describe-nat-gateways --nat-gateway-ids "$NAT_ID" \
  --query 'NatGateways[0].State' --output text 2>/dev/null || echo "not-found")

if [[ "$NAT_STATE" == "available" ]]; then
  aws ec2 delete-nat-gateway --nat-gateway-id "$NAT_ID" >/dev/null
fi

# No "nat-gateway-deleted" waiter on this CLI build - poll describe-nat-gateways instead.
echo "    ...waiting for NAT gateway to finish deleting"
while true; do
  NAT_STATE=$(aws ec2 describe-nat-gateways --nat-gateway-ids "$NAT_ID" \
    --query 'NatGateways[0].State' --output text 2>/dev/null || echo "deleted")
  if [[ "$NAT_STATE" == "deleted" || "$NAT_STATE" == "None" || "$NAT_STATE" == "not-found" ]]; then
    break
  fi
  echo "        state: $NAT_STATE ...still waiting"
  sleep 10
done

echo "==> Releasing Elastic IP: $EIP_ALLOC"
aws ec2 release-address --allocation-id "$EIP_ALLOC"

# ---------------------------------------------------------------------------
# 3. Security groups
#    DB_SG holds the rules that reference WEB_SG as a source, so delete it
#    first - that clears the reference and lets WEB_SG delete cleanly.
# ---------------------------------------------------------------------------
echo "==> Deleting security groups: $DB_SG $WEB_SG"
aws ec2 delete-security-group --group-id "$DB_SG"
aws ec2 delete-security-group --group-id "$WEB_SG"

# ---------------------------------------------------------------------------
# 4. Subnets
#    Deleting a subnet automatically removes its route table association,
#    so this must happen before the route tables are deleted.
# ---------------------------------------------------------------------------
echo "==> Deleting subnets: $PUB_A $PUB_B $PRIV_A $PRIV_B"
aws ec2 delete-subnet --subnet-id "$PUB_A"
aws ec2 delete-subnet --subnet-id "$PUB_B"
aws ec2 delete-subnet --subnet-id "$PRIV_A"
aws ec2 delete-subnet --subnet-id "$PRIV_B"

# ---------------------------------------------------------------------------
# 5. Route tables (now unassociated, safe to delete)
# ---------------------------------------------------------------------------
echo "==> Deleting route tables: $PUB_RT $PRIV_RT"
aws ec2 delete-route-table --route-table-id "$PUB_RT"
aws ec2 delete-route-table --route-table-id "$PRIV_RT"

# ---------------------------------------------------------------------------
# 6. Internet gateway
# ---------------------------------------------------------------------------
echo "==> Detaching and deleting Internet Gateway: $IGW_ID"
aws ec2 detach-internet-gateway --internet-gateway-id "$IGW_ID" --vpc-id "$VPC_ID"
aws ec2 delete-internet-gateway --internet-gateway-id "$IGW_ID"

# ---------------------------------------------------------------------------
# 7. VPC itself (only succeeds once everything above is gone)
# ---------------------------------------------------------------------------
echo "==> Deleting VPC: $VPC_ID"
aws ec2 delete-vpc --vpc-id "$VPC_ID"

echo "==> Torn down."
```
<img width="871" height="213" alt="image" src="https://github.com/user-attachments/assets/5b751516-c20f-4f3f-b5d2-b946b93d6f2e" />

Script worked

## Reflection

### 1. Console vs. script at scale (3 regions × 4 envs = 12 stacks)
Script. Console = not repeatable, not diffable, too slow at scale. Script still lacks a dependency graph/state — at this scale you'd actually want Terraform, but between just these two, script wins.

### 2. Half-failed script → orphaned resources
IDs only exist as shell variables until the final write to `cli-ids.env`. Crash mid-run = resources created but never recorded — orphaned, still billing, invisible to any tooling. This is why IaC tools write state incrementally, after each resource, not at the end.

### 3. Destroy dependency order
- Instances → before subnets/SGs (ENIs block deletion)
- NAT gateway deleted → before EIP release and before public subnet deletion
- `DB_SG` (references `WEB_SG`) deleted → before `WEB_SG`
- Subnets → before route tables (subnet delete clears the association)
- IGW detached → before deleted
- VPC → last

Terraform infers this graph from resource references in config and reverses the topological sort for destroy. I had to know AWS's constraints and hardcode the order manually.

## Task 4: Remove everything, in the right order

<img width="516" height="171" alt="image" src="https://github.com/user-attachments/assets/a3799a02-c718-48e1-82f4-daf347a02b78" />
