---
title: packet captured和packet received by filter到底有什么区别
author: kamus
date: 2013-11-22T05:22:58+00:00
wpid: 1047
categories:
  - Unix / Linux
tags:
  - tcpdump

---
<div>
  <p>
    我用的是linux.&nbsp;结论是 packet received by filter是tcpdump从内核中拿到的且匹配命令上行指定的过滤条件的包， packet captured是经由pcap_loop, 或&nbsp;<span style="font-size: 13px;">pcap_dispatch 或 pcap_next，把包交给回调处理过的包的数量。这两个数字的差值是tcpdump抓到的，还来不及处理的包。</span>
  </p>
  
  <p>
    <span style="font-size: 13px;">下面是讨论的一些细节:</span>
  </p>
  
  <p>
    /////////////
  </p>
  
  <p>
    tcpdump的最后输出.&nbsp;592个包captured,&nbsp;&nbsp;1184个包received&nbsp;by&nbsp;filter。。这个差值是不是表示有多少包tcpdump没来得及处理.
  </p>
  
  <p>
    man&nbsp;tcpdump上写得好复杂，received&nbsp;by&nbsp;filter的数字取决于OS&#8230;&nbsp;1.&nbsp;包匹配不匹配命令行上指定的filter都算，如果匹配，有没有被tcpdump读出都算..&nbsp;&nbsp;&nbsp;2.&nbsp;只有匹配命令行上指定的filter的包才算，有没有被tcpdump读出都算.&nbsp;&nbsp;&nbsp;3.&nbsp;只有匹配filter才算，只有被tcpdump读出才算.
  </p>
  
  <p>
    我的理解是：如果是第3种，那captured的数字和received&nbsp;by&nbsp;filter的数字就是一样的。&nbsp;第2种的差值表示tcpdump来不及处理的包数量，理想状态上差值能为0.&nbsp;&nbsp;&nbsp;第1种情况，基本上总是有差值。
  </p>
  
  <p>
    我猜测我用的linux上应该是第2种情况.&nbsp;
  </p>
  
  <p>
    wangbin579()&nbsp;10:18:54&nbsp;<br /> 应该是匹配的才算received&nbsp;by&nbsp;filter，但奇怪的是，为啥你的系统，captured怎么少？<br /> wangbin579()&nbsp;10:19:30&nbsp;<br /> [root@hz0-12-157&nbsp;~]#&nbsp;tcpdump&nbsp;-i&nbsp;any&nbsp;tcp&nbsp;and&nbsp;port&nbsp;36524&nbsp;or&nbsp;3306&nbsp;-w&nbsp;all.pcap<br /> tcpdump:&nbsp;listening&nbsp;on&nbsp;any,&nbsp;link-type&nbsp;LINUX_SLL&nbsp;(Linux&nbsp;cooked),&nbsp;capture&nbsp;size&nbsp;65535&nbsp;bytes<br /> 10757&nbsp;packets&nbsp;captured<br /> 11171&nbsp;packets&nbsp;received&nbsp;by&nbsp;filter<br /> 334&nbsp;packets&nbsp;dropped&nbsp;by&nbsp;kernel<br /> wangbin579()&nbsp;10:20:07&nbsp;<br /> 我们这边系统，基本可以认为packets&nbsp;received&nbsp;by&nbsp;filter=packets&nbsp;captured&nbsp;+&nbsp;packets&nbsp;dropped&nbsp;by&nbsp;kernel
  </p>
  
  <p>
    siu&sup1;&ordm;&ordm;&ordm;&ordm;&ordm;&ordm;&ordm;()&nbsp;10:23:38&nbsp;<br /> /home<img loading="lazy" decoding="async" height="25" src="file:///C:\Users\KAMUSZ~1\AppData\Local\Temp\ksohtml\wps_clip_image-14656.png" width="25" />mus/tmp&nbsp;#&nbsp;time&nbsp;time&nbsp;tcpdump&nbsp;-i&nbsp;tunl0:1&nbsp;&nbsp;-w&nbsp;tmp<br /> tcpdump:&nbsp;listening&nbsp;on&nbsp;tunl0:1,&nbsp;link-type&nbsp;RAW&nbsp;(Raw&nbsp;IP),&nbsp;capture&nbsp;size&nbsp;96&nbsp;bytes<br /> 19508&nbsp;packets&nbsp;captured<br /> 39021&nbsp;packets&nbsp;received&nbsp;by&nbsp;filter<br /> 0&nbsp;packets&nbsp;dropped&nbsp;by&nbsp;kernel<br /> 0.01user&nbsp;0.02system&nbsp;0:17.04elapsed&nbsp;0%CPU&nbsp;(0avgtext+0avgdata&nbsp;0maxresident)k<br /> 0inputs+0outputs&nbsp;(0major+506minor)pagefaults&nbsp;0swaps
  </p>
  
  <p>
    real&nbsp;&nbsp;&nbsp;&nbsp;0m17.139s<br /> user&nbsp;&nbsp;&nbsp;&nbsp;0m0.012s<br /> sys&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0m0.028s<br /> wangbin579()&nbsp;10:26:03&nbsp;<br /> 如果是差是丢包，那么通过查看抓包文件，应该能看出很多不完整的session<br /> siu&sup1;&ordm;&ordm;&ordm;&ordm;&ordm;&ordm;&ordm;()&nbsp;10:28:46&nbsp;<br /> 我觉得差值是来不及写入磁盘的包.<br /> siu&sup1;&ordm;&ordm;&ordm;&ordm;&ordm;&ordm;&ordm;()&nbsp;10:29:04&nbsp;<br /> 再研究看看了。。谢谢啦/..<br /> wangbin579()&nbsp;10:30:03&nbsp;<br /> packets&nbsp;captured是pcap_loop所设置的回调函数所调用的，一旦调用回调函数，就用统计<br /> wangbin579()&nbsp;10:30:37&nbsp;<br /> 有可能内核态部分和用户态部分，速度上不匹配，有延迟导致的？<br /> siu&sup1;&ordm;&ordm;&ordm;&ordm;&ordm;&ordm;&ordm;()&nbsp;10:32:33&nbsp;<br /> 我现在理解,&nbsp;received&nbsp;by&nbsp;filter是pcap库从内核中拿到的又匹配命令行上filter的包的数量，&nbsp;packets&nbsp;captured是经由pcap_loop,&nbsp;pcap_dispatch之类通过callback交付出去的包数量.&nbsp;差值就是还没来得及处理的.<br /> wangbin579()&nbsp;10:32:48&nbsp;<br /> 17s，每秒也就2000多个，不算多，用户态程序应该来得及处理
  </p>
  
  <p>
    wangbin579()&nbsp;10:33:58&nbsp;<br /> 我这边系统很破，处理速度也比这个快，也没有来不及处理<br /> wangbin579()&nbsp;10:34:45&nbsp;<br /> 看看我的：<br /> wangbin579()&nbsp;10:34:47&nbsp;<br /> [root@hz0-12-157&nbsp;~]#&nbsp;time&nbsp;tcpdump&nbsp;-i&nbsp;any&nbsp;tcp&nbsp;and&nbsp;port&nbsp;36524&nbsp;or&nbsp;3306&nbsp;-w&nbsp;3306.pcap&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br /> tcpdump:&nbsp;listening&nbsp;on&nbsp;any,&nbsp;link-type&nbsp;LINUX_SLL&nbsp;(Linux&nbsp;cooked),&nbsp;capture&nbsp;size&nbsp;65535&nbsp;bytes<br /> 294663&nbsp;packets&nbsp;captured<br /> 295432&nbsp;packets&nbsp;received&nbsp;by&nbsp;filter<br /> 693&nbsp;packets&nbsp;dropped&nbsp;by&nbsp;kernel
  </p>
  
  <p>
    real&nbsp;&nbsp;&nbsp;&nbsp;0m17.676s<br /> user&nbsp;&nbsp;&nbsp;&nbsp;0m0.897s<br /> sys&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0m3.502s<br /> wangbin579()&nbsp;10:35:52&nbsp;<br /> 量比你大7倍多，也没有出现来不及处理啊，当然我的是物理机，3G内存，<br /> siu&sup1;&ordm;&ordm;&ordm;&ordm;&ordm;&ordm;&ordm;()&nbsp;10:36:59&nbsp;<br /> 呃<img loading="lazy" decoding="async" height="25" src="file:///C:\Users\KAMUSZ~1\AppData\Local\Temp\ksohtml\wps_clip_image-30198.png" width="25" />&nbsp;那你觉得这个差值不是来不及处理的包么？。我觉得应该还是来不及处理的。我在想，可能是写到的磁盘文件系统是NFS之类的&nbsp;&#8230;.我继续排查一下。<br /> wangbin579()&nbsp;10:37:43&nbsp;<br /> 有可能，我的是写入本地磁盘。<br /> wangbin579()&nbsp;10:37:58&nbsp;<br /> 你这种情况，我还是第一次碰到<br /> siu&sup1;&ordm;&ordm;&ordm;&ordm;&ordm;&ordm;&ordm;()&nbsp;10:39:05&nbsp;<br /> 我先去运维那边了解下情况&#8230;多谢啦&nbsp;<img loading="lazy" decoding="async" height="25" src="file:///C:\Users\KAMUSZ~1\AppData\Local\Temp\ksohtml\wps_clip_image-16870.png" width="25" /><br /> wangbin579()&nbsp;10:39:18&nbsp;<br /> 算涨见识了，还以为一般dropped&nbsp;by&nbsp;kernel为0就代表不丢包呢，居然还有你这种情况。<br /> 你可以看看抓包文件，session是不是很多不完整，如果不完整，你的推测是对的<br /> siu&sup1;&ordm;&ordm;&ordm;&ordm;&ordm;&ordm;&ordm;()&nbsp;10:39:58&nbsp;<br /> 嗯。呵呵~~&nbsp;做IT，每天都会碰到挑战宇宙规律的现象。<br /> siu&sup1;&ordm;&ordm;&ordm;&ordm;&ordm;&ordm;&ordm;()&nbsp;10:40:07&nbsp;<br /> <img loading="lazy" decoding="async" height="25" src="file:///C:\Users\KAMUSZ~1\AppData\Local\Temp\ksohtml\wps_clip_image-6803.png" width="25" /><br /> мe(～&nbsp;o&nbsp;мe(632813052)&nbsp;10:41:09&nbsp;<br /> 呵呵<br /> wangbin579()&nbsp;10:41:24&nbsp;<br /> 其实，网络方面的问题，最复杂了。<br /> 我现在已经陷入到网络的汪洋大海之中了，各种各样的问题都会有，而且没有尽头。<br /> 早知道如此，3年前我就不搞这一块了<br /> siu&sup1;&ordm;&ordm;&ordm;&ordm;&ordm;&ordm;&ordm;()&nbsp;10:42:30&nbsp;<br /> 同感。写一点点代码，都非常难以调试。各种认为理所当然的假设，通通是bug的温床
  </p>
  
  <p>
    @wangbin579&nbsp;&nbsp;麻烦你在tcpdump前加个time，。。把输出贴出来。我好像看出问题来了。
  </p>
  
  <p>
    [root@hz0-12-157&nbsp;~]#&nbsp;time&nbsp;tcpdump&nbsp;-i&nbsp;any&nbsp;tcp&nbsp;and&nbsp;port&nbsp;36524&nbsp;or&nbsp;3306&nbsp;-w&nbsp;3306.pcap&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br /> tcpdump:&nbsp;listening&nbsp;on&nbsp;any,&nbsp;link-type&nbsp;LINUX_SLL&nbsp;(Linux&nbsp;cooked),&nbsp;capture&nbsp;size&nbsp;65535&nbsp;bytes<br /> 294663&nbsp;packets&nbsp;captured<br /> 295432&nbsp;packets&nbsp;received&nbsp;by&nbsp;filter<br /> 693&nbsp;packets&nbsp;dropped&nbsp;by&nbsp;kernel
  </p>
  
  <p>
    real&nbsp;&nbsp;&nbsp;&nbsp;0m17.676s<br /> user&nbsp;&nbsp;&nbsp;&nbsp;0m0.897s<br /> sys&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0m3.502s<br /> wangbin579()&nbsp;10:56:03&nbsp;<br /> 不是加了time了吗？<br /> wangbin579()&nbsp;10:57:15&nbsp;<br /> [root@hz0-12-157&nbsp;~]#&nbsp;time&nbsp;time&nbsp;tcpdump&nbsp;-i&nbsp;any&nbsp;tcp&nbsp;and&nbsp;port&nbsp;36524&nbsp;or&nbsp;3306&nbsp;-w&nbsp;3306.pcap<br /> tcpdump:&nbsp;listening&nbsp;on&nbsp;any,&nbsp;link-type&nbsp;LINUX_SLL&nbsp;(Linux&nbsp;cooked),&nbsp;capture&nbsp;size&nbsp;65535&nbsp;bytes<br /> ^C202061&nbsp;packets&nbsp;captured<br /> 202523&nbsp;packets&nbsp;received&nbsp;by&nbsp;filter<br /> 369&nbsp;packets&nbsp;dropped&nbsp;by&nbsp;kernel<br /> 0.66user&nbsp;2.50system&nbsp;0:11.99elapsed&nbsp;26%CPU&nbsp;(0avgtext+0avgdata&nbsp;24208maxresident)k<br /> 0inputs+105656outputs&nbsp;(0major+660minor)pagefaults&nbsp;0swaps
  </p>
  
  <p>
    real&nbsp;&nbsp;&nbsp;&nbsp;0m11.999s<br /> user&nbsp;&nbsp;&nbsp;&nbsp;0m0.661s<br /> sys&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0m2.506s<br /> wangbin579()&nbsp;10:57:26&nbsp;<br /> 加两个，结果如上<br /> siu&sup1;&ordm;&ordm;&ordm;&ordm;&ordm;&ordm;&ordm;()&nbsp;10:59:29&nbsp;<br /> 问题找到的。我这边运行的tcpdump，根本就没有抢到cpu时间来处理.<br /> wangbin579()&nbsp;11:00:05&nbsp;<br /> <img loading="lazy" decoding="async" height="25" src="file:///C:\Users\KAMUSZ~1\AppData\Local\Temp\ksohtml\wps_clip_image-21252.png" width="25" /><br /> siu&sup1;&ordm;&ordm;&ordm;&ordm;&ordm;&ordm;&ordm;()&nbsp;11:00:06&nbsp;
  </p>
  
  <p>
    Real&nbsp;&nbsp;0m3.914s
  </p>
  
  <p>
    User&nbsp;&nbsp;0m0.008s
  </p>
  
  <p>
    Sys&nbsp;&nbsp;&nbsp;0m0.000s
  </p>
  
  <p>
    跑了4秒钟，用户空间才抢到0.008秒，内核态几乎是0&nbsp;&#8230;.<br /> siu&sup1;&ordm;&ordm;&ordm;&ordm;&ordm;&ordm;&ordm;()&nbsp;11:00:25&nbsp;<br /> 那个差值确实是没有来得及处理的包的数量。<br /> wangbin579()&nbsp;11:00:41&nbsp;<br /> 奥，那你系统这么繁忙啊
  </p>
  
  <p>
    siu&sup1;&ordm;&ordm;&ordm;&ordm;&ordm;&ordm;&ordm;()&nbsp;11:02:22&nbsp;<br /> 所以，解决了一个问题又会有新的颠覆宇宙规律的问题&#8230;系统负载很高，但cpu使用率很低。。
  </p>
  
  <p>
    <span style="color: rgb(0, 0, 0); font-family: Verdana, Geneva, sans-serif; font-size: 16px; line-height: 22px;">copyright ykyi.net</span>
  </p>
  
  <p>
    &nbsp;
  </p>
</div>