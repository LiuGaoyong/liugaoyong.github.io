---
title: "Linux服务——web（LAMP环境搭建）"
date: 2018-04-26T18:09:19+08:00
draft: false
slug: "linux-lamp"
categories:
  - "Linux运维"
  - "服务管理"
tags:
  - "Linux"
  - "Web"
  - "LAMP"
aliases:
  - "/lamp/"
---

**更新日志**

> - 2018-04-26：创建
> - 2018-04-28：添加图片
> - 2026-12-22：修正 phpMyAdmin 配置文件名、版本号不一致与 PHP 注释语法错误，补全源码编译顺序说明、生产安全提示及现代系统（`systemctl` / `firewalld` / MariaDB）对照

---

## 一、实验环境准备

| 属性 | 服务端 | 客户端 |
| :--- | :--- | :--- |
| 系统 | CentOS 6.9 | Windows 10 (Chrome) |
| IP / 掩码 | `192.168.1.125/24` | `192.168.1.119/24` |
| 网关 | `192.168.1.1` | `192.168.1.1` |
| DNS | — | `59.49.49.49` |

### 1. 放行防火墙 HTTP（80）端口

```bash
vim /etc/sysconfig/iptables
# 在 22 端口规则之后添加（如需 HTTPS 可同时放行 443）：
-A INPUT -m state --state NEW -m tcp -p tcp --dport 80 -j ACCEPT

# 重启防火墙
service iptables restart
```

> CentOS 7+ / RHEL 8+ 使用 `firewalld`：`sudo firewall-cmd --permanent --add-service=http --add-service=https && sudo firewall-cmd --reload`。

### 2. 调试阶段调整 SELinux（生产环境建议按需配置策略而非完全关闭）

```bash
vi /etc/selinux/config
# 将 SELINUX=enforcing 改为 SELINUX=disabled（或 permissive）
SELINUX=disabled

# 临时生效（无需立即重启）
setenforce 0
```

---

## 二、通过 `yum` 快速安装 LAMP

### 1. Apache（`httpd`）

```bash
yum -y install httpd
chkconfig httpd on
service httpd start

# 按需安装常用 Apache 模块
yum -y install httpd-manual mod_ssl mod_perl mod_auth_mysql
```

> 验证：在客户端浏览器访问 `http://192.168.1.125`，出现 Apache 默认测试页即正常：
![](http://p7b7this6.bkt.clouddn.com/18-5-6/10061803.jpg)

### 2. MySQL（CentOS 7+ 默认替换为兼容分支 MariaDB）

```bash
# mysql（客户端）、mysql-server（服务端）、mysql-devel（开发头文件）
yum -y install mysql mysql-server mysql-devel
chkconfig mysqld on
service mysqld start

# 运行官方安全初始化向导（设置 root 密码、移除匿名用户与测试库）
/usr/bin/mysql_secure_installation
```

> 验证：执行 `netstat -tulpn | grep -i mysql`（或 `ss -tulnp | grep 3306`）：
![](http://p7b7this6.bkt.clouddn.com/18-5-6/2685760.jpg)

### 3. PHP

```bash
yum -y install php php-mysql
# 安装常用 PHP 扩展
yum -y install gd php-gd gd-devel php-xml php-common \
               php-mbstring php-ldap php-pear php-xmlrpc php-imap

# 务必重启 httpd 以加载 mod_php 模块
service httpd restart
```

> 验证 PHP 解析是否生效：

```bash
cat <<'EOF' > /var/www/html/info.php
<?php
    phpinfo();
?>
EOF
```

在浏览器访问 `http://192.168.1.125/info.php`，看到 PHP 环境信息页即成功：
![](http://p7b7this6.bkt.clouddn.com/18-5-6/18875061.jpg)

> <mark>安全提醒</mark>：验证完成后务必删除 `info.php`（`rm -f /var/www/html/info.php`），避免在公网暴露服务器路径、模块与版本信息。

---

## 三、源码编译安装流程概览

如需自定义编译参数或安装较新版本，源码编译 LAMP 需遵循严格的依赖顺序：

1. **基础依赖库**：`apr` → `apr-util` → `pcre`（正则库）→ `openssl`；
2. **Apache httpd**：`./configure --prefix=/usr/local/apache2 --enable-so --enable-ssl --enable-rewrite && make -j4 && make install`；
3. **MySQL / MariaDB**：通过 `cmake` 编译或直接采用官方二进制通用包（推荐二进制包以节省数小时编译时间）；
4. **PHP**：编译时通过 `--with-apxs2=/usr/local/apache2/bin/apxs` 生成 `libphp` 模块（或启用 `--enable-fpm` 搭配 `mod_proxy_fcgi`），并在 `httpd.conf` 中添加 `AddType application/x-httpd-php .php`。

> 参考资料：[Linux 下 LAMP 源码编译笔记](https://www.cnblogs.com/guishou/articles/7045940.html)

---

## 四、扩展工具与常见排错

### 1. phpMyAdmin（MySQL Web 管理端）

> 注意 phpMyAdmin 版本需匹配当前 PHP 版本（例如 PHP 5.3 对应 phpMyAdmin 4.0.x，更高版本 PHP 可选用 4.8+ / 5.x）。

```bash
# 以 4.0.10.20 为例下载并部署至网站目录
PMA_VER="4.0.10.20"
wget "https://files.phpmyadmin.net/phpMyAdmin/${PMA_VER}/phpMyAdmin-${PMA_VER}-all-languages.zip"
unzip "phpMyAdmin-${PMA_VER}-all-languages.zip"
mv "phpMyAdmin-${PMA_VER}-all-languages" /usr/local/phpmyadmin
ln -s /usr/local/phpmyadmin /var/www/html/phpmyadmin
cd /var/www/html/phpmyadmin

# 创建并编辑配置文件
cp libraries/config.default.php config.inc.php
vi config.inc.php
```

按需修改 `config.inc.php` 中的关键字段（注意 PHP 注释符 `//` 与变量名 `$cfg`）：

```php
$cfg['PmaAbsoluteUri'] = '';               // phpMyAdmin 访问地址（可留空自动检测）
$cfg['Servers'][$i]['host'] = 'localhost'; // MySQL 主机名或 IP
$cfg['Servers'][$i]['port'] = '';          // MySQL 端口（留空使用默认 3306）
$cfg['Servers'][$i]['user'] = 'root';      // MySQL 用户名（生产建议使用 auth_type = 'cookie'）
$cfg['Servers'][$i]['password'] = '';      // 对应密码（不建议在配置文件明文写死 root 密码）
```

重启 `httpd` 后在浏览器访问 `http://192.168.1.125/phpmyadmin`：

```bash
service httpd restart
```

![](http://p7b7this6.bkt.clouddn.com/18-5-6/11886655.jpg)

### 2. PHP 缺少 `mcrypt` 扩展报错

CentOS 6/7 默认源不包含 `php-mcrypt`，需先启用 EPEL 仓库（参考 [mcrypt 扩展报错排查](https://blog.csdn.net/baiquan17/article/details/53216175)）：

```bash
yum install -y epel-release
yum install -y libmcrypt libmcrypt-devel mcrypt mhash php-mcrypt
service httpd restart
```

> 注：PHP 7.2 起已移除 `mcrypt`，改用系统内置的 `openssl` 扩展。现代系统（CentOS 7+/8+、Ubuntu）中服务启停请使用 `systemctl enable --now httpd mariadb`。
