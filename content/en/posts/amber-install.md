---
title: "Installing Amber 14 (Serial & Parallel Versions)"
date: 2017-05-19T18:09:19+08:00
draft: false
slug: "amber-install"
categories:
  - "Chemistry"
  - "Computational Chemistry Software"
tags:
  - "Computational Chemistry"
  - "Amber"
---

**Changelog**

> 2017-02-19: Created

---

## Prerequisites

- Required system libraries
- Amber 14
- AmberTools 14
- OpenMPI (required for the parallel build)
- Linux environment (e.g., CentOS 6.8)

## Installation Steps

### 1. Install System Libraries

```sh
yum install libXt-devel libXext-devel libX11-devel \
            libICE-devel libSM-devel fftw.x86_64
```

### 2. Install Serial Amber

- Extract the Amber 14 and AmberTools 14 archives (`tar zxvf <archive>`).
- Add the following to `~/.bashrc`:

```sh
# Amber14 setup
export AMBERHOME="/path/to/amber"
```

- Compile from the terminal:

```sh
cd $AMBERHOME
./configure gnu
make install
```

### 3. Install OpenMPI

- Extract the OpenMPI archive (`tar zxvf <archive>`).
- Compile from the terminal:

```sh
cd /home/<username>
mkdir openmpi_after_compile
cd "/path/to/openmpi-source"
./configure --prefix=/home/<username>/openmpi_after_compile
make install
```

- Add the following to `~/.bashrc`:

```sh
# openMPI setup
export MPI_HOME=/home/<username>/openmpi_after_compile
export PATH=$PATH:$MPI_HOME/bin
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$MPI_HOME/lib
```

### 4. Install Parallel Amber

- Compile from the terminal:

```sh
cd $AMBERHOME
make clean
./configure -mpi gnu
make install
```

- Add the following to `~/.bashrc`:

```sh
# Amber14 setup
export AMBERHOME="/path/to/amber"
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$AMBERHOME/lib
export PATH=$PATH:$AMBERHOME/bin
export DO_PARALLEL="mpirun -np 8"
```

### 5. Run Test Suites (Optional)

- Execute in the terminal:

```sh
cd $AMBERHOME/test
make
# Test serial Amber
./test_amber_serial.sh >& test_serial.log &
# Test parallel Amber
./test_amber_clean.sh
./test_amber_parallel.sh >& test_parallel.log &

cd $AMBERHOME/AmberTools/test
# Test serial AmberTools
./test_at_serial.sh >& test_serial.log &
# Test parallel AmberTools
./test_at_parallel.sh >& test_parallel.log &
```

- Inspect the four generated `.log` files to verify the installation.
