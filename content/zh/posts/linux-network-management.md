---
title: "Linux网络管理"
date: 2018-04-24T18:09:19+08:00
draft: false
slug: "linux-network-management"
categories:
  - "Linux运维"
  - "系统管理"
tags:
  - "Linux"
  - "Network"
aliases:
  - "/network/"
---

**更新日志**

> - 2018-04-25：创建
> - 2026-12-22：修正 `iproute2` 软件包名及“四次挥手”术语，补充 `ip`/`ss`/排错命令、`ifcfg-eth0` 静态配置模板及现代 Linux（`nmcli` / `netplan`）说明

---

### 一、网络协议基础

#### 1. TCP/IP 四层模型

![](http://p7b7this6.bkt.clouddn.com/18-4-25/79196621.jpg)

#### 2. IP 与 TCP 报文首部

![](http://p7b7this6.bkt.clouddn.com/18-4-25/38309777.jpg)
![](http://p7b7this6.bkt.clouddn.com/18-4-25/35269192.jpg)

#### 3. TCP 的三次握手与四次挥手

![](http://p7b7this6.bkt.clouddn.com/18-4-25/52246500.jpg)

- **三次握手（建立连接）**：`SYN` → `SYN + ACK` → `ACK`，确认双方收发能力与初始序列号（ISN）；
- **四次挥手（断开连接）**：`FIN` → `ACK` → `FIN` → `ACK`，因 TCP 为全双工协议，主动方与被动方需分别关闭各自的发送通道。

---

### 二、网络命令行配置（<mark>立即生效，重启网络后失效</mark>）

现代 Linux 发行版已全面使用 **`iproute2`** 套件中的 `ip` 与 `ss` 替代旧版 `net-tools` 中的 `ifconfig`、`route` 与 `netstat`：

```bash
# 查看网卡状态与 IP 地址（替代 ifconfig）
ip addr show          # 简写：ip a
ip link show          # 查看链路层状态（UP/DOWN、MAC 地址）

# 临时配置或删除 IP 地址、启停网卡
sudo ip addr add 192.168.1.125/24 dev eth0
sudo ip addr del 192.168.1.125/24 dev eth0
sudo ip link set eth0 up

# 查看与配置路由表（替代 route -n）
ip route show         # 简写：ip r
sudo ip route add default via 192.168.1.1

# 查看监听端口与网络连接（替代 netstat -tulnp）
ss -tulnp
```

#### 常用连通性与 DNS 排错命令

```bash
ping -c 4 192.168.1.1         # 测试 ICMP 连通性与往返时延
traceroute example.com        # 追踪数据包经过的路由跳点（或 tracepath / mtr）
dig example.com +short        # 查询 DNS 解析记录（或 nslookup）
curl -I https://example.com   # 检查 HTTP/HTTPS 响应头与端口连通性
```

---

### 三、配置文件持久化管理（<mark>重启网络后生效且持久保留</mark>）

#### 1. CentOS / RHEL 6–7 传统网络脚本

- **全局网络与主机名配置**：`/etc/sysconfig/network`
- **网卡静态 IP 配置示例**：`/etc/sysconfig/network-scripts/ifcfg-eth0`

```ini
DEVICE=eth0
TYPE=Ethernet
ONBOOT=yes
BOOTPROTO=static
IPADDR=192.168.1.125
PREFIX=24
GATEWAY=192.168.1.1
DNS1=223.5.5.5
DNS2=8.8.8.8
```

- **静态路由配置**：`/etc/sysconfig/network-scripts/route-eth0`（如 `10.10.0.0/16 via 192.168.1.254 dev eth0`）
- **DNS 解析文件**：`/etc/resolv.conf`

修改后重启网络服务（CentOS 6 用 `service network restart`，CentOS 7 用 `systemctl restart network`）。

#### 2. 现代 Linux 发行版配置工具

- **RHEL 8/9 / Rocky Linux / CentOS Stream**：默认使用 NetworkManager，推荐通过 `nmcli` 管理（如 `nmcli con show`、`nmcli con mod ...`、`nmcli con up ...`）；
- **Ubuntu 18.04+**：使用 **Netplan**，配置文件位于 `/etc/netplan/*.yaml`，修改后执行 `sudo netplan try` 或 `sudo netplan apply`。
