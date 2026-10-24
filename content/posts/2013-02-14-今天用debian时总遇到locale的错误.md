---
title: 今天用Debian时总遇到locale的错误.
author: kamus
date: 2013-02-14T13:59:56+00:00
wpid: 925
categories:
  - Tech Articles
  - Unix / Linux
tags:
  - debian
  - Linux

---
我的debian一般把LC\_ALL设成en\_US.UTF-8。这次dpkg-reconfigure locales时没有选美国英语，而是用了香港英语。于是就出错了。

解决方法的关键在于 &nbsp;/etc/environment 文件, &nbsp;dpkg-reconfigure locales 命令用来配置local，以及locale命令列出当前期待的locale，还有 local-gen 命令可以生成local.

debian报得错误类似于：

perl: warning: Setting locale failed.  
perl: warning: Please check that your locale settings:  
&nbsp;&nbsp; &nbsp;LANGUAGE = "en_US:en",  
&nbsp;&nbsp; &nbsp;LC_ALL = (unset),  
&nbsp;&nbsp; &nbsp;LANG = "en_US"  
&nbsp; &nbsp; are supported and installed on your system.

////////////

另外今天还解决了编译内核后，用新内核启动时报错：

kernel panic &#8211; not syncing VFS: unable to mount root fs on unknown block (0, 0)

// 通常这是因为对应文件系统被编译成模块，那么就应该生成initrd加载对应的文件驱动模块。在debian下，用update-initramfs 命令生成对应的initrd. 如：&nbsp;update-initramfs -c -k 3.0.63

&nbsp;