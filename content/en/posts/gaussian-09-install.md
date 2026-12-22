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

> Official website: [http://gaussian.com/](http://gaussian.com/)

**Changelog**

> - 2017-02-17: Created
> - 2026-12-22: Fixed `tar` flags and `.profile` sourcing note; added directory permission rules, verification test, and maintenance tips

---

## 1. Prerequisites

- Gaussian 09 Linux binary archive (typically `.tgz` or `.tar.gz`, matching your CPU instruction set such as `EM64T` / `AVX` / `AVX2`)
- Linux environment (e.g., CentOS / Rocky Linux / Ubuntu)
- Sufficient disk space for temporary scratch files (`GAUSS_SCRDIR`; large MP2 or frequency jobs can require tens to hundreds of GB)

---

## 2. Installation Steps

### 1. Extract the Archive

```bash
tar -zxvf g09.tar.gz
```

> If the archive is `.tbz` or `.tar.bz2`, use `tar -jxvf g09.tbz`.

### 2. Move to Target Directory and Set Permissions

Move the extracted `g09` directory to a shared location (e.g., `/usr/local`):

```bash
sudo mv g09 /usr/local/
```

<mark>Important permission requirement</mark>: Gaussian enforces strict permissions and **refuses to run if world (`other`) permissions are granted**. Create a dedicated group (e.g., `gaussian`) and restrict access to owner and group only:

```bash
sudo groupadd -f gaussian
sudo chgrp -R gaussian /usr/local/g09
sudo chmod -R 750 /usr/local/g09
```

### 3. Create a Scratch Directory

The `scratch` directory stores temporary read-write files (`.rwf`, etc.). Place it on a fast local SSD or large partition, and match it in Step 4:

```bash
mkdir -p /home/<username>/scr
```

### 4. Configure Environment Variables

Append the following lines to <mark>the current user's</mark> `~/.bashrc`. Note that the **leading dot `.` followed by a space** on the last line is the POSIX `source` command—do not omit it or confuse it with a colon `:`:

```bash
# Gaussian 09 setup
export g09root="/usr/local"                    # parent directory of g09
export GAUSS_EXEDIR="$g09root/g09:$g09root/g09/bsd"
export GAUSS_SCRDIR="/home/<username>/scr"
. "$g09root/g09/bsd/g09.profile"
```

Reload `~/.bashrc`:

```bash
source ~/.bashrc
```

### 5. Verify the Installation

Check that `g09` is on `PATH`:

```bash
which g09
# Expected output: /usr/local/g09/g09
```

Run a minimal water test job (`test.gjf`; keep at least one trailing blank line):

```text
%nprocshared=2
%mem=1GB
#p HF/3-21G

H2O test

0 1
O   0.000000   0.000000   0.117300
H   0.000000   0.757200  -0.469200
H   0.000000  -0.757200  -0.469200

```

Execute and check the final lines:

```bash
g09 < test.gjf > test.log 2>&1
tail -n 3 test.log
# "Normal termination of Gaussian 09" confirms a working setup
```

---

## 3. Multi-User Access & Maintenance Tips

- **Granting access to other users**:
  1. Add the user to the `gaussian` group (the user must log out and back in for group membership to take effect):
     ```bash
     sudo gpasswd -a <username> gaussian
     ```
  2. Repeat **Step 3** (give each user their own `GAUSS_SCRDIR`) and **Step 4** in that user's `~/.bashrc`.
- **Clean up `GAUSS_SCRDIR` periodically**: Aborted jobs can leave behind large `Gau-*.rwf` files; remove stale files once no jobs are running.
- **Gaussian 16**: The installation procedure for Gaussian 16 is identical—replace `g09root` / `g09` with `g16root` / `g16` and source `$g16root/g16/bsd/g16.profile`.
