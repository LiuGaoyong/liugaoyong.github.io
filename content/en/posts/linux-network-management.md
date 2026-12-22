---
title: "Linux Network Management"
date: 2018-04-24T18:09:19+08:00
draft: false
slug: "linux-network-management"
categories:
  - "Linux Ops"
  - "System Administration"
tags:
  - "Linux"
  - "Network"
---

**Changelog**

> 2018-04-25: Created

---

### Networking Protocols

#### Four-Layer TCP/IP Model

![](http://p7b7this6.bkt.clouddn.com/18-4-25/79196621.jpg)

#### Packet Headers

![](http://p7b7this6.bkt.clouddn.com/18-4-25/38309777.jpg)
![](http://p7b7this6.bkt.clouddn.com/18-4-25/35269192.jpg)

#### TCP Three-Way Handshake and Four-Way Teardown

![](http://p7b7this6.bkt.clouddn.com/18-4-25/52246500.jpg)

### Network Configuration

#### Command-Line Configuration (<mark>takes effect immediately; lost after restarting networking</mark>)

##### `ifconfig`
##### `ip` (from the `iproute2` package)

#### Configuration Files (<mark>persists; takes effect after restarting networking</mark>)

##### Global Network Configuration

```sh
vim /etc/sysconfig/network
```

##### Interface Configuration

```sh
vim /etc/sysconfig/network-scripts/ifcfg-eth0
```

##### Static Route Configuration

```sh
vim /etc/sysconfig/network-scripts/route-eth0
```
