---
title: "Installing Gentoo Linux"
date: 2018-06-02T19:58:44+08:00
draft: false
slug: "gentoo-install"
categories:
  - "Linux Ops"
  - "Gentoo"
tags:
  - "Linux"
  - "Gentoo"
---

**Changelog**

> 2018-06-02: Created

## Preparing the Installation Environment

### Boot Environment

> You can use an existing Linux environment, or preferably the official Gentoo [LiveCD](https://www.gentoo.org/downloads/) as illustrated below:
![](http://p7b7this6.bkt.clouddn.com/18-6-2/82978522.jpg)
![](http://p7b7this6.bkt.clouddn.com/18-6-2/518881.jpg)
![](http://p7b7this6.bkt.clouddn.com/18-6-2/96020345.jpg)

### Configuring Networking

> Network setup inside a VM is straightforward—the LiveCD usually connects automatically. For details, see the [official Gentoo Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Networking).
![](http://p7b7this6.bkt.clouddn.com/18-6-2/83910657.jpg)

### Enabling `sshd`

> Start the SSH daemon with `/etc/init.d/sshd start`.
> Edit `/etc/ssh/sshd_config` with `vi` to enable password authentication:
![](http://p7b7this6.bkt.clouddn.com/18-6-2/73642801.jpg)

## Preparing the Disk

### Default Partition Layout

![](http://p7b7this6.bkt.clouddn.com/18-6-2/41447592.jpg)

### Creating the Partition Table

> Partition the disk with `fdisk` to achieve the layout shown below:
![](http://p7b7this6.bkt.clouddn.com/18-6-2/40478433.jpg)

### Creating Filesystems

```bash
mkfs.ext2 -T small /dev/sda2

mkfs.ext4 -T small /dev/sda5
mkfs.ext4 -T small /dev/sda6
```

### Activating Swap

```bash
mkswap /dev/sda3
swapon /dev/sda3
```

### Mounting Partitions

![](http://p7b7this6.bkt.clouddn.com/18-6-2/97976949.jpg)
![](http://p7b7this6.bkt.clouddn.com/18-6-2/23441804.jpg)

## Installing the Gentoo Stage3 Tarball

### Download Stage3

> Download the official [stage3 archive](https://www.gentoo.org/downloads/) and place it under `/mnt/gentoo` on the LiveCD.

### Verify (Optional) and Extract Stage3

> Refer to the [official Stage installation guide](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Stage):

```bash
cd /mnt/gentoo

xz -d stage3-*
tar xvf stage3*

# Alternative:
# tar xvjpf stage3-*.tar.bz2 --xattrs --numeric-owner
```

### Configuring Compile Options

> Portage reads its settings from `/etc/portage/make.conf`. Edit `vi /mnt/gentoo/etc/portage/make.conf`:
![](http://p7b7this6.bkt.clouddn.com/18-6-12/29231760.jpg)

## Installing the Gentoo Base System

### Entering the Chroot Environment

```bash
# Select a fast mirror (e.g., 163 mirror in China)
mirrorselect -i -o >> /mnt/gentoo/etc/portage/make.conf

# Configure Gentoo ebuild repository
mkdir /mnt/gentoo/etc/portage/repos.conf
cp /mnt/gentoo/usr/share/portage/config/repos.conf \
   /mnt/gentoo/etc/portage/repos.conf/gentoo.conf

# Copy DNS configuration so networking works inside chroot
cp -L /etc/resolv.conf /mnt/gentoo/etc/

# Mount pseudo-filesystems (/proc, /sys, /dev)
# --make-rslave is required if installing systemd later
mount -t proc /proc /mnt/gentoo/proc
mount --rbind /sys /mnt/gentoo/sys
mount --make-rslave /mnt/gentoo/sys
mount --rbind /dev /mnt/gentoo/dev
mount --make-rslave /mnt/gentoo/dev

# Chroot into the new environment
chroot /mnt/gentoo /bin/bash
source /etc/profile             # Reload environment variables
export PS1="(chroot) $PS1"      # Distinguish the chroot prompt

# Mount the /boot partition
mkdir /boot
mount /dev/sda2 /boot
```

### Configuring Portage

```bash
# Install an ebuild repository snapshot from the web
emerge-webrsync

# Sync the Portage ebuild tree
emerge --sync

# Choose an appropriate profile
eselect profile list
eselect profile set NUMBER

# Update the @world set
emerge --ask --update --deep --newuse @world
```

### Configuring Timezone and Locale

```bash
# Configure timezone
ls /usr/share/zoneinfo
echo "Asia/Shanghai" > /etc/timezone
emerge --config sys-libs/timezone-data

# Configure locales (US and CN)
echo 'en_US ISO-8859-1
en_US.UTF-8 UTF-8
zh_CN GBK
zh_CN.UTF-8 UTF-8
' >> /etc/locale.gen
locale-gen

eselect locale list
eselect locale set NUMBER

# Reload environment
env-update && source /etc/profile && export PS1="(chroot) $PS1"
```

## Configuring the Linux Kernel

### Install Kernel Sources

```bash
emerge --ask sys-kernel/gentoo-sources

ls -l /usr/src/linux
```

### Manual Kernel Configuration & Build

> See the [Gentoo Kernel Configuration Guide](https://wiki.gentoo.org/wiki/Kernel/Gentoo_Kernel_Configuration_Guide):

```bash
cd /usr/src/linux
# Configure kernel
make menuconfig

# Compile kernel and modules
make && make modules_install
# Install kernel
make install
```

## Configuring the System

### Filesystem Table (`/etc/fstab`)

![](http://p7b7this6.bkt.clouddn.com/18-6-2/34674673.jpg)

### Set Root Password

`passwd root`

## Installing System Tools

### Vim

`emerge --ask vim`

### Wireless Firmware

`emerge sys-kernel/linux-firmware`

### `wpa_supplicant`

`emerge wpa_supplicant`

### DHCP Client

`emerge dhcpcd`

### PPPoE Client

`emerge --ask net-dialup/ppp`

### System Logger

```bash
emerge syslog-ng
rc-update add syslog-ng default
```

### Cron Daemon

```bash
emerge --ask sys-process/cronie
rc-update add cronie default
crontab /etc/crontab
```

## Configuring the Bootloader

```bash
echo 'GRUB_PLATFORMS="efi-64"' >> /etc/portage/make.conf
emerge --ask sys-boot/grub:2

grub-install --target=x86_64-efi --efi-directory=/boot

grub-mkconfig -o /boot/grub/grub.cfg

reboot
```
