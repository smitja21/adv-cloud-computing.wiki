# Lab 1.2 - Installing Xen

## Task 1: Check and enable VT-x / AMD-V

### Checking to see CPU virtualisation option is enabled

1. Booted into BIOS via F2

2. Went into Virtualization Support - Virtualisation

<img alt="image" src="https://github.com/user-attachments/assets/9623da8b-6316-49d4-b565-0b83366ee274" />

Verified that Virtualisation is installed

| **Component** | **Specification** |
|---------------|-------------------|
| **Model** | Dell Precision Tower 3620 |
| **Service Tag** | 9FK31H2 |
| **Processor (CPU)** | Intel Core i7-6700 @ 3.40 GHz |
| **Memory (RAM)** | 16 GB (2 × 8 GB) DDR4-2133 MHz |
| **Storage** | 256 GB SATA SSD |
| **Graphics Card (GPU)** | NVIDIA Quadro M2000 |

## Task 2: Install the base system

<img alt="image" src="https://github.com/user-attachments/assets/12f0a2a6-227b-4026-a081-cbcd0ed31987" />

Set main OS to 50GB

<img width alt="image" src="https://github.com/user-attachments/assets/7ad2ac89-5f08-434d-8db3-ddfa96238997" />

Confirmed networking was working

## Task 3: Install the hypervisor

<img width="1920" height="1440" alt="image" src="https://github.com/user-attachments/assets/acaf35cb-dd70-4097-afbb-fb588d3ae19d" />

| Command | Metric / Key | Value |
| :--- | :--- | :--- |
| **uname -r** | Kernel Version | `5.4.0-216-generic` |
| **free -h** | Total RAM | `15Gi` |
| | Used RAM | `211Mi` |
| | Free RAM | `14Gi` |
| | Shared RAM | `1.0Mi` |
| | Buff/Cache | `384Mi` |
| | Available RAM | `15Gi` |
| | Total Swap | `4.0Gi` |
| | Used Swap | `0B` |
| | Free Swap | `4.0Gi` |
| **sudo dmesg \| grep -i hypervisor** | Output | *(empty / no hypervisor detected)* |

Before state so we could contrast later on

