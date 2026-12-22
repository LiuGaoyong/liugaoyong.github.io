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

> 2018-04-17: Created

---

### Introduction

#### Characteristics of `sed`

> 1. Stream Editor (`sed`)
> 2. Line-oriented editor

#### How `sed` Works

> 1. Reads one line matching the pattern at a time from the input file into memory (the *pattern space*);
> 2. Applies the specified editing command(s) to the text in the pattern space;
> 3. Outputs the contents of the pattern space.

### Detailed Usage

#### Command Syntax

```sh
sed [options] 'AddressCommand' FILENAME
```

#### Address Formats

> 1. `StartLine,EndLine`
>    Example: `1,100` (line 1 through line 100); `$` represents the last line.

> 2. `/RegExp/`
>    Lines matching the regular expression.

> 3. `/RegExp1/,/RegExp2/`
>    From the <mark>first</mark> line matching `RE1` through the <mark>first</mark> line matching `RE2`.

> 4. `LineNumber`
>    A specific line number.

> 5. `StartLine,+N`
>    `N` lines following `StartLine`.

#### Editing Commands

Command | Meaning
--- | ---
`d` | Delete matching lines
`p` | Print matching lines
`a \STRING` | Append a new line containing `STRING` <mark>after</mark> matching lines (`\n` inserts newlines)
`i \STRING` | Insert a new line containing `STRING` <mark>before</mark> matching lines (`\n` inserts newlines)
`r FILE` | Read and insert the contents of `FILE` after matching lines
`w FILE` | Write lines within the specified address range to `FILE`
`s/RegExp/STRING/flags` | Search for `RegExp` on matching lines and replace with `STRING` (replaces only the first match per line by default). Common flags: `g` (global), `i` (case-insensitive). Supports backreferences `\( \)` / `\1`, and `&` refers to the entire matched string.
`s###`, `s@@@`, `s%%%`, ... | Equivalent to `s///` (most delimiter characters can be used)

### Practice Exercises

#### 1. Remove leading whitespace from `/etc/grub.conf`

```sh
sed 's/^[[:space:]]*//' /etc/grub.conf
```

#### 2. Change the runlevel digit in `id:3:initdefault:` of `/etc/inittab` to `5`

```sh
sed 's/id:[[:digit:]]*:initdefault:/id:5:initdefault:/' /etc/inittab
```

#### 3. Delete all blank lines in `/etc/inittab`

```sh
sed '/^$/d' /etc/inittab
```

#### 4. Remove a leading `#` from lines in `/etc/inittab`

```sh
sed 's/^#//' /etc/inittab
```

#### 5. Remove a leading `#` and following whitespace only when `#` is followed by at least one whitespace character

```sh
sed 's/^#[[:space:]]\{1,\}//' /etc/inittab
```

#### 6. Remove leading whitespace and `#` from lines starting with whitespace followed by `#`

```sh
sed 's/^[[:space:]]\{1,\}#//' /etc/inittab
```
