# Lab 7.1: Terraform

## Task 1: Install Terraform

Because Terraform no longer supports Ubuntu 20.04, I ran the commands below instead, as I couldn't install Terraform using apt.

```
sudo apt update
sudo apt install -y unzip wget

wget https://releases.hashicorp.com/terraform/1.16.0/terraform_1.16.0_linux_amd64.zip

unzip -o terraform_1.16.0_linux_amd64.zip

sudo mv terraform /usr/local/bin/terraform

rm terraform_1.16.0_linux_amd64.zip

terraform -version
```
<img width="411" height="82" alt="image" src="https://github.com/user-attachments/assets/8fbe847c-4323-44f5-aacb-0c3747e9a0e6" />

Able to run `terraform -version`

## Task 2: Create your working directory

<img width="410" height="74" alt="image" src="https://github.com/user-attachments/assets/92227c45-4a96-4910-ac13-a595407c6a14" />

## Task 3: Bring in your credentials

<img width="923" height="262" alt="image" src="https://github.com/user-attachments/assets/7d9099a5-706a-4e58-973e-2163cd703bd2" />

## Task 4: Create lab7.tf

```
terraform {
  required_version = ">= 0.14.0"

  required_providers {
    openstack = {
      source  = "terraform-provider-openstack/openstack"
      version = "~> 1.35.0"
    }
  }
}

provider "openstack" {
  cloud = "catalystcloud"
}
```

<img width="932" height="298" alt="image" src="https://github.com/user-attachments/assets/bdbb77ec-ffea-4e92-80da-6e5533994ade" />

## Task 5: Source your credentials and initialise

<img width="948" height="617" alt="image" src="https://github.com/user-attachments/assets/0962878a-340a-4aeb-86c6-9735c4dcba48" />

## Task 6: See what init actually created

<img width="624" height="179" alt="image" src="https://github.com/user-attachments/assets/2f8c3d1e-69ce-446d-a04e-e621af37293c" />

## Task 7: Find your own image and flavor IDs

I had to install the cli first: `sudo apt install python3-openstackclient`

<img width="869" height="450" alt="image" src="https://github.com/user-attachments/assets/a55c8a50-6543-4f4a-b9a5-ed032f3186f9" />

```
| b5b590b4-cf98-45fd-b44a-257181fcfad7 | ubuntu-20.04-x86_64                                               | active |
```

```
| 99fb31cc-fdad-4636-b12b-b1e23e84fb25 | c1.c1r1    |   1024 |   10 |         0 |     1 | True      |
```

## Task 8: Add a compute instance resource

```
terraform {
  required_version = ">= 0.14.0"

  required_providers {
    openstack = {
      source  = "terraform-provider-openstack/openstack"
      version = "~> 1.35.0"
    }
  }
}

provider "openstack" {
  cloud = "catalystcloud"
}

resource "openstack_compute_instance_v2" "smitja21" {
  name            = "smitja21-tf"
  image_id        = "b5b590b4-cf98-45fd-b44a-257181fcfad7"
  flavor_id       = "99fb31cc-fdad-4636-b12b-b1e23e84fb25"
  key_pair        = "smitja21-key"
  security_groups = ["default"]

  network {
    name = "private-net"
  }
}
```

<img width="939" height="400" alt="image" src="https://github.com/user-attachments/assets/031fa7a4-527b-482d-9d1d-68635406c1cd" />

<img width="419" height="85" alt="image" src="https://github.com/user-attachments/assets/d5c22d94-c1ac-44f7-b0b9-942fa7580b9e" />

## Task 9: Preview the change

<img width="941" height="700" alt="image" src="https://github.com/user-attachments/assets/ae2013c7-deda-44ad-af78-015c4bc9bdb2" />

## Task 10: Apply the configuration

<img width="917" height="810" alt="image" src="https://github.com/user-attachments/assets/e9cf3d2f-1a45-439c-b558-81b127b6f372" />

<img width="942" height="315" alt="image" src="https://github.com/user-attachments/assets/c6086ee7-7cd8-4ace-8063-231b2ed87e04" />

## Task 11: Re-run apply and observe the no-op

<img width="922" height="143" alt="image" src="https://github.com/user-attachments/assets/d87d638d-c65b-4448-badf-49e28499c280" />

## Task 12: Destroy everything Terraform created

<img width="938" height="790" alt="image" src="https://github.com/user-attachments/assets/07eebf0f-48dd-4502-8e32-be39cd1e3e0e" />

## Task 13: Verify it is gone

<img width="933" height="325" alt="image" src="https://github.com/user-attachments/assets/5f42ac76-ce91-4cba-ac70-6fd3dc0d2a55" />

Now gone

## Reflection

### 1. Declarative vs. Imperative

**Declarative:** You describe what you want, and Terraform creates it.

**Imperative:** You give commands telling OpenStack exactly what to do.

### 2. `terraform.tfstate`

It records the resources Terraform manages.

If you delete the VM manually, Terraform will notice it is missing and create it again when you run `terraform apply`.

### 3. Image and Flavor IDs

IDs can be different between environments, so we use the IDs available in our own OpenStack environment.

### 4. `terraform destroy` vs. Manual Delete

`terraform destroy` removes the VM and updates Terraform's state.

`openstack server delete` only removes the VM, so Terraform may still think it exists.