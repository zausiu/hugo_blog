---
title: 原来比特位也有大小端endinness.字节序和比特序的故事
author: kamus
date: 2016-09-13T11:52:46+00:00
wpid: 1318
meta_description:
  - 比特序和字节序
meta_keywords:
  - 大小端
categories:
  - Network
  - Tech Articles
tags:
  - 大小端

---
<pre>我一直以为<strong>大小端endianness</strong>只针对字节，不针对比特位。
我一直以为全世界所有的cpu解释bit序都是一样的。

昨天才知道endianness也针对bit。
于是就想不明白了。
因为观察到用 htonl 函数转换endianness后，bit位没有变化，只有字节顺序改了呀。</pre>

于是google呀，找到这篇好文：

<http://www.linuxjournal.com/article/6788?page=0,0>

“[Byte and Bit Order Dissection][1]”(字节序和比特序深入剖析)

看了这篇文章，才知道 bit序的翻转是由硬件完成的。原来以前这方面很多概念都没理解对。

 [1]: http://www.linuxjournal.com/article/6788?page=0,0