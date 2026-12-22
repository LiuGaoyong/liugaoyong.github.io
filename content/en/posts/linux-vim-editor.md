---
title: "The Vim Editor"
date: 2018-04-23T12:00:56+08:00
draft: true
slug: "linux-vim-editor"
categories:
  - "Linux Ops"
  - "System Basics"
tags:
  - "Linux"
  - "Shell"
  - "vi"
  - "vim"
---

**Changelog**

> 2018-04-21: Created

---

### Overview

> `vi`: Visual Interface
> `vim`: VI Improved

#### Characteristics

> 1. Full-screen terminal editor
> 2. Modal editor (keystrokes have different meanings depending on the active mode)

#### Modes

<img src="http://p7b7this6.bkt.clouddn.com/18-4-21/72518673.jpg" width="330" height="220" />

### Basic Usage

#### Opening Files

> 1. `vim FILENAME`: Open a file (creates it if it does not exist)
> 2. `vim +12 FILENAME`: Open a file and jump to line 12
> 3. `vim + FILENAME`: Open a file and jump to the last line
> 4. `vim +/RegExp FILENAME`: Open a file and jump to the first line matching `RegExp`

#### Saving & Exiting

Command | Meaning
--- | ---
`:q` | Quit
`:wq` | Save and quit
`:q!` | Force quit without saving
`:w` | Save
`:w!` | Force save (requires appropriate permissions)
`:x` | Equivalent to `:wq`
`ZZ` | Save and quit (in Normal mode)

#### Cursor Navigation (Normal Mode)
