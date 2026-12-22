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

> 2018-04-21: Created

---

### Loop Structures

#### `for` Loop

```sh
for I in 1 2 3 4 5 6 7 8 9; do
    exp1
    exp2
    ...
done
    # I     : loop variable
    # 1..9  : item list
    # If `do` is placed on the next line, the semicolon `;` can be omitted
```

### Practice Exercises

#### 1. Print all positive integers up to 100 that are divisible by 3

```bash
#!/bin/bash
# Author: LiuGaoyong
# Date:   2018-04-21

for I in {1..100}; do
    let REMAINDER=$I%3
    if [ $REMAINDER -eq 0 ]; then
        echo "$I is divisible by 3."
    fi
done

    # {1..100}: brace expansion for integers 1 through 100
    # seq [FIRST [INCREMENT]] LAST
    #   seq 100
    #   seq 1 100
    #   seq 1 2 100
```

#### 2. Compute and display the sum of all odd numbers and all even numbers from 1 to 100

```bash
#!/bin/bash
# Author: LiuGaoyong
# Date:   2018-04-21

let SUM_ODD=0
let SUM_EVEN=0
for I in {1..100}; do
    let REMAINDER=I%2
    if [ $REMAINDER -eq 0 ]; then
        let SUM_EVEN=$SUM_EVEN+$I
    else
        let SUM_ODD=$SUM_ODD+$I
    fi
done
echo "Sum of odd numbers (1-100): $SUM_ODD; sum of even numbers: $SUM_EVEN"
```
