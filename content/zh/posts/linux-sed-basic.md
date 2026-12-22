---
title: "流编辑器 sed 的使用（基础篇）"
date: 2018-04-17T19:58:44+08:00
draft: false
slug: "linux-sed-basic"
categories:
  - "Linux运维"
  - "系统管理"
tags:
  - "Linux"
  - "Shell"
  - "bash"
  - "sed"
aliases:
  - "/sed_basic/"
---

**更新日志**

> - 2018-04-17：创建
> - 2026-12-22：修正英文拼写（`Stream Editor`、`r FILE`）与地址格式（`StartLine,+N`），补充 `-n` / `-i` / `-E` / `-e` 核心选项及 GNU 与 macOS BSD `sed -i` 差异说明

---

### 一、命令简介

#### 1. `sed` 特性

- **流编辑器（Stream Editor）**：默认不直接修改原文件，仅将编辑后的结果输出到标准输出（加 `-i` 才写回原文件）；
- **逐行编辑器**：按行流式处理大文件，内存占用极低，非常适合脚本自动化批量替换。

#### 2. 工作模式

1. 每次从输入文件读取一行放入内存缓冲区（**模式空间，Pattern Space**）；
2. 若该行满足指定的地址定界（Address），则按顺序执行编辑命令；
3. 默认输出当前模式空间内容（加 `-n` 时关闭自动输出），然后清空并读取下一行，直至文件末尾。

---

### 二、用法详解

#### 1. 命令格式与核心选项

```bash
sed [options] 'AddressCommand' FILENAME
```

| 常用选项 | 作用 |
| :--- | :--- |
| `-n` | 静默模式（关闭默认逐行打印），通常与 `p` 命令联用只输出匹配行（如 `sed -n '1,5p' file`） |
| `-i[SUFFIX]` | **直接修改原文件**（强烈建议先不加 `-i` 预览结果，或使用 `-i.bak` 自动备份原文件） |
| `-E`（GNU 亦支持 `-r`） | 使用扩展正则表达式（ERE），分组 `()` 与量词 `+` / `{m,n}` 无需反斜杠转义 |
| `-e` | 单次执行多条编辑脚本（如 `sed -e 's/foo/bar/g' -e '/^$/d' file`） |
| `-f SCRIPT` | 从指定脚本文件中读取 `sed` 命令 |

> <mark>跨平台提示</mark>：Linux（GNU `sed`）原地修改可直接写 `sed -i 's/a/b/g' file`；macOS（BSD `sed`）要求 `-i` 后必须显式给出备份后缀（不备份写作 `sed -i '' 's/a/b/g' file`）。

#### 2. 地址定界（Address）

1. **`StartLine,EndLine`**：行号区间，如 `1,100` 表示第 1 行到第 100 行，`$` 表示最后一行（如 `10,$`）；
2. **`/RegExp/`**：匹配指定正则表达式的所有行；
3. **`/RegExp1/,/RegExp2/`**：从<mark>第一次</mark>被 `RegExp1` 匹配的行开始，至随后<mark>第一次</mark>被 `RegExp2` 匹配的行结束；
4. **`LineNumber`**：精确指定某一行（如 `5d` 删除第 5 行）；
5. **`StartLine,+N`**：从 `StartLine` 开始及其后连续 `N` 行（GNU 扩展，逗号后不要加空格）。

#### 3. 常用编辑命令（Command）

| 命令 | 意义 |
| :--- | :--- |
| `d` | 删除符合地址条件的行 |
| `p` | 打印符合条件的行（常配合 `-n` 避免重复打印） |
| `a \STRING` | 在匹配行<mark>后面</mark>追加新行（`\n` 可插入多行） |
| `i \STRING` | 在匹配行<mark>前面</mark>插入新行（`\n` 可插入多行） |
| `c \STRING` | 将匹配整行替换为 `STRING` |
| `r FILE` | 将指定文件 `FILE` 的内容读入并插入到匹配行之后 |
| `w FILE` | 将地址范围内的行另存到 `FILE` 中 |
| `s/RegExp/STRING/flags` | 查找匹配 `RegExp` 的子串并替换为 `STRING`（默认每行只替首次匹配）。常用修饰符：`g` 全局替换、`i` 忽略大小写、`p` 打印发生替换的行。支持后向引用 `\( \)` 与 `\1`，`&` 引用整段匹配到的文本 |
| `s###`、`s@@@`、`s%%%` | 替换命令的自定义分隔符（替换含 `/` 的路径时，用 `s#/old/path#/new/path#g` 可免去大量转义） |

---

### 三、实例练习

#### 1. 删除 `/etc/grub.conf` 中行首的空白字符

```bash
sed 's/^[[:space:]]*//' /etc/grub.conf
```

#### 2. 将 `/etc/inittab` 中 `id:3:initdefault:` 一行的数字替换为 `5`

```bash
sed 's/id:[[:digit:]]*:initdefault:/id:5:initdefault:/' /etc/inittab
```

#### 3. 删除 `/etc/inittab` 中的空白行

```bash
sed '/^$/d' /etc/inittab
```

#### 4. 删除 `/etc/inittab` 中行首的 `#` 号

```bash
sed 's/^#//' /etc/inittab
```

#### 5. 删除行首的 `#` 及紧跟其后的空白字符（要求 `#` 后至少有一个空白字符）

```bash
sed 's/^#[[:space:]]\{1,\}//' /etc/inittab
# 使用 -E 扩展正则更简洁：
sed -E 's/^#[[:space:]]+//' /etc/inittab
```

#### 6. 删除以空白字符加 `#` 开头的行首空白字符及 `#`

```bash
sed 's/^[[:space:]]\{1,\}#//' /etc/inittab
# 或 ERE：
sed -E 's/^[[:space:]]+#//' /etc/inittab
```
