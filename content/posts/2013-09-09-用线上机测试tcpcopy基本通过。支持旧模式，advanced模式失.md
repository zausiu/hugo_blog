---
title: 用线上机测试tcpcopy基本通过。支持旧模式，Advanced模式失败
author: kamus
date: 2013-09-09T01:54:06+00:00
wpid: 999
categories:
  - Uncategorized
tags:
  - tcpcopy

---
<p class="p0">
  <b><span style="font-family:宋体">测试结果介绍：</span><span lang="EN-US"><o:p></o:p></span></b>
</p>

<p class="p0">
  <span lang="EN-US">&nbsp;</span>
</p>

<p class="p0">
  <span lang="EN-US" style="color:blue">tcpcopy</span><span style="font-family:宋体;color:blue">在编译期配置成使用</span><span lang="EN-US" style="color:blue">NFQueue</span><span style="font-family:宋体;color:blue">模式，用</span><span lang="EN-US" style="color:blue">Raw Socket</span><span style="font-family:宋体;<br /><br />
color:blue">抓包。线上机的流量被成功复制并导向测试机。经改动的<span lang="EN-US">tcpd</span>初期工作正常。</span><span lang="EN-US" style="color:blue"><o:p></o:p></span>
</p>

<p class="p0">
  <span style="font-family:宋体">改动版的</span><span lang="EN-US">tcpd(</span><span style="font-family:宋体">实际上是一个</span><span lang="EN-US">echo</span><span style="font-family:宋体">服务器</span><span lang="EN-US">)</span><span style="font-family:宋体">。测试机上的</span><span lang="EN-US">tcpd</span><span style="font-family:宋体">把收到的报文被打印到日志文件。但日志文件到</span><span lang="EN-US">6M</span><span lang="EN-US" style="font-family:宋体">+</span><span style="font-family:宋体">大小的时候，就停止打印。目前还没有查到原因，可能是改动后的<span lang="EN-US">tcpd</span>的</span><span lang="EN-US">Bug</span><span style="font-family:宋体">。此时，</span><span lang="EN-US">tcpdump</span><span style="font-family:宋体">仍然抓到大量从线上机复制来的真实流量到达测试机。<span lang="EN-US">tcpcopy</span>应该是工作正常的。<span lang="EN-US"><o:p></o:p></span></span>
</p>

<p class="p0">
  <span lang="EN-US" style="font-family:宋体">&nbsp;</span>
</p>

<p class="p0">
  <span lang="EN-US" style="font-family:宋体;color:blue">tcpcopy</span><span style="font-family:宋体;color:blue">被编译成使用</span><span lang="EN-US" style="color:blue">libpcap</span><span style="font-family:宋体;color:blue">抓包时</span><span style="font-family:宋体;color:red">不能</span><span style="font-family:宋体;<br /><br />
color:blue">在线上机上正常工作。</span><span lang="EN-US" style="font-family:宋体">tcpdump</span><span style="font-family:宋体">没有抓到预期从线上机复制到测试机的报文。原因是：线上机</span><span lang="EN-US">10.130.68.100</span><span style="font-family:宋体">上的真实流量从网络接口</span><span lang="EN-US">tunl0:0</span><span style="font-family:宋体">进入，从网络接口</span><span lang="EN-US">eth1</span><span style="font-family:宋体">发出。分析</span><span lang="EN-US">tcpd</span><span style="font-family:宋体">的日志发现，</span><span lang="EN-US">tcpd</span><span style="font-family:宋体">使用</span><span lang="EN-US">libpcap</span><span style="font-family:宋体">只拿到</span><span lang="EN-US">tunl0</span><span style="font-family:宋体">的</span><span lang="EN-US">IP</span><span style="font-family:宋体">，没有发现</span><span lang="EN-US">tunl0:0</span><span style="font-family:宋体">的</span><span lang="EN-US">IP</span><span style="font-family:宋体">。需要了解</span><span lang="EN-US">IP</span><span style="font-family:宋体">隧道，和</span><span lang="EN-US">libpcap</span><span style="font-family:宋体">库的相关知识，有可能解决这个问题。<span lang="EN-US"><o:p></o:p></span></span>
</p>

<p class="p0">
  <span lang="EN-US">&nbsp;</span>
</p>

<p class="p0">
  <span style="font-family:宋体;color:blue">编译成使用<span lang="EN-US">Raw Socket</span>抓包，和</span><span lang="EN-US" style="color:blue">Advanced</span><span style="font-family:宋体;color:blue">模式时，<span lang="EN-US">tcpcopy</span>启动失败，错误日志显示</span><span lang="EN-US" style="color:blue">Advanced</span><span style="font-family:宋体;<br /><br />
color:blue">模式只能使用</span><span lang="EN-US" style="color:blue">libpcap</span><span style="font-family:宋体;color:blue">库抓包。</span><span style="font-family:宋体">因此，只有在解决</span><span lang="EN-US">libpcap</span><span style="font-family:宋体">正确识别</span><span lang="EN-US">tunl0:0</span><span style="font-family:宋体">网络接口后，才能在线上机上运行</span><span lang="EN-US">tcpcopy</span><span style="font-family:宋体">。</span>
</p>

<p class="p0">
  <span lang="EN-US">&nbsp;</span>
</p>

<p class="p0">
  <b><span style="font-family:宋体">预备知识：</span><span lang="EN-US"><o:p></o:p></span></b>
</p>

<p class="p0">
  <span lang="EN-US" style="font-family:宋体">Tcpcopy</span><span style="font-family:宋体">可以编译成用</span><span lang="EN-US">libpcap</span><span style="font-family:宋体">抓包或者使用</span><span lang="EN-US">Raw Socket</span><span style="font-family:宋体">抓包。</span><span lang="EN-US">Libpcap</span><span style="font-family:宋体">库是</span><span lang="EN-US">tcpdump</span><span style="font-family:宋体">使用的抓包库，</span><span lang="EN-US">Raw Socket</span><span style="font-family:宋体">是操作系统内建的功能。<span lang="EN-US"><o:p></o:p></span></span>
</p>

<p class="p0">
  <span style="font-family:宋体">官方文档建议用</span><span lang="EN-US">libpcap</span><span style="font-family:宋体">抓包，以获得更高性能和较低丢包率。<span lang="EN-US"><o:p></o:p></span></span>
</p>

<p class="p0">
  <span lang="EN-US" style="font-family:宋体">&nbsp;</span>
</p>

<p class="p0">
  <span lang="EN-US" style="font-family:宋体">Tcpcopy</span><span style="font-family:宋体">在编译期指定工作模式。</span><span lang="EN-US">tcpcopy</span><span style="font-family:宋体">目前有两种工作模式，一种使用</span><span lang="EN-US">IPQueue</span><span style="font-family:宋体">技术或者</span><span lang="EN-US">NFQueue</span><span style="font-family:宋体">技术。</span><span lang="EN-US">NFQueue</span><span style="font-family:宋体">技术是用来替代</span><span lang="EN-US">IPQueue</span><span style="font-family:宋体">技术的。我们目前使用的</span><span lang="EN-US">tlinux</span><span style="font-family:宋体">，内建了</span><span lang="EN-US">NFQueue</span><span style="font-family:宋体">内核模块，没有开启</span><span lang="EN-US">IPQueue</span><span style="font-family:宋体">模块。因为<span lang="EN-US">NFQueue</span>是内建的即<span lang="EN-US">CONF_XXXXXX = y</span>，而不是编译成模块，即<span lang="EN-US">CONF_XXXXX = m, </span>所以我们在环境中不需要使用<span lang="EN-US">modprobe </span>加载<span lang="EN-US">IPQueue</span>或者<span lang="EN-US">NFQueue</span>模块。忽略官方文档中提到的<span lang="EN-US">modprobe ip_queue</span>。<span lang="EN-US"><o:p></o:p></span></span>
</p>

<p class="p0">
  <span lang="EN-US">&nbsp;</span>
</p>

<p class="p0">
  <b><span style="font-family:宋体">测试步骤：<span lang="EN-US"><o:p></o:p></span></span></b>
</p>

<p class="p0">
  <span lang="EN-US" style="font-family:宋体">&nbsp;</span>
</p>

<p class="p0">
  <span style="font-family:宋体">使用<span lang="EN-US">NFQueue</span>模式：<span lang="EN-US"><o:p></o:p></span></span>
</p>

<p class="p0">
  <span style="font-family:宋体">线上机：<span lang="EN-US">10.130.68.100<o:p></o:p></span></span>
</p>

<p class="p0">
  <span style="font-family:宋体">编译<span lang="EN-US">tcpcopy</span>时指定使用</span><span lang="EN-US">NFQueue</span><span style="font-family:宋体">。<span style="color:blue">不要指定 </span></span><span lang="EN-US" style="color:blue">&#8211;enable-pcap</span><span style="font-family:宋体">，则默认使用</span><span lang="EN-US">raw socket</span><span style="font-family:宋体">抓包。用</span><span lang="EN-US">pcap</span><span style="font-family:宋体">抓包时识别不到网络接口</span><span lang="EN-US">tunl0:0</span><span style="font-family:宋体">，而</span><span lang="EN-US">tunl0:0</span><span style="font-family:宋体">是真实流量的入口。<span lang="EN-US"><o:p></o:p></span></span>
</p>

<p class="p0">
  <span lang="EN-US" style="font-family:宋体"># ./configure &#8211;enable-nfqueue <o:p></o:p></span>
</p>

<p class="p0">
  <span lang="EN-US" style="font-family:宋体">#./make<o:p></o:p></span>
</p>

<p class="p0">
  <span style="font-family:宋体">生成的</span><span lang="EN-US">tcpcopy</span><span style="font-family:宋体">在 </span><span lang="EN-US">src/tcpcopy </span><span style="font-family:宋体">目录下。<span lang="EN-US"><o:p></o:p></span></span>
</p>

<p class="p0">
  <span style="font-family:宋体">运行</span><span lang="EN-US">tcpcopy</span><span style="font-family:宋体">命令，把流量复制到测试机：<span lang="EN-US"><o:p></o:p></span></span>
</p>

<p class="p0">
  <span lang="EN-US" style="font-family:宋体"># ./tcpcopy -x 80-10.213.243.156 <o:p></o:p></span>
</p>

<p class="p0">
  <span style="font-family:宋体">测试机：<span lang="EN-US">10.213.243.156<o:p></o:p></span></span>
</p>

<p class="p0">
  <span style="font-family:宋体">编译</span><span lang="EN-US">tcpcopy</span><span style="font-family:宋体">时同样指定</span><span lang="EN-US">&#8211;enable-nfqueue</span><span style="font-family:宋体">，不要指定</span><span lang="EN-US">&#8211;enable-pcap</span><span style="font-family:宋体">。然后运行</span><span lang="EN-US">intercept</span><span lang="EN-US" style="font-family:宋体"><o:p></o:p></span>
</p>

<p class="p0">
  <span lang="EN-US" style="font-family:宋体"># ./intercept<o:p></o:p></span>
</p>

<p class="p0">
  <span lang="EN-US" style="font-family:宋体">&nbsp;</span>
</p>

<p class="p0">
  <span style="font-family:宋体">使用</span><span lang="EN-US">Advanced</span><span style="font-family:宋体">模式：<span lang="EN-US"><o:p></o:p></span></span>
</p>

<p class="p0">
  <span style="font-family:宋体">因为暂时未能解决用</span><span lang="EN-US">libpcap</span><span style="font-family:宋体">识别到网络设备</span><span lang="EN-US">tunel0:0</span><span style="font-family:宋体">的问题，实际上</span><span lang="EN-US">Advanced</span><span style="font-family:宋体">模式暂时不能工作。根据以前的使用经验，用</span><span lang="EN-US">Advanced</span><span style="font-family:宋体">模式时需要注意两点：<span lang="EN-US"><o:p></o:p></span></span>
</p>

<p class="p0">
  <span lang="EN-US" style="font-family:宋体">1. </span><span style="font-family:宋体">在</span><span lang="EN-US">./configure</span><span style="font-family:宋体">时指定 </span><span lang="EN-US">&#8211;enable-advaned </span><span style="font-family:宋体">和 </span><span lang="EN-US">&#8211;enable-pcap</span><span style="font-family:宋体">。<span lang="EN-US"><o:p></o:p></span></span>
</p>

<p class="p0">
  <span lang="EN-US" style="font-family:宋体">2. Advanced</span><span style="font-family:宋体">模式需要两台测试机，需要设成一条路由把复制后的真实流量导向测试机。需要更改默认路由：删掉当前的默认路由，新的默认路由从正确的网卡指向测试机</span><span lang="EN-US">2</span><span style="font-family:宋体">的</span><span lang="EN-US">IP</span><span style="font-family:宋体">。<span lang="EN-US"><o:p></o:p></span></span>
</p>

<p class="p0">
  <span lang="EN-US" style="font-family:宋体"># route del default<o:p></o:p></span>
</p>

<p class="p0">
  <span lang="EN-US" style="font-family:宋体"># route add default gw 10.213.243.156 dev eth1</span>
</p>

<p class="p0">
  <span lang="EN-US" style="font-family:宋体"><o:p></o:p></span><span style="color: rgb(0, 0, 0); font-family: Verdana, Geneva, sans-serif; font-size: 16px; line-height: 22px;">copyright ykyi.net</span><span lang="EN-US" style="font-family:宋体"><o:p></o:p></span>
</p>