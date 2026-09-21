# Lab 10.1: Deploy a Pod on Kubernetes

## Task 1: Confirm your Learner Lab credentials are active

<img width="779" height="137" alt="image" src="https://github.com/user-attachments/assets/dfc6c8e6-9265-4eaf-b782-21818d2cd0fb" />

## Task 2: Write a Terraform configuration for one instance

<img width="726" height="453" alt="image" src="https://github.com/user-attachments/assets/1da559ed-7b02-4272-8369-e76b9b0e4b65" />

<img width="942" height="309" alt="image" src="https://github.com/user-attachments/assets/bac8be0d-bfce-4eda-aca1-4b70689f148b" />

main.tf

```
data "aws_ssm_parameter" "ubuntu_ami" {
  name = "/aws/service/canonical/ubuntu/server/22.04/stable/current/amd64/hvm/ebs-gp2/ami-id"
}

data "aws_vpc" "default" {
  default = true
}

data "aws_subnets" "default" {
  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.default.id]
  }
}

resource "aws_key_pair" "k8s" {
  key_name   = "smitja21-k8s-key"
  public_key = file("k8s-key.pub")
}

resource "aws_security_group" "k8s" {
  name   = "smitja21-k8s-sg"
  vpc_id = data.aws_vpc.default.id

  ingress {
    description = "SSH"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description = "Kubernetes NodePort range"
    from_port   = 30000
    to_port     = 32767
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_instance" "k8s_node" {
  ami           = data.aws_ssm_parameter.ubuntu_ami.value
  instance_type = "t3.medium"
  subnet_id     = data.aws_subnets.default.ids[0]
  key_name      = aws_key_pair.k8s.key_name

  vpc_security_group_ids = [aws_security_group.k8s.id]

  root_block_device {
    volume_size = 20
  }

  tags = {
    Name = "smitja21-k8s-node"
  }
}

output "node_public_ip" {
  value = aws_instance.k8s_node.public_ip
}

output "node_private_ip" {
  value = aws_instance.k8s_node.private_ip
}
```

<img width="951" height="469" alt="image" src="https://github.com/user-attachments/assets/09945dc6-3b4e-4b9a-bcd1-5d41676f1abf" />

## Task 3: Apply and connect

<img width="630" height="310" alt="image" src="https://github.com/user-attachments/assets/2cf4464d-8d70-436c-9b69-5ad9a1519e91" />

<img width="942" height="383" alt="image" src="https://github.com/user-attachments/assets/bc0a2247-5c79-421d-8545-e645e07e925a" />

```
Outputs:

node_private_ip = "172.31.95.235"
node_public_ip = "44.206.225.166"
```

<img width="538" height="453" alt="image" src="https://github.com/user-attachments/assets/53072d39-dfe1-4e4c-aa12-a491305ab1ca" />

## Task 4: Install Docker

<img width="436" height="267" alt="image" src="https://github.com/user-attachments/assets/b6f91329-8749-4eb0-8d93-d27a1fdaa417" />

## Task 5: Install MicroK8s

<img width="631" height="202" alt="image" src="https://github.com/user-attachments/assets/30f360ef-e15a-49ce-801d-742063160682" />

<img width="517" height="63" alt="image" src="https://github.com/user-attachments/assets/358e3493-d91f-4602-bf37-f26c84b7e0e0" />

## Task 6: Write a pod manifest

<img width="745" height="144" alt="image" src="https://github.com/user-attachments/assets/7ae702c8-daf2-4f57-aeed-6ac5bc713e87" />

## Task 7: Deploy it

<img width="513" height="96" alt="image" src="https://github.com/user-attachments/assets/288473dc-f679-4d6a-bc17-79457c89624b" />

