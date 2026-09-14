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

## Task 10: Install Docker on the manager, then each worker

Ran these on the manager and the two workers 
```
sudo apt update
sudo apt install -y docker.io
sudo usermod -aG docker $USER
newgrp docker
docker info
```

## Task 11: On the manager: initialise

<img width="944" height="157" alt="image" src="https://github.com/user-attachments/assets/a74a23fd-94ed-41f7-823a-4c37c2512adc" />

```
ubuntu@ip-172-31-35-238:~$ sudo docker swarm init --advertise-addr 172.31.35.238
Swarm initialized: current node (7xerq9rkl82iu7ehlo4bkz887) is now a manager.

To add a worker to this swarm, run the following command:

    docker swarm join --token SWMTKN-1-3j8bo6tdw4r821zc55tnq3ihfpfz95selytf6jt3u41563krvc-a06wlh8spdpzqycvd0ia2f764 172.31.35.238:2377

To add a manager to this swarm, run 'docker swarm join-token manager' and follow the instructions.
ubuntu@ip-172-31-35-238:~$
```

## Task 12: On each worker: join

<img width="934" height="70" alt="image" src="https://github.com/user-attachments/assets/e062e00d-7521-443e-96da-d4049063335a" />

<img width="933" height="63" alt="image" src="https://github.com/user-attachments/assets/9bc672d2-070d-4852-aa7b-8795f1bfecd2" />

## Task 13: On the manager: verify

<img width="931" height="195" alt="image" src="https://github.com/user-attachments/assets/156c87bd-2dc1-4cc8-ba6b-d5e8e34b2e13" />

## Task 14: Create the secret

<img width="828" height="104" alt="image" src="https://github.com/user-attachments/assets/b0a1f7f6-5cf9-473d-a4a5-7d930315bc4d" />

## Task 15: Write the stack file ( Or Use the One In the Lab9 Folder)

I SCP'd it to the mgmt server and then copied it to the swam master

<img width="1102" height="243" alt="image" src="https://github.com/user-attachments/assets/4aa24dad-a65c-4e69-912e-ec544427bd45" />

<img width="241" height="59" alt="image" src="https://github.com/user-attachments/assets/5f849497-4da1-4424-ba11-1e03202765ba" />

## Task 17: Build the application images on the manager

I ran 

`docker build -t smitja21/docker-swarm-web -f deployments/Dockerfile.web .`

<img width="477" height="69" alt="image" src="https://github.com/user-attachments/assets/8172c360-5a46-47ac-89d9-466a352d091d" />

then:

`docker build -t smitja21/docker-swarm-nginx -f deployments/Dockerfile.nginx .`

<img width="488" height="64" alt="image" src="https://github.com/user-attachments/assets/437a64e4-7ab5-4a48-9cde-84f6d9a15e0f" />

<img width="935" height="137" alt="image" src="https://github.com/user-attachments/assets/e2234897-f8ec-4328-afef-e255aeeb5a02" />

## Task 18: Make the images available to the Swarm nodes

<img width="856" height="286" alt="image" src="https://github.com/user-attachments/assets/fb7db0cd-1fb7-4f2d-88ab-bf2099be2ddc" />

<img width="904" height="449" alt="image" src="https://github.com/user-attachments/assets/6a4b86b0-7feb-4404-a183-f5e95922dec5" />

## Task 19: Deploy the stack from the manager

<img width="818" height="122" alt="image" src="https://github.com/user-attachments/assets/ec893f26-72b5-4568-b78b-71a41fd5aba7" />

Had to go in and set it to be my username

<img width="750" height="151" alt="image" src="https://github.com/user-attachments/assets/44944b7f-635f-4040-90d6-eaa27fdf9233" />

<img width="957" height="325" alt="image" src="https://github.com/user-attachments/assets/ff2723ab-8f94-4bce-b82a-8c3567800b78" />

## Task 20: See where each service’s tasks landed

<img width="899" height="160" alt="image" src="https://github.com/user-attachments/assets/828c0ece-5e9f-4342-b408-779952b51778" />

<img width="794" height="417" alt="image" src="https://github.com/user-attachments/assets/178591d4-c927-4e13-9c43-3d5cb787de3a" />

<img width="897" height="77" alt="image" src="https://github.com/user-attachments/assets/5da5d822-5387-4ce6-aa84-6529497397f3" />

## Task 21: Confirm from the containers themselves

<img width="939" height="99" alt="image" src="https://github.com/user-attachments/assets/10ae0d65-8a5a-46b9-80cc-f67d39e5b244" />

## Task 22: Label the idle node

I chose ip-172-31-45-154 (node ID ke8rli43knlnkbwqmyw6sxlfv) as the node to label because it was the only node not already running a mystack_web replica — the other two, ip-172-31-45-209 and the manager ip-172-31-35-238, each held one. Labelling it meant both replicas had to relocate when the constraint was applied, making the constraint's effect unambiguous in docker service ps.

<img width="833" height="153" alt="image" src="https://github.com/user-attachments/assets/9c249b40-45c4-4b20-9390-5651e45814cb" />

## Task 23: Add a placement constraint

<img width="360" height="456" alt="image" src="https://github.com/user-attachments/assets/1cc29769-ab21-4cdc-a421-80bc5c2a9049" />

I redeployed with: `sudo docker stack deploy --compose-file docker-compose.yml mystack`

<img width="923" height="122" alt="image" src="https://github.com/user-attachments/assets/6102e89f-efd4-4ef6-a861-8b5727fbcf93" />

## Task 24: Load the app in a browser

I had having issues but running the following fixed it `sudo docker service update --force mystack_nginx`

<img width="356" height="800" alt="image" src="https://github.com/user-attachments/assets/cf2872f3-7e03-424c-9140-109c3ec2b29b" />

## Task 25: Tear down the stack and leave the swarm

On manager:
 
<img width="351" height="112" alt="image" src="https://github.com/user-attachments/assets/3750579a-2d32-4437-92b0-a1bb23cb69ce" />

On nodes:

<img width="309" height="52" alt="image" src="https://github.com/user-attachments/assets/0ee4816d-c6c0-4bdc-ad7d-31f9f7b28c2b" />

<img width="313" height="56" alt="image" src="https://github.com/user-attachments/assets/54aae7d5-6c78-462c-85b7-d13ca0b654e1" />

On manager:

<img width="358" height="49" alt="image" src="https://github.com/user-attachments/assets/c7c11f4f-2656-4cc6-9f55-40fb1025d4ca" />

## Task 26: Destroy every AWS resource

```
ubuntu@ip-172-31-27-183:~/terraform-swarm$ terraform destroy
data.aws_vpc.default: Reading...
aws_key_pair.swarm: Refreshing state... [id=smitja21-swarm-key]
data.aws_ssm_parameter.ubuntu_ami: Reading...
data.aws_ssm_parameter.ubuntu_ami: Read complete after 0s [id=/aws/service/canonical/ubuntu/server/22.04/stable/current/amd64/hvm/ebs-gp2/ami-id]
data.aws_vpc.default: Read complete after 0s [id=vpc-05d5b4da56db2b790]
data.aws_subnet.selected: Reading...
aws_security_group.swarm: Refreshing state... [id=sg-0e5a725b254fe7ab0]
data.aws_subnet.selected: Read complete after 0s [id=subnet-042fb1f9951e480b4]
aws_instance.worker2: Refreshing state... [id=i-04d9bd06107321da3]
aws_instance.manager: Refreshing state... [id=i-0b382f515c2b9a7c7]
aws_instance.worker1: Refreshing state... [id=i-05d75782332a3855d]

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the
following symbols:
  - destroy

Terraform will perform the following actions:

  # aws_instance.manager will be destroyed
  - resource "aws_instance" "manager" {
      - ami                                  = (sensitive value) -> null
      - arn                                  = "arn:aws:ec2:us-east-1:913086234043:instance/i-0b382f515c2b9a7c7" -> null
      - associate_public_ip_address          = true -> null
      - availability_zone                    = "us-east-1a" -> null
      - cpu_core_count                       = 1 -> null
      - cpu_threads_per_core                 = 2 -> null
      - disable_api_stop                     = false -> null
      - disable_api_termination              = false -> null
      - ebs_optimized                        = false -> null
      - get_password_data                    = false -> null
      - hibernation                          = false -> null
      - id                                   = "i-0b382f515c2b9a7c7" -> null
      - instance_initiated_shutdown_behavior = "stop" -> null
      - instance_state                       = "running" -> null
      - instance_type                        = "t3.micro" -> null
      - ipv6_address_count                   = 0 -> null
      - ipv6_addresses                       = [] -> null
      - key_name                             = "smitja21-swarm-key" -> null
      - monitoring                           = false -> null
      - placement_partition_number           = 0 -> null
      - primary_network_interface_id         = "eni-0cc9b62131636c187" -> null
      - private_dns                          = "ip-172-31-35-238.ec2.internal" -> null
      - private_ip                           = "172.31.35.238" -> null
      - public_dns                           = "ec2-54-205-193-172.compute-1.amazonaws.com" -> null
      - public_ip                            = "54.205.193.172" -> null
      - secondary_private_ips                = [] -> null
      - security_groups                      = [
          - "smitja21-swarm-sg",
        ] -> null
      - source_dest_check                    = true -> null
      - subnet_id                            = "subnet-042fb1f9951e480b4" -> null
      - tags                                 = {
          - "Name" = "smitja21-swarm-mgr"
        } -> null
      - tags_all                             = {
          - "Name" = "smitja21-swarm-mgr"
        } -> null
      - tenancy                              = "default" -> null
      - user_data_replace_on_change          = false -> null
      - vpc_security_group_ids               = [
          - "sg-0e5a725b254fe7ab0",
        ] -> null
        # (7 unchanged attributes hidden)

      - capacity_reservation_specification {
          - capacity_reservation_preference = "open" -> null
        }

      - cpu_options {
          - core_count       = 1 -> null
          - threads_per_core = 2 -> null
            # (1 unchanged attribute hidden)
        }

      - credit_specification {
          - cpu_credits = "unlimited" -> null
        }

      - enclave_options {
          - enabled = false -> null
        }

      - maintenance_options {
          - auto_recovery = "default" -> null
        }

      - metadata_options {
          - http_endpoint               = "enabled" -> null
          - http_protocol_ipv6          = "disabled" -> null
          - http_put_response_hop_limit = 1 -> null
          - http_tokens                 = "optional" -> null
          - instance_metadata_tags      = "disabled" -> null
        }

      - private_dns_name_options {
          - enable_resource_name_dns_a_record    = false -> null
          - enable_resource_name_dns_aaaa_record = false -> null
          - hostname_type                        = "ip-name" -> null
        }

      - root_block_device {
          - delete_on_termination = true -> null
          - device_name           = "/dev/sda1" -> null
          - encrypted             = false -> null
          - iops                  = 100 -> null
          - tags                  = {} -> null
          - tags_all              = {} -> null
          - throughput            = 0 -> null
          - volume_id             = "vol-0d6ac57e8f7aadb35" -> null
          - volume_size           = 8 -> null
          - volume_type           = "gp2" -> null
            # (1 unchanged attribute hidden)
        }
    }

  # aws_instance.worker1 will be destroyed
  - resource "aws_instance" "worker1" {
      - ami                                  = (sensitive value) -> null
      - arn                                  = "arn:aws:ec2:us-east-1:913086234043:instance/i-05d75782332a3855d" -> null
      - associate_public_ip_address          = true -> null
      - availability_zone                    = "us-east-1a" -> null
      - cpu_core_count                       = 1 -> null
      - cpu_threads_per_core                 = 2 -> null
      - disable_api_stop                     = false -> null
      - disable_api_termination              = false -> null
      - ebs_optimized                        = false -> null
      - get_password_data                    = false -> null
      - hibernation                          = false -> null
      - id                                   = "i-05d75782332a3855d" -> null
      - instance_initiated_shutdown_behavior = "stop" -> null
      - instance_state                       = "running" -> null
      - instance_type                        = "t3.micro" -> null
      - ipv6_address_count                   = 0 -> null
      - ipv6_addresses                       = [] -> null
      - key_name                             = "smitja21-swarm-key" -> null
      - monitoring                           = false -> null
      - placement_partition_number           = 0 -> null
      - primary_network_interface_id         = "eni-0cc8b77daddd0e117" -> null
      - private_dns                          = "ip-172-31-45-154.ec2.internal" -> null
      - private_ip                           = "172.31.45.154" -> null
      - public_dns                           = "ec2-34-227-73-199.compute-1.amazonaws.com" -> null
      - public_ip                            = "34.227.73.199" -> null
      - secondary_private_ips                = [] -> null
      - security_groups                      = [
          - "smitja21-swarm-sg",
        ] -> null
      - source_dest_check                    = true -> null
      - subnet_id                            = "subnet-042fb1f9951e480b4" -> null
      - tags                                 = {
          - "Name" = "smitja21-swarm-w1"
        } -> null
      - tags_all                             = {
          - "Name" = "smitja21-swarm-w1"
        } -> null
      - tenancy                              = "default" -> null
      - user_data_replace_on_change          = false -> null
      - vpc_security_group_ids               = [
          - "sg-0e5a725b254fe7ab0",
        ] -> null
        # (7 unchanged attributes hidden)

      - capacity_reservation_specification {
          - capacity_reservation_preference = "open" -> null
        }

      - cpu_options {
          - core_count       = 1 -> null
          - threads_per_core = 2 -> null
            # (1 unchanged attribute hidden)
        }

      - credit_specification {
          - cpu_credits = "unlimited" -> null
        }

      - enclave_options {
          - enabled = false -> null
        }

      - maintenance_options {
          - auto_recovery = "default" -> null
        }

      - metadata_options {
          - http_endpoint               = "enabled" -> null
          - http_protocol_ipv6          = "disabled" -> null
          - http_put_response_hop_limit = 1 -> null
          - http_tokens                 = "optional" -> null
          - instance_metadata_tags      = "disabled" -> null
        }

      - private_dns_name_options {
          - enable_resource_name_dns_a_record    = false -> null
          - enable_resource_name_dns_aaaa_record = false -> null
          - hostname_type                        = "ip-name" -> null
        }

      - root_block_device {
          - delete_on_termination = true -> null
          - device_name           = "/dev/sda1" -> null
          - encrypted             = false -> null
          - iops                  = 100 -> null
          - tags                  = {} -> null
          - tags_all              = {} -> null
          - throughput            = 0 -> null
          - volume_id             = "vol-0108b92a3a8afadca" -> null
          - volume_size           = 8 -> null
          - volume_type           = "gp2" -> null
            # (1 unchanged attribute hidden)
        }
    }

  # aws_instance.worker2 will be destroyed
  - resource "aws_instance" "worker2" {
      - ami                                  = (sensitive value) -> null
      - arn                                  = "arn:aws:ec2:us-east-1:913086234043:instance/i-04d9bd06107321da3" -> null
      - associate_public_ip_address          = true -> null
      - availability_zone                    = "us-east-1a" -> null
      - cpu_core_count                       = 1 -> null
      - cpu_threads_per_core                 = 2 -> null
      - disable_api_stop                     = false -> null
      - disable_api_termination              = false -> null
      - ebs_optimized                        = false -> null
      - get_password_data                    = false -> null
      - hibernation                          = false -> null
      - id                                   = "i-04d9bd06107321da3" -> null
      - instance_initiated_shutdown_behavior = "stop" -> null
      - instance_state                       = "running" -> null
      - instance_type                        = "t3.micro" -> null
      - ipv6_address_count                   = 0 -> null
      - ipv6_addresses                       = [] -> null
      - key_name                             = "smitja21-swarm-key" -> null
      - monitoring                           = false -> null
      - placement_partition_number           = 0 -> null
      - primary_network_interface_id         = "eni-078125e7a247b800b" -> null
      - private_dns                          = "ip-172-31-45-209.ec2.internal" -> null
      - private_ip                           = "172.31.45.209" -> null
      - public_dns                           = "ec2-52-90-178-237.compute-1.amazonaws.com" -> null
      - public_ip                            = "52.90.178.237" -> null
      - secondary_private_ips                = [] -> null
      - security_groups                      = [
          - "smitja21-swarm-sg",
        ] -> null
      - source_dest_check                    = true -> null
      - subnet_id                            = "subnet-042fb1f9951e480b4" -> null
      - tags                                 = {
          - "Name" = "smitja21-swarm-w2"
        } -> null
      - tags_all                             = {
          - "Name" = "smitja21-swarm-w2"
        } -> null
      - tenancy                              = "default" -> null
      - user_data_replace_on_change          = false -> null
      - vpc_security_group_ids               = [
          - "sg-0e5a725b254fe7ab0",
        ] -> null
        # (7 unchanged attributes hidden)

      - capacity_reservation_specification {
          - capacity_reservation_preference = "open" -> null
        }

      - cpu_options {
          - core_count       = 1 -> null
          - threads_per_core = 2 -> null
            # (1 unchanged attribute hidden)
        }

      - credit_specification {
          - cpu_credits = "unlimited" -> null
        }

      - enclave_options {
          - enabled = false -> null
        }

      - maintenance_options {
          - auto_recovery = "default" -> null
        }

      - metadata_options {
          - http_endpoint               = "enabled" -> null
          - http_protocol_ipv6          = "disabled" -> null
          - http_put_response_hop_limit = 1 -> null
          - http_tokens                 = "optional" -> null
          - instance_metadata_tags      = "disabled" -> null
        }

      - private_dns_name_options {
          - enable_resource_name_dns_a_record    = false -> null
          - enable_resource_name_dns_aaaa_record = false -> null
          - hostname_type                        = "ip-name" -> null
        }

      - root_block_device {
          - delete_on_termination = true -> null
          - device_name           = "/dev/sda1" -> null
          - encrypted             = false -> null
          - iops                  = 100 -> null
          - tags                  = {} -> null
          - tags_all              = {} -> null
          - throughput            = 0 -> null
          - volume_id             = "vol-0b514ea8fd8de7584" -> null
          - volume_size           = 8 -> null
          - volume_type           = "gp2" -> null
            # (1 unchanged attribute hidden)
        }
    }

  # aws_key_pair.swarm will be destroyed
  - resource "aws_key_pair" "swarm" {
      - arn             = "arn:aws:ec2:us-east-1:913086234043:key-pair/smitja21-swarm-key" -> null
      - fingerprint     = "b1:92:4e:2c:35:12:3d:d4:12:da:52:a8:e2:a9:81:13" -> null
      - id              = "smitja21-swarm-key" -> null
      - key_name        = "smitja21-swarm-key" -> null
      - key_pair_id     = "key-00160fa1984f7ca35" -> null
      - key_type        = "rsa" -> null
      - public_key      = "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQDhlacEb1ta1V9vZSQcF0dxTnXw0n8doOWcH3dJzHeq9hm6M1lTN8nci/jViXS8pYn3jLJSWErTOyIG579qq7Y6UBPyfycCDKFlstcKqdT/yviXDnLosoQ0FLK0mbZ9KOwI1q1u/TLIH1+P0ZpiUmG5PgJfCcDkNj310An0QzQ1V0B3yWwOoHrE1Ihsry6BX6s70krqpPMm9h8PqG4LfEZaJ+mUluOL2Xl6OhoUrbZrrnM6Egg3Y56bXE9yTwY3Un0IkcYTct3AqbeT/qKEDq1enwbh9JB5O7XVYGC/qSWd6pe2zRobJB9rR0ZKbMTLLvGgvre7ByU3NsQyEIjbEWA/XvKS8Ri2izxUtOW7DXOcS5xvchzXVmnOm7wTl2u0DzXedpo0hJLgTJtncKCWiC9okclhblxAXHBXT6iEAltIYKv4nIN4EY6ZK0TKYhHMDe3KCzw2xIwE3hfxgMvddiimpFDdf8JCpMVRjVtP3tAK16fLOJcqA5q7L3i1/Cqtfe8= ubuntu@ip-172-31-27-183" -> null
      - tags            = {} -> null
      - tags_all        = {} -> null
        # (1 unchanged attribute hidden)
    }

  # aws_security_group.swarm will be destroyed
  - resource "aws_security_group" "swarm" {
      - arn                    = "arn:aws:ec2:us-east-1:913086234043:security-group/sg-0e5a725b254fe7ab0" -> null
      - description            = "Managed by Terraform" -> null
      - egress                 = [
          - {
              - cidr_blocks      = [
                  - "0.0.0.0/0",
                ]
              - from_port        = 0
              - ipv6_cidr_blocks = []
              - prefix_list_ids  = []
              - protocol         = "-1"
              - security_groups  = []
              - self             = false
              - to_port          = 0
                # (1 unchanged attribute hidden)
            },
        ] -> null
      - id                     = "sg-0e5a725b254fe7ab0" -> null
      - ingress                = [
          - {
              - cidr_blocks      = [
                  - "0.0.0.0/0",
                ]
              - description      = "SSH"
              - from_port        = 22
              - ipv6_cidr_blocks = []
              - prefix_list_ids  = []
              - protocol         = "tcp"
              - security_groups  = []
              - self             = false
              - to_port          = 22
            },
          - {
              - cidr_blocks      = [
                  - "0.0.0.0/0",
                ]
              - description      = "Swarm-published web app"
              - from_port        = 8000
              - ipv6_cidr_blocks = []
              - prefix_list_ids  = []
              - protocol         = "tcp"
              - security_groups  = []
              - self             = false
              - to_port          = 8000
            },
          - {
              - cidr_blocks      = []
              - from_port        = 2377
              - ipv6_cidr_blocks = []
              - prefix_list_ids  = []
              - protocol         = "tcp"
              - security_groups  = []
              - self             = true
              - to_port          = 2377
                # (1 unchanged attribute hidden)
            },
          - {
              - cidr_blocks      = []
              - from_port        = 4789
              - ipv6_cidr_blocks = []
              - prefix_list_ids  = []
              - protocol         = "udp"
              - security_groups  = []
              - self             = true
              - to_port          = 4789
                # (1 unchanged attribute hidden)
            },
          - {
              - cidr_blocks      = []
              - from_port        = 7946
              - ipv6_cidr_blocks = []
              - prefix_list_ids  = []
              - protocol         = "tcp"
              - security_groups  = []
              - self             = true
              - to_port          = 7946
                # (1 unchanged attribute hidden)
            },
          - {
              - cidr_blocks      = []
              - from_port        = 7946
              - ipv6_cidr_blocks = []
              - prefix_list_ids  = []
              - protocol         = "udp"
              - security_groups  = []
              - self             = true
              - to_port          = 7946
                # (1 unchanged attribute hidden)
            },
        ] -> null
      - name                   = "smitja21-swarm-sg" -> null
      - owner_id               = "913086234043" -> null
      - revoke_rules_on_delete = false -> null
      - tags                   = {} -> null
      - tags_all               = {} -> null
      - vpc_id                 = "vpc-05d5b4da56db2b790" -> null
        # (1 unchanged attribute hidden)
    }

Plan: 0 to add, 0 to change, 5 to destroy.

Changes to Outputs:
  - manager_private_ip = "172.31.35.238" -> null
  - manager_public_ip  = "54.205.193.172" -> null
  - worker_public_ips  = [
      - "34.227.73.199",
      - "52.90.178.237",
    ] -> null

Do you really want to destroy all resources?
  Terraform will destroy all your managed infrastructure, as shown above.
  There is no undo. Only 'yes' will be accepted to confirm.

  Enter a value: yes

aws_instance.worker2: Destroying... [id=i-04d9bd06107321da3]
aws_instance.worker1: Destroying... [id=i-05d75782332a3855d]
aws_instance.manager: Destroying... [id=i-0b382f515c2b9a7c7]
aws_instance.worker2: Still destroying... [id=i-04d9bd06107321da3, 00m10s elapsed]
aws_instance.worker1: Still destroying... [id=i-05d75782332a3855d, 00m10s elapsed]
aws_instance.manager: Still destroying... [id=i-0b382f515c2b9a7c7, 00m10s elapsed]
aws_instance.manager: Destruction complete after 20s
aws_instance.worker2: Still destroying... [id=i-04d9bd06107321da3, 00m20s elapsed]
aws_instance.worker1: Still destroying... [id=i-05d75782332a3855d, 00m20s elapsed]
aws_instance.worker2: Still destroying... [id=i-04d9bd06107321da3, 00m30s elapsed]
aws_instance.worker1: Still destroying... [id=i-05d75782332a3855d, 00m30s elapsed]
aws_instance.worker1: Destruction complete after 30s
aws_instance.worker2: Destruction complete after 30s
aws_key_pair.swarm: Destroying... [id=smitja21-swarm-key]
aws_security_group.swarm: Destroying... [id=sg-0e5a725b254fe7ab0]
aws_key_pair.swarm: Destruction complete after 0s
aws_security_group.swarm: Destruction complete after 0s

Destroy complete! Resources: 5 destroyed.
ubuntu@ip-172-31-27-183:~/terraform-swarm$
```

<img width="334" height="59" alt="image" src="https://github.com/user-attachments/assets/311d62a4-4ca7-4134-80d4-1604dfe1fb53" />

<img width="1319" height="56" alt="image" src="https://github.com/user-attachments/assets/dcdb5bf5-7e5e-4963-8bf2-1872f964e493" />

## Reflection

### 1. Public IP vs private IP for `--advertise-addr`

`swarm init --advertise-addr` binds to an address on the instance's own interfaces. EC2 instances have no public IP configured locally, because the public address is NAT translated at the AWS edge. Running `ip a` on the manager only shows the private address `172.31.35.238`. Passing the public IP would have failed at init with an error about the address not being available on any interface. Even if it had bound, cluster traffic on ports 2377, 7946, and 4789 would have routed out to the internet and back, and my security group only allows those ports with `self = true`, meaning between members of the same group by private address. The workers' join attempts would therefore have been dropped.

### 2. AWS default VPC vs OpenStack network, subnet, and router

The OpenStack version required creating a network, a subnet, and a router, then attaching the router to the external network, before any instance could reach another instance or the internet. AWS's default VPC already provides all of that: a subnet in each availability zone, an internet gateway attached, a route table pointing at it, and automatic public IP assignment. Placing all three instances in the same default subnet was the entire networking requirement. No router, gateway, or route configuration was written in Terraform at all.

### 3. Why secrets are files rather than environment variables

Environment variables leak. They are visible in `docker inspect`, in `/proc/<pid>/environ`, inherited by every child process, and frequently written into logs or crash reports. Anything baked into an image with `ENV` is also readable by anyone who pulls that image. A file under `/run/secrets/` is mounted at container start on a tmpfs, exists only in memory, is scoped to the services explicitly granted access, and never enters the image or the container's configuration.

### 4. Placement constraint vs placement preference

A constraint is a hard filter. The constraint `node.labels.mylabel == true` made only `ip-172-31-45-154` eligible, and both web replicas relocated there from the manager and from `ip-172-31-45-209`. Nodes that fail the test are never considered, and if no node matches, the service simply does not schedule.

A preference such as `--placement-pref spread=node.labels.mylabel` is a soft weighting. It biases how evenly replicas spread across nodes sharing a label value, but every node stays eligible and Swarm will still schedule even when the preference cannot be satisfied. A constraint decides where tasks run; a preference only influences how evenly they are distributed.

### 5. What the on-page password message revealed

Docker delivered the secret correctly. It was encrypted in the Raft log, mounted as a file at `/run/secrets/db_password`, and never written into the image or an environment variable. The application then read that file and printed the value in the HTML of a page served publicly on port 8000. The platform's protection ends at the file read. Everything after that is the application's responsibility, and no amount of correct secret management prevents an application from disclosing a value it has legitimately been given.

### 6. Why the authentication vs networking distinction matters

It tells you where to look. An authentication error means the credentials aged out, since Learner Lab tokens last roughly four hours, and the fix is re-pasting three values into `~/.aws/credentials`. That takes seconds and touches nothing else. A networking error would instead point at a security group, a route, or the instance itself. Misreading an expired token as a connectivity fault sends you editing Terraform, rebuilding security groups, or destroying working infrastructure to fix something that was never broken.



