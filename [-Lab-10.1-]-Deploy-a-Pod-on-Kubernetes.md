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

## Task 8: Inspect and log it

<img width="928" height="829" alt="image" src="https://github.com/user-attachments/assets/3dc779d8-09b8-4b2c-804e-a4355af43de2" />

<img width="468" height="786" alt="image" src="https://github.com/user-attachments/assets/2f5e4938-164d-4e57-bc35-03561191818b" />

## Task 9: Remove the pod

<img width="544" height="53" alt="image" src="https://github.com/user-attachments/assets/510a7fd7-5a2a-47cf-b3d8-e862318b2548" />

## Task 10: Write the Flask application

<img width="386" height="56" alt="image" src="https://github.com/user-attachments/assets/6270bf92-9684-436d-b2c6-79926837a128" />

<img width="623" height="226" alt="image" src="https://github.com/user-attachments/assets/1d0278ce-3618-46c9-af69-b23a4c68f2f3" />

<img width="774" height="63" alt="image" src="https://github.com/user-attachments/assets/a5be18c8-0b7a-4aae-9c05-e5304ee5df1b" />

## Task 11: Write the Dockerfile and build the image

<img width="774" height="290" alt="image" src="https://github.com/user-attachments/assets/e187f31b-2e19-4da9-b887-e4b811c2583f" />

<img width="968" height="475" alt="image" src="https://github.com/user-attachments/assets/ff5e2d64-b52e-4764-8c11-9c7b4eb16bcc" />

## Task 12: Give MicroK8s access to your image, via its built-in registry

<img width="1082" height="607" alt="image" src="https://github.com/user-attachments/assets/96eef664-a7ba-476f-a271-87f2f1a4d25c" />

## Task 13: Write the Deployment manifest

<img width="802" height="335" alt="image" src="https://github.com/user-attachments/assets/732277c3-604d-4c45-9358-1479799bf37a" />

## Task 14: Write the Service manifest

<img width="682" height="259" alt="image" src="https://github.com/user-attachments/assets/dd9c766a-d71f-4ce6-840d-a3054f27ac1f" />

## Task 15: Apply both manifests and verify

<img width="747" height="170" alt="image" src="https://github.com/user-attachments/assets/40e02daf-6c6b-4a5d-8518-c5b3182a3a47" />

## Task 16: Access the app from outside

<img width="1080" height="2424" alt="image" src="https://github.com/user-attachments/assets/1e75c686-cd5b-4880-9847-22419994c0c2" />

## Task 17: Scale the deployment

<img width="799" height="121" alt="image" src="https://github.com/user-attachments/assets/1644bd9e-741e-4f64-a6e1-79377be47d68" />

## Task 18: Remove the Kubernetes resources

<img width="868" height="233" alt="image" src="https://github.com/user-attachments/assets/9fd1e16d-3831-41d5-9ada-27cb6ee7996d" />

## Task 19: Destroy the AWS node
<img width="959" height="598" alt="image" src="https://github.com/user-attachments/assets/0523c2f7-4689-4d8e-9d2d-371c5022c631" />

<img width="538" height="283" alt="image" src="https://github.com/user-attachments/assets/32292f12-58c7-4e73-b670-1536da3f8d19" />

## Reflection

### 1. Why did the bare Pod from Part 3 need no Service to be reachable via logs/describe, while the Deployment in Part 4 needed one to be reachable over HTTP?

The Pod could be accessed directly with `logs` and `describe`. The Deployment needed a Service to expose the application over HTTP.

### 2. Explain, in your own words, why `docker build` alone was not enough to get your image running under MicroK8s.

`docker build` only created the image. MicroK8s needed the image in its registry so Kubernetes could pull and run it.

### 3. What specifically would break if `selector.matchLabels` in `deployment.yml` and `selector` in `service.yml` used two different label values?

The Service would not find the Pods, so HTTP traffic would not reach the application.

### 4. Contrast how Lab 8.1’s Swarm stack scaled replicas with how Part 4 of this lab did. What has to stay the same in each case for scaling to work without breaking anything else?

Swarm scaled replicas through the stack/service configuration. Kubernetes scaled replicas through the Deployment. The Service and Pod selectors/labels must match so traffic reaches the correct replicas.
