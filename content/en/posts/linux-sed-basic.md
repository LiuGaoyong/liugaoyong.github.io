---
title: "Stream Editor sed Usage (Basics)"
date: 2018-04-17T19:58:44+08:00
draft: false
slug: "linux-sed-basic"
categories:
  - "Linux Ops"
  - "System Administration"
tags:
  - "Linux"
  - "Shell"
  - "bash"
  - "sed"
---

**Changelog**

> - 2018-04-17: Created
> - 2026-12-22: Fixed typos (`Stream Editor`, `r FILE`, `StartLine,+N`); added essential options (`-n`, `-i`, `-E`, `-e`) and GNU vs. macOS BSD `sed -i` notes

---

### 1. Overview

#### Characteristics of `sed`

- **Stream Editor**: Does not modify the input file by default; writes transformed text to standard output unless `-i` is specified.
- **Line-oriented**: Processes files line by line with minimal memory footprint—ideal for scripted text transformations.

#### Execution Model

1. Reads one line at a time into an internal buffer (the **pattern space**);
2. If the line matches the given address selector, applies the editing command(s);
3. Prints the pattern space by default (suppressed when `-n` is given), clears it, and moves to the next line.

---

### 2. Detailed Usage

#### 1. Syntax & Key Options

```bash
sed [options] 'AddressCommand' FILENAME
```

| Option | Purpose |
| :--- | :--- |
| `-n` | Suppress automatic printing; pair with `p` to output only selected lines (e.g., `sed -n '1,5p' file`) |
| `-i[SUFFIX]` | **Edit files in place** (preview without `-i` first, or use `-i.bak` to keep a backup) |
| `-E` (GNU also accepts `-r`) | Enable Extended Regular Expressions (no backslashes needed for `()`, `+`, `{m,n}`) |
| `-e` | Chain multiple editing expressions (`sed -e 's/foo/bar/g' -e '/^$/d' file`) |
| `-f SCRIPT` | Read `sed` commands from a script file |

> <mark>Portability note</mark>: On Linux (GNU `sed`), `sed -i 's/a/b/g' file` edits in place with no backup. On macOS (BSD `sed`), `-i` requires an explicit suffix argument (`sed -i '' 's/a/b/g' file` for no backup).

#### 2. Address Ranges

1. **`StartLine,EndLine`**: Line range, e.g., `1,100`; `$` refers to the last line (`10,$`);
2. **`/RegExp/`**: Lines matching the regular expression;
3. **`/RegExp1/,/RegExp2/`**: From the <mark>first</mark> line matching `RegExp1` through the <mark>first</mark> subsequent line matching `RegExp2`;
4. **`LineNumber`**: Single line number (e.g., `5d`);
5. **`StartLine,+N`**: `StartLine` plus the next `N` lines (GNU extension; no space after the comma).

#### 3. Editing Commands

| Command | Meaning |
| :--- | :--- |
| `d` | Delete matching lines |
| `p` | Print matching lines (typically combined with `-n`) |
| `a \STRING` | Append `STRING` on a new line <mark>after</mark> matching lines (`\n` for multiple lines) |
| `i \STRING` | Insert `STRING` on a new line <mark>before</mark> matching lines |
| `c \STRING` | Replace matching lines entirely with `STRING` |
| `r FILE` | Read and insert the contents of `FILE` after matching lines |
| `w FILE` | Write lines in the address range to `FILE` |
| `s/RegExp/STRING/flags` | Substitute `RegExp` with `STRING` (first match per line by default). Flags: `g` (global), `i` (case-insensitive), `p` (print substituted lines). Supports backreferences `\( \)` / `\1`, and `&` expands to the entire match |
| `s###`, `s@@@`, `s%%%` | Alternate delimiters (e.g., `s#/old/path#/new/path#g` avoids escaping slashes in file paths) |

---

### 3. Practice Exercises

#### 1. Remove leading whitespace from `/etc/grub.conf`

```bash
sed 's/^[[:space:]]*//' /etc/grub.conf
```

#### 2. Change the runlevel digit in `id:3:initdefault:` of `/etc/inittab` to `5`

```bash
sed 's/id:[[:digit:]]*:initdefault:/id:5:initdefault:/' /etc/inittab
```

#### 3. Delete all blank lines in `/etc/inittab`

```bash
sed '/^$/d' /etc/inittab
```

#### 4. Remove a leading `#` from lines in `/etc/inittab`

```bash
sed 's/^#//' /etc/inittab
```

#### 5. Remove a leading `#` and trailing whitespace only when `#` is followed by at least one whitespace character

```bash
sed 's/^#[[:space:]]\{1,\}//' /etc/inittab
# Cleaner with -E:
sed -E 's/^#[[:space:]]+//' /etc/inittab
```

#### 6. Remove leading whitespace and `#` from lines starting with whitespace followed by `#`

```bash
sed 's/^[[:space:]]\{1,\}#//' /etc/inittab
# Cleaner with -E:
sed -E 's/^[[:space:]]+#//' /etc/inittab
```
