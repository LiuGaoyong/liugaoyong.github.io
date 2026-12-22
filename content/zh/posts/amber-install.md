---
title: "Amber 14 单核版+并行版安装"
date: 2017-05-19T18:09:19+08:00
draft: false
slug: "amber-install"
categories:
  - "化学"
  - "计算化学软件安装"
tags:
  - "Computational Chemistry"
  - "Amber"
---

**更新日志**

> - 2017-02-19：创建
> - 2017-05-19：整理发布
> - 2026-12-22：修正 `tar` 参数与 `DO_PARALLEL` 变量拼写错误，补充编译器依赖、`amber.sh` 环境加载、测试结果核查及现代安装参考

---

## 一、准备工作

- GNU 编译器套件与基础构建依赖（`gcc`、`g++`、`gfortran`、`flex`、`bison`、`patch`、`bc` 等）
- Amber 14 与 AmberTools 14 源码包（官方分发通常为 `.tar.bz2`）
- OpenMPI（编译 MPI 并行版所需）
- Linux 环境（如 CentOS 6/7 或 Ubuntu）

---

## 二、安装步骤

### 1. 安装编译器与底层依赖库

以 CentOS / RHEL 系为例：

```bash
sudo yum install -y gcc gcc-c++ gcc-gfortran flex bison patch bc bzip2 \
                    libXt-devel libXext-devel libX11-devel \
                    libICE-devel libSM-devel fftw-devel
```

> Ubuntu / Debian 系对应安装：`sudo apt install -y build-essential gfortran flex bison patch bc libbz2-dev zlib1g-dev libx11-dev libxt-dev libxext-dev libfftw3-dev`。

### 2. 编译安装 Amber 单核版（Serial）

1. 解压 Amber 14 与 AmberTools 14 到同一父目录（两者解压后均进入 `amber14/` 目录）：

```bash
# 若为 .tar.bz2 使用 jxvf；若为 .tar.gz 使用 zxvf
tar -jxvf AmberTools14.tar.bz2
tar -jxvf Amber14.tar.bz2
```

2. 将 `AMBERHOME` 写入 `~/.bashrc` 并使其生效：

```bash
# Amber 14 setup
export AMBERHOME="/path/to/amber14"
```

```bash
source ~/.bashrc
```

3. 配置、应用官方补丁并编译安装（`-j` 可按机器核心数并行加速编译）：

```bash
cd "$AMBERHOME"
./configure gnu
source "$AMBERHOME/amber.sh"
make -j4 install
```

> 建议把 `source "$AMBERHOME/amber.sh"` 也添加到 `~/.bashrc`，它会自动配置 `PATH`、`LD_LIBRARY_PATH` 与 `PYTHONPATH`。

### 3. 编译安装 OpenMPI

若系统未预装与当前 `gfortran` 匹配的 OpenMPI，可源码编译到用户目录（需注意 OpenMPI 的 Fortran 编译器必须与 Amber 所用编译器一致）：

```bash
tar -zxvf openmpi-x.y.z.tar.gz
mkdir -p "/home/<用户名>/openmpi_after_compile"
cd openmpi-x.y.z
./configure --prefix="/home/<用户名>/openmpi_after_compile"
make -j4
make install
```

将 OpenMPI 路径加入 `~/.bashrc` 并<mark>立即重新加载</mark>（否则下一步无法找到 `mpif90`/`mpicc`）：

```bash
# OpenMPI setup
export MPI_HOME="/home/<用户名>/openmpi_after_compile"
export PATH="$MPI_HOME/bin:$PATH"
export LD_LIBRARY_PATH="${LD_LIBRARY_PATH:+$LD_LIBRARY_PATH:}$MPI_HOME/lib"
```

```bash
source ~/.bashrc
which mpirun mpif90   # 确认均指向 $MPI_HOME/bin/
```

### 4. 编译安装 Amber 并行版（MPI）

回到 `$AMBERHOME`，清理上一步单核编译中间产物并启用 `-mpi` 重新编译：

```bash
cd "$AMBERHOME"
make clean
./configure -mpi gnu
source "$AMBERHOME/amber.sh"
make -j4 install
```

在 `~/.bashrc` 中汇总最终环境变量（注意并行测试变量为 **`DO_PARALLEL`**）：

```bash
# Amber 14 setup
export AMBERHOME="/path/to/amber14"
source "$AMBERHOME/amber.sh"
export DO_PARALLEL="mpirun -np 4"   # 核数不超过物理核心数；部分测试要求 2 或 4 核
```

```bash
source ~/.bashrc
```

### 5. 运行官方测试套件（可选但推荐）

在终端中分别测试单核与并行版本（Amber 14 的测试通常可在 `$AMBERHOME` 直接执行 `make test`）：

```bash
cd "$AMBERHOME"

# 测试单核版（Amber + AmberTools）
make test > test_serial.log 2>&1

# 测试并行版（需先设置好 DO_PARALLEL）
make test.parallel > test_parallel.log 2>&1
```

也可按模块进入 `$AMBERHOME/test` 与 `$AMBERHOME/AmberTools/test` 分开运行。测试结束后检索汇总结果：

```bash
grep -E "passed|FAILED|Program error" test_serial.log test_parallel.log
```

> 少量因浮点舍入精度引起的微小 `possible FAILURE` 通常可接受，需查看 `logs/` 下的 `.dif` 文件确认偏差量级；若出现大量 `Program error`，则需检查 `LD_LIBRARY_PATH` 与 MPI 绑定是否正确。

---

## 三、补充说明

- **GPU 加速版（CUDA）**：若有 NVIDIA GPU 且已安装 CUDA Toolkit，可在完成上述编译后继续执行 `./configure -cuda gnu && make install`（生成 `pmemd.cuda`）以及 `./configure -cuda -mpi gnu && make install`（生成多卡版 `pmemd.cuda.MPI`）。
- **新版 AmberTools 快捷安装**：若仅需现代版 AmberTools（如 `antechamber`、`tleap`、`cpptraj`、`parmed`），目前可直接通过 Conda / Pixi 安装 `conda-forge::ambertools`，免去繁琐的源码编译过程。
