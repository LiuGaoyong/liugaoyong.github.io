---
title: "Linux Web Services: Setting Up a LAMP Stack"
date: 2018-04-26T18:09:19+08:00
draft: false
slug: "linux-lamp"
categories:
  - "Linux Ops"
  - "Service Management"
tags:
  - "Linux"
  - "Web"
  - "LAMP"
---

**Changelog**

> 2018-04-26: Created
> 2018-04-28: Added screenshots

---

## Environment Overview

Property | Server | Client
--- | --- | ---
OS | CentOS 6.9 | Windows 10 (Chrome)
IP / Mask | `192.168.1.125/24` | `192.168.1.119/24`
Gateway | `192.168.1.1` | `192.168.1.1`
DNS | — | `59.49.49.49`

### Configure Firewall

```bash
vim /etc/sysconfig/iptables
# Add the following rule after port 22:
-A INPUT -m state --state NEW -m tcp -p tcp --dport 80 -j ACCEPT

# Restart iptables
/etc/init.d/iptables restart
# or: service iptables restart
```

### Disable SELinux

```bash
vi /etc/selinux/config

# SELINUX=enforcing  # comment out
# SELINUXTYPE=targeted  # comment out
SELINUX=disabled  # add

setenforce 0  # or reboot
```

## Installing via `yum`

### Apache (`httpd`)

```bash
# Install
yum -y install httpd
# Enable on boot
chkconfig httpd on
# Start service
/etc/init.d/httpd start  # or: service httpd start

# Install common Apache modules
yum -y install httpd-manual mod_ssl mod_perl mod_auth_mysql
```

> Verification: Open `http://192.168.1.125` in Chrome on the Windows client and verify the default Apache page appears:
![](http://p7b7this6.bkt.clouddn.com/18-5-6/10061803.jpg)

### MySQL

```bash
# Install
# mysql         : client
# mysql-server  : server
# mysql-devel   : development headers/libraries
yum -y install mysql mysql-server mysql-devel
# Enable on boot
chkconfig mysqld on
# Start service
/etc/init.d/mysqld start  # or: service mysqld start
# Run initial security hardening script
/usr/bin/mysql_secure_installation
```

> Verification: Run `netstat -tulpn | grep -i mysql`:
![](http://p7b7this6.bkt.clouddn.com/18-5-6/2685760.jpg)

### PHP

```bash
# Install PHP and MySQL extension
yum -y install php php-mysql
# Install commonly used PHP extensions
yum search php
yum -y install gd php-gd gd-devel php-xml php-common \
               php-mbstring php-ldap php-pear php-xmlrpc php-imap

# Restart httpd (important!)
/etc/init.d/httpd restart  # or: service httpd restart
```

> Verification:

```bash
cd /var/www/html
vim index.php

# Add the following and save:
<?php
    phpinfo();
?>
```

> Open `http://192.168.1.125` on the Windows client to see the `phpinfo()` output:
![](http://p7b7this6.bkt.clouddn.com/18-5-6/18875061.jpg)

## Building from Source

To be added.

Reference: https://www.cnblogs.com/guishou/articles/7045940.html

## Extras

### phpMyAdmin — Web UI for MySQL

```bash
# Download
# 4.8.0.1 requires PHP 5.3+
wget https://files.phpmyadmin.net/phpMyAdmin/4.8.0.1/phpMyAdmin-4.8.0.1-all-languages.zip
wget https://files.phpmyadmin.net/phpMyAdmin/4.0.10.20/phpMyAdmin-4.0.10.20-all-languages.zip

# Install
unzip phpMyAdmin-4.2.6-all-languages.zip
mv phpMyAdmin-4.2.6-all-languages /usr/local
ln -s /usr/local/phpMyAdmin-4.2.6-all-languages /var/www/html/phpmyadmin
cd /var/www/html/phpmyadmin

# Edit configuration
cp libraries/config.default.php config.inc.php
vi config.inc.php
# Update the following fields:
$cfg['PmaAbsoluteUri'] = ''; // phpMyAdmin URL
$cfg['Servers'][$i]['host'] = 'localhost'; // MySQL hostname or IP address
$cfg['Servers'][$i]['port'] = ''; // MySQL port (leave blank for default)
$cfg['Servers'][$i]['user'] = 'root'; // MySQL username (default: root)
$cfg['Servers'][$i]['password'] = ''; // Password for the MySQL user above

# Restart httpd (important!)
/etc/init.d/httpd restart  # or: service httpd restart
```

> Verification: Open `http://192.168.1.125/phpmyadmin` on the Windows client:
![](http://p7b7this6.bkt.clouddn.com/18-5-6/11886655.jpg)

### Common Errors

> [Fixing PHP `mcrypt` extension errors](https://blog.csdn.net/baiquan17/article/details/53216175)

```bash
yum install epel-release  # Enable EPEL repository
yum update                # Refresh package metadata
yum install libmcrypt libmcrypt-devel mcrypt mhash
yum install php-mcrypt
```
