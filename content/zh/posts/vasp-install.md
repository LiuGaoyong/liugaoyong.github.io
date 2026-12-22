---
title: "VASP 的编译安装"
date: 2017-06-08T10:09:19+08:00
draft: false
slug: "vasp-install"
categories:
  - "化学"
  - "计算化学软件安装"
tags:
  - "Computational Chemistry"
  - "VASP"
aliases:
  - "/vasp_install/"
  - "/install-VASP-5.4.1/"
---

**更新日志**

> - 2017-12-08：创建
> - 2026-12-22：修正 OpenMPI 路径笔误（`/hoopt` → `/opt`）、`tar` 解压参数、续行注释语法与 PBS 脚本断行错误；补充 `ulimit -s unlimited`、MPI 栈二选一说明、编译目标说明与 Intel oneAPI 参考

---

> **核心提示（MPI 栈二选一）**：Intel Parallel Studio XE（及新版 Intel oneAPI）通常已内置 **Intel MPI（`mpiifort`）**。编译 VASP 时只需在 **Intel MPI** 或 **自编译 OpenMPI（`mpif90`）** 中**任选其一**，切勿在环境变量与 `makefile.include` 中混用两套 MPI 的编译器与 `mpirun`。

---

## 一、安装 Intel Parallel Studio XE

1. 进入解压后的安装包目录并确认执行权限：

```bash
cd /home/<当前用户>/<安装包目录>/
chmod +x install.sh
```

2. 运行安装脚本 `./install.sh`：
   - 按提示回车进入下一步；
   - 阅读许可协议时按空格翻页，最后<mark>输入 `accept`</mark> 并回车；
   - 激活步骤选择 *Alternative activation* → *Use a license file*，填写 `.lic` 许可文件的完整路径；
   - 组件选择 *Typical Install*（包含 `ifort`、MKL 与 Intel MPI）或按需仅安装 Intel Fortran Composer + MKL；
   - 安装目录默认为 `/opt/intel`，确认后等待安装完成。

3. 将环境脚本写入 `~/.bashrc` 并加载：

```bash
vim ~/.bashrc

# 添加以下内容（按实际安装路径调整）
source /opt/intel/bin/ifortvars.sh intel64
source /opt/intel/mkl/bin/mklvars.sh intel64
# 若使用内置 Intel MPI，取消下行注释（具体版本号以本机为准）：
# source /opt/intel/impi/<version>/bin64/mpivars.sh intel64
```

```bash
source ~/.bashrc
```

> **现代替代（Intel oneAPI）**：新版 Intel 编译器已整合为 **Intel oneAPI Base Toolkit + HPC Toolkit**，只需一行 `source /opt/intel/oneapi/setvars.sh` 即可同时加载编译器、MKL 与 Intel MPI。

---

## 二、编译安装 OpenMPI（若不使用 Intel MPI）

### 1. 下载源码包

从 [OpenMPI 官网](https://www.open-mpi.org/) 下载稳定版源码压缩包。

### 2. 解压、配置与编译

```bash
tar -zxvf openmpi-x.y.z.tar.gz
sudo mkdir -p /opt/openmpi_compiled
cd openmpi-x.y.z

# 使用 Intel 编译器编译 OpenMPI（若改用 GCC/GFortran，可省略 CC/CXX/F77/FC）
./configure --prefix=/opt/openmpi_compiled CC=icc CXX=icpc F77=ifort FC=ifort
make -j8
sudo make install
```

将 OpenMPI 路径写入 `~/.bashrc` 并重载：

```bash
# OpenMPI setup
export MPI_HOME="/opt/openmpi_compiled"
export PATH="$MPI_HOME/bin:$PATH"
export LD_LIBRARY_PATH="${LD_LIBRARY_PATH:+$LD_LIBRARY_PATH:}$MPI_HOME/lib"
```

```bash
source ~/.bashrc
```

### 3. 验证 MPI 环境

- 检查环境变量与可执行路径：

```bash
which mpirun mpif90
mpif90 -v
# 确认 mpirun 指向 /opt/openmpi_compiled/bin/mpirun
```

- 编译并运行官方示例（使用普通账户）：

```bash
cd /path/to/openmpi-x.y.z/examples
make
mpirun -np 2 hello_c

# 预期输出：
#   Hello, world, I am 0 of 2
#   Hello, world, I am 1 of 2
```

---

## 三、编译 VASP

### 1. 核查编译与 FFTW 环境

- **检查 Intel 编译器、MKL 与 MPI**：

```bash
which ifort      # Intel Fortran 编译器
echo "$MKLROOT"  # Intel MKL 根目录
which mpiifort   # 若选用 Intel MPI（选用 OpenMPI 则检查 which mpif90）
```

- **检查 Intel MKL FFTW3 接口库（`libfftw3xf_intel.a`）**：

```bash
ls -l "$MKLROOT/interfaces/fftw3xf/libfftw3xf_intel.a"

# 若不存在，将其拷贝至用户目录编译后再放回：
cp -a "$MKLROOT/interfaces/fftw3xf" ~/fftw3xf
cd ~/fftw3xf
make libintel64
sudo cp libfftw3xf_intel.a "$MKLROOT/interfaces/fftw3xf/"
```

### 2. 整理 VASP 源码与整合 VTST（可选）

- **解压 VASP 源码包**：

```bash
tar -zxvf vasp.5.4.x.tar.gz
```

- **整合 VTST（用于 NEB / Dimer 过渡态搜索，可选）**：

  1. 下载并复制 VTST 源码至 `src/`：
     ```bash
     cd vasp.5.4.x
     wget http://theory.cm.utexas.edu/code/vtstcode.tgz
     tar -xvf vtstcode.tgz
     cp vtstcode-*/* src/
     ```
  2. 修改 `src/main.F`（约第 3233 行，按对应 VASP 版本附带的 VTST 说明核对参数）：
     ```fortran
     ! 原代码：
     ! CALL CHAIN_FORCE(T_INFO%NIONS,DYN%POSION,TOTEN,TIFOR, &
     !      LATT_CUR%A,LATT_CUR%B,IO%IU6)
     ! 修改为（增加 TSIF 应力张量参数）：
     CALL CHAIN_FORCE(T_INFO%NIONS,DYN%POSION,TOTEN,TIFOR, &
           TSIF,LATT_CUR%A,LATT_CUR%B,IO%IU6)
     ```
  3. 修改 `src/.objects`，在 `chain.o` 之前（约第 67 行）插入以下对象文件（<mark>注意行尾反斜杠 `\` 后面绝不能有空格</mark>）：
     ```makefile
     bfgs.o dynmat.o instanton.o lbfgs.o sd.o cg.o dimer.o bbm.o \
     fire.o lanczos.o neb.o qm.o opt.o \
     ```

### 3. 配置 `makefile.include` 并正式编译

```bash
cp arch/makefile.include.linux_intel makefile.include
```

> 若使用 **OpenMPI** 而非 Intel MPI，需编辑 `makefile.include`，将 `FC = mpiifort` / `FCL = mpiifort ...` 改为 `mpif90`，并确认 `MKLROOT` 与 `INCS` / `LLIBS` 路径正确。

执行编译：

```bash
make all    # 依次编译生成 bin/vasp_std、bin/vasp_gam、bin/vasp_ncl
# 也可单独编译：make std / make gam / make ncl
```

编译完成后确认动态链接正常：

```bash
ls -lh bin/
ldd bin/vasp_std | grep "not found"   # 正常应无任何输出
```

三个可执行版本的用途区别：
- `vasp_std`：标准版，支持任意 K 点网格（最常用）；
- `vasp_gam`：仅 Gamma 点实数版，适用于大超胞或孤立分子/团簇，速度更快且内存占用更小；
- `vasp_ncl`：非共线磁矩 / 自旋轨道耦合（SOC）版。

---

## 四、VASP 运行脚本示例

> <mark>防段错误要点</mark>：运行 VASP 前务必执行 `ulimit -s unlimited` 解除栈空间上限，否则大体系计算极易在启动阶段发生 `Segmentation fault`。

### 1. 单机并行封装脚本

```bash
#!/bin/bash
set -euo pipefail

# 解除栈大小限制，避免大体系段错误
ulimit -s unlimited

# 加载 Intel 编译器、MKL 与 MPI 环境（与编译时保持一致）
source /opt/intel/bin/ifortvars.sh intel64
source /opt/intel/mkl/bin/mklvars.sh intel64
source /opt/intel/impi/<version>/bin64/mpivars.sh intel64

# 用法：vasp <核心数>
NCORES="${1:-4}"
mpirun -np "$NCORES" /path/to/vasp/bin/vasp_std
```

将上述脚本保存为 `vasp`，执行 `chmod +x vasp` 并放入 `PATH` 目录，进入包含 `INCAR` / `POSCAR` / `POTCAR` / `KPOINTS` 的目录后运行 `vasp 8` 即可。

### 2. Torque / PBS 集群作业脚本

```bash
#!/bin/bash
#PBS -q batch
#PBS -N vasp
#PBS -l nodes=1:ppn=4
#PBS -j oe
#PBS -V
#PBS -l walltime=1500:00:00

ulimit -s unlimited

# 按集群实际路径加载编译器与 OpenMPI 环境
source /opt/intel/composerxe/bin/compilervars.sh intel64
export PATH="/opt/openmpi_compiled/bin:$PATH"
export LD_LIBRARY_PATH="/opt/openmpi_compiled/lib:${LD_LIBRARY_PATH:-}"
export MANPATH="/opt/openmpi_compiled/share/man:${MANPATH:-}"

cd "$PBS_O_WORKDIR"
EXEC="/path/to/vasp/bin/vasp_std"
NP=$(wc -l < "$PBS_NODEFILE")

mpirun -np "$NP" -machinefile "$PBS_NODEFILE" "$EXEC" > vasp.out 2>&1
```

---

## 参考网址

- [Linux Ubuntu 12.04 下的 VASP 5.2 安装方法](http://blog.csdn.net/txcokokok/article/details/42219099)
- [教你从头编译 VASP 5.4.1（计算化学公社）](http://bbs.keinsci.com/thread-4267-1-1.html)
- [VASP 5.4.1 + VTST 编译安装（中科大超算中心）](http://scc.ustc.edu.cn/zlsc/jsrj/201703/t20170330_273337.html/)

---

## 附：历史参考（Ubuntu 16.04 / VASP-5.4.1 与 Intel Parallel Studio 安装包）

<table border="1">
  <tr>
    <th>软件版本</th>
    <th>百度云链接</th>
    <th>提取码</th>
  </tr>
  <tr>
    <td>IPS 2011</td>
    <td>http://pan.baidu.com/s/1nv4PYOx</td>
    <td>59tu</td>
  </tr>
  <tr>
    <td>IPS 2013</td>
    <td>http://pan.baidu.com/s/1o6sPd8m</td>
    <td>无</td>
  </tr>
  <tr>
    <td>IPS 2015</td>
    <td>https://pan.baidu.com/s/1o8U6yvw</td>
    <td>无</td>
  </tr>
</table>
