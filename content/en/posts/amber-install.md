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

> - 2017-02-19: Created
> - 2017-05-19: Published
> - 2026-12-22: Fixed `tar` flags and `DO_PARALLEL` typo; added compiler dependencies, `amber.sh` sourcing, test summary check, and modern installation notes

---

## 1. Prerequisites

- GNU compilers and build tools (`gcc`, `g++`, `gfortran`, `flex`, `bison`, `patch`, `bc`)
- Amber 14 and AmberTools 14 source archives (officially distributed as `.tar.bz2`)
- OpenMPI (required for the MPI parallel build)
- Linux environment (e.g., CentOS 6/7 or Ubuntu)

---

## 2. Installation Steps

### 1. Install Compilers and System Libraries

On CentOS / RHEL:

```bash
sudo yum install -y gcc gcc-c++ gcc-gfortran flex bison patch bc bzip2 \
                    libXt-devel libXext-devel libX11-devel \
                    libICE-devel libSM-devel fftw-devel
```

> On Ubuntu / Debian: `sudo apt install -y build-essential gfortran flex bison patch bc libbz2-dev zlib1g-dev libx11-dev libxt-dev libxext-dev libfftw3-dev`.

### 2. Build Serial Amber

1. Extract both Amber 14 and AmberTools 14 into the same parent directory (both unpack into `amber14/`):

```bash
# Use -jxvf for .tar.bz2 archives, or -zxvf for .tar.gz
tar -jxvf AmberTools14.tar.bz2
tar -jxvf Amber14.tar.bz2
```

2. Set `AMBERHOME` in `~/.bashrc` and reload:

```bash
# Amber 14 setup
export AMBERHOME="/path/to/amber14"
```

```bash
source ~/.bashrc
```

3. Configure and compile:

```bash
cd "$AMBERHOME"
./configure gnu
source "$AMBERHOME/amber.sh"
make -j4 install
```

> Adding `source "$AMBERHOME/amber.sh"` to `~/.bashrc` automatically configures `PATH`, `LD_LIBRARY_PATH`, and `PYTHONPATH`.

### 3. Build OpenMPI

If a compatible OpenMPI built with the same `gfortran` is not already installed, compile OpenMPI into a user directory:

```bash
tar -zxvf openmpi-x.y.z.tar.gz
mkdir -p "/home/<username>/openmpi_after_compile"
cd openmpi-x.y.z
./configure --prefix="/home/<username>/openmpi_after_compile"
make -j4
make install
```

Add OpenMPI to `~/.bashrc` and <mark>reload immediately</mark> so `./configure -mpi` can locate `mpif90` and `mpicc`:

```bash
# OpenMPI setup
export MPI_HOME="/home/<username>/openmpi_after_compile"
export PATH="$MPI_HOME/bin:$PATH"
export LD_LIBRARY_PATH="${LD_LIBRARY_PATH:+$LD_LIBRARY_PATH:}$MPI_HOME/lib"
```

```bash
source ~/.bashrc
which mpirun mpif90   # Confirm both point to $MPI_HOME/bin/
```

### 4. Build Parallel Amber (MPI)

Clean previous object files and rebuild with `-mpi`:

```bash
cd "$AMBERHOME"
make clean
./configure -mpi gnu
source "$AMBERHOME/amber.sh"
make -j4 install
```

Finalize `~/.bashrc` (note the exact variable name **`DO_PARALLEL`**):

```bash
# Amber 14 setup
export AMBERHOME="/path/to/amber14"
source "$AMBERHOME/amber.sh"
export DO_PARALLEL="mpirun -np 4"   # Keep within physical cores; some tests require 2 or 4 ranks
```

```bash
source ~/.bashrc
```

### 5. Run the Test Suite (Optional but Recommended)

```bash
cd "$AMBERHOME"

# Serial tests (Amber + AmberTools)
make test > test_serial.log 2>&1

# Parallel tests (requires DO_PARALLEL)
make test.parallel > test_parallel.log 2>&1
```

Inspect the test summary:

```bash
grep -E "passed|FAILED|Program error" test_serial.log test_parallel.log
```

> Occasional tiny numerical differences (`possible FAILURE`) are usually harmless—check the `.dif` files under `logs/`. Widespread `Program error` entries usually indicate a library path or MPI mismatch.

---

## 3. Additional Notes

- **GPU build (CUDA)**: On systems with NVIDIA GPUs and CUDA Toolkit, you can additionally build `pmemd.cuda` via `./configure -cuda gnu && make install` (and multi-GPU `pmemd.cuda.MPI` with `-cuda -mpi`).
- **Modern AmberTools**: If you only need modern AmberTools utilities (`antechamber`, `tleap`, `cpptraj`, `parmed`), installing `conda-forge::ambertools` via Conda / Pixi is much simpler than compiling from source.
