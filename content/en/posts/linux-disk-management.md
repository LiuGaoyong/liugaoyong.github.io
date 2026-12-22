---
title: "Linux Disk Management"
date: 2018-04-29T18:09:19+08:00
draft: false
slug: "linux-disk-management"
categories:
  - "Linux Ops"
  - "System Administration"
tags:
  - "Linux"
  - "Disk"
---

**Changelog**

> - 2018-04-29: Created
> - 2026-12-22: Filled in disk inspection, MBR/GPT partitioning, filesystem formatting, UUID-based `/etc/fstab` mounting, Swap management, and LVM basics

---

### 1. Inspecting Disks, Partitions & Usage

```bash
lsblk -f             # Tree view of block devices, partitions, filesystem types, UUIDs, and mount points
sudo fdisk -l        # Detailed partition tables
sudo blkid           # Partition UUIDs and filesystem types
df -hT               # Mounted filesystem capacity and types
du -sh /var/log/*    # Disk usage summary per directory/file
```

---

### 2. Partitioning: MBR vs. GPT

- **MBR (Master Boot Record)**: Legacy layout, up to 4 primary partitions and **2 TB** max disk size (`fdisk`);
- **GPT (GUID Partition Table)**: Modern standard supporting disks > 2 TB, up to 128 partitions by default, and backup header tables (`parted`, `gdisk`, or modern `fdisk`).

#### Creating a GPT Partition with `parted` (double-check device name before running!)

```bash
sudo parted /dev/sdb mklabel gpt
sudo parted -a optimal /dev/sdb mkpart primary ext4 0% 100%
sudo partprobe /dev/sdb   # Inform kernel of updated partition table
```

---

### 3. Filesystem Formatting & Checking

The two most common Linux journaling filesystems are **`ext4`** (general-purpose, supports growing and offline shrinking) and **`xfs`** (default on RHEL/CentOS 7+, strong large-file parallel I/O, grow-only):

```bash
sudo mkfs.ext4 /dev/sdb1
# or:
sudo mkfs.xfs /dev/sdb1

# Check/repair filesystem (always unmount first!)
sudo umount /dev/sdb1
sudo fsck -f /dev/sdb1      # For XFS use: sudo xfs_repair /dev/sdb1
```

---

### 4. Mounting & Persistent `/etc/fstab`

#### 1. Temporary Mount & Unmount

```bash
sudo mkdir -p /data
sudo mount /dev/sdb1 /data
# If umount reports "target is busy", inspect with `lsof +D /data` or `fuser -m /data`
sudo umount /data
```

#### 2. Persistent Mount Using UUID

Device names (`/dev/sdX`) can shift across reboots, so always mount by **UUID** in `/etc/fstab`:

```bash
sudo blkid /dev/sdb1
# Example: /dev/sdb1: UUID="a1b2c3d4-..." TYPE="ext4"
```

Append to `/etc/fstab`:

```text
UUID=a1b2c3d4-xxxx-xxxx-xxxx-xxxxxxxxxxxx  /data  ext4  defaults,noatime  0  2
```

> <mark>Critical safety check</mark>: Always run `sudo mount -a` immediately after editing `/etc/fstab` to confirm zero syntax or mount errors before rebooting.

---

### 5. Swap Space Management

Creating a swap file requires no repartitioning:

```bash
sudo fallocate -l 4G /swapfile    # Use dd if filesystem does not support fallocate
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
swapon --show

# Persist in /etc/fstab:
# /swapfile  none  swap  sw  0  0
```

---

### 6. LVM (Logical Volume Manager) Basics

For data volumes that may need online expansion (such as compute-node `/home` or `/scratch`), LVM abstracts disks into Physical Volumes (PV) → Volume Groups (VG) → Logical Volumes (LV):

```bash
sudo pvcreate /dev/sdb1                       # 1. Initialize PV
sudo vgcreate vg_data /dev/sdb1               # 2. Create VG
sudo lvcreate -l 100%FREE -n lv_work vg_data  # 3. Create LV
sudo mkfs.ext4 /dev/vg_data/lv_work           # 4. Format and mount

# Later online expansion after adding /dev/sdc1 (-r resizes the filesystem automatically):
# sudo vgextend vg_data /dev/sdc1
# sudo lvextend -r -l +100%FREE /dev/vg_data/lv_work
```
