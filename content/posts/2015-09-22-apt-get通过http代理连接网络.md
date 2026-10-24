---
title: apt-get通过http代理连接网络
author: kamus
date: 2015-09-22T03:17:41+00:00
wpid: 1299
categories:
  - Tech Articles

---
编辑/etc/apt/apt.conf加入下面这行:

Acquire::http::Proxy "http://web-proxy.oa.com:8080";  
按照你的http服务器的地址做相应修改