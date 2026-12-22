---
title: "Troubleshooting Gaussian L502 Error (SCF Convergence Failure)"
date: 2017-12-30T12:20:31+08:00
draft: false
slug: "gaussian-l502-error"
categories:
  - "Chemistry"
  - "Quantum Chemistry"
tags:
  - "Computational Chemistry"
  - "Gaussian"
  - "FAQ"
---

**Changelog**

> - 2017-12-30: Created
> - 2026-12-22: Fixed typos (`guess=read`, `basis set`, keywords) and enriched with practical SCF convergence strategies (`xqc`/`yqc`, `fermi`, `vshift`, `int=ultrafine`, `stable=opt`)

---

## 1. How the Error Appears in Output Logs

```text
>>>>>>>>>> Convergence criterion not met.
SCF Done:  E(RB3LYP) =  -4049.96612106     A.U. after  129 cycles
NFock=128  Conv=0.23D-04     -V/T= 2.0016
KE= 4.043428818037D+03 PE=-1.078527227163D+04 EE= 2.119393178062D+03
Convergence failure -- run terminated.
Error termination via Lnk1e in /usr/local/g09/l502.exe at Tue Feb 21 18:51:15 2017.
```

---

## 2. Why It Occurs

`Convergence criterion not met` and `Convergence failure` indicate an <mark>SCF (Self-Consistent Field) convergence failure</mark>. Common root causes include:

1. **Unphysical initial geometry** (clashing atoms, severely distorted bonds, or bad coordination geometry);
2. **Incorrect charge or spin multiplicity** (very common for transition-metal complexes and radicals);
3. **Small HOMO–LUMO gap** (metal clusters, open-shell transition metals, multireference character), causing orbital occupations to oscillate between iterations;
4. **Diffuse basis functions** (`6-31+G*`, `aug-cc-pVTZ`) combined with an insufficiently fine DFT integration grid or near-linear dependence.

---

## 3. Recommended Fixes (In Priority Order)

### 1. Inspect Geometry, Charge, and Spin Multiplicity First

Before tuning solver options, visualize the structure in GaussView to rule out overlapping atoms or broken bonding, and double-check the total charge and spin multiplicity. Fixing a bad starting structure solves far more `L502` failures than tweaking SCF flags.

### 2. Increase the Maximum SCF Cycles

Use `scf=(maxcycle=N)` (default is `128`):

```text
#p B3LYP/6-31G(d) scf=(maxcycle=256)
```

> Keep `N <= 512`. If energy and `Conv` oscillate without steady decay, adding more cycles rarely helps—switch algorithms instead.

### 3. Enable Quadratically Convergent SCF (`xqc` or `yqc`)

Plain `scf=qc` is expensive, so prefer hybrid options:

- **`scf=(maxcycle=80,xqc)`**: runs standard DIIS for up to 80 cycles and automatically falls back to `qc` if still unconverged;
- **`scf=yqc`** (often faster than `xqc`): uses steepest-descent/EDIIS pre-convergence followed by DIIS, switching to `qc` only if needed.

```text
#p B3LYP/6-311+G(d,p) scf=(maxcycle=80,xqc)
```

### 4. Tame Small-Gap Oscillations: `vshift` and `fermi`

For transition-metal complexes, clusters, or small HOMO–LUMO gap systems:

- **Level shifting**: `scf=(vshift=300)` (in milliHartree; typical range `100`–`500`) shifts virtual orbitals upward to suppress level crossing;
- **Fermi broadening**: `scf=fermi` (e.g., `scf=(fermi,maxcycle=300)`), which smears orbital occupations early in SCF and anneals to 0 K near convergence—highly effective for metallic and transition-metal systems.

### 5. Symmetry and Integration Grid Adjustments

- **Symmetry**: Add `nosymm` (or slightly perturb coordinates) when enforcing point-group symmetry prevents the wavefunction from relaxing; use `scf=symm` only when you specifically need to preserve orbital symmetry.
- **Diffuse basis sets**: In Gaussian 09, explicitly specify `int=ultrafine` (default in Gaussian 16), and consider `scf=novaracc` to turn off early integral accuracy cutoffs.

### 6. Bootstrap the Wavefunction from a Smaller Basis Set (`guess=read`)

Converge the calculation first with a smaller basis set (without diffuse functions) and save the checkpoint file (`.chk`), then restart at the target basis set using `guess=read`:

```text
%chk=mol.chk
#p B3LYP/6-31+G(d) guess=read geom=allcheck scf=xqc
```

<mark>Tip</mark>: This two-step approach is particularly effective when moving from `6-31G*` to `6-31+G*`, `cc-pVTZ` to `aug-cc-pVTZ`, or gas phase to implicit solvation (`scrf=smd`).

### 7. Open-Shell / Diradical Stability Checks

If a closed-shell restricted calculation refuses to converge or may be unstable, switch to an unrestricted functional (e.g., `UB3LYP`) with `guess=mix` (breaks α/β spatial symmetry) and run `stable=opt` to relax to a stable electronic state.
