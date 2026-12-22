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

> - 2017-02-18: Created
> - 2026-12-22: Fixed `tar` flags and directory-name mismatch; added `gview.sh` launcher note, SSH X11 forwarding, and OpenGL troubleshooting

---

## 1. Prerequisites

- GaussView 5 Linux archive (usually extracts to a `gv` directory)
- A Linux desktop session or SSH with X11 forwarding (`ssh -X` / `ssh -Y`)
- Basic X11 and OpenGL libraries (`libX11`, `libXext`, `libGLU` / Mesa)

---

## 2. Installation Steps

### 1. Extract the Archive

```bash
tar -zxvf gv5.tar.gz
```

> Use `tar -jxvf gv5.tbz` if the archive is `.tbz` / `.tar.bz2`.

### 2. Move to the Target Directory

Move the extracted `gv` directory to `/usr/local/gv` (if your archive extracts to `gv5`, rename it to `gv` or match the path in Step 3):

```bash
sudo mv gv /usr/local/gv
```

For multi-user access, ensure read/execute permissions:

```bash
sudo chmod -R a+rX /usr/local/gv
```

### 3. Configure Environment Variables and Alias

Append the following to <mark>the current user's</mark> `~/.bashrc`:

```bash
# GaussView 5 setup
export GV_DIR="/usr/local/gv"
export LIBPATH="$GV_DIR"
export LD_LIBRARY_PATH="${LD_LIBRARY_PATH:+$LD_LIBRARY_PATH:}$GV_DIR/lib"
export PATH="$GV_DIR:$PATH"
# Prefer the official wrapper gview.sh (sets up bundled Qt/runtime libs);
# fall back to "$GV_DIR/gview.exe" only if gview.sh is absent
alias gv="$GV_DIR/gview.sh"
```

Reload `~/.bashrc` and launch GaussView:

```bash
source ~/.bashrc
gv &
```

---

## 3. Multi-User Setup & Troubleshooting

### 1. Enabling GaussView 5 for Other Users

Make sure `/usr/local/gv` is readable and executable by the target users, then repeat **Step 3** in each user's `~/.bashrc`.

### 2. Common Graphics Issues

- **Cannot open display over SSH (`cannot connect to X server`)**:
  - Connect with trusted X11 forwarding: `ssh -Y user@host` (requires XQuartz on macOS, or MobaXterm / VcXsrv on Windows).
- **Blank 3D canvas or `GLXBadContext` OpenGL errors**:
  - Fall back to software Mesa / indirect GLX rendering:
    ```bash
    export USE_MESAGL=1
    export LIBGL_ALWAYS_INDIRECT=1
    gv &
    ```
- **Missing shared libraries (e.g., `libGLU.so.1`)**:
  - CentOS / RHEL: `sudo yum install mesa-libGLU libXrender libXext`
  - Ubuntu / Debian: `sudo apt install libglu1-mesa libxrender1 libxext6`
- **Integrating with Gaussian**: Once [Gaussian 09 is installed and configured](/en/posts/gaussian-09-install/) in the same environment, GaussView can submit jobs directly and visualize `.chk` / `.fchk` files.
