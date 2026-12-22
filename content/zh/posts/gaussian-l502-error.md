---
title: "Gaussian L502 错误（SCF 收敛失败）排查与解决"
date: 2017-12-30T12:20:31+08:00
draft: false
slug: "gaussian-l502-error"
categories:
  - "化学"
  - "量子化学计算"
tags:
  - "Computational Chemistry"
  - "Gaussian"
  - "FAQ"
---

**更新日志**

> - 2017-12-30：创建
> - 2026-12-22：重写原机翻中文并修正 `guess=read`、`basis set` 及关键词拼写错误，补充 `scf=xqc`/`yqc`、`scf=fermi`、`scf=vshift`、`int=ultrafine` 等实用收敛策略

---

## 一、报错在输出文件中的表现

```text
>>>>>>>>>> Convergence criterion not met.
SCF Done:  E(RB3LYP) =  -4049.96612106     A.U. after  129 cycles
NFock=128  Conv=0.23D-04     -V/T= 2.0016
KE= 4.043428818037D+03 PE=-1.078527227163D+04 EE= 2.119393178062D+03
Convergence failure -- run terminated.
Error termination via Lnk1e in /usr/local/g09/l502.exe at Tue Feb 21 18:51:15 2017.
```

---

## 二、错误原因

日志中的 `Convergence criterion not met` 与 `Convergence failure` 表明 <mark>SCF（自洽场）迭代未能在限定步数内收敛</mark>。常见诱因包括：

1. **初始分子结构不合理**（原子间距过近、键长畸变或配位环境错误）；
2. **电荷或自旋多重度设置错误**（尤其在过渡金属配合物与自由基体系中）；
3. **HOMO–LUMO 能隙很小**（金属团簇、开壳层过渡金属、多参考特征体系），导致轨道占据在迭代间来回振荡；
4. **使用了含弥散函数的基组**（如 `6-31+G*`、`aug-cc-pVTZ`），积分格点精度不足或基组近线性相关。

---

## 三、排查与解决策略（按推荐优先级）

### 1. 先检查构型、电荷与自旋多重度

在调任何 SCF 关键词之前，务必先在 GaussView 中核查分子构型是否存在原子碰撞、断键或错误成键，并确认电荷与自旋多重度物理上合理。结构本身严重畸变时，强行调参数往往徒劳，**修正几何构型是最根本的办法**。

### 2. 适度增加最大 SCF 迭代步数

使用 `scf=(maxcycle=N)` 提高最大循环数（默认 `128`）：

```text
#p B3LYP/6-31G(d) scf=(maxcycle=256)
```

> 建议 `N <= 512`。若观察日志发现 `Conv` 与能量持续振荡而非单调下降，继续增大步数意义不大，应转向以下算法策略。

### 3. 启用二次收敛算法 `xqc` 或 `yqc`（最常用）

直接用 `scf=qc`（Quadratically Convergent SCF）耗时很高，推荐使用组合选项：

- **`scf=(maxcycle=80,xqc)`**：先用默认 DIIS 迭代 80 步；若仍未收敛，则自动切换至更稳健的 `qc` 算法完成收敛；
- **`scf=yqc`**（Gaussian 09/16 支持，通常比 `xqc` 更快）：先做短步数最速下降/EDIis 预收敛，再切入 DIIS，失败时自动转入 `qc`。

```text
#p B3LYP/6-311+G(d,p) scf=(maxcycle=80,xqc)
```

### 4. 处理小能隙与过渡金属振荡：`vshift` 与 `fermi`

对于过渡金属配合物、纳米团簇或小 HOMO–LUMO 能隙体系，虚轨道与占据轨道频繁交叉导致振荡时：

- **能级平移（Level Shifting）**：`scf=(vshift=300)`（单位为毫 Hartree，常见范围 `100`–`500`），人为抬高虚轨道能量以抑制振荡；
- **费米展宽（Fermi Broadening）**：`scf=fermi`（可与 `scf=(fermi,maxcycle=300)` 联用），对小能隙体系和过渡金属极为有效（Gaussian 会在接近收敛时逐步退火至 0 K）。

### 5. 调整对称性与积分格点

- **对称性干扰**：若分子接近高对称但波函数需破缺对称性，可加 `nosymm`（或轻微扰动原子坐标打破对称性）；若需要保持特定轨道对称性，可使用 `scf=symm`；
- **弥散基组与 DFT 数值精度**：使用 `+` / `aug-` 等弥散基组时，Gaussian 09 默认积分格点（`Fine`）有时精度不够，建议显式指定 `int=ultrafine`（Gaussian 16 已设为默认），必要时加 `scf=novaracc` 禁用前期积分截断加速。

### 6. 分步读取初猜波函数（`guess=read`）

先用不含弥散函数的小基组（如 `6-31G*` 或 `cc-pVTZ`）收敛并保存 `.chk` 文件，再在目标大基组任务中用 `guess=read` 读入已收敛的波函数作为初猜：

```text
%chk=mol.chk
#p B3LYP/6-31+G(d) guess=read geom=allcheck scf=xqc
```

<mark>提示</mark>：这一策略在涉及弥散基组（如 `6-31G*` → `6-31+G*`、`cc-pVTZ` → `aug-cc-pVTZ`）或从气相过渡到溶剂模型（`scrf=smd`）时非常高效。

### 7. 开壳层体系的波函数稳定性检查

若开壳层/双自由基体系用限制性方法（RDFT）难以收敛或怀疑得到不稳定解，可改用非限制性方法（如 `UB3LYP`）并搭配 `guess=mix`（破坏 α/β 空间对称性）及 `stable=opt` 自动优化至稳定波函数。
