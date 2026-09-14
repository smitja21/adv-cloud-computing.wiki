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

