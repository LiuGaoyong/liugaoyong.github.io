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

> 2017-12-08: Created

---

## 1. Intel Parallel Studio XE

- Enter the extracted directory and adjust permissions:

```bash
cd /home/<username>/<installer-dir>/
chmod -R +rwx /home/<username>/<installer-dir>/
```

- Run the installer: `./install.sh`.
- Press Enter through the prompts.
- At the license screen, page through with Space, then <mark>type `accept`</mark> and press Enter.
- Under *Alternative activation*, choose *use a license file, provide the full path*, and enter `/path/to/license.lic` (wording may vary slightly by version).
- Choose either *Typical Install* or only *Intel Fortran Composer* (refer to the package documentation for included components).
- If the target directory (default `/opt/intel`) already exists (e.g., holding the license file), confirm overwrite (`yes`) and finish installation.
- Configure environment variables:

```bash
vim ~/.bashrc

# add the following
source /opt/intel/bin/ifortvars.sh intel64
source /opt/intel/mkl/bin/mklvars.sh intel64
```

## 2. OpenMPI

### 2.1 Download Package ([Official Website](http://www.open-mpi.org/))

### 2.2 Build and Install

- Extract the OpenMPI archive (`tar zxvf <archive>`).
- Configure and compile:

```bash
cd
mkdir openmpi_compiled
sudo mv openmpi_compiled /opt
./configure --prefix=/opt/openmpi_compiled F77=ifort FC=ifort \
        # CC=icc CXX=icpc F77=ifort FC=ifort (defaults to gcc if omitted)
make -j8 # parallel build with 8 cores
make install
```

- Add the following to `~/.bashrc`:

```bash
# openMPI setup
export MPI_HOME=/opt/openmpi_compiled
export PATH=$PATH:$MPI_HOME/bin
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$MPI_HOME/lib
```

### 2.3 Verify MPI Installation

- Check environment variables:

```bash
echo $PATH
echo $LD_LIBRARY_PATH

# Verify that the newly added bin and lib directories appear
```

- Check `mpirun`:

```bash
which mpirun
mpif90 -v # check compiler version

# Expected: /opt/openmpi_compiled/bin/mpirun
```

- Run an MPI test program (as a regular user):

```bash
cd /path/to/openmpi-source/examples
make
mpirun -np 2 hello_c  # run on 2 cores

# Expected output:
#   Hello, world, I am 0 of 2
#   Hello, world, I am 1 of 2
```

## 3. Compiling VASP

### 3.1 Verify Environment Variables

- **Check Intel compiler, MKL, and MPI environment**:

```bash
which ifort    # Fortran compiler
echo $MKLROOT  # MKL root directory
which mpiifort # Intel MPI: . /opt/intel/impi/5.0.2.044/bin64/mpivars.sh intel64
```

- **Check Intel FFTW wrapper library**:

```bash
ll $MKLROOT/interfaces/fftw3xf/libfftw3xf_intel.a

# If missing, compile libfftw3xf_intel.a in a writable copy:
cd /opt/intel/mkl/interfaces/
cp -a fftw3xf ~/
sudo cp -a fftw3xf fftw3xf_bkp
cd ~/fftw3xf
make libintel64
# Produces libfftw3xf_intel.a in the current directory
sudo cp -a ~/fftw3xf /opt/intel/mkl/interfaces
```

### 3.2 Prepare VASP Source Code

- **Extract source archives**:

```bash
cd
tar zxvf <vasp-source.tgz>
tar zxvf <vasp-lib.tgz>
```

- **Integrate VTST (optional)**:

#### a. Copy VTST source files into `src/`

```bash
cd vasp.X.X.X # extracted VASP root directory
wget http://theory.cm.utexas.edu/code/vtstcode.tgz
tar xvf vtstcode.tgz
cp vtstcode-XXX/* src/
```

#### b. Patch `src/main.F`

```fortran
! Around line 3233, replace:
! CALL CHAIN_FORCE(T_INFO%NIONS,DYN%POSION,TOTEN,TIFOR, &
!      LATT_CUR%A,LATT_CUR%B,IO%IU6)
! with (note the added TSIF argument):

CALL CHAIN_FORCE(T_INFO%NIONS,DYN%POSION,TOTEN,TIFOR, &
      TSIF,LATT_CUR%A,LATT_CUR%B,IO%IU6)
```

#### c. Update `src/.objects`

```makefile
# Insert the following before chain.o (around line 67):

bfgs.o dynmat.o instanton.o lbfgs.o sd.o cg.o dimer.o bbm.o \
fire.o lanczos.o neb.o qm.o opt.o \

# Note: do not leave trailing spaces after '\'
```

### 3.3 Build VASP

```bash
cp arch/makefile.include.linux_intel makefile.include
make   # default build generates vasp_std, vasp_gam, and vasp_ncl in bin/
```

## 4. VASP Run Scripts

### 4.1 Single-Node Parallel Script

```bash
#!/bin/bash
#
# Load Intel compiler, MKL, and MPI environment
source /opt/intel/bin/ifortvars.sh intel64
source /opt/intel/mkl/bin/mklvars.sh intel64
source /opt/intel/impi/5.0.2.044/bin64/mpivars.sh intel64
# Run VASP
mpirun -np $1 /path/to/vasp/bin/vasp_std
```

- Save the script as `vasp`, make it executable (`chmod +x vasp`), and place it on `PATH`.
- Enter the directory containing your VASP input files and run `vasp <CORE_NUMBER>`.

### 4.2 Torque / PBS Cluster Script

```bash
#!/bin/bash
#PBS -q batch
#PBS -N vasp
#PBS -l nodes=1:ppn=4
#PBS -j oe
#PBS -V
#PBS -l walltime=1500:00:00
export LD_LIBRARY_PATH=/export/home/cluser1/intel/composerxe/mkl/lib/intel64:$LD_LIBRARY_PATH
source /export/home/cluser1/intel/composerxe/bin/compilervars.sh intel64
export PATH=/export/home/cluser1/intel/composerxe/bin:$PATH
export LD_LIBRARY_PATH=/export/home/cluser1/intel/lib/intel64:$LD_LIBRARY_PATH
export PATH=/export/home/cluser1/openmpi-1.6.5-intel-v12.1.5/bin:$PATH
export LD_LIBRARY_PATH=/export/home/cluser1/openmpi-1.6.5-intel-v12.1.5/lib:$LD_LIBRARY_PATH
export MANPATH=/export/home/cluser1/openmpi-1.6.5-intel-v12.1.5/share/man:$MANPATH
cd $PBS_O_WORKDIR
EXEC=/path/to/vasp/bin/vasp_gam
LOG_FILE=vasptest.log
NP=`cat $PBS_NODEFILE | wc -l`
NN=`cat $PBS_NODEFILE | sort | uniq | tee /tmp/nodes.$$ | wc -l`
cat $PBS_NODEFILE > /tmp/nodefile.$$
mpirun -n $NP $EXEC
rm -f /tmp/nodefile.$$
```

---

## References

- [Installing VASP 5.2 on Ubuntu 12.04](http://blog.csdn.net/txcokokok/article/details/42219099)
- [Compiling VASP 5.4.1 from Scratch](http://bbs.keinsci.com/thread-4267-1-1.html)
- [Compiling VASP 5.4.1 with VTST (USTC Supercomputing Center)](http://scc.ustc.edu.cn/zlsc/jsrj/201703/t20170330_273337.html/)

---

## Appendix: Legacy Notes (Ubuntu 16.04 / VASP 5.4.1 & Intel Parallel Studio Archives)

### 1. Installer Archive Links (`IPS2015` Recommended)

<table border="1">
  <tr>
    <th>Version</th>
    <th>Baidu Netdisk Link</th>
    <th>Access Code</th>
  </tr>
  <tr>
    <th>2011</th>
    <th>http://pan.baidu.com/s/1nv4PYOx</th>
    <th>59tu</th>
  </tr>
  <tr>
    <th>2013</th>
    <th>http://pan.baidu.com/s/1o6sPd8m</th>
    <th>None</th>
  </tr>
  <tr>
    <th>2015</th>
    <th>https://pan.baidu.com/s/1o8U6yvw</th>
    <th>None</th>
  </tr>
</table>
