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

> - 2018-04-26: Created
> - 2018-04-28: Added screenshots
> - 2026-12-22: Fixed phpMyAdmin config typos, version mismatch, and PHP comment syntax; added source-build workflow overview, security reminders, and modern `systemctl` / `firewalld` / MariaDB notes

---

## 1. Environment Overview

| Property | Server | Client |
| :--- | :--- | :--- |
| OS | CentOS 6.9 | Windows 10 (Chrome) |
| IP / Mask | `192.168.1.125/24` | `192.168.1.119/24` |
| Gateway | `192.168.1.1` | `192.168.1.1` |
| DNS | — | `59.49.49.49` |

### 1. Allow HTTP (Port 80) in the Firewall

```bash
vim /etc/sysconfig/iptables
# Add after the port 22 rule (also allow 443 if enabling HTTPS):
-A INPUT -m state --state NEW -m tcp -p tcp --dport 80 -j ACCEPT

# Restart iptables
service iptables restart
```

> On CentOS 7+ / RHEL 8+ with `firewalld`: `sudo firewall-cmd --permanent --add-service=http --add-service=https && sudo firewall-cmd --reload`.

### 2. Adjust SELinux for Lab Testing

```bash
vi /etc/selinux/config
# Set SELINUX=disabled (or permissive; in production prefer proper SELinux booleans/contexts)
SELINUX=disabled

# Apply temporarily without rebooting
setenforce 0
```

---

## 2. Installing LAMP via `yum`

### 1. Apache (`httpd`)

```bash
yum -y install httpd
chkconfig httpd on
service httpd start

# Optional common Apache modules
yum -y install httpd-manual mod_ssl mod_perl mod_auth_mysql
```

> Verification: Open `http://192.168.1.125` in the client browser to confirm the default Apache page loads:
![](http://p7b7this6.bkt.clouddn.com/18-5-6/10061803.jpg)

### 2. MySQL (Replaced by Drop-In MariaDB on CentOS 7+)

```bash
# mysql (client), mysql-server (daemon), mysql-devel (headers)
yum -y install mysql mysql-server mysql-devel
chkconfig mysqld on
service mysqld start

# Run security hardening wizard (set root password, remove anonymous users & test DB)
/usr/bin/mysql_secure_installation
```

> Verification: `netstat -tulpn | grep -i mysql` (or `ss -tulnp | grep 3306`):
![](http://p7b7this6.bkt.clouddn.com/18-5-6/2685760.jpg)

### 3. PHP

```bash
yum -y install php php-mysql
# Common PHP extensions
yum -y install gd php-gd gd-devel php-xml php-common \
               php-mbstring php-ldap php-pear php-xmlrpc php-imap

# Restart httpd so mod_php takes effect
service httpd restart
```

> Verify PHP execution:

```bash
cat <<'EOF' > /var/www/html/info.php
<?php
    phpinfo();
?>
EOF
```

Open `http://192.168.1.125/info.php` in the browser:
![](http://p7b7this6.bkt.clouddn.com/18-5-6/18875061.jpg)

> <mark>Security reminder</mark>: Delete `info.php` (`rm -f /var/www/html/info.php`) after verification so server paths and module versions are not exposed publicly.

---

## 3. Building from Source (Overview)

When custom compile options or newer releases are required, compile the stack in dependency order:

1. **Core libraries**: `apr` → `apr-util` → `pcre` → `openssl`;
2. **Apache httpd**: `./configure --prefix=/usr/local/apache2 --enable-so --enable-ssl --enable-rewrite && make -j4 && make install`;
3. **MySQL / MariaDB**: Build with `cmake` or unpack the official generic binary tarball (recommended to save hours of build time);
4. **PHP**: Configure with `--with-apxs2=/usr/local/apache2/bin/apxs` (or `--enable-fpm` with `mod_proxy_fcgi`), then add `AddType application/x-httpd-php .php` in `httpd.conf`.

> Reference: [Source-compiling LAMP on Linux](https://www.cnblogs.com/guishou/articles/7045940.html)

---

## 4. Extras & Troubleshooting

### 1. phpMyAdmin (Web UI for MySQL)

> Match phpMyAdmin to your installed PHP version (e.g., phpMyAdmin 4.0.x for PHP 5.3; 4.8+ / 5.x for newer PHP).

```bash
PMA_VER="4.0.10.20"
wget "https://files.phpmyadmin.net/phpMyAdmin/${PMA_VER}/phpMyAdmin-${PMA_VER}-all-languages.zip"
unzip "phpMyAdmin-${PMA_VER}-all-languages.zip"
mv "phpMyAdmin-${PMA_VER}-all-languages" /usr/local/phpmyadmin
ln -s /usr/local/phpmyadmin /var/www/html/phpmyadmin
cd /var/www/html/phpmyadmin

cp libraries/config.default.php config.inc.php
vi config.inc.php
```

Configure key fields in `config.inc.php`:

```php
$cfg['PmaAbsoluteUri'] = '';               // phpMyAdmin URL (leave empty to auto-detect)
$cfg['Servers'][$i]['host'] = 'localhost'; // MySQL host or IP
$cfg['Servers'][$i]['port'] = '';          // MySQL port (blank = default 3306)
$cfg['Servers'][$i]['user'] = 'root';      // MySQL username (use auth_type='cookie' in production)
$cfg['Servers'][$i]['password'] = '';      // Password (avoid hardcoding root password in production)
```

Restart `httpd` and visit `http://192.168.1.125/phpmyadmin`:

```bash
service httpd restart
```

![](http://p7b7this6.bkt.clouddn.com/18-5-6/11886655.jpg)

### 2. Missing PHP `mcrypt` Extension

Enable EPEL first on CentOS 6/7 (reference: [fixing PHP `mcrypt` errors](https://blog.csdn.net/baiquan17/article/details/53216175)):

```bash
yum install -y epel-release
yum install -y libmcrypt libmcrypt-devel mcrypt mhash php-mcrypt
service httpd restart
```

> Note: PHP 7.2+ removed `mcrypt` in favor of `openssl`. On modern systems (CentOS 7+/8+, Ubuntu), manage services via `systemctl enable --now httpd mariadb`.
