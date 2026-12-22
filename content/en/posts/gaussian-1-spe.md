---
title: "Interpreting Single-Point Energy (SPE) Results"
date: 2018-02-12T11:09:19+08:00
draft: true
slug: "gaussian-1-spe"
categories:
  - "Chemistry"
  - "Quantum Chemistry"
  - "Single-Point Energy"
tags:
  - "Computational Chemistry"
  - "Gaussian"
---

**Changelog**

> 2018-02-12: Created

---

> In the [previous tutorial](/en/posts/gaussian-0/), we ran a water molecule calculation with the following input file: ![](http://p7b7this6.bkt.clouddn.com/18-6-3/82020918.jpg)
> That input computes the single-point energy (SPE; the `SP` keyword is the default and can be omitted). What information and analyses can we extract from a single-point energy calculation?

### System Energy

> Energy plays a central role in the microscopic world. The energy obtained from the SPE calculation is shown below:
![](http://p7b7this6.bkt.clouddn.com/18-6-3/84397485.jpg)
> Thus, the energy of the water molecule is `E(RB3LYP, water) = -76.4080189877 a.u.`
>
> Why is the energy negative?
> Consider Mount Everest: its height is 8,844 m (see [Wikipedia](https://en.wikipedia.org/wiki/Mount_Everest)) relative to sea level (0 m). If we instead defined the summit of Mount Everest as 0 m, we would be living around -8,800 m—effectively "underground".
> Absolute elevation depends on the chosen zero reference; only **relative differences** carry physical meaning.
> Similarly, electronic energies become meaningful in comparison with other states or molecules. For instance, benzene has `E(RB3LYP, benzene) = -232.248028177 a.u.` (gas-phase calculation).
![](http://p7b7this6.bkt.clouddn.com/18-6-3/89646817.jpg)
