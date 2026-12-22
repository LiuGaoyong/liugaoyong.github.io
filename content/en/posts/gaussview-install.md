---
title: "Installing GaussView 5 on Linux"
date: 2017-05-18T18:09:19+08:00
draft: false
slug: "gaussview-install"
categories:
  - "Chemistry"
  - "Computational Chemistry Software"
tags:
  - "Computational Chemistry"
  - "GaussView"
---

**Changelog**

> 2017-02-18: Created

---

## Prerequisites

- GaussView 5 installation archive
- Linux environment (e.g., CentOS 6.8)

## Installation Steps

1. Extract the installation archive:

```sh
tar -zxvf gv5.tar.gz
```

2. Move `gv5` to a target directory (e.g., `/usr/local`):

```sh
mv gv5 /usr/local
```

3. Append the following lines to <mark>the current user's</mark> `~/.bashrc`:

```sh
# GaussView Setup
export GV_DIR=/usr/local/gv
export LIBPATH=/usr/local/gv
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/gv/lib
alias gv='/usr/local/gv/gview.exe'
```

---

## Note: Enabling GaussView 5 for Other Users

- Repeat Step 3 for each additional user.
