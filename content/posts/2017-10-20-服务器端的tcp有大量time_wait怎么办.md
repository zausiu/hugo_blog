---
title: 服务器端的tcp有大量TIME_WAIT怎么办
author: kamus
date: 2017-10-20T06:03:06+00:00
wpid: 1409
meta_keywords:
  - TIME_WAIT
  - tcp
categories:
  - Network
  - Unix / Linux

---
公司的群里讨论tcp的TIME\_WAIT的问题。TIME\_WAIT这个状态可是面试时经常问的知识点啊。  
讨论的问题是：有一个服务器，它对外网提供服务，同时它作为客户端连接很多后端的其它服务器。这位同事连后端其它服务器时用了短tcp连接。结果出现了大量的tcp TIME_WAIT状态，吞吐量上不去，怎么办？

先说结论：  
1. 如果该服务器要处理外网IP的入流量，那最好的办法应该是用tcp长链接改造它与后端服务器的连接。如果用中间件，比如上zeromq那更省心了。  
2. 如果不想做改动，并且在应用层确认已经交互已经完成，则可以用shutdown()直接发RST结束tcp会话，而不走正常的4次挥手。查阅shutdown系统调用的文档获知如何发RST。  
3. 如果该服务器不需要处理处网IP请求的话，那么，启用port reuse 即打开net.ipv4.tcp\_tw\_reuse不会有太大问题(如果处理外网请求就有问题，和NAT相关，见<https://vincent.bernat.im/en/blog/2014-tcp-time-wait-state-linux>)，或者更好的，把/proc/sys/net/ipv4/tcp\_fin\_timeout改小，改成1或者2。让TIME_WAIT只保持很短的时间。

首先，需要知道一个tcp会话由 src\_ip, src\_port, dest\_ip, dest\_port 四元组确定。  
我们公司的IDC环境中， 上述的服务器作为客户端再发起tcp连接联后端服务器，则 src\_ip 固定了， dest\_ip是后端服务器的ip, port是后端服务器监听端口。这样只有 src_port 是可变化的，但port只有16个bits还不能用well-known ports，这样就更少了。

再说，主动关闭时，tcp连接需要进入TIME_WAIT状态，保持两倍MSL时长，是为了处理两种情况：  
1) 让当前这个会话的迷路包在网路中消失。这样不会干扰到新建的会话。  
2) 确保主动关闭方的FIN-ACK包，如果丢失的话，还能重发。  
1981年的TCP RFC上把MSL设成两分钟，https://tools.ietf.org/html/rfc793

> Maximum Segment Lifetime, the time a TCP segment can exist in  
> the internetwork system. Arbitrarily defined to be 2 minutes. 

MSL设置这么长，因为以前的网络环境差啊。不过现在因为移动互联网，比较差的网络状态也是非常常见的。但RFC允许实现方减少MSL值。事实上linux的MSL写死在代码中为1分钟并且不可在运行期配置。  
如果tcp连接的双方都在性能高速稳定的内网中，这个MSL就太长了。

调试时，还发现如果port用完了，connect的时候内核代码会用自旋锁忙等检查port资源。有linux内核开发基础的开发者都知道spin\_lock的时候是不会让出cpu的，于是cpu全被spin\_lock吃掉了。一直要等到有port被释放。再后来又发现，如果scoket没有设定SO_REUSEADDR选项，则connect()系统调用会返回EADDRINUSE。

tcp的连接双方都是确定且长期的，用什么tcp短连接呢？？改造吧~~~