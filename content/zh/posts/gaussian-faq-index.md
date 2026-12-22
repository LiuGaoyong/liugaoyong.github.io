---
title: "Gaussian FAQ 索引"
date: 2018-01-01T19:16:16+08:00
draft: false
slug: "gaussian-faq-index"
categories:
  - "化学"
  - "量子化学计算"
tags:
  - "Computational Chemistry"
  - "Gaussian"
  - "FAQ"
---

整理原 `Gaussian-FAQ` 仓库及本站积累的 Gaussian 安装、入门、常用命令与排错笔记（参考：[计算化学公社讨论帖](http://bbs.keinsci.com/thread-4829-1-1.html)）。

## 本站 Gaussian 相关文章索引

| 编号 | 主题与文章链接 | 类别 |
| :---: | :--- | :--- |
| 0 | [Gaussian 09 基于 Linux 的安装](/posts/gaussian-09-install/) | 软件安装 |
| 1 | [GaussView 5 基于 Linux 的安装](/posts/gaussview-install/) | 可视化工具 |
| 2 | [第一次 Gaussian 计算（输入文件与执行入门）](/posts/gaussian-0/) | 入门教程 |
| 3 | [单点能（SPE）计算的结果解读](/posts/gaussian-1-spe/) | 入门教程 |
| 4 | [Gaussian 常用的脚本与命令](/posts/gaussian-useful-scripts-and-commands/) | 结果提取 |
| 5 | [Gaussian L502 错误（SCF 收敛失败）排查与解决](/posts/gaussian-l502-error/) | 常见报错 |

---

## 常见 Gaussian 报错 Link 速查

Gaussian 异常终止时，日志末尾通常会出现 `Error termination via Lnk1e in .../lXXX.exe`。根据 `lXXX` 编号可快速定位出错阶段：

| Link 编号 | 负责阶段 | 常见诱因与排查方向 |
| :--- | :--- | :--- |
| `l101` | 读取输入文件 | 文件末尾缺少空行、电荷/自旋多重度与总电子数奇偶不匹配、坐标格式错误 |
| `l103` / `l9999` | 几何优化 | 优化步数达到上限仍未收敛；检查初始构型、增大 `opt=(maxcycles=N)` 或用 `opt=calcfc` 提高 Hessian 精度 |
| `l202` | 坐标与对称性处理 | 两个原子距离过近（`Small interatomic distances encountered`）或线性角导致内坐标奇异；检查结构或尝试 `opt=cartesian` / `nosymm` |
| `l301` | 基组与赝势读取 | 指定了基组不支持的元素（如对过渡金属误用 `6-31G*`）；改用 `def2-SVP`/`def2-TZVP` 或 `GenECP` |
| `l502` | SCF 电子自洽场求解 | SCF 迭代未收敛；详见 [L502 排查与解决](/posts/gaussian-l502-error/) |
| `l716` / `l1002` | 频率与 CPHF | 内存（`%mem`）或临时磁盘空间（`GAUSS_SCRDIR`）不足；适当增大 `%mem` 并清理 `scratch` 目录 |
