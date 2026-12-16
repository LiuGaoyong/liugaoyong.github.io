---
title: "Gaussian 09 基于 Linux 的安装"
date: 2017-05-17T18:09:19+08:00
draft: false
slug: "gaussian-09-install"
categories:
  - "化学"
  - "计算化学软件安装"
tags:
  - "Computational Chemistry"
  - "Gaussian"
aliases:
  - "/gaussian_install/"
---

> 软件官网：http://gaussian.com/

**更新日志** 

> 2017-02-17: 创建

---

## **需要的东西：** 
 - G09安装包
 - linux环境（例如：CentOS 6.8）


## **安装步骤：** 
1. 解压安装包
```sh
tar -zxcf g09.tar.gz
```
2. 把g09移动到某文件夹下（比如， /usr/local）
```sh
mv g09 /usr/local
```
3. 新建`screch`文件夹（可以随意指定，但要与第4步中的对应配置相同）
```sh
mkdir /home/当前用户名/scr
```

4. 将下列内容加到<mark>本用户</mark>的`.bashrc`文件尾部
   （注：冒号一定要有！！！）
```sh
# Gaussian 09 setup
export g09root="09的父目录"
export GAUSS_EXEDIR="09的父目录/g09"
export GAUSS_SCRDIR="/home/当前用户名/scr"
. $g09root/g09/bsd/g09.profile
```


----
##  注：关于如何启用其他用户使用g09
- 重复上面的 3 和 4 步骤
- 添加本用户到`g09`所属用户组：`gpasswd -a 用户名 组名`
