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




