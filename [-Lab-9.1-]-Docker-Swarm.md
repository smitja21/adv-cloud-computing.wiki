# Lab 9.1: Docker Swarm

## Task 1: Prepare your AWS environment

<img width="1911" height="715" alt="image" src="https://github.com/user-attachments/assets/b479e66f-a07c-47e3-bc49-840ca40ae083" />

I created a mgmt server to do the lab from

<img width="907" height="695" alt="image" src="https://github.com/user-attachments/assets/9e3de419-cace-4161-b0b5-6441eeeb0ae3" />

SSH'd in

Ran the following to install AWS CLI

```
sudo apt update
sudo apt install -y unzip curl
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip -q awscliv2.zip
sudo ./aws/install
aws --version
```

I then put my credentials in:
`~/.aws/credentials`

<img width="832" height="152" alt="image" src="https://github.com/user-attachments/assets/c741ad2c-b1b0-4ceb-8a0f-4600121be3f1" />

It worked!

## Task 2: Prepare Terraform

Then I installed Teraform with the following:

```
sudo apt install -y gnupg software-properties-common
wget -O- https://apt.releases.hashicorp.com/gpg | \
  sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] \
https://apt.releases.hashicorp.com noble main" | \
  sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update
sudo apt install -y terraform
terraform -version
```

<img width="479" height="83" alt="image" src="https://github.com/user-attachments/assets/2acfa9a6-64ad-4a83-abd2-c764f607b049" />

Terraform is now installed

## Task 3: Create your Terraform project

<img width="541" height="66" alt="image" src="https://github.com/user-attachments/assets/45cb4416-ed84-44d4-8ec6-8ce1d2cf9260" />

## Task 4: Generate and register an SSH key pair

<img width="704" height="400" alt="image" src="https://github.com/user-attachments/assets/5a4f78a6-8f67-42ba-b791-a88c5afe68ef" />

## Task 5: Configure the AWS provider

<img width="928" height="314" alt="image" src="https://github.com/user-attachments/assets/795a6fff-0ae4-4851-b31a-080a19301b11" />

## Task 6: Look up a current Ubuntu AMI and your default network, instead of
hardcoding IDs

<img width="926" height="406" alt="image" src="https://github.com/user-attachments/assets/f5bce996-4061-4dce-a845-813662096df0" />

## Task 7: Import your key pair and create a security group

```
ubuntu@ip-172-31-27-183:~/terraform-swarm$ cat main.tf
data "aws_ssm_parameter" "ubuntu_ami" {
  name = "/aws/service/canonical/ubuntu/server/22.04/stable/current/amd64/hvm/ebs-gp2/ami-id"
}

data "aws_vpc" "default" {
  default = true
}

data "aws_subnet" "selected" {
  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.default.id]
  }

  filter {
    name   = "availability-zone"
    values = ["us-east-1a"]
  }
}

resource "aws_key_pair" "swarm" {
  key_name   = "smitja21-swarm-key"
  public_key = file("swarm-key.pub")
}

resource "aws_security_group" "swarm" {
  name   = "smitja21-swarm-sg"
  vpc_id = data.aws_vpc.default.id

  ingress {
    description = "SSH"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description = "Swarm-published web app"
    from_port   = 8000
    to_port     = 8000
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  # Swarm cluster management -- only between nodes in this same security group
  ingress {
    from_port = 2377
    to_port   = 2377
    protocol  = "tcp"
    self      = true
  }

  ingress {
    from_port = 7946
    to_port   = 7946
    protocol  = "tcp"
    self      = true
  }

  ingress {
    from_port = 7946
    to_port   = 7946
    protocol  = "udp"
    self      = true
  }

  ingress {
    from_port = 4789
    to_port   = 4789
    protocol  = "udp"
    self      = true
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

## Task 8: Define the three instances

I then appended

```
resource "aws_instance" "manager" {
  ami                    = data.aws_ssm_parameter.ubuntu_ami.value
  instance_type          = "t3.micro"
  subnet_id              = data.aws_subnet.selected.id
  key_name               = aws_key_pair.swarm.key_name
  vpc_security_group_ids = [aws_security_group.swarm.id]

  tags = {
    Name = "smitja21-swarm-mgr"
  }
}

resource "aws_instance" "worker1" {
  ami                    = data.aws_ssm_parameter.ubuntu_ami.value
  instance_type          = "t3.micro"
  subnet_id              = data.aws_subnet.selected.id
  key_name               = aws_key_pair.swarm.key_name
  vpc_security_group_ids = [aws_security_group.swarm.id]

  tags = {
    Name = "smitja21-swarm-w1"
  }
}

resource "aws_instance" "worker2" {
  ami                    = data.aws_ssm_parameter.ubuntu_ami.value
  instance_type          = "t3.micro"
  subnet_id              = data.aws_subnet.selected.id
  key_name               = aws_key_pair.swarm.key_name
  vpc_security_group_ids = [aws_security_group.swarm.id]

  tags = {
    Name = "smitja21-swarm-w2"
  }
}

output "manager_public_ip" {
  value = aws_instance.manager.public_ip
}

output "manager_private_ip" {
  value = aws_instance.manager.private_ip
}

output "worker_public_ips" {
  value = [
    aws_instance.worker1.public_ip,
    aws_instance.worker2.public_ip
  ]
}
```
## Task 9: Apply

```
ubuntu@ip-172-31-27-183:~/terraform-swarm$ terraform init
Initializing the backend...

Initializing provider plugins...
- Finding hashicorp/aws versions matching "~> 5.0"...
- Installing hashicorp/aws v5.100.0...
- Installed hashicorp/aws v5.100.0 (signed by HashiCorp)

Terraform has created a lock file .terraform.lock.hcl to record the provider
selections it made above. Include this file in your version control repository
so that Terraform can guarantee to make the same selections by default when
you run "terraform init" in the future.

Terraform has been successfully initialized!

You may now begin working with Terraform. Try running "terraform plan" to see
any changes that are required for your infrastructure. All Terraform commands
should now work.

If you ever set or change modules or backend configuration for Terraform,
rerun this command to reinitialize your working directory. If you forget, other
commands will detect it and remind you to do so if necessary.
ubuntu@ip-172-31-27-183:~/terraform-swarm$ terraform plan
data.aws_ssm_parameter.ubuntu_ami: Reading...
data.aws_vpc.default: Reading...
data.aws_ssm_parameter.ubuntu_ami: Read complete after 0s [id=/aws/service/canonical/ubuntu/server/22.04/stable/current/amd64/hvm/ebs-gp2/ami-id]
data.aws_vpc.default: Read complete after 0s [id=vpc-05d5b4da56db2b790]
data.aws_subnet.selected: Reading...
data.aws_subnet.selected: Read complete after 1s [id=subnet-042fb1f9951e480b4]

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated
with the following symbols:
  + create

Terraform will perform the following actions:

  # aws_instance.manager will be created
  + resource "aws_instance" "manager" {
      + ami                                  = (sensitive value)
      + arn                                  = (known after apply)
      + associate_public_ip_address          = (known after apply)
      + availability_zone                    = (known after apply)
      + cpu_core_count                       = (known after apply)
      + cpu_threads_per_core                 = (known after apply)
      + disable_api_stop                     = (known after apply)
      + disable_api_termination              = (known after apply)
      + ebs_optimized                        = (known after apply)
      + enable_primary_ipv6                  = (known after apply)
      + get_password_data                    = false
      + host_id                              = (known after apply)
      + host_resource_group_arn              = (known after apply)
      + iam_instance_profile                 = (known after apply)
      + id                                   = (known after apply)
      + instance_initiated_shutdown_behavior = (known after apply)
      + instance_lifecycle                   = (known after apply)
      + instance_state                       = (known after apply)
      + instance_type                        = "t3.micro"
      + ipv6_address_count                   = (known after apply)
      + ipv6_addresses                       = (known after apply)
      + key_name                             = "smitja21-swarm-key"
      + monitoring                           = (known after apply)
      + outpost_arn                          = (known after apply)
      + password_data                        = (known after apply)
      + placement_group                      = (known after apply)
      + placement_partition_number           = (known after apply)
      + primary_network_interface_id         = (known after apply)
      + private_dns                          = (known after apply)
      + private_ip                           = (known after apply)
      + public_dns                           = (known after apply)
      + public_ip                            = (known after apply)
      + secondary_private_ips                = (known after apply)
      + security_groups                      = (known after apply)
      + source_dest_check                    = true
      + spot_instance_request_id             = (known after apply)
      + subnet_id                            = "subnet-042fb1f9951e480b4"
      + tags                                 = {
          + "Name" = "smitja21-swarm-mgr"
        }
      + tags_all                             = {
          + "Name" = "smitja21-swarm-mgr"
        }
      + tenancy                              = (known after apply)
      + user_data                            = (known after apply)
      + user_data_base64                     = (known after apply)
      + user_data_replace_on_change          = false
      + vpc_security_group_ids               = (known after apply)

      + capacity_reservation_specification (known after apply)

      + cpu_options (known after apply)

      + ebs_block_device (known after apply)

      + enclave_options (known after apply)

      + ephemeral_block_device (known after apply)

      + instance_market_options (known after apply)

      + maintenance_options (known after apply)

      + metadata_options (known after apply)

      + network_interface (known after apply)

      + private_dns_name_options (known after apply)

      + root_block_device (known after apply)
    }

  # aws_instance.worker1 will be created
  + resource "aws_instance" "worker1" {
      + ami                                  = (sensitive value)
      + arn                                  = (known after apply)
      + associate_public_ip_address          = (known after apply)
      + availability_zone                    = (known after apply)
      + cpu_core_count                       = (known after apply)
      + cpu_threads_per_core                 = (known after apply)
      + disable_api_stop                     = (known after apply)
      + disable_api_termination              = (known after apply)
      + ebs_optimized                        = (known after apply)
      + enable_primary_ipv6                  = (known after apply)
      + get_password_data                    = false
      + host_id                              = (known after apply)
      + host_resource_group_arn              = (known after apply)
      + iam_instance_profile                 = (known after apply)
      + id                                   = (known after apply)
      + instance_initiated_shutdown_behavior = (known after apply)
      + instance_lifecycle                   = (known after apply)
      + instance_state                       = (known after apply)
      + instance_type                        = "t3.micro"
      + ipv6_address_count                   = (known after apply)
      + ipv6_addresses                       = (known after apply)
      + key_name                             = "smitja21-swarm-key"
      + monitoring                           = (known after apply)
      + outpost_arn                          = (known after apply)
      + password_data                        = (known after apply)
      + placement_group                      = (known after apply)
      + placement_partition_number           = (known after apply)
      + primary_network_interface_id         = (known after apply)
      + private_dns                          = (known after apply)
      + private_ip                           = (known after apply)
      + public_dns                           = (known after apply)
      + public_ip                            = (known after apply)
      + secondary_private_ips                = (known after apply)
      + security_groups                      = (known after apply)
      + source_dest_check                    = true
      + spot_instance_request_id             = (known after apply)
      + subnet_id                            = "subnet-042fb1f9951e480b4"
      + tags                                 = {
          + "Name" = "smitja21-swarm-w1"
        }
      + tags_all                             = {
          + "Name" = "smitja21-swarm-w1"
        }
      + tenancy                              = (known after apply)
      + user_data                            = (known after apply)
      + user_data_base64                     = (known after apply)
      + user_data_replace_on_change          = false
      + vpc_security_group_ids               = (known after apply)

      + capacity_reservation_specification (known after apply)

      + cpu_options (known after apply)

      + ebs_block_device (known after apply)

      + enclave_options (known after apply)

      + ephemeral_block_device (known after apply)

      + instance_market_options (known after apply)

      + maintenance_options (known after apply)

      + metadata_options (known after apply)

      + network_interface (known after apply)

      + private_dns_name_options (known after apply)

      + root_block_device (known after apply)
    }

  # aws_instance.worker2 will be created
  + resource "aws_instance" "worker2" {
      + ami                                  = (sensitive value)
      + arn                                  = (known after apply)
      + associate_public_ip_address          = (known after apply)
      + availability_zone                    = (known after apply)
      + cpu_core_count                       = (known after apply)
      + cpu_threads_per_core                 = (known after apply)
      + disable_api_stop                     = (known after apply)
      + disable_api_termination              = (known after apply)
      + ebs_optimized                        = (known after apply)
      + enable_primary_ipv6                  = (known after apply)
      + get_password_data                    = false
      + host_id                              = (known after apply)
      + host_resource_group_arn              = (known after apply)
      + iam_instance_profile                 = (known after apply)
      + id                                   = (known after apply)
      + instance_initiated_shutdown_behavior = (known after apply)
      + instance_lifecycle                   = (known after apply)
      + instance_state                       = (known after apply)
      + instance_type                        = "t3.micro"
      + ipv6_address_count                   = (known after apply)
      + ipv6_addresses                       = (known after apply)
      + key_name                             = "smitja21-swarm-key"
      + monitoring                           = (known after apply)
      + outpost_arn                          = (known after apply)
      + password_data                        = (known after apply)
      + placement_group                      = (known after apply)
      + placement_partition_number           = (known after apply)
      + primary_network_interface_id         = (known after apply)
      + private_dns                          = (known after apply)
      + private_ip                           = (known after apply)
      + public_dns                           = (known after apply)
      + public_ip                            = (known after apply)
      + secondary_private_ips                = (known after apply)
      + security_groups                      = (known after apply)
      + source_dest_check                    = true
      + spot_instance_request_id             = (known after apply)
      + subnet_id                            = "subnet-042fb1f9951e480b4"
      + tags                                 = {
          + "Name" = "smitja21-swarm-w2"
        }
      + tags_all                             = {
          + "Name" = "smitja21-swarm-w2"
        }
      + tenancy                              = (known after apply)
      + user_data                            = (known after apply)
      + user_data_base64                     = (known after apply)
      + user_data_replace_on_change          = false
      + vpc_security_group_ids               = (known after apply)

      + capacity_reservation_specification (known after apply)

      + cpu_options (known after apply)

      + ebs_block_device (known after apply)

      + enclave_options (known after apply)

      + ephemeral_block_device (known after apply)

      + instance_market_options (known after apply)

      + maintenance_options (known after apply)

      + metadata_options (known after apply)

      + network_interface (known after apply)

      + private_dns_name_options (known after apply)

      + root_block_device (known after apply)
    }

  # aws_key_pair.swarm will be created
  + resource "aws_key_pair" "swarm" {
      + arn             = (known after apply)
      + fingerprint     = (known after apply)
      + id              = (known after apply)
      + key_name        = "smitja21-swarm-key"
      + key_name_prefix = (known after apply)
      + key_pair_id     = (known after apply)
      + key_type        = (known after apply)
      + public_key      = "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQDhlacEb1ta1V9vZSQcF0dxTnXw0n8doOWcH3dJzHeq9hm6M1lTN8nci/jViXS8pYn3jLJSWErTOyIG579qq7Y6UBPyfycCDKFlstcKqdT/yviXDnLosoQ0FLK0mbZ9KOwI1q1u/TLIH1+P0ZpiUmG5PgJfCcDkNj310An0QzQ1V0B3yWwOoHrE1Ihsry6BX6s70krqpPMm9h8PqG4LfEZaJ+mUluOL2Xl6OhoUrbZrrnM6Egg3Y56bXE9yTwY3Un0IkcYTct3AqbeT/qKEDq1enwbh9JB5O7XVYGC/qSWd6pe2zRobJB9rR0ZKbMTLLvGgvre7ByU3NsQyEIjbEWA/XvKS8Ri2izxUtOW7DXOcS5xvchzXVmnOm7wTl2u0DzXedpo0hJLgTJtncKCWiC9okclhblxAXHBXT6iEAltIYKv4nIN4EY6ZK0TKYhHMDe3KCzw2xIwE3hfxgMvddiimpFDdf8JCpMVRjVtP3tAK16fLOJcqA5q7L3i1/Cqtfe8= ubuntu@ip-172-31-27-183"
      + tags_all        = (known after apply)
    }

  # aws_security_group.swarm will be created
  + resource "aws_security_group" "swarm" {
      + arn                    = (known after apply)
      + description            = "Managed by Terraform"
      + egress                 = [
          + {
              + cidr_blocks      = [
                  + "0.0.0.0/0",
                ]
              + from_port        = 0
              + ipv6_cidr_blocks = []
              + prefix_list_ids  = []
              + protocol         = "-1"
              + security_groups  = []
              + self             = false
              + to_port          = 0
                # (1 unchanged attribute hidden)
            },
        ]
      + id                     = (known after apply)
      + ingress                = [
          + {
              + cidr_blocks      = [
                  + "0.0.0.0/0",
                ]
              + description      = "SSH"
              + from_port        = 22
              + ipv6_cidr_blocks = []
              + prefix_list_ids  = []
              + protocol         = "tcp"
              + security_groups  = []
              + self             = false
              + to_port          = 22
            },
          + {
              + cidr_blocks      = [
                  + "0.0.0.0/0",
                ]
              + description      = "Swarm-published web app"
              + from_port        = 8000
              + ipv6_cidr_blocks = []
              + prefix_list_ids  = []
              + protocol         = "tcp"
              + security_groups  = []
              + self             = false
              + to_port          = 8000
            },
          + {
              + cidr_blocks      = []
              + from_port        = 2377
              + ipv6_cidr_blocks = []
              + prefix_list_ids  = []
              + protocol         = "tcp"
              + security_groups  = []
              + self             = true
              + to_port          = 2377
                # (1 unchanged attribute hidden)
            },
          + {
              + cidr_blocks      = []
              + from_port        = 4789
              + ipv6_cidr_blocks = []
              + prefix_list_ids  = []
              + protocol         = "udp"
              + security_groups  = []
              + self             = true
              + to_port          = 4789
                # (1 unchanged attribute hidden)
            },
          + {
              + cidr_blocks      = []
              + from_port        = 7946
              + ipv6_cidr_blocks = []
              + prefix_list_ids  = []
              + protocol         = "tcp"
              + security_groups  = []
              + self             = true
              + to_port          = 7946
                # (1 unchanged attribute hidden)
            },
          + {
              + cidr_blocks      = []
              + from_port        = 7946
              + ipv6_cidr_blocks = []
              + prefix_list_ids  = []
              + protocol         = "udp"
              + security_groups  = []
              + self             = true
              + to_port          = 7946
                # (1 unchanged attribute hidden)
            },
        ]
      + name                   = "smitja21-swarm-sg"
      + name_prefix            = (known after apply)
      + owner_id               = (known after apply)
      + revoke_rules_on_delete = false
      + tags_all               = (known after apply)
      + vpc_id                 = "vpc-05d5b4da56db2b790"
    }

Plan: 5 to add, 0 to change, 0 to destroy.

Changes to Outputs:
  + manager_private_ip = (known after apply)
  + manager_public_ip  = (known after apply)
  + worker_public_ips  = [
      + (known after apply),
      + (known after apply),
    ]

──────────────────────────────────────────────────────────────────────────────────────────────────────────────────

Note: You didn't use the -out option to save this plan, so Terraform can't guarantee to take exactly these actions
if you run "terraform apply" now.
ubuntu@ip-172-31-27-183:~/terraform-swarm$ terraform apply
data.aws_vpc.default: Reading...
data.aws_ssm_parameter.ubuntu_ami: Reading...
data.aws_ssm_parameter.ubuntu_ami: Read complete after 0s [id=/aws/service/canonical/ubuntu/server/22.04/stable/current/amd64/hvm/ebs-gp2/ami-id]
data.aws_vpc.default: Read complete after 0s [id=vpc-05d5b4da56db2b790]
data.aws_subnet.selected: Reading...
data.aws_subnet.selected: Read complete after 0s [id=subnet-042fb1f9951e480b4]

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated
with the following symbols:
  + create

Terraform will perform the following actions:

  # aws_instance.manager will be created
  + resource "aws_instance" "manager" {
      + ami                                  = (sensitive value)
      + arn                                  = (known after apply)
      + associate_public_ip_address          = (known after apply)
      + availability_zone                    = (known after apply)
      + cpu_core_count                       = (known after apply)
      + cpu_threads_per_core                 = (known after apply)
      + disable_api_stop                     = (known after apply)
      + disable_api_termination              = (known after apply)
      + ebs_optimized                        = (known after apply)
      + enable_primary_ipv6                  = (known after apply)
      + get_password_data                    = false
      + host_id                              = (known after apply)
      + host_resource_group_arn              = (known after apply)
      + iam_instance_profile                 = (known after apply)
      + id                                   = (known after apply)
      + instance_initiated_shutdown_behavior = (known after apply)
      + instance_lifecycle                   = (known after apply)
      + instance_state                       = (known after apply)
      + instance_type                        = "t3.micro"
      + ipv6_address_count                   = (known after apply)
      + ipv6_addresses                       = (known after apply)
      + key_name                             = "smitja21-swarm-key"
      + monitoring                           = (known after apply)
      + outpost_arn                          = (known after apply)
      + password_data                        = (known after apply)
      + placement_group                      = (known after apply)
      + placement_partition_number           = (known after apply)
      + primary_network_interface_id         = (known after apply)
      + private_dns                          = (known after apply)
      + private_ip                           = (known after apply)
      + public_dns                           = (known after apply)
      + public_ip                            = (known after apply)
      + secondary_private_ips                = (known after apply)
      + security_groups                      = (known after apply)
      + source_dest_check                    = true
      + spot_instance_request_id             = (known after apply)
      + subnet_id                            = "subnet-042fb1f9951e480b4"
      + tags                                 = {
          + "Name" = "smitja21-swarm-mgr"
        }
      + tags_all                             = {
          + "Name" = "smitja21-swarm-mgr"
        }
      + tenancy                              = (known after apply)
      + user_data                            = (known after apply)
      + user_data_base64                     = (known after apply)
      + user_data_replace_on_change          = false
      + vpc_security_group_ids               = (known after apply)

      + capacity_reservation_specification (known after apply)

      + cpu_options (known after apply)

      + ebs_block_device (known after apply)

      + enclave_options (known after apply)

      + ephemeral_block_device (known after apply)

      + instance_market_options (known after apply)

      + maintenance_options (known after apply)

      + metadata_options (known after apply)

      + network_interface (known after apply)

      + private_dns_name_options (known after apply)

      + root_block_device (known after apply)
    }

  # aws_instance.worker1 will be created
  + resource "aws_instance" "worker1" {
      + ami                                  = (sensitive value)
      + arn                                  = (known after apply)
      + associate_public_ip_address          = (known after apply)
      + availability_zone                    = (known after apply)
      + cpu_core_count                       = (known after apply)
      + cpu_threads_per_core                 = (known after apply)
      + disable_api_stop                     = (known after apply)
      + disable_api_termination              = (known after apply)
      + ebs_optimized                        = (known after apply)
      + enable_primary_ipv6                  = (known after apply)
      + get_password_data                    = false
      + host_id                              = (known after apply)
      + host_resource_group_arn              = (known after apply)
      + iam_instance_profile                 = (known after apply)
      + id                                   = (known after apply)
      + instance_initiated_shutdown_behavior = (known after apply)
      + instance_lifecycle                   = (known after apply)
      + instance_state                       = (known after apply)
      + instance_type                        = "t3.micro"
      + ipv6_address_count                   = (known after apply)
      + ipv6_addresses                       = (known after apply)
      + key_name                             = "smitja21-swarm-key"
      + monitoring                           = (known after apply)
      + outpost_arn                          = (known after apply)
      + password_data                        = (known after apply)
      + placement_group                      = (known after apply)
      + placement_partition_number           = (known after apply)
      + primary_network_interface_id         = (known after apply)
      + private_dns                          = (known after apply)
      + private_ip                           = (known after apply)
      + public_dns                           = (known after apply)
      + public_ip                            = (known after apply)
      + secondary_private_ips                = (known after apply)
      + security_groups                      = (known after apply)
      + source_dest_check                    = true
      + spot_instance_request_id             = (known after apply)
      + subnet_id                            = "subnet-042fb1f9951e480b4"
      + tags                                 = {
          + "Name" = "smitja21-swarm-w1"
        }
      + tags_all                             = {
          + "Name" = "smitja21-swarm-w1"
        }
      + tenancy                              = (known after apply)
      + user_data                            = (known after apply)
      + user_data_base64                     = (known after apply)
      + user_data_replace_on_change          = false
      + vpc_security_group_ids               = (known after apply)

      + capacity_reservation_specification (known after apply)

      + cpu_options (known after apply)

      + ebs_block_device (known after apply)

      + enclave_options (known after apply)

      + ephemeral_block_device (known after apply)

      + instance_market_options (known after apply)

      + maintenance_options (known after apply)

      + metadata_options (known after apply)

      + network_interface (known after apply)

      + private_dns_name_options (known after apply)

      + root_block_device (known after apply)
    }

  # aws_instance.worker2 will be created
  + resource "aws_instance" "worker2" {
      + ami                                  = (sensitive value)
      + arn                                  = (known after apply)
      + associate_public_ip_address          = (known after apply)
      + availability_zone                    = (known after apply)
      + cpu_core_count                       = (known after apply)
      + cpu_threads_per_core                 = (known after apply)
      + disable_api_stop                     = (known after apply)
      + disable_api_termination              = (known after apply)
      + ebs_optimized                        = (known after apply)
      + enable_primary_ipv6                  = (known after apply)
      + get_password_data                    = false
      + host_id                              = (known after apply)
      + host_resource_group_arn              = (known after apply)
      + iam_instance_profile                 = (known after apply)
      + id                                   = (known after apply)
      + instance_initiated_shutdown_behavior = (known after apply)
      + instance_lifecycle                   = (known after apply)
      + instance_state                       = (known after apply)
      + instance_type                        = "t3.micro"
      + ipv6_address_count                   = (known after apply)
      + ipv6_addresses                       = (known after apply)
      + key_name                             = "smitja21-swarm-key"
      + monitoring                           = (known after apply)
      + outpost_arn                          = (known after apply)
      + password_data                        = (known after apply)
      + placement_group                      = (known after apply)
      + placement_partition_number           = (known after apply)
      + primary_network_interface_id         = (known after apply)
      + private_dns                          = (known after apply)
      + private_ip                           = (known after apply)
      + public_dns                           = (known after apply)
      + public_ip                            = (known after apply)
      + secondary_private_ips                = (known after apply)
      + security_groups                      = (known after apply)
      + source_dest_check                    = true
      + spot_instance_request_id             = (known after apply)
      + subnet_id                            = "subnet-042fb1f9951e480b4"
      + tags                                 = {
          + "Name" = "smitja21-swarm-w2"
        }
      + tags_all                             = {
          + "Name" = "smitja21-swarm-w2"
        }
      + tenancy                              = (known after apply)
      + user_data                            = (known after apply)
      + user_data_base64                     = (known after apply)
      + user_data_replace_on_change          = false
      + vpc_security_group_ids               = (known after apply)

      + capacity_reservation_specification (known after apply)

      + cpu_options (known after apply)

      + ebs_block_device (known after apply)

      + enclave_options (known after apply)

      + ephemeral_block_device (known after apply)

      + instance_market_options (known after apply)

      + maintenance_options (known after apply)

      + metadata_options (known after apply)

      + network_interface (known after apply)

      + private_dns_name_options (known after apply)

      + root_block_device (known after apply)
    }

  # aws_key_pair.swarm will be created
  + resource "aws_key_pair" "swarm" {
      + arn             = (known after apply)
      + fingerprint     = (known after apply)
      + id              = (known after apply)
      + key_name        = "smitja21-swarm-key"
      + key_name_prefix = (known after apply)
      + key_pair_id     = (known after apply)
      + key_type        = (known after apply)
      + public_key      = "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQDhlacEb1ta1V9vZSQcF0dxTnXw0n8doOWcH3dJzHeq9hm6M1lTN8nci/jViXS8pYn3jLJSWErTOyIG579qq7Y6UBPyfycCDKFlstcKqdT/yviXDnLosoQ0FLK0mbZ9KOwI1q1u/TLIH1+P0ZpiUmG5PgJfCcDkNj310An0QzQ1V0B3yWwOoHrE1Ihsry6BX6s70krqpPMm9h8PqG4LfEZaJ+mUluOL2Xl6OhoUrbZrrnM6Egg3Y56bXE9yTwY3Un0IkcYTct3AqbeT/qKEDq1enwbh9JB5O7XVYGC/qSWd6pe2zRobJB9rR0ZKbMTLLvGgvre7ByU3NsQyEIjbEWA/XvKS8Ri2izxUtOW7DXOcS5xvchzXVmnOm7wTl2u0DzXedpo0hJLgTJtncKCWiC9okclhblxAXHBXT6iEAltIYKv4nIN4EY6ZK0TKYhHMDe3KCzw2xIwE3hfxgMvddiimpFDdf8JCpMVRjVtP3tAK16fLOJcqA5q7L3i1/Cqtfe8= ubuntu@ip-172-31-27-183"
      + tags_all        = (known after apply)
    }

  # aws_security_group.swarm will be created
  + resource "aws_security_group" "swarm" {
      + arn                    = (known after apply)
      + description            = "Managed by Terraform"
      + egress                 = [
          + {
              + cidr_blocks      = [
                  + "0.0.0.0/0",
                ]
              + from_port        = 0
              + ipv6_cidr_blocks = []
              + prefix_list_ids  = []
              + protocol         = "-1"
              + security_groups  = []
              + self             = false
              + to_port          = 0
                # (1 unchanged attribute hidden)
            },
        ]
      + id                     = (known after apply)
      + ingress                = [
          + {
              + cidr_blocks      = [
                  + "0.0.0.0/0",
                ]
              + description      = "SSH"
              + from_port        = 22
              + ipv6_cidr_blocks = []
              + prefix_list_ids  = []
              + protocol         = "tcp"
              + security_groups  = []
              + self             = false
              + to_port          = 22
            },
          + {
              + cidr_blocks      = [
                  + "0.0.0.0/0",
                ]
              + description      = "Swarm-published web app"
              + from_port        = 8000
              + ipv6_cidr_blocks = []
              + prefix_list_ids  = []
              + protocol         = "tcp"
              + security_groups  = []
              + self             = false
              + to_port          = 8000
            },
          + {
              + cidr_blocks      = []
              + from_port        = 2377
              + ipv6_cidr_blocks = []
              + prefix_list_ids  = []
              + protocol         = "tcp"
              + security_groups  = []
              + self             = true
              + to_port          = 2377
                # (1 unchanged attribute hidden)
            },
          + {
              + cidr_blocks      = []
              + from_port        = 4789
              + ipv6_cidr_blocks = []
              + prefix_list_ids  = []
              + protocol         = "udp"
              + security_groups  = []
              + self             = true
              + to_port          = 4789
                # (1 unchanged attribute hidden)
            },
          + {
              + cidr_blocks      = []
              + from_port        = 7946
              + ipv6_cidr_blocks = []
              + prefix_list_ids  = []
              + protocol         = "tcp"
              + security_groups  = []
              + self             = true
              + to_port          = 7946
                # (1 unchanged attribute hidden)
            },
          + {
              + cidr_blocks      = []
              + from_port        = 7946
              + ipv6_cidr_blocks = []
              + prefix_list_ids  = []
              + protocol         = "udp"
              + security_groups  = []
              + self             = true
              + to_port          = 7946
                # (1 unchanged attribute hidden)
            },
        ]
      + name                   = "smitja21-swarm-sg"
      + name_prefix            = (known after apply)
      + owner_id               = (known after apply)
      + revoke_rules_on_delete = false
      + tags_all               = (known after apply)
      + vpc_id                 = "vpc-05d5b4da56db2b790"
    }

Plan: 5 to add, 0 to change, 0 to destroy.

Changes to Outputs:
  + manager_private_ip = (known after apply)
  + manager_public_ip  = (known after apply)
  + worker_public_ips  = [
      + (known after apply),
      + (known after apply),
    ]

Do you want to perform these actions?
  Terraform will perform the actions described above.
  Only 'yes' will be accepted to approve.

  Enter a value: yes

aws_key_pair.swarm: Creating...
aws_security_group.swarm: Creating...
aws_key_pair.swarm: Creation complete after 0s [id=smitja21-swarm-key]
aws_security_group.swarm: Creation complete after 2s [id=sg-0e5a725b254fe7ab0]
aws_instance.manager: Creating...
aws_instance.worker1: Creating...
aws_instance.worker2: Creating...
aws_instance.manager: Still creating... [00m10s elapsed]
aws_instance.worker1: Still creating... [00m10s elapsed]
aws_instance.worker2: Still creating... [00m10s elapsed]
aws_instance.worker2: Creation complete after 13s [id=i-04d9bd06107321da3]
aws_instance.manager: Creation complete after 13s [id=i-0b382f515c2b9a7c7]
aws_instance.worker1: Creation complete after 13s [id=i-05d75782332a3855d]

Apply complete! Resources: 5 added, 0 changed, 0 destroyed.

Outputs:

manager_private_ip = "172.31.35.238"
manager_public_ip = "54.205.193.172"
worker_public_ips = [
  "34.227.73.199",
  "52.90.178.237",
]
ubuntu@ip-172-31-27-183:~/terraform-swarm$
```

<img width="552" height="194" alt="image" src="https://github.com/user-attachments/assets/17111b99-5b36-4d53-a952-e68a717baadf" />


