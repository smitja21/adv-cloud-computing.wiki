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
