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

> 2018-04-27: Created
> 2018-04-28: Added Cacti installation steps
> 2018-04-28: Added screenshots

---

## Installing Cacti

### Environment Overview

Property | Client | Monitored Host | Cacti Server
--- | --- | --- | ---
OS | Windows 10 (Chrome) | CentOS 6.9 | Apache Virtual Host
IP / Mask | `192.168.1.119/24` | `192.168.1.125/24` | `192.168.1.200/24`
Gateway | `192.168.1.1` | `192.168.1.1` | `192.168.1.1`
DNS | `59.49.49.49` | `59.49.49.49` | `59.49.49.49`

> Prerequisites: LAMP stack + firewall rules allowing MySQL (`3306`) and SNMP (`161`):

```bash
vim /etc/sysconfig/iptables
# Add after port 22:
-A INPUT -m state --state NEW -m tcp -p tcp --dport 3306 -j ACCEPT
-A INPUT -m state --state NEW -m tcp -p tcp --dport 161 -j ACCEPT

# Restart firewall
/etc/init.d/iptables restart
# or: service iptables restart
```

### Install `rrdtool`, `net-snmp`, and Dependencies

```bash
yum install rrdtool net-snmp rrdtool-devel net-snmp-devel \
            net-snmp-utils net-snmp-python net-snmp-perl \
            lm_sensors-devel file-devel rpm-devel file intltool \
            libart_lgpl libart_lgpl-devel elfutils pango-devel* \
            cairo-devel* mysql-devel mod_auth_mysql php-mysql \
            cairo dejavu-fonts-common.noarch \
            dejavu-lgc-sans-mono-fonts.noarch dejavu-sans-mono-fonts.noarch \
            fontpackages-filesystem.noarch libXft libXrender libthai pango \
            pixman perl-rrdtool net-snmp net-snmp-utils tcp_wrappers-devel
```

### Download and Deploy Cacti

```bash
wget http://www.cacti.net/downloads/cacti-0.8.8f.tar.gz
tar zxvf cacti-0.8.8f.tar.gz
mv cacti-0.8.8f /usr/local
ln -s /usr/local/cacti-0.8.8f/ /var/www/html/cacti
```

### Configure the MySQL Database for Cacti

```bash
# Enter MySQL console
mysql -u root -p

# Inside MySQL console:
# Create database cactidb
CREATE DATABASE IF NOT EXISTS cactidb DEFAULT CHARSET utf8 COLLATE utf8_general_ci;
# Create user cactiuser with password 123456
INSERT INTO mysql.user(Host, User, Password) VALUES ('localhost', 'cactiuser', PASSWORD('123456'));
# Grant full privileges on cactidb to cactiuser
GRANT ALL ON cactidb.* TO 'cactiuser'@'%' IDENTIFIED BY '123456' WITH GRANT OPTION;
FLUSH PRIVILEGES;
USE cactidb;
# Import initial Cacti schema
SOURCE /usr/local/nginx/html/cacti.sql;
EXIT;

# Configure database connection in include/config.php
vi /usr/local/nginx/html/include/config.php
$database_type = "mysql";
$database_default = "cactidb";     # database name
$database_hostname = "localhost";  # host
$database_username = "cactiuser";  # username
$database_password = "123456";     # password
$database_port = "3306";           # MySQL port
$database_ssl = false;
```

### Web Setup Wizard

> Open `http://192.168.1.125/cacti` in a browser and step through the installer until the login page appears:
![](http://p7b7this6.bkt.clouddn.com/18-5-6/22155900.jpg)
> You will be prompted to change the default password on first login:
![](http://p7b7this6.bkt.clouddn.com/18-5-6/30607701.jpg)

### Configure Cron Polling Job

```bash
# Install cron daemon
yum install -y vixie-cron
# Enable on boot
chkconfig crond on

# Poll Cacti metrics every 5 minutes
crontab -e
*/5 * * * * php /usr/local/nginx/html/poller.php &> /dev/null

# Start crond
service crond start
# Run poller manually once
/usr/bin/php /usr/local/nginx/html/poller.php
```

## To Be Added
