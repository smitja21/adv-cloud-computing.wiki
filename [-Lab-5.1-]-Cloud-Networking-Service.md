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



