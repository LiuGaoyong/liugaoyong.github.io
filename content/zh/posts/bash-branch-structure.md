---
title: "Bash脚本编程——分支结构"
date: 2018-04-15T17:16:26+08:00
draft: false
slug: "bash-branch-structure"
categories:
  - "Linux运维"
  - "Bash编程"
tags:
  - "Linux"
  - "Shell"
  - "bash"
  - "Branch_Structure"
---

**更新日志**

> - 2018-04-14：创建
> - 2018-04-15：增加字符测试
> - 2026-12-22：修正字符串测试表（`!=`、`-n`、`-z`、`>` 含义错误）、算术表达式写法及例题 2 管道 `$?` 逻辑 Bug；补全例题 7 脚本，并补充逻辑组合运算符与 `case` 多分支语句

---

### 一、Bash 条件测试

#### 1. 整数测试（双目操作符）

| 符号 | 数学符号 | 含义 |
| :--- | :---: | :--- |
| `-eq` | `=` | 相等（equal） |
| `-ne` | `≠` | 不等（not equal） |
| `-gt` | `>` | 大于（greater than） |
| `-ge` | `≥` | 大于等于（greater or equal） |
| `-lt` | `<` | 小于（less than） |
| `-le` | `≤` | 小于等于（less or equal） |

#### 2. 字符串测试（双目 / 单目）

| 符号 | 含义 |
| :--- | :--- |
| `=` / `==` | 判断两个字符串是否**相等**（POSIX `[ ]` 推荐用 `=`，`[[ ]]` 两者皆可） |
| `!=` | 判断两个字符串是否**不相等** |
| `<` | 按 ASCII 字典序小于（在 `[ ]` 中需转义为 `\<`，在 `[[ ]]` 中直接写 `<`） |
| `>` | 按 ASCII 字典序大于（在 `[ ]` 中需转义为 `\>`，在 `[[ ]]` 中直接写 `>`） |
| `-n "$STR"` | 判断字符串是否**非空**（长度 > 0） |
| `-z "$STR"` | 判断字符串是否**为空**（长度 = 0） |

> <mark>最佳实践</mark>：在 `[ ... ]` 中使用变量务必加双引号（如 `[ -n "$STR" ]`），否则当变量为空或含空格时会触发语法报错。

#### 3. 文件测试（单目操作符）

| 符号 | 含义 |
| :--- | :--- |
| `-e "$FILE"` | 路径是否存在 |
| `-f "$FILE"` | 是否存在且为普通文件 |
| `-d "$FILE"` | 是否存在且为目录 |
| `-L "$FILE"` | 是否为符号链接（软链接） |
| `-r "$FILE"` | 当前用户是否可读 |
| `-w "$FILE"` | 当前用户是否可写 |
| `-x "$FILE"` | 当前用户是否可执行 |
| `-s "$FILE"` | 文件是否存在且非空（大小 > 0） |

#### 4. 条件测试与逻辑组合写法

```bash
[ expression ]       # 等价于 test 命令，方括号内外必须留空格
[[ expression ]]     # Bash 扩展测试：支持 && / ||、正则 =~ 且防空变量分裂，推荐优先使用
test expression      # 内置测试命令

# 逻辑组合：与(&&)、或(||)、非(!)
if [[ -f "$file" && -r "$file" ]]; then
  echo "Readable regular file"
fi
```

#### 5. 整数算术运算

```bash
C=$(( A + B ))        # 推荐写法：POSIX 标准，最清晰高效
let C=A+B             # Bash 内置算术赋值
C=$(expr "$A" + "$B") # 传统外部命令：运算符两侧必须有空格，乘号需转义为 \*
# 注：旧语法 $[ A + B ] 已废弃，不建议继续使用
```

---

### 二、分支结构

#### 1. `if` / `elif` / `else` 语句

```bash
# 单分支
if 条件判断表达式; then
  expression1
fi

# 双分支
if 条件判断表达式; then
  expression1
else
  expression2
fi

# 多分支
if 条件判断表达式1; then
  expression1
elif 条件判断表达式2; then
  expression2
else
  expression3
fi
```

#### 2. `case` 多分支模式匹配

当需要根据同一个变量的多个离散取值或通配符分支时，`case` 比多层 `elif` 更清晰：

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

### 三、实例练习

#### 1. 给定用户名：若 UID 为 0 则显示管理员，否则显示普通用户

```bash
#!/bin/bash
# Author: LiuGaoyong
# Date:   2018-04-15

USER_UID=$(id -u "$1")  # $1 为脚本第一个位置参数，依此类推 $2、$3...

if [ "$USER_UID" -eq 0 ]; then
  echo "This is an administrator."
else
  echo "This is a regular user."
fi
```

#### 2. 判断系统上是否有默认 Shell 为 `bash` 的用户；若有则输出人数

> <mark>避坑说明</mark>：原写法先运行 `grep "bash$" /etc/passwd | wc -l` 再判断 `$?` 存在逻辑缺陷——管道的 `$?` 默认是最后一条命令 `wc -l` 的退出状态（恒为 `0`），即使匹配数为 0 也会误判为真！正确做法是直接判断计数是否大于 0，或用 `grep -c`。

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

# 区分命令输出与命令退出状态：
#   1. A=$(ls)    # 捕获标准输出结果
#   2. ls; A=$?   # 捕获上一条命令的退出状态码（0 表示成功，非 0 表示失败）
```

#### 3. 判断给定文件是否存在空白行；若有则输出空白行数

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

#### 4. 判断给定用户的 UID 与 GID 是否相同（相同输出 `good guy`，否则 `bad guy`）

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

#### 5. 不使用 `id` 命令，通过 `/etc/passwd` 判断 UID 与 GID 是否相同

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

# cut 命令按列截取：
#   -d : 指定字段分隔符
#   -f : 指定提取第几列
```

#### 6. 判断给定路径是普通文件、目录还是其他/不存在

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

#### 7. 判断给定用户的用户名与其基本组名是否一致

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
