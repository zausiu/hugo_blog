---
title: boost::io_service的poll_one和run_one有什么区别
author: kamus
date: 2014-03-18T11:03:02+00:00
wpid: 1225
categories:
  - Tech Articles
tags:
  - boost
  - c++

---
<span style="font-size:18px;">boost::io_service的poll_one会立即返回(non-blocking)，不管有没有已经被触发的处理函数(ready handler)。</span>

<span style="font-size:18px;">而run_one有可能阻塞。如果还没有被触发的处理函数，run_one会阻塞到有一个handler被调用为止。</span>

<span style="font-size:18px;">更多资料：&nbsp;<a href="http://think-async.com/">http://think-async.com/</a></span>

<span style="font-size:18px;">呃。这篇日志也太短了！！！</span>

<span style="font-size:18px;">BOOST库真是个好东西啊~~好多写法很有现代脚本语言的taste。~~而且，那么丰富的库让生产效率大大提高了。</span>

&nbsp;

copyright ykyi.net