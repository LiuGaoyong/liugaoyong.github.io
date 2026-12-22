---
title: "Compiling and Installing VASP"
date: 2017-06-08T10:09:19+08:00
draft: false
slug: "vasp-install"
categories:
  - "Chemistry"
  - "Computational Chemistry Software"
tags:
  - "Computational Chemistry"
  - "VASP"
---

**Changelog**

> - 2017-12-08: Created
> - 2026-12-22: Fixed `/hoopt` path typo, `tar` flags, line-continuation syntax, and broken PBS line wraps; added `ulimit -s unlimited`, MPI stack guidance, target binary descriptions, and Intel oneAPI note

---

> **Key Note (Pick One MPI Stack)**: Intel Parallel Studio XE (and modern Intel oneAPI) bundles **Intel MPI (`mpiifort`)**. Choose **either** Intel MPI **or** a self-compiled OpenMPI (`mpif90`)—never mix compilers and `mpirun` launchers from two different MPI stacks.

---

## 1. Installing Intel Parallel Studio XE

1. Enter the extracted installer directory and ensure the script is executable:

```bash
cd /home/<username>/<installer-dir>/
chmod +x install.sh
```

2. Run `./install.sh`:
   - Press Enter to step through the welcome prompts;
   - Page through the license agreement with Space, then <mark>type `accept`</mark> and press Enter;
   - Under *Alternative activation*, choose *Use a license file* and provide the full path to your `.lic` file;
   - Choose *Typical Install* (includes `ifort`, MKL, and Intel MPI) or install Intel Fortran Composer + MKL;
   - Confirm the installation prefix (default `/opt/intel`) and complete installation.

3. Add environment scripts to `~/.bashrc` and reload:

```bash
vim ~/.bashrc

# Add the following (adjust paths for your installed version)
source /opt/intel/bin/ifortvars.sh intel64
source /opt/intel/mkl/bin/mklvars.sh intel64
# Uncomment if using bundled Intel MPI:
# source /opt/intel/impi/<version>/bin64/mpivars.sh intel64
```

```bash
source ~/.bashrc
```

> **Modern Alternative (Intel oneAPI)**: Current Intel toolchains ship as **Intel oneAPI Base Toolkit + HPC Toolkit**, where a single `source /opt/intel/oneapi/setvars.sh` loads compilers, MKL, and Intel MPI together.

---

## 2. Building OpenMPI (Only If Not Using Intel MPI)

### 1. Download Source Archive

Download a stable release from the [OpenMPI website](https://www.open-mpi.org/).

### 2. Configure, Build, and Install

```bash
tar -zxvf openmpi-x.y.z.tar.gz
sudo mkdir -p /opt/openmpi_compiled
cd openmpi-x.y.z

# Build OpenMPI with Intel compilers (omit CC/CXX/F77/FC to build with GCC/GFortran)
./configure --prefix=/opt/openmpi_compiled CC=icc CXX=icpc F77=ifort FC=ifort
make -j8
sudo make install
```

Add OpenMPI to `~/.bashrc` and reload:

```bash
# OpenMPI setup
export MPI_HOME="/opt/openmpi_compiled"
export PATH="$MPI_HOME/bin:$PATH"
export LD_LIBRARY_PATH="${LD_LIBRARY_PATH:+$LD_LIBRARY_PATH:}$MPI_HOME/lib"
```

```bash
source ~/.bashrc
```

### 3. Verify MPI

- Check binary paths and Fortran wrapper:

```bash
which mpirun mpif90
mpif90 -v
# Expected mpirun: /opt/openmpi_compiled/bin/mpirun
```

- Compile and run a sample program (as a regular user):

```bash
cd /path/to/openmpi-x.y.z/examples
make
mpirun -np 2 hello_c

# Expected output:
#   Hello, world, I am 0 of 2
#   Hello, world, I am 1 of 2
```

---

## 3. Compiling VASP

### 1. Verify Compiler, MKL, and FFTW Environment

- **Check toolchain variables**:

```bash
which ifort      # Intel Fortran compiler
echo "$MKLROOT"  # Intel MKL root
which mpiifort   # Intel MPI wrapper (or `which mpif90` for OpenMPI)
```

- **Check Intel MKL FFTW3 wrapper (`libfftw3xf_intel.a`)**:

```bash
ls -l "$MKLROOT/interfaces/fftw3xf/libfftw3xf_intel.a"

# If missing, compile it in a writable copy and copy the archive back:
cp -a "$MKLROOT/interfaces/fftw3xf" ~/fftw3xf
cd ~/fftw3xf
make libintel64
sudo cp libfftw3xf_intel.a "$MKLROOT/interfaces/fftw3xf/"
```

### 2. Prepare VASP Sources & Optional VTST Integration

- **Extract VASP**:

```bash
tar -zxvf vasp.5.4.x.tar.gz
```

- **Integrate VTST (optional, for NEB / Dimer transition-state searches)**:

  1. Download and copy VTST files into `src/`:
     ```bash
     cd vasp.5.4.x
     wget http://theory.cm.utexas.edu/code/vtstcode.tgz
     tar -xvf vtstcode.tgz
     cp vtstcode-*/* src/
     ```
  2. Patch `src/main.F` (around line 3233; verify against the VTST README for your exact VASP version):
     ```fortran
     ! Original:
     ! CALL CHAIN_FORCE(T_INFO%NIONS,DYN%POSION,TOTEN,TIFOR, &
     !      LATT_CUR%A,LATT_CUR%B,IO%IU6)
     ! Replace with (adds TSIF stress tensor argument):
     CALL CHAIN_FORCE(T_INFO%NIONS,DYN%POSION,TOTEN,TIFOR, &
           TSIF,LATT_CUR%A,LATT_CUR%B,IO%IU6)
     ```
  3. Update `src/.objects` by inserting the following before `chain.o` (around line 67; <mark>do not leave trailing spaces after `\`</mark>):
     ```makefile
     bfgs.o dynmat.o instanton.o lbfgs.o sd.o cg.o dimer.o bbm.o \
     fire.o lanczos.o neb.o qm.o opt.o \
     ```

### 3. Configure `makefile.include` and Build

```bash
cp arch/makefile.include.linux_intel makefile.include
```

> If you chose **OpenMPI** instead of Intel MPI, edit `makefile.include` to set `FC = mpif90` and `FCL = mpif90 ...`, and verify `MKLROOT`, `INCS`, and `LLIBS`.

Compile VASP:

```bash
make all    # Builds bin/vasp_std, bin/vasp_gam, and bin/vasp_ncl
# Or build individually: make std / make gam / make ncl
```

Verify shared library resolution:

```bash
ls -lh bin/
ldd bin/vasp_std | grep "not found"   # Should print nothing
```

Choosing the right binary:
- `vasp_std`: Standard version supporting arbitrary k-point meshes (most common);
- `vasp_gam`: Gamma-point-only real-valued build—faster and uses less memory for large supercells or isolated molecules/clusters;
- `vasp_ncl`: Non-collinear magnetism and spin–orbit coupling (SOC) build.

---

## 4. VASP Run Scripts

> <mark>Preventing segfaults</mark>: Always run `ulimit -s unlimited` before launching VASP; otherwise large systems frequently crash with a segmentation fault at startup.

### 1. Single-Node Parallel Wrapper

```bash
#!/bin/bash
set -euo pipefail

# Remove stack-size limit to avoid segfaults on large systems
ulimit -s unlimited

# Load the same Intel compiler, MKL, and MPI environment used during compilation
source /opt/intel/bin/ifortvars.sh intel64
source /opt/intel/mkl/bin/mklvars.sh intel64
source /opt/intel/impi/<version>/bin64/mpivars.sh intel64

# Usage: vasp <num_cores>
NCORES="${1:-4}"
mpirun -np "$NCORES" /path/to/vasp/bin/vasp_std
```

Save as `vasp`, run `chmod +x vasp`, place it on `PATH`, then enter a job directory containing `INCAR`, `POSCAR`, `POTCAR`, and `KPOINTS` and run `vasp 8`.

### 2. Torque / PBS Cluster Script

```bash
#!/bin/bash
#PBS -q batch
#PBS -N vasp
#PBS -l nodes=1:ppn=4
#PBS -j oe
#PBS -V
#PBS -l walltime=1500:00:00

ulimit -s unlimited

# Load compiler and OpenMPI paths matching your cluster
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

## References

- [Installing VASP 5.2 on Ubuntu 12.04](http://blog.csdn.net/txcokokok/article/details/42219099)
- [Compiling VASP 5.4.1 from Scratch (Keinsci Forum)](http://bbs.keinsci.com/thread-4267-1-1.html)
- [Compiling VASP 5.4.1 with VTST (USTC Supercomputing Center)](http://scc.ustc.edu.cn/zlsc/jsrj/201703/t20170330_273337.html/)

---

## Appendix: Legacy Reference (Ubuntu 16.04 / VASP 5.4.1 & Intel Parallel Studio Archives)

<table border="1">
  <tr>
    <th>Version</th>
    <th>Baidu Netdisk Link</th>
    <th>Access Code</th>
  </tr>
  <tr>
    <td>IPS 2011</td>
    <td>http://pan.baidu.com/s/1nv4PYOx</td>
    <td>59tu</td>
  </tr>
  <tr>
    <td>IPS 2013</td>
    <td>http://pan.baidu.com/s/1o6sPd8m</td>
    <td>None</td>
  </tr>
  <tr>
    <td>IPS 2015</td>
    <td>https://pan.baidu.com/s/1o8U6yvw</td>
    <td>None</td>
  </tr>
</table>
