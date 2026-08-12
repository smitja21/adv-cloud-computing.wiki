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

`sudo xen-create-image --hostname=lab41img --lvm=ubuntu-vg --dist=trusty --memory=512M --dhcp`

<img width="746" height="870" alt="image" src="https://github.com/user-attachments/assets/4cfa7a2e-d19e-4ee7-97bb-2faf0591b2d4" />

## Task 4: Verify the disk: LVM volumes

<img width="747" height="155" alt="image" src="https://github.com/user-attachments/assets/c843d67e-76cc-4b53-a97f-6287aff7f1a1" />

## Task 5: Verify the configuration: the guest’s .cfg file

<img width="556" height="796" alt="image" src="https://github.com/user-attachments/assets/c7e58e9a-66e4-468f-8320-eea7163fbcbb" />

## Task 6: Verify the OS: boot the guest and log in


