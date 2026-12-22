---
title: "Interpreting Single-Point Energy (SPE) Results"
date: 2018-02-12T11:09:19+08:00
draft: false
slug: "gaussian-1-spe"
math: true
categories:
  - "Chemistry"
  - "Quantum Chemistry"
  - "Single-Point Energy"
tags:
  - "Computational Chemistry"
  - "Gaussian"
---

**Changelog**

> - 2018-02-12: Created
> - 2026-12-22: Corrected the misconception about comparing total energies across different chemical formulas; added energy unit conversions, relative-energy formulas, and key SPE electronic properties

---

In the [previous tutorial](/en/posts/gaussian-0/), we ran a single-point energy (SPE; `SP` is the default job type in Gaussian and can be omitted) calculation for a water molecule using:

![](http://p7b7this6.bkt.clouddn.com/18-6-3/82020918.jpg)

An SPE job solves the electronic Schrödinger equation (SCF) at a **fixed molecular geometry**, returning both the electronic energy and ground-state wavefunction properties.

---

### 1. Total Electronic Energy (`SCF Done`)

Searching for `SCF Done` in the output log gives the converged electronic energy:

![](http://p7b7this6.bkt.clouddn.com/18-6-3/84397485.jpg)

For this water geometry: `E(RB3LYP, H2O) = -76.4080189877 a.u.` (atomic units, i.e., **Hartree**).

#### 1. Why Is the Energy Negative?

Just as elevation uses sea level as zero, the zero of total electronic energy is defined as **all nuclei and electrons infinitely separated and at rest**. Forming a bound molecule releases substantial energy relative to separated particles, so molecular total energies are always negative.

#### 2. <mark>Core Rule</mark> for Comparing Energies (Correcting a Common Pitfall)

Because total electronic energy includes the binding energy of all core and valence electrons, **you cannot directly compare total energies of molecules with different chemical formulas (atom counts)**.

- **Invalid comparison**: Water has `E ≈ -76.41 a.u.`, while benzene (\(\text{C}_6\text{H}_6\)) has `E ≈ -232.25 a.u.` (shown below). `-232.25 < -76.41` does **not** mean benzene is more stable than water—benzene simply has 42 electrons and 12 nuclei compared to water's 10 electrons and 3 nuclei.
- **Valid comparisons**: Always compare energies computed at the **exact same level of theory and basis set** across **stoichiometrically balanced** states:
  - **Isomers or conformers** (identical atomic composition);
  - **Reaction energies or barriers**:
    $$\Delta E_{\text{rxn}} = \sum E(\text{products}) - \sum E(\text{reactants})$$
  - **Binding or adsorption energies**:
    $$\Delta E_{\text{bind}} = E(\text{AB}) - E(\text{A}) - E(\text{B})$$

![](http://p7b7this6.bkt.clouddn.com/18-6-3/89646817.jpg)

#### 3. Common Energy Unit Conversions

| Unit | Equivalent Value |
| :--- | :--- |
| `1 Hartree (a.u.)` | `627.5095 kcal/mol` |
| `1 Hartree (a.u.)` | `2625.4996 kJ/mol` |
| `1 Hartree (a.u.)` | `27.211386 eV` |

---

### 2. Other Useful Properties in an SPE Output

Beyond the total energy, the converged wavefunction provides several key electronic descriptors (see [Useful Scripts and Commands for Gaussian](/en/posts/gaussian-useful-scripts-and-commands/) for shell extraction commands):

1. **Frontier Molecular Orbitals (HOMO / LUMO)**:
   - The last value under `Alpha occ. eigenvalues` is the **HOMO** energy;
   - The first value under `Alpha virt. eigenvalues` is the **LUMO** energy;
   - The gap \(\Delta E_{\text{gap}} = E_{\text{LUMO}} - E_{\text{HOMO}}\) offers a qualitative indicator of electronic stability and excitation behavior.
2. **Atomic Charges (Population Analysis)**:
   - Gaussian prints Mulliken charges by default (`Mulliken charges:`), showing charge polarization (e.g., negative O and positive H in water);
   - Because Mulliken charges are sensitive to basis set size (especially diffuse functions), prefer `pop=nbo`, `pop=hirshfeld`, or `pop=chelpg` for publication-grade analyses.
3. **Dipole and Quadrupole Moments**:
   - Reported under `Dipole moment (field-independent basis, Debye):`, where `Tot` gives the total dipole magnitude in Debye.
4. **Wavefunction Visualization**:
   - With `%chk=water.chk`, convert the checkpoint file using `formchk water.chk water.fchk` and visualize molecular orbitals, electron density, or electrostatic potential (ESP) maps in GaussView or Multiwfn.
