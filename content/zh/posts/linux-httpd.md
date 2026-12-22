---
title: "Linux服务——web（LAMP之httpd）"
date: 2018-04-28T18:09:19+08:00
draft: false
slug: "linux-httpd"
categories:
  - "Linux运维"
  - "服务管理"
tags:
  - "Linux"
  - "Web"
  - "httpd"
---

**更新日志**

> - 2018-04-28：创建
> - 2026-12-22：补全 HTTP 协议要点、`httpd.conf` 核心指令、虚拟主机配置与 OpenSSL HTTPS 配置详解

---

## 一、HTTP 协议基础

HTTP（HyperText Transfer Protocol）是无状态的客户端—服务端应用层协议，基于请求/响应模型工作（默认端口 `80`，HTTPS 默认端口 `443`）。

- **常见请求方法**：`GET`（获取资源）、`POST`（提交数据）、`HEAD`（仅获取响应头）、`PUT` / `DELETE`（RESTful 更新/删除）。
- **常见状态码分类**：

| 状态码段 | 含义 | 常见示例 |
| :--- | :--- | :--- |
| `2xx` | 请求成功 | `200 OK` |
| `3xx` | 重定向 | `301 Moved Permanently`、`302 Found`、`304 Not Modified` |
| `4xx` | 客户端错误 | `400 Bad Request`、`403 Forbidden`、`404 Not Found` |
| `5xx` | 服务端错误 | `500 Internal Server Error`、`502 Bad Gateway`、`503 Service Unavailable` |

---

## 二、`httpd` 核心配置

> 安装步骤参见 [LAMP 环境搭建](/posts/linux-lamp/)。

CentOS / RHEL 下主配置文件为 `/etc/httpd/conf/httpd.conf`，扩展模块与站点配置通常放在 `/etc/httpd/conf.d/*.conf`：

| 核心指令 | 说明 |
| :--- | :--- |
| `Listen 80` | 监听的 IP 与端口 |
| `ServerName www.example.com:80` | 主机域名（显式配置可消除启动告警） |
| `DocumentRoot "/var/www/html"` | 网站静态文件根目录 |
| `DirectoryIndex index.html index.php` | 默认首页文件顺序 |
| `<Directory "/var/www/html">` | 控制目录访问权限、符号链接与目录浏览（生产关闭 `Indexes`） |
| `ErrorLog` / `CustomLog` | 错误日志与访问日志路径（默认在 `/var/log/httpd/`） |

每次修改配置后，务必先做语法检测再平滑重载：

```bash
httpd -t                       # 出现 "Syntax OK" 再重载
systemctl reload httpd         # CentOS 6 使用 service httpd reload
```

---

## 三、`httpd` 虚拟主机（VirtualHost）

虚拟主机允许单台服务器托管多个独立站点（最常用**基于域名**区分）。在 `/etc/httpd/conf.d/vhosts.conf` 中添加：

```apache
<VirtualHost *:80>
    ServerName site1.example.com
    DocumentRoot "/var/www/site1"
    ErrorLog "/var/log/httpd/site1-error.log"
    CustomLog "/var/log/httpd/site1-access.log" combined

    <Directory "/var/www/site1">
        Options -Indexes +FollowSymLinks
        AllowOverride All
        Require all granted   # Apache 2.2 写 Order allow,deny / Allow from all
    </Directory>
</VirtualHost>

<VirtualHost *:80>
    ServerName site2.example.com
    DocumentRoot "/var/www/site2"
    ErrorLog "/var/log/httpd/site2-error.log"
    CustomLog "/var/log/httpd/site2-access.log" combined
</VirtualHost>
```

> 使用 `httpd -S` 可直观检查所有已加载的虚拟主机映射关系。

---

## 四、使用 OpenSSL 配置 `httpd` 提供 HTTPS 服务

### 1. 安装 `mod_ssl` 与 `openssl`

```bash
yum install -y mod_ssl openssl
```

### 2. 生成自签名测试证书（实验/内网环境）

```bash
mkdir -p /etc/httpd/ssl
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/httpd/ssl/server.key \
  -out /etc/httpd/ssl/server.crt \
  -subj "/C=CN/ST=Beijing/L=Beijing/O=Lab/CN=site1.example.com"
chmod 600 /etc/httpd/ssl/server.key
```

### 3. 配置 HTTPS 虚拟主机（`/etc/httpd/conf.d/ssl-site1.conf`）

```apache
<VirtualHost *:443>
    ServerName site1.example.com
    DocumentRoot "/var/www/site1"

    SSLEngine on
    SSLCertificateFile    /etc/httpd/ssl/server.crt
    SSLCertificateKeyFile /etc/httpd/ssl/server.key

    # 禁用老旧不安全协议
    SSLProtocol all -SSLv3 -TLSv1 -TLSv1.1
</VirtualHost>
```

放行防火墙 443 端口、校验语法并重启：

```bash
httpd -t && systemctl restart httpd
curl -kI https://site1.example.com   # 自签名证书测试加 -k
```

> <mark>公网生产提示</mark>：自签名证书会触发浏览器安全警告；面向公网的正式域名推荐使用 **Let's Encrypt + Certbot**（`certbot --apache`）免费签发并自动续期受浏览器信任的 TLS 证书。
