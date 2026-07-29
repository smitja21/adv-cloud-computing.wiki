# Lab 2.1: Creating and Cloning a Xen Virtual Machine

## Task 1: Create a logical volume for the guest

### Find the name of our volume group with the command : vgs
```
sam_josh@samjoshprecision:~$ sudo vgs
[sudo] password for sam_josh:
  VG        #PV #LV #SN Attr   VSize    VFree
  ubuntu-vg   1   1   0 wz--n- <236.47g <186.47g
```

### Now create a new volume for our guest with the command:
```
sam_josh@samjoshprecision:~$ sudo lvcreate -L 10G -n lab2_1_vol /dev/ubuntu-vg
  Logical volume "lab2_1_vol" created.
```
### This will give us a volume named lab2_1_vol.

```
sam_josh@samjoshprecision:~$ sudo lvs
  LV         VG        Attr       LSize  Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
  lab2_1_vol ubuntu-vg -wi-a----- 10.00g
  ubuntu-lv  ubuntu-vg -wi-ao---- 50.00g
````

```
sam_josh@samjoshprecision:~$ ls -l /dev/ubuntu-vg/lab2_1_vol
lrwxrwxrwx 1 root root 7 Jul 27 22:33 /dev/ubuntu-vg/lab2_1_vol -> ../dm-1
```

## Task 2: Get the Ubuntu installer kernel and initrd

<img width="911" height="237" alt="image" src="https://github.com/user-attachments/assets/8445ddbc-fa7b-4cca-9445-0dfc8f6f194e" />
Creating directory and downloading

<img width="473" height="98" alt="image" src="https://github.com/user-attachments/assets/67c7de1a-78fb-439d-9479-1e16f39baed5" />
Files are present

## 1.3 Write the installer configuration file

```
sam_josh@samjoshprecision:/etc/xen$ cat lab2_1vm.cfg
# =====================================================================
# Example PV Linux guest configuration
# =====================================================================
#
# This is a fairly minimal example of what is required for a
# Paravirtualised Linux guest. For a more complete guide see xl.cfg(5)

# Guest name
name = "lab2 1vm"

# 128-bit UUID for the domain as a hexadecimal number.
# Use "uuidgen" to generate one if required.
# The default behavior is to generate a new UUID each time the guest is started.
#uuid = "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX"

# Kernel image to boot
kernel = "/var/lib/xen/images/ubuntu-netboot/trusty/vmlinuz"

# Ramdisk (optional)
ramdisk = "/var/lib/xen/images/ubuntu-netboot/trusty/initrd.gz"

# Kernel command line options
extra = "root=/dev/xvda1"

# Initial memory allocation (MB)
memory = 1024

# Maximum memory (MB)
# If this is greater than `memory' then the slack will start ballooned
# (this assumes guest kernel support for ballooning)
#maxmem = 512

# Number of VCPUS
vcpus = 1

# Network devices
# A list of 'vifspec' entries as described in
# docs/misc/xl-network-configuration.markdown
vif = [ '' ]

# Disk Devices
# A list of `diskspec' entries as described in
# docs/misc/xl-disk-configuration.txt
disk = [ '/dev/ubuntu-vg/lab2_1_vol,raw,xvda,rw' ]
```

## Task 3: Create /etc/xen/lab1 2-install.cfg

<img width="953" height="342" alt="image" src="https://github.com/user-attachments/assets/060f139b-dc4e-42bc-ac22-eb928421a699" />

**Was Renamed to /etc/xen/lab2_1vm.cfg**

<img width="804" height="59" alt="image" src="https://github.com/user-attachments/assets/f97608b2-82c8-4642-93c4-11d1239f05a4" />

## Task 4: Run the installer as a guest domain

<img width="931" height="457" alt="image" src="https://github.com/user-attachments/assets/58042c58-bd55-4c8e-8680-c272a5875ab5" />

When we went to create it, the disk failed as we created `lab2_1_vol` not `lab1_2_vol`
`disk = ['phy:/dev/ubuntu-vg/lab2_1_vol,xvda,w']`
Modified the line above

<img width="929" height="377" alt="image" src="https://github.com/user-attachments/assets/cba08449-738f-481b-b6d4-ce4cac7bbe79" />

Fix worked!

student user was created and we just followed the generic steps for install.

<img width="573" height="237" alt="image" src="https://github.com/user-attachments/assets/042bf953-f404-4e74-be60-83fa0486f978" />

We let the install use the entire disk. 

<img width="739" height="407" alt="image" src="https://github.com/user-attachments/assets/2ced2d72-02db-4690-82e9-cb2a9347a0d8" />

Completed and we had to use the destroy command

<img width="567" height="93" alt="image" src="https://github.com/user-attachments/assets/898428cc-5e35-4c02-8623-6cc81f35a61e" />

## Task 5: Write the real configuration file

Updated config file: /etc/xen/lab2_1vm.cfg

```
# ---- lab2_1vm.cfg : the finished guest ----

name   = "lab2_1vm"
memory = 1024
vcpus  = 1

# boot the guest's OWN kernel, found by reading its GRUB config
bootloader = "/usr/lib/xen-4.11/bin/pygrub"

disk = ['phy:/dev/ubuntu-vg/lab2_1_vol,xvda,w']

vif = ['mac=00:16:3e:00:00:aa,bridge=xenbr0']

on_poweroff = 'destroy'
on_reboot   = 'restart'
on_crash    = 'restart'
```
## Task 6: Start it and log in

<img width="606" height="358" alt="image" src="https://github.com/user-attachments/assets/cf92331a-e7d1-4b57-bb17-5f52954d4bba" />

Confirmed we were able to login

<img width="708" height="431" alt="image" src="https://github.com/user-attachments/assets/2bac433d-bb9a-4117-a692-784ef2680ac5" />

Confirmed is healthy virtual domain

# Part 2 — Finalise the base image

<img width="550" height="350" alt="image" src="https://github.com/user-attachments/assets/bc3e54f1-a12e-4b32-97ee-0f87d1b99e2e" />

Updated and then upgraded, nothing was needed for the upgrade.

Then was shutdown

`sudo xl shutdown lab2_1vm`

# Part 3 — Create copy-on-write clone volumes

## Task 8: Snapshot the base volume twice

<img width="733" height="112" alt="image" src="https://github.com/user-attachments/assets/a2b162ff-e26c-41a2-8bf7-724ad8a7c1ae" />

# Part 4 — Create and launch two new guests

## Task 9: Write per-clone configuration files

<img width="615" height="45" alt="image" src="https://github.com/user-attachments/assets/866819dd-6c52-454f-9d1b-b280a4d9776b" />

Copied main config for clones

Edited config, repeated for clone 2

```
# ---- clone1.cfg : the finished guest ----

name   = "clone1"
memory = 512
vcpus  = 1

# boot the guest's OWN kernel, found by reading its GRUB config
bootloader = "/usr/lib/xen-4.11/bin/pygrub"

disk = ['phy:/dev/ubuntu-vg/clone1,xvda,w']

vif = ['mac=00:16:3e:00:01:aa,bridge=xenbr0']

on_poweroff = 'destroy'
on_reboot   = 'restart'
on_crash    = 'restart'
```

## Task 10: Launch the clones

<img width="596" height="156" alt="image" src="https://github.com/user-attachments/assets/6ba3105c-12ae-48f5-89da-4165c8803985" />

<img width="447" height="159" alt="image" src="https://github.com/user-attachments/assets/8639633d-2b8b-48d3-a5d2-2fe211465459" />

Reports the full base size, not the 1 GB snapshot

# Part 5 — The identity problem, and how to fix it

## Task 11: Individualise each clone

<img width="550" height="283" alt="image" src="https://github.com/user-attachments/assets/06f3cef0-dcf8-445d-81c9-3509868f1266" />

Clone1, Sam worked on Clone2

<img width="795" height="400" alt="image" src="https://github.com/user-attachments/assets/1bae054e-ce93-49c0-9d9e-bf58d5a0c581" />

Clone 1 Verfication

<img width="551" height="434" alt="image" src="https://github.com/user-attachments/assets/1aebd65a-1713-4006-818c-763ee9f8320e" />

Clone 2 Verification

**Reflection**

Before cloning a VM, the base image should be generalised by removing unique system data.

- SSH host keys – Prevents all clones sharing the same SSH identity and avoids host key warnings.
- Machine ID – Ensures each system has a unique identifier and avoids service conflicts.
- DHCP leases – Prevents IP address conflicts by forcing each clone to request a new lease.
- Shell history – Removes previous user commands and protects sensitive information.
- Log files – Gives each clone clean logs for easier troubleshooting.

# Part 6 — Automate it

## Task 12: Write a clone-and-launch script

<img width="838" height="457" alt="image" src="https://github.com/user-attachments/assets/168fa88e-190e-4a95-a0b8-011441600d7b" />

Copied script into directory

<img width="540" height="28" alt="image" src="https://github.com/user-attachments/assets/9c906844-8ea0-4552-8057-c62e475cc887" />

Made executable

<img width="635" height="299" alt="image" src="https://github.com/user-attachments/assets/25d071f7-12a7-4335-9e16-879bbf4eb166" />

Used Claude to create the script and ran it

Script:

```
#!/bin/bash
# =====================================================================
# clone-guest.sh — snapshot the base image and launch a new clone guest.
#
# Usage:
#   sudo clone-guest.sh NAME NN
#     NAME  = name for the new clone (e.g. clone3)
#     NN    = last MAC octet, two hex digits (e.g. 03)
#
# Example:
#   sudo clone-guest.sh clone3 03
#
# After the guest is up, individualise it by hand (Task 11):
#   sudo xl console NAME
# =====================================================================

set -euo pipefail

# ---- fixed settings: edit these to match your Lab 2.1 setup ----
VG="ubuntu-vg"                       # volume group name (from `vgs`)
BASE_VOL="lab2_1_vol"                # frozen base volume created in Part 1/2
BASE_CFG="/etc/xen/lab2_1vm.cfg"     # finished guest config from Task 5
XEN_DIR="/etc/xen"
SNAP_SIZE="1G"

# ---- must run on dom0, as root ----
if [ "$(id -u)" -ne 0 ]; then
    echo "Error: run this with sudo (e.g. sudo $0 NAME NN)." >&2
    exit 1
fi
if ! command -v xl >/dev/null 2>&1 || ! command -v lvcreate >/dev/null 2>&1; then
    echo "Error: xl and/or lvcreate not found. This script must run in dom0, not inside a guest." >&2
    exit 1
fi

# ---- argument check ----
if [ "$#" -ne 2 ]; then
    echo "Usage: sudo $0 NAME NN   (NN = last MAC octet, e.g. 03)"
    exit 1
fi

NAME="$1"
OCTET="$2"
CFG="${XEN_DIR}/${NAME}.cfg"
MAC="00:16:3e:00:00:${OCTET}"

if [ -e "/dev/${VG}/${NAME}" ]; then
    echo "Error: logical volume ${NAME} already exists in ${VG}." >&2
    echo "Remove it first: sudo xl destroy ${NAME}; sudo lvremove -y /dev/${VG}/${NAME}" >&2
    exit 1
fi

echo "==> Loading dm-snapshot module"
modprobe dm-snapshot

echo "==> Creating ${SNAP_SIZE} snapshot '${NAME}' from origin '${BASE_VOL}'"
lvcreate -s -L "${SNAP_SIZE}" -n "${NAME}" "/dev/${VG}/${BASE_VOL}"

echo "==> Writing ${CFG} from ${BASE_CFG}"
cp "${BASE_CFG}" "${CFG}"

# Update name, disk, and MAC in the new config (Task 9's edits, automated)
sed -i "s|^name.*=.*|name   = \"${NAME}\"|" "${CFG}"
sed -i "s|^memory.*=.*|memory = 512|" "${CFG}"
sed -i "s|^disk.*=.*|disk   = ['phy:/dev/${VG}/${NAME},xvda,w']|" "${CFG}"
sed -i "s|^vif.*=.*|vif    = ['mac=${MAC},bridge=xenbr0']|" "${CFG}"

echo "==> Starting guest '${NAME}'"
xl create "${CFG}"

echo "==> Done. '${NAME}' is running."
echo "    Check with:   sudo xl list"
echo "    Log in with:  sudo xl console ${NAME}"
echo "    Then individualise it by hand (Task 11): hostname, machine-id, SSH host keys, reboot."
```

## Task 12 Reflection

### Effort saved / expensive step
Each clone skips ~95%+ of Part 1's effort. The expensive step was the interactive
OS install (Task 4) — everything else (LVM commands, editing configs) takes
seconds; the install takes many minutes and needs a human present.

### Updating a shared base image
Never boot the production base directly. Snapshot it, patch the snapshot, test
it, then promote it to a new versioned base (`lab2_1_vol-v2`) rather than
overwriting the original. Roll new clones onto the new version incrementally;
keep the old version so you can fall back if it's broken.

### Mapping onto cloud image launch

| Lab step                              | Cloud equivalent                                                   |
|----------------------------------------|---------------------------------------------------------------------|
| Task 1–2 — LVM volume, installer kernel | Boot-disk provisioning; one-time OS install baked into the image    |
| Task 3–6 — config, install, pygrub      | Building the machine image (done once, by whoever maintains it)     |
| Part 2 — patch and freeze               | Golden-image pipeline                                               |
| Part 3 — `lvcreate -s` snapshot         | Copy-on-write instantiation — the "seconds" part                    |
| Part 4 — per-clone config, `xl create`  | Instance launch parameters                                          |
| Part 5 — hostname/machine-id/SSH keys   | **cloud-init**, run automatically on first boot from instance metadata |

Cloud does Tasks 1–6 once at image-build time, then repeats only Part 3–4 per
instance — that's why it's fast. Part 5 is what cloud-init automates.