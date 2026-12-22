---
title: "第一次Gaussian计算"
date: 2018-02-08T11:09:19+08:00
draft: false
slug: "gaussian-0"
categories:
  - "化学"
  - "量子化学计算"
  - "Gaussian 入门"
tags:
  - "Computational Chemistry"
  - "Gaussian"
aliases:
  - "/gaussian-0/"
---

**更新日志**

> - 2018-02-08：创建
> - 2026-12-22：修正执行命令 `go9` → `g09` 与输入文件空行结构说明，补充完整可复制的 `water.gjf` 示例、关键参数解释与结果核验命令

---

### 一、Gaussian 输入文件（`water.gjf`）

可使用 GaussView 建模生成，或直接用文本编辑器编写 `.gjf` / `.com` 输入文件（参考 [GaussView 使用教程](https://www.baidu.com/s?wd=GaussView%20%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B)）：

![](http://p7b7this6.bkt.clouddn.com/18-6-3/39730769.jpg)

一个标准、可直接运行的 `water.gjf` 文本示例如下（计算方法 `B3LYP/6-31G*`）：

```text
%nprocshared=4
%mem=2GB
%chk=water.chk
#p B3LYP/6-31G(d)

Water single-point energy calculation

0 1
O    0.00000000    0.00000000    0.11730000
H    0.00000000    0.75720000   -0.46920000
H    0.00000000   -0.75720000   -0.46920000

```

---

### 二、输入文件结构剖析

Gaussian 输入文件按顺序由以下几个区块组成，区块之间通过**单个空行**分隔（详见 [Gaussian 官方文档](https://gaussian.com/input/)）：

![](http://p7b7this6.bkt.clouddn.com/18-6-3/66392621.jpg)

1. **Link 0 指令区（以 `%` 开头）**：指定硬件资源与检查点文件，如 `%nprocshared=4`（CPU 核数）、`%mem=2GB`（内存）、`%chk=water.chk`（保存波函数与几何信息的 checkpoint 文件）。
2. **命令行 / 路由区（Route section，以 `#` 开头）**：指定计算任务、理论方法与基组，例如 `#p B3LYP/6-31G(d)`（`#p` 输出较详细信息；默认任务为单点能 `SP`，若需结构优化与频率分析可加 `opt freq`）。路由区结束后**空一行**。
3. **标题区（Title section）**：对当前计算体系的简要文字说明（不可留空、不可含空行，不参与实际计算）。结束后**空一行**。
4. **分子定义区（Molecule specification）**：
   - 首行为**电荷与自旋多重度**（`charge multiplicity`，例如中性闭壳层水分子为 `0 1`，自旋多重度为 `2S + 1`，闭壳层单重态为 `1`、单电子自由基二重态为 `2`）；
   - 其后为分子坐标（常用笛卡尔坐标 `X Y Z`，单位 Å，也可用 Z-matrix 内坐标）。
5. **附加信息区（可选）**：如 `Gen` 自定义基组、`ModRedundant` 冻结坐标等，与坐标区之间同样以空行分隔。

> <mark>新手最常见报错提示</mark>：输入文件末尾**必须保留至少 1–2 个空行**，否则 Gaussian 读取坐标或附加区时会因遇到文件尾（EOF）直接报 `L101` 错误终止。

---

### 三、计算模型（Model Chemistries）

![](http://p7b7this6.bkt.clouddn.com/18-6-3/23060002.jpg)

Gaussian 的核心理念（Model Chemistry）是：**理论方法与基组的组合**既要匹配**分子体系的大小与电子结构特征**（例如是否含弱相互作用、过渡金属或阴离子），也要权衡**可用计算资源与时间成本**。

常见理论方法与基组层级示意如下：

![](http://p7b7this6.bkt.clouddn.com/18-6-3/92851808.jpg)

- **快速预优化 / 教学示例**：`HF/3-21G`、`B3LYP/6-31G(d)`
- **常规有机小分子优化与频率**：`B3LYP-D3(BJ)/6-31G(d,p)`、`M06-2X/6-31G(d,p)`、`ωB97XD/def2-SVP`
- **高精度单点能**：`M06-2X/def2-TZVP`、`ωB97XD/def2-TZVP`、`DLPNO-CCSD(T)` 等（带阴离子或氢键体系建议加弥散函数，如 `6-311+G(d,p)` 或 `ma-def2-TZVP`）

---

### 四、执行计算

- **Linux 终端运行**（注意命令是数字 `0` 组成的 **`g09`**，或新版 `g16`，后台运行可配合 `nohup ... &`）：

```bash
g09 < water.gjf > water.log 2>&1
# 后台提交示例：
nohup g09 < water.gjf > water.log 2>&1 &
```

- **Windows 图形界面（Gaussian 09W）**：通过 GUI 打开 `.gjf` 并点击运行，如下图所示：

![](http://p7b7this6.bkt.clouddn.com/18-6-3/75662299.jpg)

---

### 五、检查输出文件（`water.out` / `water.log`）

计算完成后，使用文本编辑器或 `tail` 查看输出文件末尾；出现 **`Normal termination`** 即表示程序正常结束（若出现 `Error termination`，可查阅 [Gaussian L502 等排错索引](/posts/gaussian-faq-index/)）：

```bash
tail -n 3 water.log
```

![](http://p7b7this6.bkt.clouddn.com/18-6-3/37747855.jpg)

进一步提取能量、坐标与轨道等常用命令见 [Gaussian 常用的脚本与命令](/posts/gaussian-useful-scripts-and-commands/)。

---

### 尾语

从下图可以看出：

计算机程序可以弥补人类数值计算能力的不足，但**对现实化学问题的抽象建模**以及**对计算输出的物理解读与分析**，仍然离不开研究者的科学判断（这也是计算软件不会替代化学家本身的原因）。

近年来人工智能与机器学习在化学领域的应用发展迅猛，但扎实的量子化学基础依然是正确设置模型与辨别计算结果可靠性的前提。

![](http://p7b7this6.bkt.clouddn.com/18-6-3/84152400.jpg)
