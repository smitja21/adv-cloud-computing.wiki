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



