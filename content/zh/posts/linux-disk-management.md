---
title: "Linux磁盘管理"
date: 2018-04-29T18:09:19+08:00
draft: false
slug: "linux-disk-management"
categories:
  - "Linux运维"
  - "系统管理"
tags:
  - "Linux"
  - "Disk"
---

**更新日志**

> - 2018-04-29：创建
> - 2026-12-22：补全磁盘查看、MBR/GPT 分区、文件系统格式化、UUID 持久挂载、Swap 与 LVM 逻辑卷基础内容

---

### 一、查看磁盘、分区与空间占用

```bash
lsblk -f             # 以树状直观展示所有块设备、分区、文件系统类型、UUID 与挂载点（最常用）
sudo fdisk -l        # 查看磁盘分区表详情
sudo blkid           # 查看各分区的 UUID 与文件系统类型
df -hT               # 查看已挂载分区的容量使用率与文件系统类型
du -sh /var/log/*    # 统计指定目录下各子目录/文件的实际磁盘占用
```

---

### 二、磁盘分区：MBR 与 GPT

- **MBR（Master Boot Record）**：传统分区表，最多 4 个主分区（或 3 主 + 1 扩展分区），单盘最大支持 **2 TB**，常用工具 `fdisk`；
- **GPT（GUID Partition Table）**：现代标准，突破 2 TB 限制且默认支持 128 个分区，自带备份分区表，推荐使用 `parted` 或新版 `gdisk` / `fdisk`。

#### 使用 `parted` 创建 GPT 分区示例（操作前务必确认盘符，避免误抹数据！）

```bash
sudo parted /dev/sdb mklabel gpt
sudo parted -a optimal /dev/sdb mkpart primary ext4 0% 100%
sudo partprobe /dev/sdb   # 通知内核刷新分区表
```

---

### 三、格式化文件系统与一致性检查

Linux 最常用的两种本地日志文件系统为 **`ext4`**（通用稳定，支持在线扩容及离线缩容）与 **`xfs`**（RHEL/CentOS 7+ 默认，大文件高并发 I/O 优秀，仅支持扩容不支持缩容）：

```bash
sudo mkfs.ext4 /dev/sdb1    # 格式化为 ext4
# 或：
sudo mkfs.xfs /dev/sdb1     # 格式化为 xfs

# 文件系统错误检查（务必先卸载分区再修复！）
sudo umount /dev/sdb1
sudo fsck -f /dev/sdb1      # xfs 使用 xfs_repair /dev/sdb1
```

---

### 四、挂载与 `/etc/fstab` 开机自动挂载

#### 1. 临时挂载与卸载

```bash
sudo mkdir -p /data
sudo mount /dev/sdb1 /data
# 卸载前若提示 target is busy，可用 lsof +D /data 或 fuser -m /data 排查占用进程
sudo umount /data
```

#### 2. 持久化挂载（推荐使用 UUID）

因为多块硬盘重启后 `/dev/sdX` 盘符可能飘移，`/etc/fstab` 中应统一使用 `blkid` 查到的 **UUID**：

```bash
sudo blkid /dev/sdb1
# 输出示例：/dev/sdb1: UUID="a1b2c3d4-..." TYPE="ext4"
```

在 `/etc/fstab` 尾部追加一行：

```text
UUID=a1b2c3d4-xxxx-xxxx-xxxx-xxxxxxxxxxxx  /data  ext4  defaults,noatime  0  2
```

> <mark>关键安全校验</mark>：编辑 `/etc/fstab` 后**重启前务必执行 `sudo mount -a`** 测试挂载，若无任何报错再重启，避免写错配置导致系统无法正常启动进入紧急模式。

---

### 五、Swap 交换空间管理

当物理内存紧张时，可快速创建 Swap 文件（无需重新分区）：

```bash
sudo fallocate -l 4G /swapfile    # 若底层文件系统不支持 fallocate，改用 dd
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
swapon --show                     # 验证 Swap 已启用

# 开机自动挂载：在 /etc/fstab 中追加
# /swapfile  none  swap  sw  0  0
```

---

### 六、LVM 逻辑卷管理简介

对于需要动态扩容的数据盘（如计算节点 `/home` 或 `/scratch`），推荐使用 **LVM（Logical Volume Manager）**：物理卷（PV）→ 卷组（VG）→ 逻辑卷（LV）：

```bash
sudo pvcreate /dev/sdb1                     # 1. 初始化物理卷
sudo vgcreate vg_data /dev/sdb1             # 2. 创建卷组
sudo lvcreate -l 100%FREE -n lv_work vg_data # 3. 创建逻辑卷
sudo mkfs.ext4 /dev/vg_data/lv_work         # 4. 格式化并挂载

# 日后加盘在线扩容示例（-r 自动同步扩展底层文件系统）：
# sudo vgextend vg_data /dev/sdc1
# sudo lvextend -r -l +100%FREE /dev/vg_data/lv_work
```
