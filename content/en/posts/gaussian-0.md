---
title: "Your First Gaussian Calculation"
date: 2018-02-08T11:09:19+08:00
draft: false
slug: "gaussian-0"
categories:
  - "Chemistry"
  - "Quantum Chemistry"
  - "Gaussian Basics"
tags:
  - "Computational Chemistry"
  - "Gaussian"
---

**Changelog**

> - 2018-02-08: Created
> - 2026-12-22: Fixed command typo (`go9` -> `g09`) and input-section blank-line notes; added copyable `water.gjf` example, keyword guidance, and output verification

---

### 1. Gaussian Input File (`water.gjf`)

You can build an input file with GaussView or write a `.gjf` / `.com` file directly in any text editor:

![](http://p7b7this6.bkt.clouddn.com/18-6-3/39730769.jpg)

A minimal, runnable `water.gjf` at `B3LYP/6-31G(d)`:

```text
%nprocshared=4
%mem=2GB
%chk=water.chk
#p B3LYP/6-31G(d)

Water single-point energy calculation

0 1
O    0.00000000    0.00000000    0.11730000
H    0.00000000    0.75720000   -0.46920000
H    0.00000000   -0.75720000   -0.46920000

```

---

### 2. Anatomy of a Gaussian Input File

A Gaussian input file consists of ordered blocks separated by **single blank lines** (see the [Gaussian Input Documentation](https://gaussian.com/input/)):

![](http://p7b7this6.bkt.clouddn.com/18-6-3/66392621.jpg)

1. **Link 0 commands (starting with `%`)**: Resource and file settings such as `%nprocshared=4` (CPU cores), `%mem=2GB` (memory), and `%chk=water.chk` (checkpoint file storing wavefunctions and geometry).
2. **Route section (starting with `#`)**: Job type, method, and basis set, e.g., `#p B3LYP/6-31G(d)` (`#p` enables verbose output; single-point energy `SP` is the default—add `opt freq` for geometry optimization and vibrational frequencies). Follow with a **blank line**.
3. **Title section**: Short human-readable description (cannot be empty or contain blank lines; ignored by the solver). Follow with a **blank line**.
4. **Molecule specification**:
   - First line: **charge and spin multiplicity** (`0 1` for neutral singlet water, where multiplicity is `2S + 1`: `1` for closed-shell singlet, `2` for a doublet radical);
   - Subsequent lines: molecular geometry in Cartesian coordinates (`X Y Z`, in Å) or Z-matrix internal coordinates.
5. **Optional sections**: Extra input blocks (e.g., `Gen` basis definitions or `ModRedundant` constraints), separated by blank lines.

> <mark>Common beginner pitfall</mark>: Always leave **at least 1–2 trailing blank lines** at the end of the `.gjf` file; omitting them triggers an `L101` unexpected end-of-file error.

---

### 3. Model Chemistries

![](http://p7b7this6.bkt.clouddn.com/18-6-3/23060002.jpg)

The core philosophy of Model Chemistry is choosing a **method + basis set** that balances **chemical accuracy for the system size and electronic structure** against **available computational resources**.

![](http://p7b7this6.bkt.clouddn.com/18-6-3/92851808.jpg)

- **Quick tests / tutorials**: `HF/3-21G`, `B3LYP/6-31G(d)`
- **Routine organic optimizations & frequencies**: `B3LYP-D3(BJ)/6-31G(d,p)`, `M06-2X/6-31G(d,p)`, `ωB97XD/def2-SVP`
- **High-accuracy single-point energies**: `M06-2X/def2-TZVP`, `ωB97XD/def2-TZVP` (include diffuse functions such as `6-311+G(d,p)` or `ma-def2-TZVP` for anions and hydrogen-bonded complexes)

---

### 4. Running Gaussian

- **Linux terminal** (note the zero in **`g09`**, or `g16` for Gaussian 16):

```bash
g09 < water.gjf > water.log 2>&1
# Background execution:
nohup g09 < water.gjf > water.log 2>&1 &
```

- **Windows GUI (Gaussian 09W)**: Open the `.gjf` file and click Run, as shown below:

![](http://p7b7this6.bkt.clouddn.com/18-6-3/75662299.jpg)

---

### 5. Inspecting Output (`water.out` / `water.log`)

Check the tail of the log file; **`Normal termination`** confirms the run succeeded (if you encounter `Error termination`, see the [Gaussian FAQ Index](/en/posts/gaussian-faq-index/)):

```bash
tail -n 3 water.log
```

![](http://p7b7this6.bkt.clouddn.com/18-6-3/37747855.jpg)

For quick shell commands to parse energies, coordinates, orbitals, and charges, see [Useful Scripts and Commands for Gaussian](/en/posts/gaussian-useful-scripts-and-commands/).

---

### Closing Thoughts

As illustrated below, computational tools extend our numerical reach, yet **abstracting real chemical problems into sound theoretical models** and **critically interpreting computed outputs** still depend on human scientific judgment.

Even as AI and machine learning rapidly advance in chemistry, a solid grasp of quantum chemistry remains essential for choosing valid models and verifying physical reliability.

![](http://p7b7this6.bkt.clouddn.com/18-6-3/84152400.jpg)
