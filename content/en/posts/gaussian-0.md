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

> 2018-02-08: Created

---

### Gaussian Input File (`water.gjf`)

> See [GaussView tutorials](https://www.baidu.com/s?wd=GaussView%20%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B&rsv_spt=1&rsv_iqid=0xa91889190003e46e&issp=1&f=8&rsv_bp=0&rsv_idx=2&ie=utf-8&tn=sitehao123&rsv_enter=1&rsv_n=2&rsv_sug3=1)
![](http://p7b7this6.bkt.clouddn.com/18-6-3/39730769.jpg)

### Anatomy of an Input File

> As shown above, blank lines separate the four main sections:
> - **Section 1 (Link 0 & Route section)**: See the [Gaussian 09 user manual](https://www.baidu.com/s?wd=g09%20%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E%E4%B9%A6&rsv_spt=1&rsv_iqid=0xce519ed00005c3d7&issp=1&f=8&rsv_bp=1&rsv_idx=2&ie=utf-8&rqlang=cn&tn=sitehao123&rsv_enter=0&oq=g09%2520%25E4%25BD%25BF%25E7%2594%25A8%25E8%25AF%25B4%25E6%2598%258E%25E4%25B9%25A6&rsv_t=b5f7Sm7aKLp818iBSOkNaOHkUav6%2BKuVRyRjEvgG2xQUNzgF8chxoeDJrvjkNO2WUw&rsv_pq=eafaf8810004c4d3).
![](http://p7b7this6.bkt.clouddn.com/18-6-3/66392621.jpg)
> - **Section 2 (Title section)**: Free-text description of the system;
> - **Section 3 (Molecule specification)**: Charge, multiplicity, and Cartesian coordinates;
> - **Section 4 (Internal coordinates / optional sections)**: Optional internal coordinates or extra directives.

### Model Chemistries

> Overview of Model Chemistries:
![](http://p7b7this6.bkt.clouddn.com/18-6-3/23060002.jpg)
> In essence, the philosophy of Gaussian is that **the choice of theoretical model** should match both **the size and nature of the molecular system** and **the available computational resources**.
>
> Common model chemistries are summarized below:
> ![](http://p7b7this6.bkt.clouddn.com/18-6-3/92851808.jpg)

### Running Gaussian

> This example uses `B3LYP/6-31G*`:
> - On Linux: `g09 < water.gjf &> water.log`
> - On Windows: see the figure below.
![](http://p7b7this6.bkt.clouddn.com/18-6-3/75662299.jpg)

### Gaussian Output (`water.out` or `water.log`)

> Open the output file in a text editor; `Normal termination` at the end confirms the job completed successfully.
![](http://p7b7this6.bkt.clouddn.com/18-6-3/37747855.jpg)

### Closing Thoughts

As illustrated below:

Computer programs compensate for the limits of human numerical computation, yet **abstracting real-world problems into models** and **analyzing and interpreting computed outputs** still require human insight—which is why computers have not replaced scientists.

Research on applying artificial intelligence to chemistry is progressing rapidly; whether we will eventually reach the ultimate goal of **asking a question and immediately obtaining the answer** remains to be seen.

![](http://p7b7this6.bkt.clouddn.com/18-6-3/84152400.jpg)
