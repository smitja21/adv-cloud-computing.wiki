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

<img alt="image" src="https://github.com/user-attachments/assets/acaf35cb-dd70-4097-afbb-fb588d3ae19d" />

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

## Task 4: Verify the inversion

<img alt="image" src="https://github.com/user-attachments/assets/7d52834c-ecdd-443d-b6d9-d9a1023cf5a6" />

| Question / Command | Before Xen (Bare Metal) | After Xen (Domain-0) | Notes & Differences |
| :--- | :--- | :--- | :--- |
| **`sudo xl list`** | N/A | `Domain-0` (ID: 0, Mem: 15924 MiB, VCPUs: 8) | **Domain-0 appears:** Linux is now running as Guest #0 under the Xen Hypervisor. |
| **`sudo xl info \| head -n 25`** | N/A | Shows host `samjoshprecision`, Xen 4.11.4-pre, 8 CPUs, total memory 16275 MiB | Displays the underlying Xen hypervisor details and hardware topology. |
| **`uname -r`** | `5.4.0-216-generic` | `5.4.0-216-generic` | **Same kernel string:** The Linux kernel version is identical, but it is now booted as a PV/PVH dom0 kernel loaded by Xen (GRUB booted Xen first, then Xen booted Linux). |
| **`free -h`** (Total Mem) | `15Gi` | `15Gi` | Total allocated memory to dom0 remains effectively identical (`15Gi`). |
| **`free -h`** (Used Mem) | `211Mi` | `215Mi` | Slightly higher memory usage (~4MiB increase). |
| **`free -h`** (Free Mem) | `14Gi` | `14Gi` | Unused RAM remains at `14Gi`. |
| **`free -h`** (Buff/Cache) | `384Mi` | `299Mi` | Buffer/Cache dropped slightly from `384Mi` to `299Mi`. |
| **`free -h`** (Available) | `15Gi` | `14Gi` | Available memory shows `14Gi` post-Xen vs `15Gi` pre-Xen due to buffer changes and minor Xen overhead. |
| **`sudo xl dmesg \| grep -i "Xen version"`** | N/A (Linux `dmesg` gave no output) | `(XEN) Xen version 4.11.4-pre (...)` | Confirms the Xen hypervisor binary itself loaded before Linux. |

## Task 6: Get acquainted with xl

| Command | Key Values Captured from Screen | Observation 1 (Journal) | Observation 2 (Journal) |
| :--- | :--- | :--- | :--- |
| **`sudo xl info`** | • `xen_caps`: `xen-3.0-x86_64 xen-3.0-x86_32p hvm-3.0-x86_32 hvm-3.0-x86_32p hvm-3.0-x86_64`<br>• `virt_caps`: `hvm hvm_directio`<br>• `xen_scheduler`: `credit`<br>• `total_memory`: `16275` MiB<br>• `free_memory`: `128` MiB<br>• `nr_cpus`: `8` (4 cores / 2 threads) | The `xen_caps` line lists both `xen-3.0` (PV) and `hvm-3.0` (HVM), confirming this host natively supports both Para-Virtualization and Hardware-assisted Virtualization. | The host detects 8 logical CPUs and 16,275 MiB total RAM, using Xen's default `credit` scheduler with 128 MiB unallocated host memory remaining. |
| **`sudo xl list -l`** | *(Not run on terminal yet)* | Outputs the complete low-level JSON/S-expression representation of Domain-0 as configured by Xen at boot time (`domain_config`, `c_info`, `b_info`). | Displays Dom0's specific resource parameters, including `max_memkb`, `target_memkb`, and virtual CPU binding (`vcpus`). |
| **`sudo xl uptime`** | *(Not run yet — `xl list` showed Dom0 state time as 49.3s)* | Displays a clean overview of each active domain alongside its running time formatted in days, hours, minutes, and seconds. | Demonstrates that Xen tracks VM uptime independently from Dom0’s internal Linux uptime counter. |
| **`sudo xl sched-credit`** | • Scheduler Type: `credit`<br>• Default Weight: `256` *(standard)* | Confirms Dom0's CPU scheduling is managed by Xen's `credit` scheduler using an assigned weight (typically `256`) and cap (`0` / uncapped). | Weight determines Dom0's proportional CPU allocation relative to guest VMs under heavy CPU contention. |
| **`sudo xentop`** | *(Not run on terminal yet)* | Provides a dynamic, `top`-like interface displaying live CPU percentage, memory allocation, network interfaces (VIFs), and disk I/O per domain. | Shows that Dom0 currently holds almost the entirety of system RAM (~15.5 GB), which will require dynamic memory ballooning when launching guest domains. |