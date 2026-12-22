---
title: "Linux Monitoring with Cacti"
date: 2018-04-27T18:09:19+08:00
draft: false
slug: "linux-monitor-cacti"
categories:
  - "Linux Ops"
  - "System Monitoring"
tags:
  - "Linux"
  - "cacti"
---

**Changelog**

> - 2018-04-27: Created
> - 2018-04-28: Added Cacti installation steps and screenshots
> - 2026-12-22: Fixed `yum` line-continuation spaces, `mod_auth_mysql` casing, and path mismatch (`/var/www/html/cacti` vs. `/usr/local/nginx/html`); added monitored-host SNMP setup and graphing troubleshooting

---

## 1. Environment Overview

| Property | Client | Monitored Host | Cacti Server |
| :--- | :--- | :--- | :--- |
| OS | Windows 10 (Chrome) | CentOS 6.9 | CentOS 6.9 (Apache) |
| IP / Mask | `192.168.1.119/24` | `192.168.1.125/24` | `192.168.1.200/24` |
| Gateway | `192.168.1.1` | `192.168.1.1` | `192.168.1.1` |
| DNS | `59.49.49.49` | `59.49.49.49` | `59.49.49.49` |

Prerequisites: complete the [LAMP Stack Setup](/en/posts/linux-lamp/), and allow HTTP (TCP 80), MySQL (TCP 3306 if accessed remotely), and SNMP (**UDP 161**) in the firewall:

```bash
vim /etc/sysconfig/iptables
# Add after port 22 (note that SNMP uses UDP port 161):
-A INPUT -m state --state NEW -m tcp -p tcp --dport 80 -j ACCEPT
-A INPUT -m state --state NEW -m tcp -p tcp --dport 3306 -j ACCEPT
-A INPUT -m state --state NEW -m udp -p udp --dport 161 -j ACCEPT

service iptables restart
```

---

## 2. Install `rrdtool`, `net-snmp`, and Dependencies

```bash
yum install -y rrdtool rrdtool-devel perl-rrdtool \
               net-snmp net-snmp-devel net-snmp-utils net-snmp-python net-snmp-perl \
               lm_sensors-devel file-devel rpm-devel file intltool \
               libart_lgpl libart_lgpl-devel elfutils 'pango-devel*' \
               'cairo-devel*' mysql-devel mod_auth_mysql php-mysql \
               cairo dejavu-fonts-common dejavu-lgc-sans-mono-fonts \
               dejavu-sans-mono-fonts fontpackages-filesystem \
               libXft libXrender libthai pango pixman tcp_wrappers-devel
```

---

## 3. Download and Deploy Cacti

```bash
wget http://www.cacti.net/downloads/cacti-0.8.8f.tar.gz
tar -zxvf cacti-0.8.8f.tar.gz
mv cacti-0.8.8f /usr/local/
ln -s /usr/local/cacti-0.8.8f /var/www/html/cacti

# Grant Apache write access to rra/ and log/ so graphs can be generated
chown -R apache:apache /usr/local/cacti-0.8.8f/rra /usr/local/cacti-0.8.8f/log
```

---

## 4. Configure the MySQL Database

```bash
mysql -u root -p
```

Inside the MySQL console (ensure `SOURCE` points to `/var/www/html/cacti/cacti.sql`):

```sql
CREATE DATABASE IF NOT EXISTS cactidb DEFAULT CHARSET utf8 COLLATE utf8_general_ci;
GRANT ALL PRIVILEGES ON cactidb.* TO 'cactiuser'@'localhost' IDENTIFIED BY 'YourStrongPassword';
FLUSH PRIVILEGES;
USE cactidb;
SOURCE /var/www/html/cacti/cacti.sql;
EXIT;
```

Update `/var/www/html/cacti/include/config.php`:

```php
$database_type     = "mysql";
$database_default  = "cactidb";
$database_hostname = "localhost";
$database_username = "cactiuser";
$database_password = "YourStrongPassword";
$database_port     = "3306";
$database_ssl      = false;
```

---

## 5. Web Setup Wizard

Open `http://192.168.1.125/cacti` (adjust for your server IP), verify tool paths (`rrdtool`, `php`, `snmpwalk`), and sign in with the default credentials (`admin` / `admin`):

![](http://p7b7this6.bkt.clouddn.com/18-5-6/22155900.jpg)

Change the default password on first login to enter the dashboard:

![](http://p7b7this6.bkt.clouddn.com/18-5-6/30607701.jpg)

---

## 6. Configure the 5-Minute Cron Poller

```bash
yum install -y vixie-cron
chkconfig crond on
service crond start

crontab -e
*/5 * * * * /usr/bin/php /var/www/html/cacti/poller.php > /dev/null 2>&1

# Run manually once to verify .rrd files are created without errors
/usr/bin/php /var/www/html/cacti/poller.php
ls -lh /var/www/html/cacti/rra/
```

---

## 7. Monitored-Host SNMP Setup & Troubleshooting

### 1. Configure `net-snmp` on Monitored Hosts

```bash
yum install -y net-snmp net-snmp-utils
vim /etc/snmp/snmpd.conf
```

Allow the Cacti server to query the full OID tree (replace `public` with a private community string and restrict the source IP in production):

```text
com2sec notConfigUser  192.168.1.200  public
group   notConfigGroup v1             notConfigUser
group   notConfigGroup v2c            notConfigUser
view    all            included       .1
access  notConfigGroup ""  any  noauth  exact  all  none  none
```

Start `snmpd` and verify from the Cacti server:

```bash
# On monitored host:
chkconfig snmpd on && service snmpd start

# From Cacti server:
snmpwalk -v 2c -c public 192.168.1.125 sysDescr
```

### 2. Common "Empty Graph" Checklist

- **PHP timezone**: Set `date.timezone = Asia/Shanghai` (or your local timezone) in `/etc/php.ini` and restart `httpd`;
- **Permissions**: Ensure `rra/` and `log/` are writable by both the cron user and `apache`;
- **Firewall**: Verify **UDP 161** (not just TCP) is open on the monitored host.
