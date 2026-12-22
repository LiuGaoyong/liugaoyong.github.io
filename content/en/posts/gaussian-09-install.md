---
title: "Installing Gaussian 09 on Linux"
date: 2017-05-17T18:09:19+08:00
draft: false
slug: "gaussian-09-install"
categories:
  - "Chemistry"
  - "Computational Chemistry Software"
tags:
  - "Computational Chemistry"
  - "Gaussian"
---

> Official website: http://gaussian.com/

**Changelog**

> 2017-02-17: Created

---

## Prerequisites

- Gaussian 09 installation archive
- Linux environment (e.g., CentOS 6.8)

## Installation Steps

1. Extract the installation archive:

```sh
tar -zxvf g09.tar.gz
```

2. Move `g09` to a target directory (e.g., `/usr/local`):

```sh
mv g09 /usr/local
```

3. Create a `scratch` directory (any path works as long as it matches Step 4):

```sh
mkdir /home/<username>/scr
```

4. Append the following lines to <mark>the current user's</mark> `~/.bashrc` (note: do not omit the leading dot in `. $g09root/...`):

```sh
# Gaussian 09 setup
export g09root="/path/to/g09-parent-dir"
export GAUSS_EXEDIR="/path/to/g09-parent-dir/g09"
export GAUSS_SCRDIR="/home/<username>/scr"
. $g09root/g09/bsd/g09.profile
```

---

## Note: Enabling Gaussian 09 for Other Users

- Repeat Steps 3 and 4 for the target user;
- Add the user to the group that owns `g09`: `gpasswd -a <username> <groupname>`.
