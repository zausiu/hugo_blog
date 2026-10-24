---
title: Linux下接链Matlab的库，它们在哪里～
author: kamus
date: 2022-03-03T08:21:26+00:00
wpid: 1763
categories:
  - Tech Articles

---
这篇短博客就记一下matlab把库文件放哪～

|                64-bit Apple Mac                | 64-bit Linux                                     |
|:----------------------------------------------:| ------------------------------------------------ |
| matlabroot/bin/maci64:matlabroot/sys/os/maci64 | matlabroot/bin/glnxa64:matlabroot/sys/os/glnxa64 |

mac用的是名字是maci64， linux用的名字是glnxa64。  
好奇怪的名字, glnxa ? 是不是 Gnu LiNuX Archives 的缩写呢？google了一会儿没找到答案。