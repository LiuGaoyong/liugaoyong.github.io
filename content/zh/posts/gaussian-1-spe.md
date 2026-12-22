---
title: "单点能(SPE)计算的结果"
date: 2018-02-12T11:09:19+08:00
draft: false
slug: "gaussian-1-spe"
math: true
categories:
  - "化学"
  - "量子化学计算"
  - "单点能"
tags:
  - "Computational Chemistry"
  - "Gaussian"
---

**更新日志**

> - 2018-02-12：创建
> - 2026-12-22：修正不同化学式分子总电子能直接比较的概念误区，补充能量单位换算、相对能量计算公式及单点能输出中的轨道、电荷与偶极矩信息

---

在[上一节](/posts/gaussian-0/)中，我们运行了水分子的单点能（Single-Point Energy，简称 SPE；Gaussian 默认任务即为 `SP`，关键字可省略）计算，输入文件如下：

![](http://p7b7this6.bkt.clouddn.com/18-6-3/82020918.jpg)

单点能计算会在**固定当前分子几何结构**的前提下求解电子薛定谔方程（SCF 收敛），从而给出该构型的电子能量与基态波函数性质。下面梳理单点能输出中最核心的几类信息。

---

### 一、体系总电子能量（`SCF Done`）

在输出文件中检索 `SCF Done` 即可看到该构型的总电子能量：

![](http://p7b7this6.bkt.clouddn.com/18-6-3/84397485.jpg)

对于上述水分子：`E(RB3LYP, H2O) = -76.4080189877 a.u.`（原子单位，即 **Hartree**）。

#### 1. 为什么总能量是负值？

就像海拔以海平面作为参考零点一样，量子化学中总电子能量的零点定义为**所有原子核与所有电子彼此相距无穷远、完全孤立静止时的状态**。当原子核与电子结合形成稳定分子时，体系放出大量能量，因此分子的总电子能量为负值。

#### 2. 能量比较的<mark>核心前提</mark>（常见误区纠正）

因为总电子能量本身包含所有原子内层与价层电子的束缚能，**原子数/电子数不同的分子绝对不能直接比较总电子能大小**。

- **错误示例**：水分子能量约为 `-76.41 a.u.`，苯分子（\(\text{C}_6\text{H}_6\)）约为 `-232.25 a.u.`（见下图）。`-232.25 < -76.41` **并不说明苯比水更稳定**，而仅仅是因为苯含有 42 个电子（6 个碳原子核与 6 个氢原子核），远多于水分子的 10 个电子。
- **正确比较方式**：必须在**同一理论方法与基组**下，对**原子种类与数目严格守恒**的体系计算相对能量差 \(\Delta E\)：
  - **同分异构体或构象比较**：例如顺式/反式丁烯、不同氢键构象；
  - **化学反应能或活化能**：
    $$\Delta E_{\text{rxn}} = \sum E(\text{产物}) - \sum E(\text{反应物})$$
  - **结合能 / 吸附能**：
    $$\Delta E_{\text{bind}} = E(\text{AB}) - E(\text{A}) - E(\text{B})$$

![](http://p7b7this6.bkt.clouddn.com/18-6-3/89646817.jpg)

#### 3. 常用能量单位换算

量子化学软件默认输出 **Hartree（a.u.）**，文献中常换算为化学单位：

| 换算关系 | 数值 |
| :--- | :--- |
| `1 Hartree (a.u.)` | `627.5095 kcal/mol` |
| `1 Hartree (a.u.)` | `2625.4996 kJ/mol` |
| `1 Hartree (a.u.)` | `27.211386 eV` |

---

### 二、单点能还能提取哪些物理化学性质？

除了总能量外，单点能收敛后的波函数还会直接给出多项重要电子结构信息（可用命令行快速提取，见 [Gaussian 常用脚本与命令](/posts/gaussian-useful-scripts-and-commands/)）：

1. **前线分子轨道能量（HOMO / LUMO）**：
   - 位于 `Alpha occ. eigenvalues` 的最后一个数值为最高占据分子轨道（**HOMO**）能量；
   - 位于 `Alpha virt. eigenvalues` 的第一个数值为最低未占据分子轨道（**LUMO**）能量；
   - 两者之差 \(\Delta E_{\text{gap}} = E_{\text{LUMO}} - E_{\text{HOMO}}\) 常用于定性评估分子的化学稳定性与电子激发特性。
2. **原子电荷分布（Population Analysis）**：
   - 默认输出 Mulliken 电荷（`Mulliken charges:`），反映分子内电子云偏向（如水分子中 O 带负电、H 带正电）；
   - 注意 Mulliken 电荷对基组较敏感（尤其含弥散函数时），发表级分析建议改用 `pop=nbo`（NBO 电荷）、`pop=hirshfeld` 或 `pop=chelpg`（ESP 电荷）。
3. **偶极矩与四极矩（Dipole & Quadrupole Moments）**：
   - 位于 `Dipole moment (field-independent basis, Debye):`，其中 `Tot` 为总偶极矩大小（单位 Debye），可用于衡量分子极性。
4. **进一步波函数分析**：
   - 若输入文件中设置了 `%chk=water.chk`，可通过 `formchk water.chk water.fchk` 转换为格式化检查点文件，再导入 GaussView 或 Multiwfn 绘制分子轨道、电子密度与静电势（ESP）等值面图。
