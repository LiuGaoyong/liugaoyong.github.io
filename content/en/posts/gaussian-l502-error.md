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

---

### How This Error Appears in the Output File

```text
>>>>>>>>>> Convergence criterion not met.
SCF Done:  E(RB3LYP) =  -4049.96612106     A.U. after  129 cycles
NFock=128  Conv=0.23D-04     -V/T= 2.0016
KE= 4.043428818037D+03 PE=-1.078527227163D+04 EE= 2.119393178062D+03
Convergence failure -- run terminated.
Error termination via Lnk1e in /usr/local/g09/l502.exe at Tue Feb 21 18:51:15 2017.
```

---

### Why This Error Occurs

The output reports `Convergence criterion not met` and `Convergence failure`, indicating an <mark>SCF convergence failure</mark>.

---

### How to Resolve It

1. **Increase the maximum SCF cycles** using `scf=(maxcycle=n)` (the default is `128`). Keeping `n <= 512` is recommended, as adding even more cycles rarely helps.
2. **Enforce symmetry constraints** if Step 1 fails and the molecule is symmetric: try `scf=dsymm` or `scf=symm`.
3. **Disable or break symmetry**: use `scf=nosymm` or slightly perturb the molecular geometry to break symmetry (modifying the geometry is often more effective).
4. **Switch to quadratically convergent SCF (`qc` / `xqc`)**: `qc` is computationally expensive, so prefer `xqc`, e.g. `scf=(maxcycle=80,xqc)`.
   <mark>Note</mark>: `scf=(maxcycle=80,xqc)` instructs Gaussian to switch automatically to `qc` if standard SCF has not converged after 80 cycles.
5. **Converge at a lower level of theory first**: run with a smaller basis set to obtain a converged wavefunction, then read the initial guess from that checkpoint file (`guess=read`) for the larger basis set.
   <mark>Note</mark>: This is particularly effective when diffuse basis functions are involved, such as `6-31+G*` (starting from `6-31G*`) or `aug-cc-pVTZ` (starting from `cc-pVTZ`).
   *Warning*: This strategy works best for relatively small systems.
6. **Check and rebuild the initial structure**: if none of the above methods work, inspect the geometry carefully—an unphysical starting structure often prevents SCF convergence.
