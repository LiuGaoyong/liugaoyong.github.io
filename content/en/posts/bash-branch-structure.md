---
title: "Bash Scripting: Conditional Branching"
date: 2018-04-15T17:16:26+08:00
draft: false
slug: "bash-branch-structure"
categories:
  - "Linux Ops"
  - "Bash Scripting"
tags:
  - "Linux"
  - "Shell"
  - "bash"
  - "Branch_Structure"
---

**Changelog**

> - 2018-04-14: Created
> - 2018-04-15: Added string comparison tests
> - 2026-12-22: Fixed string test table descriptions (`!=`, `-n`, `-z`, `>`), arithmetic syntax, and pipeline `$?` bug in Exercise 2; completed Exercise 7 and added `case` branching and logical operators

---

### 1. Conditional Tests in Bash

#### 1. Integer Comparisons (Binary Operators)

| Operator | Math Symbol | Meaning |
| :--- | :---: | :--- |
| `-eq` | `=` | Equal to |
| `-ne` | `≠` | Not equal to |
| `-gt` | `>` | Greater than |
| `-ge` | `≥` | Greater than or equal to |
| `-lt` | `<` | Less than |
| `-le` | `≤` | Less than or equal to |

#### 2. String Comparisons (Binary & Unary)

| Operator | Meaning |
| :--- | :--- |
| `=` / `==` | Strings are **equal** (prefer `=` in POSIX `[ ]`; both work in `[[ ]]`) |
| `!=` | Strings are **not equal** |
| `<` | Lexicographically less than (escape as `\<` in `[ ]`; bare `<` in `[[ ]]`) |
| `>` | Lexicographically greater than (escape as `\>` in `[ ]`; bare `>` in `[[ ]]`) |
| `-n "$STR"` | String is **non-empty** (length > 0) |
| `-z "$STR"` | String is **empty** (length = 0) |

> <mark>Best practice</mark>: Always double-quote variables inside `[ ... ]` (e.g., `[ -n "$STR" ]`) to prevent word-splitting or syntax errors when a variable is empty.

#### 3. File Tests (Unary Operators)

| Operator | Meaning |
| :--- | :--- |
| `-e "$FILE"` | Path exists |
| `-f "$FILE"` | Exists and is a regular file |
| `-d "$FILE"` | Exists and is a directory |
| `-L "$FILE"` | Is a symbolic link |
| `-r "$FILE"` | Readable |
| `-w "$FILE"` | Writable |
| `-x "$FILE"` | Executable |
| `-s "$FILE"` | Exists and is non-empty (size > 0) |

#### 4. Test Syntax & Logical Operators

```bash
[ expression ]       # Equivalent to `test`; spaces inside brackets are mandatory
[[ expression ]]     # Bash extended test: supports &&, ||, regex =~, safer quoting
test expression      # Shell built-in

# Combining conditions with && (AND), || (OR), ! (NOT)
if [[ -f "$file" && -r "$file" ]]; then
  echo "Readable regular file"
fi
```

#### 5. Integer Arithmetic

```bash
C=$(( A + B ))        # Recommended: POSIX standard and fast
let C=A+B             # Bash arithmetic built-in
C=$(expr "$A" + "$B") # Legacy external command: spaces around operators required; escape \*
# Note: $[ A + B ] is deprecated and should not be used in new scripts
```

---

### 2. Branching Statements

#### 1. `if` / `elif` / `else`

```bash
# Single branch
if condition; then
  expression1
fi

# Two branches
if condition; then
  expression1
else
  expression2
fi

# Multi-branch
if condition1; then
  expression1
elif condition2; then
  expression2
else
  expression3
fi
```

#### 2. `case` Pattern Matching

When matching one variable against multiple discrete values or glob patterns, `case` is cleaner than chained `elif` blocks:

```bash
case "$1" in
  start)
    echo "Starting service..."
    ;;
  stop)
    echo "Stopping service..."
    ;;
  restart|reload)
    echo "Reloading service..."
    ;;
  *)
    echo "Usage: $0 {start|stop|restart|reload}"
    exit 1
    ;;
esac
```

---

### 3. Practice Exercises

#### 1. Given a username, print whether the user is an administrator (UID 0) or a regular user

```bash
#!/bin/bash
# Author: LiuGaoyong
# Date:   2018-04-15

USER_UID=$(id -u "$1")  # $1 is the first positional argument ($2, $3, ...)

if [ "$USER_UID" -eq 0 ]; then
  echo "This is an administrator."
else
  echo "This is a regular user."
fi
```

#### 2. Check whether any users on the system have `bash` as their default shell and display the count

> <mark>Bug note</mark>: Checking `$?` after `grep ... | wc -l` is always true because `$?` captures the exit code of `wc -l` (always `0`), even when zero lines matched! Compare the count directly or use `grep -c`.

```bash
#!/bin/bash
# Author: LiuGaoyong
# Date:   2018-04-15

BASH_USER_NUMBER=$(grep -c 'bash$' /etc/passwd)
if [ "$BASH_USER_NUMBER" -gt 0 ]; then
  echo "There are $BASH_USER_NUMBER user(s) whose default shell is bash."
else
  echo "There aren't any users whose default shell is bash."
fi

# Command output vs. exit status:
#   1. A=$(ls)    # captures standard output
#   2. ls; A=$?   # captures exit status (0 = success, non-zero = failure)
```

#### 3. Check whether a file contains blank lines and display the count

```bash
#!/bin/bash
# Author: LiuGaoyong
# Date:   2018-04-15

BLANK_LINE_NUMBER=$(grep -c '^$' "$1")
if [ "$BLANK_LINE_NUMBER" -ne 0 ]; then
  echo "There are $BLANK_LINE_NUMBER blank line(s)."
else
  echo "There aren't any blank lines."
fi
```

#### 4. Check whether a user's UID equals their GID

```bash
#!/bin/bash
# Author: LiuGaoyong
# Date:   2018-04-15

USER_UID=$(id -u "$1")
GROUP_ID=$(id -g "$1")
if [ "$USER_UID" -eq "$GROUP_ID" ]; then
  echo "good guy"
else
  echo "bad guy"
fi
```

#### 5. Same check using `/etc/passwd` without calling `id`

```bash
#!/bin/bash
# Author: LiuGaoyong
# Date:   2018-04-15

USER_UID=$(grep "^$1:" /etc/passwd | cut -d: -f3)
GROUP_ID=$(grep "^$1:" /etc/passwd | cut -d: -f4)
if [ "$USER_UID" -eq "$GROUP_ID" ]; then
  echo "good guy"
else
  echo "bad guy"
fi

# cut options:
#   -d : field delimiter
#   -f : 1-based field index
```

#### 6. Identify whether a path is a regular file, directory, or other/missing

```bash
#!/bin/bash
# Author: LiuGaoyong
# Date:   2018-04-15

if [ ! -e "$1" ]; then
  echo "$1 does not exist."
elif [ -f "$1" ]; then
  echo "$1 is a regular file."
elif [ -d "$1" ]; then
  echo "$1 is a directory."
else
  echo "$1 is another file type."
fi
```

#### 7. Check whether a username matches the user's primary group name

```bash
#!/bin/bash
# Author: LiuGaoyong
# Date:   2018-04-15

USER_NAME="$1"
PRIMARY_GROUP=$(id -gn "$USER_NAME")

if [ "$USER_NAME" = "$PRIMARY_GROUP" ]; then
  echo "Username '$USER_NAME' matches its primary group '$PRIMARY_GROUP'."
else
  echo "Username '$USER_NAME' differs from its primary group '$PRIMARY_GROUP'."
fi
```
