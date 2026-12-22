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

> 2018-04-14: Created
> 2018-04-15: Added string comparison tests

---

### Conditional Tests in Bash

#### Types of Conditional Tests

##### Integer Comparisons (Binary Operators)

Operator | Math Symbol | Meaning
--- | --- | ---
`-eq` | `=` | Equal to
`-ne` | `≠` | Not equal to
`-gt` | `>` | Greater than
`-ge` | `≥` | Greater than or equal to
`-lt` | `<` | Less than
`-le` | `≤` | Less than or equal to

##### String Comparisons (Binary & Unary)

Operator | Meaning
--- | ---
`==` | Tests whether two strings are equal
`!=` | Tests whether two strings are not equal
`<` | Lexicographically less than (ASCII order)
`>` | Lexicographically greater than (ASCII order)
`-n` | Tests whether a string is non-empty
`-z` | Tests whether a string is empty

##### File Tests (Unary Operators)

Operator | Meaning
--- | --- |
`-e $FILENAME` | Exists
`-f $FILENAME` | Is a regular file
`-d $FILENAME` | Is a directory
`-r $FILENAME` | Readable
`-w $FILENAME` | Writable
`-x $FILENAME` | Executable

#### Test Expression Syntax

```sh
[ expression ]

[[ expression ]]

test expression  # test is a Bash built-in / command
```

#### Arithmetic Evaluation

```sh
let $A+$B

$[ $A+$B ]

$(( $A+$B ))

expr $A + $B    # Note: spaces are required around operators and operands
                # Use command substitution when capturing the result
```

### Branching (`if` Statements)

#### Single-Branch `if`

```sh
if condition; then
  expression1
  expression2
  ...
fi
```

#### Two-Branch `if` / `else`

```sh
if condition; then
  expression1
  ...
else
  expression2
  ...
fi
```

#### Multi-Branch `if` / `elif` / `else`

```bash
if condition1; then
  expression1
  ...
elif condition2; then
  expression2
  ...
elif condition4; then
  expression4
  ...
else
  expression5
  ...
fi
```

### Practice Exercises

#### 1. Given a username, print whether the user is an administrator (UID 0) or a regular user

```bash
#!/bin/bash
# Author: LiuGaoyong
# Date:   2018-04-15

USER_UID=$(id -u $1)  # $1 is the first positional argument ($2, $3, ...)

if [ $USER_UID -eq 0 ]; then
  echo "This is an administrator."
else
  echo "This is a regular user."
fi
```

#### 2. Check whether any users on the system have `bash` as their default shell; print the count if so

```sh
#!/bin/bash
# Author: LiuGaoyong
# Date:   2018-04-15

BASH_USER_NUMBER=$( grep "bash$" /etc/passwd | wc -l )
if [ $? -eq 0 ]; then  # $? holds the exit status of the previous command (0=True, non-zero=False)
  echo "There are $BASH_USER_NUMBER user(s) whose default shell is bash."
else
  echo "There aren't any users whose default shell is bash."
fi

# Command output != command exit status:
#   1. A=`ls`     # captures standard output
#   2. ls; A=$?   # captures exit status
```

#### 3. Given a file, check whether it contains blank lines and display the count

```sh
#!/bin/bash
# Author: LiuGaoyong
# Date:   2018-04-15

BLANK_LINE_NUMBER=$( grep "^$" $1 | wc -l )
if [ $BLANK_LINE_NUMBER -ne 0 ]; then
  echo "There are $BLANK_LINE_NUMBER blank line(s)."
else
  echo "There aren't any blank lines."
fi
```

#### 4. Check whether a user's UID equals their GID (`good guy` vs. `bad guy`)

```sh
#!/bin/bash
# Author: LiuGaoyong
# Date:   2018-04-15

USER_UID=`id -u $1`
GROUP_ID=`id -g $1`
if [ $USER_UID -eq $GROUP_ID ]; then
  echo "good guy"
else
  echo "bad guy"
fi
```

#### 5. Same check as above without using `id`

```sh
#!/bin/bash
# Author: LiuGaoyong
# Date:   2018-04-15

USER_UID=`grep "^$1:" /etc/passwd | cut -d: -f3`
GROUP_ID=`grep "^$1:" /etc/passwd | cut -d: -f4`
if [ $USER_UID -eq $GROUP_ID ]; then
  echo "good guy"
else
  echo "bad guy"
fi

# cut command: extract fields from each line
#   -d : field delimiter
#   -f : field number(s) to extract
```

#### 6. Identify whether a given path is a regular file, a directory, or unrecognized

```sh
#!/bin/bash
# Author: LiuGaoyong
# Date:   2018-04-15

if [ ! -e $1 ]; then
  echo "Cannot identify."
elif [ -f $1 ]; then
  echo "$1 is a file."
elif [ -d $1 ]; then
  echo "$1 is a directory."
else
  echo "Cannot identify."
fi
```

#### 7. Exercise to try: pass a username to a script and check whether the username matches the user's primary group name.
