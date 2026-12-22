---
title: "Bash Scripting: Loop Structures"
date: 2018-04-21T10:00:56+08:00
draft: false
slug: "bash-loop-structure"
categories:
  - "Linux Ops"
  - "Bash Scripting"
tags:
  - "Linux"
  - "Shell"
  - "bash"
  - "Loop_Structure"
---

**Changelog**

> - 2018-04-21: Created
> - 2026-12-22: Fixed Exercise 1 to actually compute and print the sum; added C-style `for`, `while` (including safe line-by-line file reading), `until`, and `break` / `continue`

---

### 1. Loop Constructs in Bash

#### 1. List `for` Loop

```bash
for item in 1 2 3 4 5; do
    echo "$item"
done
# Notes:
#   - Lists can come from brace expansion ({1..100}, {1..100..2}), globs (*.log), or $(seq 1 2 100)
#   - The semicolon `;` can be omitted if `do` is placed on the next line
```

#### 2. C-Style `for` Loop

Convenient for numeric counters with explicit bounds and step sizes:

```bash
for (( i = 1; i <= 10; i++ )); do
    echo "Step $i"
done
```

#### 3. `while` Loop & Safe Line-by-Line File Reading

Repeats while a condition is **true**. Pairing `while` with `IFS= read -r` is the standard safe idiom for reading files line by line without stripping spaces or interpreting backslashes:

```bash
# Counter loop
count=1
while [ "$count" -le 5 ]; do
    echo "count = $count"
    (( count++ ))
done

# Safe line-by-line file reading
while IFS= read -r line; do
    echo "Line: $line"
done < input.txt
```

#### 4. `until` Loop

Repeats while a condition is **false**, exiting as soon as it becomes **true** (useful for polling):

```bash
until [ -f /tmp/job.done ]; do
    echo "Waiting for job to finish..."
    sleep 5
done
```

#### 5. Loop Control: `break` & `continue`

- `continue`: skips the rest of the current iteration and moves to the next;
- `break`: exits the enclosing loop immediately (`break 2` exits two nested loops).

---

### 2. Practice Exercises

#### 1. Compute the sum of all positive integers up to 100 divisible by 3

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
echo "Sum of integers from 1 to 100 divisible by 3: $SUM"   # Result: 1683

# Two common ways to generate integer sequences:
#   1. Brace expansion: {1..100} or stepped {3..100..3}
#   2. seq: seq [FIRST [INCREMENT]] LAST, e.g. seq 3 3 100
```

#### 2. Compute and display the sum of all odd numbers and all even numbers from 1 to 100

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
echo "Sum of odd numbers (1-100): $SUM_ODD; sum of even numbers: $SUM_EVEN"   # 2500 and 2550
```
