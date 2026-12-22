---
title: "Gaussian常用的脚本&命令"
date: 2018-01-07T15:32:48+08:00
draft: false
slug: "gaussian-useful-scripts-and-commands"
categories:
  - "化学"
  - "量子化学计算"
tags:
  - "Computational Chemistry"
  - "Gaussian"
  - "Shell"
---

**更新日志**

> - 2018-01-07：创建
> - 2026-12-22：修正第 3 节标题误标（原误写为“查看轨道能量”，实为 SCF / MP2 能量提取），为全部截图补充可直接复制的现代 `grep`/`awk` 命令，并新增虚频检查、热力学量与批量巡检脚本

---

### 1. 查看计算是否正常结束

```bash
tail -n 3 01.log
```

![结果](/images/2018-01-07_for_blog/gaussian-1.png)

---

### 2. 查看最后一步标准坐标（`Standard orientation`）

图中示例分子为甲醛（4 个原子）：`Standard orientation:` 标题行后有 4 行表头 + `N` 行原子坐标 + 1 行底部分隔线，共 `N + 5` 行，因此推荐用 `-A $((N+5))` 显式指定后文行数（图中旧写法 `grep -9` 为 `-C 9` 简写）：

```bash
# 假设体系有 N=4 个原子，提取最后一步优化后的标准坐标（N+5 = 9，共输出 N+6 = 10 行）
N=4
grep -A $((N+5)) 'Standard orientation:' 01.log | tail -n $((N+6))
```

![查看标准坐标](/images/2018-01-07_for_blog/guassian-2.png)

---

### 3. 查看体系能量（SCF 能量与 MP2 能量）

```bash
# 提取 DFT / HF 的 SCF 能量（优化过程查看最后一行可加 | tail -n 1）
grep 'SCF Done' 01.log

# 提取 MP2 相关能与总能量（EUMP2）
grep 'E2' 01-1.log
```

![查看体系能量](/images/2018-01-07_for_blog/gaussian-3.png)

---

### 4. 查看分子轨道能量（HOMO / LUMO）

`Alpha occ. eigenvalues` 的最后一个数值为 **HOMO** 能量，`Alpha virt. eigenvalues` 的第一个数值为 **LUMO** 能量（单位均为 Hartree）：

```bash
# 查看占据轨道与虚轨道能量
grep 'occ\.' 01.log
grep 'virt\.' 01.log

# 快速只看最后一步的 HOMO 与 LUMO（适合优化任务）
grep 'Alpha  occ. eigenvalues' 01.log | tail -n 1 | awk '{print "HOMO (a.u.):", $NF}'
grep 'Alpha virt. eigenvalues' 01.log | head -n 1 | awk '{print "LUMO (a.u.):", $5}'
```

![查看轨道能量](/images/2018-01-07_for_blog/guassian-4.png)

---

### 5. 查看 Mulliken 电荷分布

`Mulliken charges:` 后包含 1 行列号 + `N` 行原子电荷 + 1 行总电荷，共 `N + 2` 行：

```bash
N=4
grep -A $((N+2)) 'Mulliken charges:' 01.log | tail -n $((N+3))
```

![查看 Mulliken 电荷分布](/images/2018-01-07_for_blog/guassian-5.png)

---

### 6. 查看偶极矩与四极矩

```bash
grep -A 4 'Dipole moment' 01.log | tail -n 5
```

![查看偶极矩与四极矩](/images/2018-01-07_for_blog/guassian-6.png)

---

### 7. 补充常用命令与批量巡检脚本

#### 检查频率与虚频（`freq` 计算）

```bash
# 查看所有振动频率（若有负值即为虚频；局部极小值应无虚频，过渡态应有且仅有 1 个虚频）
grep 'Frequencies --' 01.log
```

#### 提取零点能、焓与吉布斯自由能（热化学校正）

```bash
grep -E 'Zero-point correction|Thermal correction to|Sum of electronic and thermal' 01.log
```

#### 检查几何优化收敛进度

```bash
grep -E 'Maximum Force|RMS     Force|Maximum Displacement|RMS     Displacement' 01.log | tail -n 4
```

#### 一键批量巡检当前目录所有 `.log` 作业状态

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
