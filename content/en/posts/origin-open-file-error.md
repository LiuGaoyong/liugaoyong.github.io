---
title: "Fixing the 'There Was a Problem Sending the Command to the Program' Error in Origin"
date: 2018-05-29T18:09:19+08:00
draft: false
slug: "origin-open-file-error"
categories:
  - "Tips & Tricks"
  - "Origin Tips"
tags:
  - "Origin"
---

**Changelog**

> 2018-05-29: Created

---

## Problem Description

> Double-clicking a previously saved `.opj` project file displays the error dialog *"There was a problem sending the command to the program"* (向程序发送命令时出现问题), as shown below:
![](http://p7b7this6.bkt.clouddn.com/18-5-31/58922921.jpg)

## Solution

> 1. Launch Origin.
> 2. Open the **Script Window** from the **Window** menu.
> 3. Enter `doc -ddde 1` in the Script Window, press Enter, and close Origin (see screenshot below).
> 4. Reopen Origin **as Administrator**. After that, double-clicking `.opj` files will open normally without the error prompt.
![](http://p7b7this6.bkt.clouddn.com/18-5-31/73412025.jpg)

---

## Reference

- [Fixing the DDE error when opening Origin `.opj` files (ScienceNet Blog)](http://blog.sciencenet.cn/blog-357977-948525.html)
