---
title: linux怎么把一个正在前台运行的进程用nohup放入后台运行
author: kamus
date: 2019-06-14T09:06:00+00:00
wpid: 1592
categories:
  - Tech Articles
tags:
  - Linux

---
假设进程在控制台运行。  
三个步骤：  
1. ctrl + z 停止正在运行的进程  
2. $ bg 命令把该进程放入后台  
3. disown -h [job的序号] 后台的进程有类似%1, %2, %3的序号。

至此，一个正在控制台前台运行进程被放入后台，且忽略SIGHUP信号。这样，即使关闭了控制台，也不会杀死这个进程了。