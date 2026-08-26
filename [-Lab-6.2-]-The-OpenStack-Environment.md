# Lab 6.2: The OpenStack Environment

## Task 1: Generate a key pair

<img width="632" height="152" alt="image" src="https://github.com/user-attachments/assets/22ce09e2-f070-45be-9d8c-8428457a0190" />

<img width="585" height="47" alt="image" src="https://github.com/user-attachments/assets/0001db2b-aae5-4eb9-ad73-2790582bdb04" />

## Task 2: Import the key pair into OpenStack

<img width="560" height="425" alt="image" src="https://github.com/user-attachments/assets/5cfea395-1c57-4672-8c24-d92416fec42e" />

## Task 3: Walk through the Launch Instance wizard

<img width="753" height="158" alt="image" src="https://github.com/user-attachments/assets/c8731d69-f4fa-413b-8265-2b309ec45e5c" />

## Task 4: Associate a floating IP

<img width="597" height="275" alt="image" src="https://github.com/user-attachments/assets/a818104c-00cf-4b03-8f04-55bcf900a3b0" />

## Task 5: Connect over SSH

<img width="626" height="631" alt="image" src="https://github.com/user-attachments/assets/83074774-1589-433d-a094-5d65a402b091" />

## Task 6: Create a volume

<img width="603" height="577" alt="image" src="https://github.com/user-attachments/assets/d7272db1-a2d5-447e-821e-0f44eef1cbe8" />

## Task 7: Attach it to your instance

<img width="573" height="194" alt="image" src="https://github.com/user-attachments/assets/d13d7f8c-0933-4930-8549-c8b2dd6952ba" />

## Task 8: Initialise and mount the volume, inside the instance

<img width="452" height="417" alt="image" src="https://github.com/user-attachments/assets/fe6e9054-62ae-4c8b-b7ee-4e6d88e41ea5" />

<img width="1016" height="206" alt="image" src="https://github.com/user-attachments/assets/6b23b660-0051-44f4-a1a2-d4167191940b" />

## Task 9: Create and activate a Python virtual environment

<img width="1101" height="804" alt="image" src="https://github.com/user-attachments/assets/7cf75646-69c0-439f-af1a-43a2d8a220e4" />

## Task 10: Install the OpenStack client tools

<img width="1222" height="55" alt="image" src="https://github.com/user-attachments/assets/3b7323da-c0db-4c57-b6ab-b56f1e11c050" />

<img width="381" height="61" alt="image" src="https://github.com/user-attachments/assets/551f7648-2e17-43c4-8bd2-11799bfa0fe4" />

## Task 11: Download and source your credentials (RC file)

<img width="1071" height="69" alt="image" src="https://github.com/user-attachments/assets/11fca514-1faf-495a-8c69-ce204b988ca8" />

<img width="590" height="109" alt="image" src="https://github.com/user-attachments/assets/07007880-234c-4a10-a91a-41bdc48dd33f" />

## Task 13: Create your network, subnet, and router

<img width="655" height="836" alt="image" src="https://github.com/user-attachments/assets/11497216-80c0-4c7b-9fd5-125c033fdf75" />

## Task 14: Launch your VM

<img width="1085" height="723" alt="image" src="https://github.com/user-attachments/assets/abbfb4e9-3cc8-4967-a2db-ef8f8749a0dc" />

## Task 15: Verify the instance came up

<img width="1746" height="758" alt="image" src="https://github.com/user-attachments/assets/49ebb12b-85f6-4441-a711-224bcb71784c" />

## Task 16: Allocate and associate a floating IP

<img width="1004" height="408" alt="image" src="https://github.com/user-attachments/assets/44633b8d-8454-42c4-aca2-2dd33cc728f7" />

## Task 17: Log in to your CLI-created VM

<img width="759" height="810" alt="image" src="https://github.com/user-attachments/assets/839bf59b-4aea-4c5e-908a-9abfccf1b1fb" />

## Task 19: Download a clouds.yaml file

<img width="1122" height="108" alt="image" src="https://github.com/user-attachments/assets/d39f1053-6196-47c6-be65-e0e1fb6a0633" />

## Task 20: Write a first connection script

<img width="539" height="176" alt="image" src="https://github.com/user-attachments/assets/e3c7e66b-e68b-4c6a-83fc-751d68720656" />

<img width="655" height="183" alt="image" src="https://github.com/user-attachments/assets/2f43a66e-d494-4ab0-8c24-5807593f4981" />

## Task 21: Search for one specific server by name

<img width="1009" height="229" alt="image" src="https://github.com/user-attachments/assets/f739ec52-fa0e-4e7f-8fd6-ae34ca357052" />

<img width="1207" height="189" alt="image" src="https://github.com/user-attachments/assets/2de72177-5703-4c9e-9e48-20ae9fe15188" />

## Task 22: Find your server and read its addresses

<img width="1217" height="86" alt="image" src="https://github.com/user-attachments/assets/50d453be-9c9e-465e-84bb-6c7152f55813" />

## Task 23: Delete the CLI-created resources, in dependency order

<img width="895" height="140" alt="image" src="https://github.com/user-attachments/assets/e1c82a35-2394-4954-8bff-8a79ff47f2bb" />

## Task 24: Delete the dashboard-created resources


## Task 25: Secure or remove your credentials file

<img width="639" height="47" alt="image" src="https://github.com/user-attachments/assets/363733a9-2e89-4a51-a9dd-512067e0bc58" />

# Reflection

## 1. Dashboard Wizard vs CLI

The dashboard wizard hides many of the individual steps behind a single workflow. The CLI required me to explicitly create the network, create the subnet, create the router, connect the subnet to the router, set the external gateway, create the security group, create the server, allocate a floating IP, and associate the floating IP with the server. The CLI therefore gave me more direct control and made the dependencies between resources more obvious.

## 2. Floating IP and NAT/Masquerade

A floating IP provides a publicly routable IP address that can be associated with an OpenStack instance. It allows the instance to communicate with external networks while keeping its private fixed IP on the internal network. This is related to the NAT/masquerade work from Lab 3.1 because the router translates traffic between the private internal address and the external network. A floating IP provides a stable external address that can be mapped to the instance.

## 3. Why Run Commands From Inside a VM?

The lab required the commands to be run from inside a VM because the lab environment was designed so that access to the OpenStack API was available from the provided cloud environment. Running the commands from the VM also ensured that the required OpenStack tools, Python environment, credentials, and network access were available. It provided a consistent environment for all students.

## 4. Python Virtual Environment

The Python virtual environment isolates the OpenStack client tools and their Python dependencies from the system-wide Python installation. This allows the lab to use specific package versions without affecting other software on the VM. If the OpenStack tools were installed system-wide, they could conflict with other Python packages or applications, and installing or upgrading packages could break software that depends on different versions.

## 5. RC File vs clouds.yaml

The RC file and `clouds.yaml` provide the same basic OpenStack authentication information, such as the authentication URL, username, project, and region. The difference is how the information is supplied. The RC file is a shell script that sets environment variables when it is sourced, and the OpenStack CLI reads those environment variables. The SDK instead reads the configuration from `clouds.yaml` and uses the named cloud configuration when creating its connection. In both cases, the underlying OpenStack API receives the necessary authentication and project information and uses it to make API calls.

## 6. Resource Deletion Order

The resources must be deleted in a specific order because OpenStack resources depend on each other. For example, the floating IP must be detached from the server before it can be deleted, and the subnet must be removed from the router before the router can be deleted. The network cannot be deleted while a subnet still exists on it. Therefore, the dependencies must be removed first before the resources they depend on can be safely deleted.
