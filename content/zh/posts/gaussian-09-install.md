---
title: "Gaussian 09 基于 Linux 的安装"
date: 2017-05-17T18:09:19+08:00
draft: false
slug: "gaussian-09-install"
categories:
  - "化学"
  - "计算化学软件安装"
tags:
  - "Computational Chemistry"
  - "Gaussian"
aliases:
  - "/gaussian_install/"
---

> 软件官网：[http://gaussian.com/](http://gaussian.com/)

**更新日志**

> - 2017-02-17：创建
> - 2026-12-22：修正 `tar` 解压参数与 `.profile` 加载命令说明，补充目录权限控制、环境验证与常见排错要点

---

## 一、准备工作

- Gaussian 09 Linux 二进制安装包（通常为 `.tgz` 或 `.tar.gz`，需与 CPU 指令集匹配，如 `EM64T` / `AVX` / `AVX2`）
- Linux 环境（如 CentOS / Rocky Linux / Ubuntu 等）
- 足够的磁盘空间用于存放临时读写文件（`scratch` 目录，大型 MP2/频率计算可能需要数十至数百 GB）

---

## 二、安装步骤

### 1. 解压安装包

```bash
tar -zxvf g09.tar.gz
```

> 若安装包为 `.tbz` / `.tar.bz2`，改用 `tar -jxvf g09.tbz`。

### 2. 移动至目标安装目录并设置权限

将解压后的 `g09` 目录移动到统一安装路径（例如 `/usr/local`）：

```bash
sudo mv g09 /usr/local/
```

<mark>重要权限要求</mark>：Gaussian 对安装目录权限有严格校验，**不能赋予其他用户（`other`）读写或执行权限**（否则运行 `g09` 时可能直接报错拒绝执行）。建议新建独立用户组（如 `gaussian`）并限制为仅属主与同组可读执行：

```bash
sudo groupadd -f gaussian
sudo chgrp -R gaussian /usr/local/g09
sudo chmod -R 750 /usr/local/g09
```

### 3. 新建临时文件（`scratch`）目录

`scratch` 目录用于存放计算过程中的临时读写文件（`.rwf` 等），路径可自行指定（推荐放在本地高速 SSD 或大空间分区），但必须与第 4 步中的 `GAUSS_SCRDIR` 一致：

```bash
mkdir -p /home/<用户名>/scr
```

### 4. 配置环境变量

将下列内容添加到<mark>当前用户</mark>的 `~/.bashrc` 文件尾部（注：最后一行开头的**句点 `.` 及其后的空格**等价于 `source`，用于将 `g09.profile` 中的环境变量导入当前 Shell，**绝对不能省略或误写为冒号 `:`**）：

```bash
# Gaussian 09 setup
export g09root="/usr/local"                    # g09 所在的父目录
export GAUSS_EXEDIR="$g09root/g09:$g09root/g09/bsd"
export GAUSS_SCRDIR="/home/<用户名>/scr"
. "$g09root/g09/bsd/g09.profile"
```

使配置立即生效：

```bash
source ~/.bashrc
```

### 5. 验证安装

检查可执行文件路径与版本：

```bash
which g09
# 正常输出示例：/usr/local/g09/g09
```

可新建一个最简水分子测试文件 `test.gjf` 验证是否能正常结束：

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

运行并检查尾部输出：

```bash
g09 < test.gjf > test.log 2>&1
tail -n 3 test.log
# 出现 "Normal termination of Gaussian 09" 即表示安装与环境配置成功
```

---

## 三、多用户共享配置与维护提示

- **授权其他用户使用 `g09`**：
  1. 将目标用户加入 `g09` 所属用户组（需重新登录终端使新用户组生效）：
     ```bash
     sudo gpasswd -a <用户名> gaussian
     ```
  2. 为该用户重复上述**第 3 步**（各自独立的 `GAUSS_SCRDIR`）和**第 4 步**（写入其 `~/.bashrc` 并 `source`）。
- **定期清理 `GAUSS_SCRDIR`**：作业异常中断时可能残留大体积 `Gau-*.rwf` 临时文件，占用磁盘空间，确认无作业运行后应及时清理。
- **Gaussian 16 兼容性**：Gaussian 16 的 Linux 安装流程完全一致，只需将上述变量名中的 `g09root`、`g09` 替换为 `g16root`、`g16`（脚本为 `$g16root/g16/bsd/g16.profile`）。
