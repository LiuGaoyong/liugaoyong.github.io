---
title: "Linux System Administration: Common Commands"
date: 2018-04-13T15:00:56+08:00
draft: false
slug: "linux-useful-commands"
categories:
  - "Linux Ops"
  - "System Basics"
tags:
  - "Linux"
  - "Shell"
  - "bash"
---

**Changelog**

> - 2018-04-13: Created initial outline
> - 2026-12-22: Filled in missing sections (file search, archiving/compression, permissions, process & resource monitoring) with practical examples

---

### 1. Help & Manual Commands

- <mark>`man`</mark>: Read full manual pages for commands, syscalls, and config files (e.g., `man ls`, `man 5 passwd`; press `/` to search, `q` to quit)
- `help`: Show help for Bash built-ins (e.g., `help cd`, `help test`); external commands usually support `cmd --help`
- `info`: Read GNU hypertext documentation (e.g., `info tar`)

---

### 2. Directory, File & Text Operations

> Under Unix/Linux philosophy, "everything is a file"—directories are simply special files containing name-to-inode mappings.

| Directory Management | File Management | Text Processing |
| :--- | :--- | :--- |
| `ls` (list entries, e.g., `ls -lah`) | `cp` (copy; use `-r` or `-a` for directories) | `cat` / `tac` (forward / reverse output) |
| `cd` (change dir; `cd -` toggles previous) | `mv` (move or rename) | `more` / `less` (pager; prefer `less`) |
| `pwd` (print working directory) | `rm` (remove; `-r` for dirs, caution with `-rf`) | `head` / `tail` (`tail -f` follows live logs) |
| `mkdir` (create dir; `-p` for parents) | `ln` (links; `-s` for symbolic links) | `wc` (count lines `-l`, words `-w`, bytes `-c`) |
| `rmdir` (remove empty directory only) | `touch` (create empty file / update timestamp) | `sort` / `uniq` / `cut` (sort, deduplicate, slice fields) |

---

### 3. User & Group Management

| Command | Purpose & Example |
| :--- | :--- |
| `useradd` / `userdel` | Create / delete users (`sudo useradd -m -s /bin/bash alice`, `sudo userdel -r alice`) |
| `usermod` | Modify accounts (`sudo usermod -aG wheel alice`; **never omit `-a`** when appending groups) |
| `passwd` | Change password (`passwd` for self, `sudo passwd alice` for another user) |
| `id` | Show UID, GID, and group memberships (`id alice`) |
| `who` / `w` | Show logged-in users and active sessions |
| `su` / `sudo` | Switch user (`su - root`) or run a command with elevated privileges |

---

### 4. Permissions & Ownership

Permissions apply to owner (`u`), group (`g`), and others (`o`), combining read (`r=4`), write (`w=2`), and execute (`x=1`):

```bash
chmod 750 script.sh              # Numeric: owner rwx(7), group r-x(5), others ---(0)
chmod u+x,go-w script.sh         # Symbolic: add +x for owner, remove w for group/others
chmod -R a+rX /path/to/dir       # Recursive: capital X grants +x only to dirs and existing executables
sudo chown alice:dev file.txt    # Change owner to alice and group to dev
sudo chgrp -R dev /path/to/dir   # Change group only
```

---

### 5. File & Command Search

```bash
# Search recursively by name, type, size, or modification time
find /var/log -name "*.log" -mtime -7         # .log files modified in the last 7 days
find . -type f -size +100M                    # Regular files larger than 100 MB

# Locate executables and documentation
which python3                                 # Resolve command on PATH
whereis gcc                                   # Locate binary, source, and man pages
locate nginx.conf                             # Fast indexed lookup (refresh via updatedb)
```

> For searching **inside file contents**, see [Text Filtering with grep and Regular Expression Basics](/en/posts/linux-grep-regex/).

---

### 6. Archiving & Compression

```bash
# tar archiving & compression
tar -zcvf archive.tar.gz dir/     # gzip compress (.tar.gz / .tgz)
tar -zxvf archive.tar.gz          # gzip extract (add -C /target/dir to extract elsewhere)
tar -jcvf archive.tar.bz2 dir/    # bzip2 compress
tar -Jcvf archive.tar.xz dir/     # xz high-ratio compress
tar -tf archive.tar.gz            # List archive contents without extracting

# Single-file gzip and zip
gzip file.txt && gunzip file.txt.gz
zip -r archive.zip dir/ && unzip archive.zip
```

---

### 7. Process & Resource Inspection

```bash
ps aux | grep python       # Inspect matching processes
top                        # Real-time CPU / memory monitor (or htop)
kill -15 <PID>             # Graceful termination (fall back to kill -9 <PID> if hung)
df -h                      # Disk space usage per mounted filesystem
du -sh *                   # Size of each item in the current directory
free -h                    # RAM and swap utilization
```
