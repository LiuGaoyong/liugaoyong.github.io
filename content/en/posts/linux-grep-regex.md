---
title: "Text Filtering with grep and Regular Expression Basics"
date: 2018-04-14T18:09:19+08:00
draft: false
slug: "linux-grep-regex"
categories:
  - "Linux Ops"
  - "System Basics"
tags:
  - "Linux"
  - "Shell"
  - "bash"
  - "grep"
  - "Regular_Expression"
---

**Changelog**

> - 2018-04-14: Created
> - 2026-12-22: Fixed regex bug in Example 3 (`*` allowed zero non-whitespace chars) and table formatting; added common `grep` flags, POSIX character classes, and ERE equivalents

---

### 1. The `grep` Command

#### Purpose

Searches text line by line against a pattern and prints lines that match (or do not match) to standard output.

#### Common Options

| Option | Meaning |
| :--- | :--- |
| `--color=auto` | Highlight matched substrings in color |
| `-i` | Case-insensitive matching |
| `-v` | Invert match (print non-matching lines) |
| `-o` | Print only the matched substring instead of the entire line |
| `-n` | Prefix each matching line with its line number |
| `-c` | Print only a count of matching lines |
| `-r` / `-R` | Recursively search files under directories |
| `-A N` / `-B N` / `-C N` | Show `N` lines of trailing / leading / surrounding context |
| `-E` (`egrep`) | Interpret pattern as an **Extended Regular Expression (ERE)** (default is BRE) |
| `-F` (`fgrep`) | Treat pattern as literal fixed strings (faster, no regex parsing) |

---

### 2. Regular Expressions

#### 1. Basic Regular Expressions (BRE)

**Character Matching**

| Symbol | Meaning |
| :--- | :--- |
| `.` | Any single character (except newline) |
| `[ ]` | Any single character in the bracketed set (e.g., `[0-9]`, `[a-zA-Z]`) |
| `[^ ]` | Any single character outside the bracketed set |

Common POSIX character classes (used inside `[ ]` for locale safety): `[[:digit:]]`, `[[:alpha:]]`, `[[:alnum:]]`, `[[:space:]]`, `[[:lower:]]`, `[[:upper:]]`.

**Quantifiers (greedy by default)**

| Symbol | Meaning |
| :--- | :--- |
| `*` | Zero or more occurrences of the preceding item |
| `\?` | Zero or one occurrence (GNU extension) |
| `\+` | One or more occurrences (GNU extension) |
| `\{m,n\}` | Between `m` and `n` occurrences (`\{m,\}` for at least `m`, `\{m\}` for exactly `m`) |

**Anchors**

| Symbol | Meaning |
| :--- | :--- |
| `^` | Start of line |
| `$` | End of line |
| `^$` | Empty line |
| `\<` (or `\b`) | Start of word |
| `\>` (or `\b`) | End of word |

**Grouping & Backreferences**

| Symbol | Meaning |
| :--- | :--- |
| `\( \)` | Groups and captures a sub-expression |
| `\1`, `\2`, ... | Backreference to the 1st, 2nd, ... capturing group |

---

#### 2. Extended Regular Expressions (ERE, `grep -E`)

Character matching and anchors are <mark>the same as BRE</mark>, while quantifiers, grouping, and alternation no longer require backslash escapes:

| Category | Symbol | Meaning |
| :--- | :--- | :--- |
| Quantifiers | `*`, `?`, `+`, `{m,n}` | 0+, 0 or 1, 1+, or `m` to `n` occurrences |
| Grouping | `( )`, `\1`, `\2` | Capturing group and backreferences |
| Alternation | `\|` (written `|` in ERE) | Logical OR (e.g., `grep -E 'cat|dog'`) |

---

### 3. Practice Examples

#### 1. Lines in `/proc/meminfo` starting with `s` (case-insensitive)

```bash
grep -i '^s' /proc/meminfo
# or:
grep '^[sS]' /proc/meminfo
```

#### 2. Lines in `/etc/passwd` ending with `nologin`

```bash
grep 'nologin$' /etc/passwd
```

#### 3. Lines in `/etc/inittab` starting with `#`, followed by whitespace and at least one non-whitespace character

> Note: using `[^[:space:]]*` would erroneously match blank comments (`#   `); require at least one non-whitespace character with `[^[:space:]]`.

```bash
# BRE
grep '^#[[:space:]]\{1,\}[^[:space:]]' /etc/inittab

# ERE (cleaner)
grep -E '^#[[:space:]]+[^[:space:]]' /etc/inittab
```

#### 4. Lines in `/etc/inittab` containing `:digit:`

```bash
grep ':[0-9]:' /etc/inittab
```

#### 5. Lines in `/boot/grub/grub.conf` beginning with one or more whitespace characters

```bash
grep '^[[:space:]]\{1,\}' /boot/grub/grub.conf
# or ERE:
grep -E '^[[:space:]]+' /boot/grub/grub.conf
```

#### 6. Lines in `/etc/inittab` that start and end with the exact same digit

```bash
grep '^\([0-9]\).*\1$' /etc/inittab
# or ERE:
grep -E '^([0-9]).*\1$' /etc/inittab
```
