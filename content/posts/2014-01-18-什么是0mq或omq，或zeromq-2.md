---
title: 什么是0MQ或ØMQ，或ZeroMQ
author: kamus
date: 2014-01-18T10:39:00+00:00
wpid: 1170
categories:
  - Network
  - Tech Articles
tags:
  - 0MQ

---
<span style="line-height: 1.6em;">&Oslash;MQ或者拼写成ZeroMQ,0MQ，是一个高性能异步消息队列库，旨在在分布式可扩展的并行程序中使用。它提供了一个消息队列，但不像面向消息的中间件，即使没有特定的消息经纪人(Message Broker)，0MQ也能正常工作。</span>

&nbsp;

这个库在TCP的基础上开发，但能获得比TCP更高的性能，更不用说它提供了各种安全机制和分布式易扩展的特性。

&nbsp;

0MQ的API和传统的socket很像。OMQ中的socket描述了一个,多个终端之间的多对多的连接。0MQ还有一个消息模式的概念。基本的0MQ消息模式有：

Request-reply:

用来连接一组客户端和一组服务。这个模式是一个远程过程调用RPC，和多任务分发模式。

Publish-subscribe:

用来连接一组发行端和一组接收端。这是一个数据分发模式。

Push-Pull(Pipeline)

用扇入/扇出模式连接很多结点，通常要分好几个步骤。这是一个多任务并行分布和收集的模式。

Exclusive Pair:

用排它模式连组两个socket。这其实是一个为特殊需求准备的高级底层模式。

&nbsp;

每一种模式定义了一个对应的网络拓扑。Request-reply模式定义了所谓的&rdquo;服务总线&rdquo;，publish-subscribe定义了数据分发树，push-pull定义了并行管道。这样模式都被精心设计，使他们可以在互联网上被无限扩展。

&nbsp;

不想译了,。更多内容见wikipedia。<a href="mailto:kamuszhou@qq.com" style="font-size: 13px;">kamuszhou@qq.com</a><span style="font-size: 13px;">&nbsp;腾讯视频广告</span>

copyright ykyi.net