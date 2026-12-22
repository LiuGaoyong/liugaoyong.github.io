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

### The `grep` Command

#### Purpose

> Searches text according to a pattern and prints lines that match.

#### Common Options

> `--color`: highlight matching text in color

> `-i`: case-insensitive matching

> `-v`: invert match (print lines that do not match)

> `-o`: print only the matched parts of a line

> `-E` (`egrep`): interpret pattern as an extended regular expression (by default `grep` uses basic regular expressions)

> `-F` (`fgrep`): treat pattern as fixed literal strings rather than regular expressions

---

### Regular Expressions

#### Basic Regular Expressions (BRE)

> Character Matching

Symbol | Meaning
--- | ---
`.` | Any single character
`[ ]` | Any single character within the specified set
`[^ ]` | Any single character outside the specified set

> Quantifiers (greedy by default)

Symbol | Meaning
--- | ---
`*` | Zero or more occurrences of the preceding item (`0, 1, ...`)
`\?` | Zero or one occurrence (`0, 1`)
`\{m,n\}` | Between `m` and `n` occurrences (`m, m+1, ..., n`)

> Anchors

Symbol | Meaning
--- | ---
`^` | Start of line
`$` | End of line
`^$` | Blank line
`\<` (`\b`) | Start of word
`\>` (`\b`) | End of word

> Grouping & Backreferences

Symbol | Meaning
--- | ---
`\( \)` | Groups sub-expressions as a single unit
`\1` | Backreference to the 1st capturing group
`\2` | Backreference to the 2nd capturing group
`...` | Additional capturing groups

#### Extended Regular Expressions (ERE)

> Character Matching (<mark>same as BRE</mark>)

Symbol | Meaning
--- | ---
`.` | Any single character
`[ ]` | Any single character within the specified set
`[^ ]` | Any single character outside the specified set

> Quantifiers (greedy by default)

Symbol | Meaning
--- | ---
`*` | Zero or more occurrences (`0, 1, ...`)
`?` | Zero or one occurrence (`0, 1`)
`+` | One or more occurrences (`1, ...`)
`{m,n}` | Between `m` and `n` occurrences (`m, m+1, ..., n`)

> Anchors

Symbol | Meaning
--- | ---
`^` | Start of line
`$` | End of line
`^$` | Blank line
`\<` (`\b`) | Start of word
`\>` (`\b`) | End of word

> Grouping & Backreferences

Symbol | Meaning
--- | ---
`()` | Groups sub-expressions as a single unit
`\1` | Backreference to the 1st capturing group
`\2` | Backreference to the 2nd capturing group
`...` | Additional capturing groups

> Alternation

Symbol | Meaning
--- | ---
`\|` (written `|` in ERE) | Logical OR

### Practice Examples

#### 1. Display lines in `/proc/meminfo` starting with `s` (case-insensitive)

```sh
grep -i '^s' /proc/meminfo

grep '^[sS]' /proc/meminfo
```

#### 2. Display lines in `/etc/passwd` ending with `nologin`

```sh
grep 'nologin$' /etc/passwd
```

#### 3. Display lines in `/etc/inittab` starting with `#`, followed by one or more whitespace characters and then non-whitespace characters

```sh
grep '^#[[:space:]]\{1,\}[^[:space:]]*' /etc/inittab
```

#### 4. Display lines in `/etc/inittab` containing `:digit:` (a single digit between two colons)

```sh
grep ':[0-9]:' /etc/inittab
```

#### 5. Display lines in `/boot/grub/grub.conf` starting with one or more whitespace characters

```sh
grep '^[[:space:]]\{1,\}' /boot/grub/grub.conf
```

#### 6. Display lines in `/etc/inittab` that begin and end with the exact same digit

```sh
grep '^\([0-9]\).*\1$' /etc/inittab
```
