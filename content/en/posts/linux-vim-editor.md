---
title: "The Vim Editor"
date: 2018-04-23T12:00:56+08:00
draft: false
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

> - 2018-04-21: Created
> - 2026-12-22: Fixed regex jump syntax (`vim +/RegExp`); completed cursor navigation, editing, search & replace, and starter `~/.vimrc` configuration

---

### 1. Overview

- `vi`: Visual (originating from the full-screen visual mode of the `ex` editor)
- `vim`: Vi IMproved (adds syntax highlighting, multilevel undo, visual selections, and plugin extensibility)

#### Core Characteristics

1. Full-screen terminal editor—essential for SSH and headless server administration;
2. Modal editor—the same key performs different actions in **Normal**, **Insert**, **Visual**, and **Command-line** modes.

<img src="http://p7b7this6.bkt.clouddn.com/18-4-21/72518673.jpg" width="330" height="220" />

---

### 2. Opening, Saving & Exiting

#### 1. Opening Files

```bash
vim FILENAME             # Open file (creates it upon saving if new)
vim +12 FILENAME         # Open and jump directly to line 12
vim + FILENAME           # Open and jump to the last line
vim +/RegExp FILENAME    # Open and jump to the first match of RegExp (forward slash `/`)
vim -O file1 file2       # Open two files side by side (switch windows with Ctrl+w w)
```

#### 2. Saving & Quitting (press `Esc` first to enter Normal mode)

| Command | Meaning |
| :--- | :--- |
| `:q` | Quit (when there are no unsaved changes) |
| `:wq` / `:x` | Save and quit |
| `:q!` | Force quit, discarding unsaved changes |
| `:w` | Save (`:w newfile` to save as) |
| `:w!` | Force overwrite read-only file (with permissions) |
| `ZZ` | Quick save & quit in Normal mode (`ZQ` quits without saving) |

---

### 3. Essential Normal-Mode Operations

#### 1. Cursor Navigation

| Key | Movement |
| :--- | :--- |
| `h` / `j` / `k` / `l` | Left / Down / Up / Right |
| `w` / `b` / `e` | Next word start / previous word start / word end |
| `0` / `^` / `$` | Column 0 / first non-blank character / end of line |
| `gg` / `G` | First line / last line of the file |
| `12G` or `:12` | Jump to line 12 |
| `Ctrl+f` / `Ctrl+b` | Page down / page up |

#### 2. Entering Insert & Visual Modes

| Key | Action |
| :--- | :--- |
| `i` / `I` | Insert before cursor / at first non-blank of line |
| `a` / `A` | Append after cursor / at end of line |
| `o` / `O` | Open a new line below / above and enter Insert mode |
| `v` / `V` / `Ctrl+v` | Character / Line / Block (column) Visual mode |
| `Esc` | Return to Normal mode |

#### 3. Editing, Yanking, Pasting & Undo

| Key | Action |
| :--- | :--- |
| `x` / `dd` / `3dd` | Delete character / delete current line / delete 3 lines |
| `dw` / `d$` | Delete to next word / delete to end of line |
| `yy` / `3yy` | Yank (copy) current line / 3 lines |
| `p` / `P` | Paste after cursor (or below line) / before cursor (or above line) |
| `u` / `Ctrl+r` | Undo / Redo |
| `.` | Repeat the last editing change |

---

### 4. Search & Replace

```vim
/pattern          " Search forward (n = next match, N = previous match)
?pattern          " Search backward
:noh              " Clear search highlight

:%s/old/new/g     " Replace all occurrences across the entire file
:%s/old/new/gc    " Replace interactively with confirmation (y/n/a/q)
:10,20s/old/new/g " Replace only between lines 10 and 20
```

---

### 5. Practical Starter `~/.vimrc`

```vim
syntax on             " Enable syntax highlighting
set number            " Show line numbers
set cursorline        " Highlight current line
set tabstop=4         " Display width of a tab character
set shiftwidth=4      " Indentation width
set expandtab         " Insert spaces instead of tab characters
set hlsearch          " Highlight search matches
set incsearch         " Incremental search while typing
set ignorecase        " Case-insensitive search
set smartcase         " Case-sensitive when pattern contains uppercase
```
