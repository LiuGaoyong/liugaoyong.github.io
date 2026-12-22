---
title: "Bash脚本编程——循环结构"
date: 2018-04-21T10:00:56+08:00
draft: false
slug: "bash-loop-structure"
categories:
  - "Linux运维"
  - "Bash编程"
tags:
  - "Linux"
  - "Shell"
  - "bash"
  - "Loop_Structure"
---

**更新日志**

> - 2018-04-21：创建
> - 2026-12-22：修正例题 1 未实际累加求和的问题；补充 C 风格 `for`、`while`（含安全逐行读文件）、`until` 循环及 `break` / `continue` 控制语句

---

### 一、Bash 常见循环结构

#### 1. 列表 `for` 循环

```bash
for item in 1 2 3 4 5; do
    echo "$item"
done
# 说明：
#   - 列表可用花括号展开 {1..100}、步长 {1..100..2}、通配符 *.log 或 $(seq 1 2 100)
#   - 若 do 单独换行，for 语句末尾的分号 ; 可省略
```

#### 2. C 语言风格 `for` 循环

适合明确起止值与步长的数值迭代：

```bash
for (( i = 1; i <= 10; i++ )); do
    echo "Step $i"
done
```

#### 3. `while` 循环与安全逐行读取文件

当条件为**真**时反复执行；结合 `IFS= read -r` 是 Bash 中最安全的逐行读文件惯用法（不会破坏行首尾空格或反斜杠）：

```bash
# 条件循环
count=1
while [ "$count" -le 5 ]; do
    echo "count = $count"
    (( count++ ))
done

# 逐行读取文本文件
while IFS= read -r line; do
    echo "Line: $line"
done < input.txt
```

#### 4. `until` 循环

与 `while` 相反，条件为**假**时持续循环，直到条件变为**真**时退出（常用于等待服务或文件就绪）：

```bash
until [ -f /tmp/job.done ]; do
    echo "Waiting for job to finish..."
    sleep 5
done
```

#### 5. 循环控制：`break` 与 `continue`

- `continue`：跳过本次循环剩余语句，立即进入下一次迭代；
- `break`：立即跳出当前循环（`break 2` 可跳出两层嵌套循环）。

---

### 二、实例练习

#### 1. 计算 100 以内所有能被 3 整除的正整数之和

```bash
#!/bin/bash
# Author: LiuGaoyong
# Date:   2018-04-21

SUM=0
for I in {1..100}; do
    if (( I % 3 == 0 )); then
        (( SUM += I ))
    fi
done
echo "1-100 内所有能被 3 整除的正整数之和为：$SUM"   # 结果：1683

# 生成整数序列的两种常用方式：
#   1. 花括号展开：{1..100} 或带步长 {3..100..3}
#   2. seq 命令：seq [起始(默认1) [步长(默认1)]] 结束，如 seq 3 3 100
```

#### 2. 分别计算 100 以内所有奇数之和与所有偶数之和

```bash
#!/bin/bash
# Author: LiuGaoyong
# Date:   2018-04-21

SUM_ODD=0
SUM_EVEN=0
for I in {1..100}; do
    if (( I % 2 == 0 )); then
        (( SUM_EVEN += I ))
    else
        (( SUM_ODD += I ))
    fi
done
echo "1-100 的奇数和为 $SUM_ODD，偶数和为 $SUM_EVEN"   # 奇数和 2500，偶数和 2550
```
