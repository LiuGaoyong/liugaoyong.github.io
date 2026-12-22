---
title: "Gaussian FAQ Index"
date: 2018-01-01T19:16:16+08:00
draft: false
slug: "gaussian-faq-index"
categories:
  - "Chemistry"
  - "Quantum Chemistry"
tags:
  - "Computational Chemistry"
  - "Gaussian"
  - "FAQ"
---

Curated index of Gaussian installation guides, tutorials, parsing commands, and troubleshooting notes migrated from the legacy `Gaussian-FAQ` repository (reference: [Keinsci Computational Chemistry Forum thread](http://bbs.keinsci.com/thread-4829-1-1.html)).

## Gaussian Articles on This Blog

| No. | Article | Topic |
| :---: | :--- | :--- |
| 0 | [Installing Gaussian 09 on Linux](/en/posts/gaussian-09-install/) | Installation |
| 1 | [Installing GaussView 5 on Linux](/en/posts/gaussview-install/) | Visualization |
| 2 | [Your First Gaussian Calculation](/en/posts/gaussian-0/) | Getting Started |
| 3 | [Interpreting Single-Point Energy (SPE) Results](/en/posts/gaussian-1-spe/) | Getting Started |
| 4 | [Useful Scripts and Commands for Gaussian](/en/posts/gaussian-useful-scripts-and-commands/) | Output Parsing |
| 5 | [Troubleshooting Gaussian L502 Error (SCF Convergence Failure)](/en/posts/gaussian-l502-error/) | Troubleshooting |

---

## Quick Reference: Common Gaussian Error Links

When Gaussian terminates abnormally, the end of the log displays `Error termination via Lnk1e in .../lXXX.exe`. The link number points directly to the failing stage:

| Link | Stage | Typical Causes & Fixes |
| :--- | :--- | :--- |
| `l101` | Input parsing | Missing trailing blank line, charge/multiplicity parity mismatch, or malformed coordinates |
| `l103` / `l9999` | Geometry optimization | Optimization exceeded max steps; inspect geometry, increase `opt=(maxcycles=N)`, or add `opt=calcfc` |
| `l202` | Coordinates & symmetry | Overlapping atoms (`Small interatomic distances encountered`) or near-linear redundant internal coordinates; inspect structure or try `opt=cartesian` / `nosymm` |
| `l301` | Basis set & ECP setup | Basis set does not cover one of the elements (e.g., `6-31G*` on heavy metals); switch to `def2-SVP`/`def2-TZVP` or `GenECP` |
| `l502` | SCF solver | SCF failed to converge; see [Troubleshooting Gaussian L502 Error](/en/posts/gaussian-l502-error/) |
| `l716` / `l1002` | Frequencies & CPHF | Insufficient memory (`%mem`) or scratch disk space (`GAUSS_SCRDIR`); increase `%mem` and clean stale scratch files |
