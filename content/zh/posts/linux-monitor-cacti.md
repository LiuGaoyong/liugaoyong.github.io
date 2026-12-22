---
title: "Linux监控——cacti"
date: 2018-04-27T18:09:19+08:00
draft: false
slug: "linux-monitor-cacti"
categories:
  - "Linux运维"
  - "系统监控"
tags:
  - "Linux"
  - "cacti"
aliases:
  - "/cacti/"
---

**更新日志**

> - 2018-04-27：创建
> - 2018-04-28：添加 Cacti 安装与截图
> - 2026-12-22：修正 `yum` 续行尾随空格、`mod_auth_mysql` 大小写及 `/var/www/html/cacti` 与 `/usr/local/nginx/html` 路径不一致问题；补全被监控端 SNMP 配置、权限设置与常见排错

---

## 一、实验环境准备

| 属性 | 客户端 | 被监控端 | Cacti 服务端 |
| :--- | :--- | :--- | :--- |
| 系统 | Windows 10 (Chrome) | CentOS 6.9 | CentOS 6.9 (Apache) |
| IP / 掩码 | `192.168.1.119/24` | `192.168.1.125/24` | `192.168.1.200/24` |
| 网关 | `192.168.1.1` | `192.168.1.1` | `192.168.1.1` |
| DNS | `59.49.49.49` | `59.49.49.49` | `59.49.49.49` |

前提：先完成 [LAMP 环境搭建](/posts/linux-lamp/)，并在防火墙放行 HTTP（TCP 80）、MySQL（TCP 3306，仅需远程访问时）与 SNMP（**UDP 161**）：

```bash
vim /etc/sysconfig/iptables
# 在 22 端口规则之后添加（注意 SNMP 默认走 UDP 161 端口）：
-A INPUT -m state --state NEW -m tcp -p tcp --dport 80 -j ACCEPT
-A INPUT -m state --state NEW -m tcp -p tcp --dport 3306 -j ACCEPT
-A INPUT -m state --state NEW -m udp -p udp --dport 161 -j ACCEPT

service iptables restart
```

---

## 二、安装 `rrdtool`、`net-snmp` 及依赖包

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

## 三、下载并部署 Cacti

```bash
wget http://www.cacti.net/downloads/cacti-0.8.8f.tar.gz
tar -zxvf cacti-0.8.8f.tar.gz
mv cacti-0.8.8f /usr/local/
ln -s /usr/local/cacti-0.8.8f /var/www/html/cacti

# 赋予 Apache 运行用户对 rra/ 与 log/ 目录的写权限（否则无法生成监控曲线图）
chown -R apache:apache /usr/local/cacti-0.8.8f/rra /usr/local/cacti-0.8.8f/log
```

---

## 四、配置 Cacti 的 MySQL 数据库

```bash
mysql -u root -p
```

在 MySQL 控制台依次执行（注意 `SOURCE` 路径需与上文实际部署路径 `/var/www/html/cacti/cacti.sql` 一致）：

```sql
CREATE DATABASE IF NOT EXISTS cactidb DEFAULT CHARSET utf8 COLLATE utf8_general_ci;
GRANT ALL PRIVILEGES ON cactidb.* TO 'cactiuser'@'localhost' IDENTIFIED BY 'YourStrongPassword';
FLUSH PRIVILEGES;
USE cactidb;
SOURCE /var/www/html/cacti/cacti.sql;
EXIT;
```

编辑 `/var/www/html/cacti/include/config.php` 配置数据库连接：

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

## 五、浏览器初始化向导

在浏览器访问 `http://192.168.1.125/cacti`（按实际服务端 IP 调整），跟随向导确认 `rrdtool`、`php`、`snmpwalk` 等二进制路径后进入登录页（默认账号/密码 `admin` / `admin`）：

![](http://p7b7this6.bkt.clouddn.com/18-5-6/22155900.jpg)

首次登录强制修改密码，完成后进入主界面：

![](http://p7b7this6.bkt.clouddn.com/18-5-6/30607701.jpg)

---

## 六、配置计划任务（每 5 分钟轮询采集）

```bash
yum install -y vixie-cron
chkconfig crond on
service crond start

# 添加定时任务（以 apache 用户或 root 运行，路径指向实际部署目录）
crontab -e
*/5 * * * * /usr/bin/php /var/www/html/cacti/poller.php > /dev/null 2>&1

# 手动测试执行一次采集，确认无 PHP 报错且 rra/ 目录生成了 .rrd 文件
/usr/bin/php /var/www/html/cacti/poller.php
ls -lh /var/www/html/cacti/rra/
```

---

## 七、配置被监控端 SNMP 与常见排错

### 1. 被监控主机配置 `net-snmp`

在每台需要监控的 Linux 主机上安装并配置 `net-snmp`：

```bash
yum install -y net-snmp net-snmp-utils
vim /etc/snmp/snmpd.conf
```

关键配置示例（允许 Cacti 服务端以团体名 `public` 采集整棵 OID 树；生产环境请替换强团体名并限制来源 IP）：

```text
com2sec notConfigUser  192.168.1.200  public
group   notConfigGroup v1             notConfigUser
group   notConfigGroup v2c            notConfigUser
view    all            included       .1
access  notConfigGroup ""  any  noauth  exact  all  none  none
```

启动服务并在 Cacti 服务端测试连通性：

```bash
# 被监控端：
chkconfig snmpd on && service snmpd start

# Cacti 服务端验证能否拉取系统信息：
snmpwalk -v 2c -c public 192.168.1.125 sysDescr
```

### 2. 常见不出图排查清单

- **PHP 时区警告**：在 `/etc/php.ini` 中显式设置 `date.timezone = Asia/Shanghai` 后重启 `httpd`；
- **目录权限不足**：确保 `/var/www/html/cacti/rra/` 与 `log/` 对运行 `poller.php` 和 `httpd` 的用户可写；
- **SNMP 端口被拦截**：确认被监控端防火墙放行的是 **UDP 161**（而非仅 TCP 161）。
