---
title: "GaussView 5 基于Linux的安装"
date: 2017-05-18T18:09:19+08:00
draft: false
slug: "gaussview-install"
categories:
  - "化学"
  - "计算化学软件安装"
tags:
  - "Computational Chemistry"
  - "GaussView"
aliases:
  - "/gaussview_install/"
---

**更新日志**

> - 2017-02-18：创建
> - 2026-12-22：修正 `tar` 解压参数与目录名不一致问题，补充 `gview.sh` 启动方式、SSH X11 转发与 OpenGL 报错排查

---

## 一、准备工作

- GaussView 5 Linux 安装包（通常解压后目录名为 `gv`）
- Linux 图形桌面环境，或通过支持 X11 转发的终端远程连接（`ssh -X` / `ssh -Y`）
- 基础图形依赖库（如 `libX11`、`libXext`、`libGLU` / Mesa OpenGL）

---

## 二、安装步骤

### 1. 解压安装包

```bash
tar -zxvf gv5.tar.gz
```

> 若压缩包为 `.tbz` / `.tar.bz2`，使用 `tar -jxvf gv5.tbz`。

### 2. 移动至目标安装目录

将解压出的 `gv` 目录（若解压目录名为 `gv5`，移动时顺带重命名为 `gv`，或保持与第 3 步 `GV_DIR` 一致）移动到 `/usr/local`：

```bash
sudo mv gv /usr/local/gv
```

若需要多用户共享，可赋予读执行权限：

```bash
sudo chmod -R a+rX /usr/local/gv
```

### 3. 配置环境变量与启动别名

将下列内容添加到<mark>当前用户</mark>的 `~/.bashrc` 文件尾部：

```bash
# GaussView 5 setup
export GV_DIR="/usr/local/gv"
export LIBPATH="$GV_DIR"
export LD_LIBRARY_PATH="${LD_LIBRARY_PATH:+$LD_LIBRARY_PATH:}$GV_DIR/lib"
export PATH="$GV_DIR:$PATH"
# 优先通过官方启动脚本 gview.sh 启动（会自动补全 Qt 与动态库环境）；
# 若目录中仅有 gview.exe，则改为 alias gv="$GV_DIR/gview.exe"
alias gv="$GV_DIR/gview.sh"
```

使环境变量生效并测试启动：

```bash
source ~/.bashrc
gv &
```

---

## 三、多用户配置与常见报错排查

### 1. 启用其他用户使用 GaussView 5

确保 `/usr/local/gv` 对目标用户可读可执行，并为对应用户重复**第 3 步**即可。

### 2. 常见图形启动报错

- **远程 SSH 无法弹出窗口（`cannot connect to X server`）**：
  - 连接服务器时需开启 X11 转发：`ssh -Y user@host`（macOS 需安装 XQuartz，Windows 可使用 MobaXterm 或 VcXsrv）。
- **OpenGL / 分子视图黑屏或报错（`GLXBadContext` / 缺少硬件加速）**：
  - 尝试使用 GaussView 自带的软件渲染开关，或设置间接渲染环境变量：
    ```bash
    export USE_MESAGL=1
    export LIBGL_ALWAYS_INDIRECT=1
    gv &
    ```
- **缺少 `libGLU.so.1` 或 `libpng` 等系统共享库**：
  - CentOS / RHEL 系：`sudo yum install mesa-libGLU libXrender libXext`
  - Ubuntu / Debian 系：`sudo apt install libglu1-mesa libxrender1 libxext6`
- **关联 Gaussian 直接提交计算**：在同一用户环境中完成 [Gaussian 09 的安装配置](/posts/gaussian-09-install/) 后，即可直接在 GaussView 菜单中调用本地 `g09` 提交任务或读取 `.chk` / `.fchk` 文件。
