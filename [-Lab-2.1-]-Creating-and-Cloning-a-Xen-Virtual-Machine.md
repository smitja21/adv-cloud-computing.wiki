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
