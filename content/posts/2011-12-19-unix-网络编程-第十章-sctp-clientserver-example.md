---
title: Unix 网络编程 第十章 SCTP Client/Server Example
author: kamus
date: 2011-12-19T11:25:57+00:00
wpid: 313
categories:
  - Network
  - Tech Articles
  - Unix / Linux
tags:
  - Unix
  - 网络编程

---
这一章的内容还是满少的。也就是给出一个SCTP的简单例子。所以也没有太多需要做笔记的。

1. **什么是 head-of-line blocking.**

Head-of-line blocking occurs when a TCP segment is lost and a subsequent TCP segment arrives out of order. That subsequent segment is held until the first TCP segment is retransmitted and arrives at the receiver.

2. **怎么更改SCTP连接的stream的数量。**

SCTP连接的streams的数量是在association的握手之前协商好的。对于FreeBSD的KAME实现，SCTP的outbound streams默认为10。这个值可以用setsocket函数更改。与SCTP\_INITMSG scoket option相关，设置struct sctp\_initmsg结构体。

也可以用sendmsg函数发送ancillary数据来到达同样的目标。但发送ancillary data只对one-to-many形式的sctp socket有效。

3. **怎么结束一个SCTP连接。**

可以设置sctp\_sndrcvinfo结构的sinfo\_flags值的MSG_EOF flag来关闭一个sctp连接gracefully. This flag forces an association to shut down after the message being sent is acknowledged.

还可以给sinfo\_flags设置 MSG\_ABORT。这样就会立即发送一个ABORT给peer端。任何还没来得及发送出的数据会被丢弃。