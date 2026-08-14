# Lab 4.2: Xen-Tools

## Task 1: Confirm your prerequisites

<img width="373" height="86" alt="image" src="https://github.com/user-attachments/assets/2b4d6aaa-a690-4d03-94fb-8a338df6756e" />

Confirmed we have a usable LVM volume group

## Task 2: Install the xen-tools package

<img width="564" height="238" alt="image" src="https://github.com/user-attachments/assets/9b167f91-bb76-40e5-b0e2-e48159761660" />

Updated packages

<img width="481" height="108" alt="image" src="https://github.com/user-attachments/assets/ddf05fd4-730c-4b2f-960e-4249783386ff" />

Installed xen-tools, was already installed

## Task 3: Run xen-create-image

<img width="866" height="767" alt="image" src="https://github.com/user-attachments/assets/193d93c8-2617-47a3-8e14-20f2a569b387" />

Ran bionic instead, since trusty's filesystem was formatted by dom0's modern e2fsprogs with ext4 features (64bit, metadata_csum) that trusty's old kernel/initramfs couldn't recognise, causing false "disk errors" on every boot even though fsck confirmed the disk was clean. Bionic's tooling is new enough to be compatible with dom0's defaults, avoiding the issue.

```

```
## Task 4: Verify the disk: LVM volumes

<img width="772" height="205" alt="image" src="https://github.com/user-attachments/assets/e2ee9422-8af1-4282-a608-b8258ad52b65" />

## Task 5: Verify the configuration: the guest’s .cfg file

<img width="532" height="806" alt="image" src="https://github.com/user-attachments/assets/fa197716-b3e5-40af-afd2-b59079acc13d" />

## Task 6: Verify the OS: boot the guest and log in

<img width="614" height="481" alt="image" src="https://github.com/user-attachments/assets/9188b9ef-2e02-4524-bb7f-f454f3a0bda6" />

It worked!!

<img width="487" height="182" alt="image" src="https://github.com/user-attachments/assets/eba4ade0-518d-4b95-a7d7-9232de4ecbb8" />

Did an extra ping to verify internet connection in guest 

## Task 7: Review the build log

Ran: `sudo cat /var/log/xen-tools/lab41img.log`

<img width="885" height="383" alt="image" src="https://github.com/user-attachments/assets/df156239-47f9-49d9-8e56-0219278c1bc5" />

## Task 8: Inspect the Xen-Tools configuration file

<img width="874" height="110" alt="image" src="https://github.com/user-attachments/assets/46d6c66a-b376-4481-a183-6886600892f0" />

## Task 9: See which distributions are available

<img width="870" height="162" alt="image" src="https://github.com/user-attachments/assets/920c3b6f-562f-460a-9c5f-cfca20a7ffe7" />

## Task 10: Build a Debian-based guest

Created with `sudo xen-create-image --hostname=lab41img-deb --lvm=ubuntu-vg --dist=buster --mirror=http://archive.debian.org/debian --memory=512M --dhcp`

<img width="530" height="716" alt="image" src="https://github.com/user-attachments/assets/99f17413-2c9f-4117-8e62-bcfc5974b27b" />

<img width="516" height="217" alt="image" src="https://github.com/user-attachments/assets/6dda1556-a965-429a-8a24-c0853ec246fd" />

Logged in with the root user

## Task 11: List every Xen-Tools-managed image

<img width="361" height="449" alt="image" src="https://github.com/user-attachments/assets/99df13f4-e01b-4950-ac60-b5c8382041c5" />

## Task 12: Update an offline guest

<img width="881" height="509" alt="image" src="https://github.com/user-attachments/assets/fcc5b9ef-a299-433e-ade5-b42bb2a43218" />

The offline update mostly succeeded, but rsyslog's post-install script failed because it tried to restart the service — something that requires a running init system and /dev/pts, neither of which exist in an offline chroot. This left the package half-configured until the guest was booted for real and dpkg --configure -a was run to finish the setup.

<img width="882" height="240" alt="image" src="https://github.com/user-attachments/assets/5a837455-5a55-4b1c-8922-50dd23723b8d" />

Upgraded packages manually 

## Task 13: Delete a guest image

<img width="878" height="249" alt="image" src="https://github.com/user-attachments/assets/f5bcd89f-bc7a-4fb6-ac77-13e369f5cdcf" />

## Reflection

### 1. Manual vs. Automated Guest Creation
Manual meant you had to do everything yourself: set up the storage, install the OS, and write the config file. With the automated process, there's less chance of human error, but you can't see as much of what's going on in the backend. This actually happened to me with the trusty build, the tool picked settings I couldn't see, and the problem only showed up when I tried to boot the guest.

### 2. What debootstrap Does
debootstrap installs a Linux system into a folder or disk, without needing a normal interactive installer. It downloads the packages from a mirror and sets up just enough for the system to boot.

Since this download happens inside the xen-create-image command, if dom0 has no internet or the mirror is wrong, it just looks like xen-create-image failed. It doesn't display a clear message like "network problem," you have to know that debootstrap needs internet access to figure that out.

### 3. Option Precedence: Command Line vs. Config File vs. Defaults
If you type a flag, that wins. If you don't, it checks the config file. If the config file doesn't say anything either, it uses whatever is built into the tool.

Example from this lab: I never typed --size when creating lab41img, but it still got a 4G disk. That value came from the config file (xen-tools.conf), not a flag, not a hidden default.

### 4. Why xen-delete-image Matters
If you just delete the .cfg file yourself, the actual disk (the LVM volumes) stays behind. It's now just sitting there taking up space with nothing pointing to it.

xen-delete-image removes both the config file and the LVM volumes together, so nothing gets left behind by accident. Task 13 showed this, after deleting lab41img-deb, running lvs confirmed the volumes were actually gone too.