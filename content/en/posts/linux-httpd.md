---
title: "Linux Web Services: Apache httpd (LAMP Stack)"
date: 2018-04-28T18:09:19+08:00
draft: false
slug: "linux-httpd"
categories:
  - "Linux Ops"
  - "Service Management"
tags:
  - "Linux"
  - "Web"
  - "httpd"
---

**Changelog**

> - 2018-04-28: Created
> - 2026-12-22: Filled in HTTP protocol fundamentals, core `httpd.conf` directives, VirtualHost setup, and HTTPS configuration with OpenSSL

---

## 1. HTTP Protocol Fundamentals

HTTP (HyperText Transfer Protocol) is a stateless client–server application protocol operating on a request/response cycle (default port `80`; HTTPS uses `443`).

- **Common request methods**: `GET` (retrieve resource), `POST` (submit payload), `HEAD` (headers only), `PUT` / `DELETE` (update/delete).
- **Status code classes**:

| Class | Meaning | Examples |
| :--- | :--- | :--- |
| `2xx` | Success | `200 OK` |
| `3xx` | Redirection | `301 Moved Permanently`, `302 Found`, `304 Not Modified` |
| `4xx` | Client error | `400 Bad Request`, `403 Forbidden`, `404 Not Found` |
| `5xx` | Server error | `500 Internal Server Error`, `502 Bad Gateway`, `503 Service Unavailable` |

---

## 2. Core `httpd` Configuration

> For installation steps, see [LAMP Stack Setup](/en/posts/linux-lamp/).

On CentOS / RHEL, the main configuration lives at `/etc/httpd/conf/httpd.conf` and drop-in site/module configs live under `/etc/httpd/conf.d/*.conf`:

| Directive | Purpose |
| :--- | :--- |
| `Listen 80` | Listening IP and port |
| `ServerName www.example.com:80` | Canonical hostname (silences startup warning) |
| `DocumentRoot "/var/www/html"` | Default web root directory |
| `DirectoryIndex index.html index.php` | Default index filenames |
| `<Directory "/var/www/html">` | Access control, symlinks, and directory listing (disable `Indexes` in production) |
| `ErrorLog` / `CustomLog` | Log file paths (default under `/var/log/httpd/`) |

Always validate syntax before reloading:

```bash
httpd -t                       # Proceed only on "Syntax OK"
systemctl reload httpd         # On CentOS 6: service httpd reload
```

---

## 3. Apache Virtual Hosts

Name-based virtual hosts allow one server to host multiple domains. Add `/etc/httpd/conf.d/vhosts.conf`:

```apache
<VirtualHost *:80>
    ServerName site1.example.com
    DocumentRoot "/var/www/site1"
    ErrorLog "/var/log/httpd/site1-error.log"
    CustomLog "/var/log/httpd/site1-access.log" combined

    <Directory "/var/www/site1">
        Options -Indexes +FollowSymLinks
        AllowOverride All
        Require all granted   # Apache 2.2: Order allow,deny / Allow from all
    </Directory>
</VirtualHost>

<VirtualHost *:80>
    ServerName site2.example.com
    DocumentRoot "/var/www/site2"
    ErrorLog "/var/log/httpd/site2-error.log"
    CustomLog "/var/log/httpd/site2-access.log" combined
</VirtualHost>
```

> Run `httpd -S` to inspect all loaded virtual host mappings.

---

## 4. Enabling HTTPS with OpenSSL

### 1. Install `mod_ssl` and `openssl`

```bash
yum install -y mod_ssl openssl
```

### 2. Generate a Self-Signed Certificate (Testing / Internal Use)

```bash
mkdir -p /etc/httpd/ssl
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/httpd/ssl/server.key \
  -out /etc/httpd/ssl/server.crt \
  -subj "/C=CN/ST=Beijing/L=Beijing/O=Lab/CN=site1.example.com"
chmod 600 /etc/httpd/ssl/server.key
```

### 3. Configure an HTTPS VirtualHost (`/etc/httpd/conf.d/ssl-site1.conf`)

```apache
<VirtualHost *:443>
    ServerName site1.example.com
    DocumentRoot "/var/www/site1"

    SSLEngine on
    SSLCertificateFile    /etc/httpd/ssl/server.crt
    SSLCertificateKeyFile /etc/httpd/ssl/server.key

    # Disable legacy insecure protocols
    SSLProtocol all -SSLv3 -TLSv1 -TLSv1.1
</VirtualHost>
```

Allow port 443 in the firewall, validate, and restart:

```bash
httpd -t && systemctl restart httpd
curl -kI https://site1.example.com   # -k skips verification for self-signed certs
```

> <mark>Production tip</mark>: Self-signed certificates trigger browser warnings. For public domains, use **Let's Encrypt + Certbot** (`certbot --apache`) to issue and auto-renew trusted TLS certificates for free.
