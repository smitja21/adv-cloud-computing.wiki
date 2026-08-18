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

