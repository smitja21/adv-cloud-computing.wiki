# Lab 4.1: Configuring Guest Disks - Attaching, Partitioning, and Sharing Block Storage

## Task 1: Create a logical volume for guest storage 

<img width="745" height="245" alt="image" src="https://github.com/user-attachments/assets/95d53dfa-eef6-4472-8c98-9b977c4fc3c0" />

## Task 2: Add a second disk to the diskspec

<img width="793" height="385" alt="image" src="https://github.com/user-attachments/assets/491bf4bd-087a-4726-8ea7-64fe8d6c04fb" />

Modified clone1.cfg to have 2nd disk

## Task 3: Restart the guest so it sees the new disk

<img width="442" height="43" alt="image" src="https://github.com/user-attachments/assets/a2fe7731-470a-4051-a29e-f612df6a740c" />

Stopped vm

<img width="609" height="113" alt="image" src="https://github.com/user-attachments/assets/f5a67633-c2ba-4de6-b5a6-ef96be68b1ff" />

Created vm again

<img width="405" height="89" alt="image" src="https://github.com/user-attachments/assets/b9ecf96a-d377-4665-93b0-36693417a724" />

Connected to guest and verified it had the 2nd disk - `sudo xl console clone1`

## Task 4: Create a partition with fdisk

<img width="544" height="701" alt="image" src="https://github.com/user-attachments/assets/ba0dd7de-3b1e-45e0-a976-895d70478b4d" />

Created new partition with default config

<img width="409" height="154" alt="image" src="https://github.com/user-attachments/assets/5e8c9a31-433f-4f05-a3fc-749da0c9a32a" />

Verified creation of partition 

## Task 5: Format the partition as ext4

<img width="489" height="215" alt="image" src="https://github.com/user-attachments/assets/5529d6ad-4d5c-4cba-ab91-8c5b970fde19" />

<img width="489" height="215" alt="image" src="https://github.com/user-attachments/assets/6abf5031-3f6f-4f6f-95ad-7989b2c5e5b2" />

## Task 6: Mount the filesystem

<img width="381" height="94" alt="image" src="https://github.com/user-attachments/assets/954ae242-bb2c-4e29-aeeb-1f73df97b368" />

Mounted filesystem

<img width="627" height="128" alt="image" src="https://github.com/user-attachments/assets/fd444ed6-7947-43ac-bf88-9c9a4680da00" />

Created test file onto the new filesystem

## Task 7: Make the mount persistent

<img width="593" height="309" alt="image" src="https://github.com/user-attachments/assets/94e278f0-1a4c-4375-bef1-58ae0fb0d3ce" />

<img width="383" height="121" alt="image" src="https://github.com/user-attachments/assets/e975d4df-a7d6-4e73-a253-f30dbf1308c6" />

Formatting creates a filesystem on the partition while mounting allows it to be used by the operating system

## Task 8: Hand the volume off, cleanly

<img width="577" height="90" alt="image" src="https://github.com/user-attachments/assets/a83f02e9-094f-43a0-b365-ceba6184ba64" />

Creating test message and unmounting

<img width="417" height="53" alt="image" src="https://github.com/user-attachments/assets/9dedd50c-df6e-48a3-8519-fa4ead0920a4" />

Shutdown clone1

<img width="795" height="378" alt="image" src="https://github.com/user-attachments/assets/f48aea8a-5777-4eca-8b9b-dcde4a07fcb4" />

Modified clone2 to have the shared storagevol

<img width="679" height="139" alt="image" src="https://github.com/user-attachments/assets/3570893c-df9a-4980-8e37-cc665524a205" />

Created clone2, had to use the lvcreate command first

<img width="306" height="113" alt="image" src="https://github.com/user-attachments/assets/90e2673c-f213-4469-ace0-df2829f7fe3f" />

Confirmed the disk is attached

<img width="410" height="107" alt="image" src="https://github.com/user-attachments/assets/0fb0b4bd-6aae-42cd-97b9-39010a815448" />

Created mount and verified could access file on it

# Reflection Record

## 1. Virtualisation Boundary

You performed six operations — `lvcreate`, editing the diskspec, `fdisk`, `mkfs.ext4`,
`mount`, and editing `fstab`.

For each operation, state whether it ran in **dom0** or in the **guest**, and explain
why it belongs on that side of the virtualisation boundary.

| Operation | Where? (dom0 / guest) | Why does it belong there? |
|---|---|---|
| `lvcreate` | dom0 | Creates the logical volume that provides storage for the guest. |
| Editing the diskspec | dom0 | The diskspec defines which storage is presented/attached to the guest. |
| `fdisk` | guest | Partitions the disk as seen by the guest OS. |
| `mkfs.ext4` | guest | Creates the ext4 filesystem that the guest will use. |
| `mount` | guest | Mounts the filesystem so it can be accessed by the guest OS. |
| Editing `fstab` | guest | Configures the guest OS to automatically mount the filesystem at boot. |

### Answer

> 


---

## 2. Full Storage Stack

Draw the full stack for a single write to:

`/mnt/storage/test.txt`

Show the path from the **application in the guest**, through `xvdb1`, the
**diskspec**, the **LVM logical volume**, and finally to the **physical disk**.

### Storage Stack

```text
Application
     ↓
/mnt/storage/test.txt
     ↓
     
     ↓
xvdb1
     ↓
     
     ↓
Diskspec
     ↓
     
     ↓
LVM Logical Volume
     ↓
     
     ↓
Physical Disk
