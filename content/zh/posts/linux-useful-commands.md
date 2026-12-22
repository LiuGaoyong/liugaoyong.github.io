---
title: "Linux系统管理——常用命令"
date: 2018-04-13T15:00:56+08:00
draft: false
slug: "linux-useful-commands"
categories:
  - "Linux运维"
  - "系统基础"
tags:
  - "Linux"
  - "Shell"
  - "bash"
aliases:
  - "/useful_command/"
---

**更新日志**

> - 2018-04-13：创建文档，简略写下框架
> - 2026-12-22：补全文件搜索、压缩归档、权限与进程监控等空缺章节，并补充常用示例与参数速查

---

### 一、帮助与手册命令

- <mark>`man`</mark>：查阅系统命令、系统调用或配置文件的完整手册（如 `man ls`、`man 5 passwd`；按 `/` 搜索，`q` 退出）
- `help`：查看 Shell 内置命令帮助（如 `help cd`、`help test`）；外部命令通常支持 `cmd --help`
- `info`：查看 GNU 项目的超文本格式说明文档（如 `info tar`）

---

### 二、目录、文件与文本处理

> 在 Linux 的设计哲学中，“一切皆文件”，目录本质上也是一种特殊文件。

| 目录管理 | 文件管理 | 文本文件处理 |
| :--- | :--- | :--- |
| `ls`（列出目录内容，常用 `ls -lah`） | `cp`（复制，目录加 `-r` 或 `-a`） | `cat` / `tac`（正序 / 倒序输出） |
| `cd`（切换目录，`cd -` 返回上次目录） | `mv`（移动或重命名） | `more` / `less`（分页查看，推荐 `less`） |
| `pwd`（显示当前绝对路径） | `rm`（删除，目录加 `-r`，慎用 `-rf`） | `head` / `tail`（查看首尾行，`tail -f` 实时追踪日志） |
| `mkdir`（建目录，递归加 `-p`） | `ln`（创建链接，软链接用 `ln -s`） | `wc`（统计行数 `-l`、词数 `-w`、字节 `-c`） |
| `rmdir`（仅删除空目录） | `touch`（创建空文件或更新时间戳） | `sort` / `uniq` / `cut`（排序、去重、切列） |

---

### 三、用户与组管理

| 命令 | 作用与常用示例 |
| :--- | :--- |
| `useradd` / `userdel` | 新增 / 删除用户（如 `sudo useradd -m -s /bin/bash alice`、`sudo userdel -r alice`） |
| `usermod` | 修改用户属性（如 `sudo usermod -aG wheel alice` 追加附加组，**切勿漏掉 `-a`**） |
| `passwd` | 修改用户密码（`passwd` 改自己，`sudo passwd alice` 改他人） |
| `id` | 查看当前或指定用户的 UID、GID 与所属组（`id alice`） |
| `who` / `w` | 查看当前已登录的用户及正在执行的进程 |
| `su` / `sudo` | 切换用户（`su - root`）或以管理员权限执行单条命令 |

---

### 四、权限与归属管理

Linux 文件权限分为属主（`u`）、属组（`g`）、其他人（`o`）三组，每组包含读（`r=4`）、写（`w=2`）、执行（`x=1`）：

```bash
chmod 750 script.sh              # 数字法：属主 rwx(7)，属组 r-x(5)，其他人 ---(0)
chmod u+x,go-w script.sh         # 符号法：给属主加执行，移除组和其他人写权限
chmod -R a+rX /path/to/dir       # 递归授权：仅给目录和原本可执行的文件加 x（大写 X）
sudo chown alice:dev file.txt    # 修改属主为 alice、属组为 dev
sudo chgrp -R dev /path/to/dir   # 仅修改属组
```

---

### 五、文件与命令搜索

```bash
# 按文件名、类型、大小或修改时间递归搜索
find /var/log -name "*.log" -mtime -7         # 7 天内修改过的 .log 文件
find . -type f -size +100M                    # 当前目录下大于 100 MB 的普通文件

# 定位可执行文件或手册位置
which python3                                 # 按 PATH 查找命令实际路径
whereis gcc                                   # 查找二进制、源码与手册路径
locate nginx.conf                             # 基于数据库快速检索（需先 updatedb）
```

> 若需按**文件内容**检索，详见 [文本过滤命令 grep 与正则表达式基础](/posts/linux-grep-regex/)。

---

### 六、压缩与归档

```bash
# tar 打包并压缩 / 解压（科研与运维最常用）
tar -zcvf archive.tar.gz dir/     # gzip 压缩（.tar.gz / .tgz）
tar -zxvf archive.tar.gz          # gzip 解压（可加 -C /target/dir 指定解压目录）
tar -jcvf archive.tar.bz2 dir/    # bzip2 压缩
tar -Jcvf archive.tar.xz dir/     # xz 高压缩率打包
tar -tf archive.tar.gz            # 仅预览包内文件列表而不解压

# 单文件压缩与 zip
gzip file.txt && gunzip file.txt.gz
zip -r archive.zip dir/ && unzip archive.zip
```

---

### 七、进程与系统资源速查

```bash
ps aux | grep python       # 查看指定进程
top                        # 动态查看 CPU / 内存占用（或更友好的 htop）
kill -15 <PID>             # 礼貌终止进程（无响应再用 kill -9 <PID>）
df -h                      # 查看各磁盘分区剩余空间
du -sh *                   # 统计当前目录下各文件/子目录占用空间
free -h                    # 查看内存与 Swap 使用情况
```
