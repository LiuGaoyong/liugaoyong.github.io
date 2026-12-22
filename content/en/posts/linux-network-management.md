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

> - 2018-04-25: Created
> - 2026-12-22: Fixed package name (`iproute2`) and TCP teardown terminology; added `ip`/`ss`/diagnostic commands, static `ifcfg-eth0` example, and modern `nmcli`/`netplan` notes

---

### 1. Networking Protocol Fundamentals

#### 1. Four-Layer TCP/IP Model

![](http://p7b7this6.bkt.clouddn.com/18-4-25/79196621.jpg)

#### 2. IP & TCP Packet Headers

![](http://p7b7this6.bkt.clouddn.com/18-4-25/38309777.jpg)
![](http://p7b7this6.bkt.clouddn.com/18-4-25/35269192.jpg)

#### 3. TCP Three-Way Handshake and Four-Way Teardown

![](http://p7b7this6.bkt.clouddn.com/18-4-25/52246500.jpg)

- **Three-way handshake (connection setup)**: `SYN` → `SYN + ACK` → `ACK`, synchronizing initial sequence numbers (ISN) and confirming bidirectional reachability;
- **Four-way teardown (connection close)**: `FIN` → `ACK` → `FIN` → `ACK`, allowing each side of the full-duplex stream to close independently.

---

### 2. Runtime Command-Line Configuration (<mark>immediate; lost on network restart</mark>)

Modern Linux distributions replace legacy `net-tools` (`ifconfig`, `route`, `netstat`) with **`iproute2`** (`ip`, `ss`):

```bash
# Inspect interfaces and IP addresses (replaces ifconfig)
ip addr show          # shorthand: ip a
ip link show          # link state (UP/DOWN) and MAC addresses

# Temporarily add/remove an IP or bring an interface up
sudo ip addr add 192.168.1.125/24 dev eth0
sudo ip addr del 192.168.1.125/24 dev eth0
sudo ip link set eth0 up

# Inspect and manage routing table (replaces route -n)
ip route show         # shorthand: ip r
sudo ip route add default via 192.168.1.1

# List listening sockets and active connections (replaces netstat -tulnp)
ss -tulnp
```

#### Common Connectivity & DNS Diagnostics

```bash
ping -c 4 192.168.1.1         # ICMP reachability and latency
traceroute example.com        # Inspect routing hops (or tracepath / mtr)
dig example.com +short        # Query DNS records (or nslookup)
curl -I https://example.com   # Inspect HTTP/HTTPS response headers
```

---

### 3. Persistent Configuration Files (<mark>persists across reboots</mark>)

#### 1. Traditional CentOS / RHEL 6–7 Network Scripts

- **Global network settings**: `/etc/sysconfig/network`
- **Static interface configuration example**: `/etc/sysconfig/network-scripts/ifcfg-eth0`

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

- **Static routes**: `/etc/sysconfig/network-scripts/route-eth0` (e.g., `10.10.0.0/16 via 192.168.1.254 dev eth0`)
- **DNS resolver**: `/etc/resolv.conf`

Apply changes via `service network restart` (CentOS 6) or `systemctl restart network` (CentOS 7).

#### 2. Modern Linux Network Managers

- **RHEL 8/9 / Rocky Linux / CentOS Stream**: NetworkManager with `nmcli` (`nmcli con show`, `nmcli con mod`, `nmcli con up`);
- **Ubuntu 18.04+**: **Netplan** YAML configs under `/etc/netplan/*.yaml`, validated and applied via `sudo netplan try` or `sudo netplan apply`.
