---
title: "Useful Scripts and Commands for Gaussian"
date: 2018-01-07T15:32:48+08:00
draft: false
slug: "gaussian-useful-scripts-and-commands"
categories:
  - "Chemistry"
  - "Quantum Chemistry"
tags:
  - "Computational Chemistry"
  - "Gaussian"
  - "Shell"
---

**Changelog**

> - 2018-01-07: Created
> - 2026-12-22: Fixed mislabeled Section 3 heading (actually SCF / MP2 energies, not orbital energies); added copyable modern `grep`/`awk` commands alongside all screenshots plus frequency, thermochemistry, and batch-check scripts

---

### 1. Check for Normal Termination

```bash
tail -n 3 01.log
```

![Normal termination check](/images/2018-01-07_for_blog/gaussian-1.png)

---

### 2. Extract Standard Orientation Coordinates

In the example below (formaldehyde, `N = 4` atoms), `Standard orientation:` is followed by 4 header lines + `N` atom lines + 1 closing rule = `N + 5` lines. Using `-A $((N+5))` explicitly is cleaner and more portable than the legacy `-C` shorthand (`grep -9`):

```bash
# Example for N=4 atoms: print the last Standard orientation block (N+6 lines total)
N=4
grep -A $((N+5)) 'Standard orientation:' 01.log | tail -n $((N+6))
```

![Standard orientation coordinates](/images/2018-01-07_for_blog/guassian-2.png)

---

### 3. Extract Total Energy (SCF & MP2)

```bash
# DFT / HF SCF energies (append `| tail -n 1` to get only the final step)
grep 'SCF Done' 01.log

# MP2 correlation energy (E2) and total MP2 energy (EUMP2)
grep 'E2' 01-1.log
```

![SCF and MP2 energies](/images/2018-01-07_for_blog/gaussian-3.png)

---

### 4. Inspect Molecular Orbital Energies (HOMO / LUMO)

The last entry on the final `Alpha occ. eigenvalues` line is the **HOMO**, and the first entry on `Alpha virt. eigenvalues` is the **LUMO** (in Hartree):

```bash
# List occupied and virtual orbital eigenvalues
grep 'occ\.' 01.log
grep 'virt\.' 01.log

# Quick HOMO / LUMO extraction
grep 'Alpha  occ. eigenvalues' 01.log | tail -n 1 | awk '{print "HOMO (a.u.):", $NF}'
grep 'Alpha virt. eigenvalues' 01.log | head -n 1 | awk '{print "LUMO (a.u.):", $5}'
```

![Orbital energies](/images/2018-01-07_for_blog/guassian-4.png)

---

### 5. Inspect Mulliken Atomic Charges

`Mulliken charges:` is followed by 1 column-index line + `N` atom lines + 1 total-charge line (`N + 2` lines after the match):

```bash
N=4
grep -A $((N+2)) 'Mulliken charges:' 01.log | tail -n $((N+3))
```

![Mulliken charges](/images/2018-01-07_for_blog/guassian-5.png)

---

### 6. Inspect Dipole and Quadrupole Moments

```bash
grep -A 4 'Dipole moment' 01.log | tail -n 5
```

![Dipole and quadrupole moments](/images/2018-01-07_for_blog/guassian-6.png)

---

### 7. Bonus Commands & Batch Status Script

#### Check Vibrational & Imaginary Frequencies (`freq` Jobs)

```bash
# Negative values indicate imaginary frequencies (0 for a minimum, exactly 1 for a transition state)
grep 'Frequencies --' 01.log
```

#### Extract Thermochemistry (ZPE, Enthalpy, Gibbs Free Energy)

```bash
grep -E 'Zero-point correction|Thermal correction to|Sum of electronic and thermal' 01.log
```

#### Check Geometry Optimization Convergence Criteria

```bash
grep -E 'Maximum Force|RMS     Force|Maximum Displacement|RMS     Displacement' 01.log | tail -n 4
```

#### Batch-Check All `.log` Files in the Current Directory

```bash
for f in *.log; do
    if tail -n 3 "$f" | grep -q 'Normal termination'; then
        status="OK"
    elif tail -n 10 "$f" | grep -q 'Error termination'; then
        status="ERROR"
    else
        status="RUNNING/INCOMPLETE"
    fi
    energy=$(grep 'SCF Done' "$f" | tail -n 1 | awk '{print $5}')
    printf "%-30s %-18s E=%s\n" "$f" "$status" "${energy:-N/A}"
done
```
