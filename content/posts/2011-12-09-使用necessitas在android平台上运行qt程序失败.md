---
title: 使用Necessitas在Android平台上运行Qt程序失败
author: kamus
date: 2011-12-09T12:31:21+00:00
wpid: 274
categories:
  - Tech Articles
tags:
  - Qt

---
<div>
  <p>
    <strong>什么是&nbsp;<span style="font-family: Times New Roman;">Necessitas?</span></strong>
  </p>
  
  <p>
    Necessitas<span style="font-family: 宋体;">是</span><span style="font-family: Times New Roman;">Qt</span><span style="font-family: 宋体;">在</span><span style="font-family: Times New Roman;">Android</span><span style="font-family: 宋体;">操作系统上的一个移植，同时提供了</span><span style="font-family: Times New Roman;">Qt&nbsp;Creator</span><span style="font-family: 宋体;">与</span><span style="font-family: Times New Roman;">Android</span><span style="font-family: 宋体;">的集成。</span><span style="font-family: Times New Roman;">Necessitas</span><span style="font-family: 宋体;">计划为你提供了</span><span style="font-family: Times New Roman;">Android</span><span style="font-family: 宋体;">平台下的</span><span style="font-family: Times New Roman;">Qt,</span><span style="font-family: 宋体;">以及一个一流的平易近人的</span><span style="font-family: Times New Roman;">IDE</span><span style="font-family: 宋体;">，方便你在安卓平台下管理，开发，部署，运行&nbsp;</span><span style="font-family: Times New Roman;">&&nbsp;</span><span style="font-family: 宋体;">调试你的</span><span style="font-family: Times New Roman;">Qt</span><span style="font-family: 宋体;">应用。</span>
  </p>
  
  <p>
    <strong>什么是<span style="font-family: Times New Roman;">Minstro?</span></strong>
  </p>
  
  <p>
    <a href="http://sourceforge.net/p/necessitas/home/necessitas/">Necessitas</a>也是<span style="font-family: Times New Roman;">Ministro</span><span style="font-family: 宋体;">的官网。</span><span style="font-family: Times New Roman;">Ministro</span><span style="font-family: 宋体;">为</span><span style="font-family: Times New Roman;">LGPL&nbsp;Qt</span><span style="font-family: 宋体;">共享库提供了一个系统范围的下载器</span><span style="font-family: Times New Roman;">(downloader)</span><span style="font-family: 宋体;">和安装器</span><span style="font-family: Times New Roman;">(installer)</span><span style="font-family: 宋体;">。你可以在</span><span style="font-family: Times New Roman;">Andorid</span><span style="font-family: 宋体;">软体市场</span><a href="https://market.android.com/details?id=eu.licentia.necessitas.ministro">获得<span style="font-family: Times New Roman;">Ministro</span></a>。
  </p>
  
  <p>
    如何安装Necessitas&nbsp;SDK<span style="font-family: 宋体;">开发包</span><span style="font-family: Times New Roman;">?</span>
  </p>
  
  <p>
    相当地<span style="font-family: Times New Roman;">easy</span><span style="font-family: 宋体;">啊！</span><a href="http://sourceforge.net/projects/necessitas/files/">http://sourceforge.net/projects/necessitas/files/</a>&nbsp;下载<span style="font-family: Times New Roman;">sdk</span><span style="font-family: 宋体;">开发包。有</span><span style="font-family: Times New Roman;">linux,&nbsp;win,&nbsp;mac&nbsp;</span><span style="font-family: 宋体;">三个平台下的。安装过程傻瓜式&nbsp;</span><span style="font-family: Times New Roman;">next&nbsp;next&nbsp;next&nbsp;</span><span style="font-family: 宋体;">。哥尝试在</span><span style="font-family: Times New Roman;">Linux</span><span style="font-family: 宋体;">下安装出错了。安装程序没有加载起来。</span>
  </p>
  
  <p>
    zausiu@potassium:/tmp$&nbsp;./necessitas-0.3-online-sdk-installer-linux&nbsp;
  </p>
  
  <p>
    ./necessitas-0.3-online-sdk-installer-linux:&nbsp;error&nbsp;while&nbsp;loading&nbsp;shared&nbsp;libraries:&nbsp;libgobject-2.0.so.0:&nbsp;cannot&nbsp;open&nbsp;shared&nbsp;object&nbsp;file:&nbsp;No&nbsp;such&nbsp;file&nbsp;or&nbsp;directory
  </p>
  
  <p>
    &nbsp;
  </p>
  
  <p>
    我先尝试在<span style="font-family: Times New Roman;">deibian</span><span style="font-family: 宋体;">安装</span><span style="font-family: Times New Roman;">linux</span><span style="font-family: 宋体;">版本。结果安装文件启动时加载</span><span style="font-family: Times New Roman;">libglobject.so</span><span style="font-family: 宋体;">失败了！但是明明在</span><span style="font-family: Times New Roman;">/lib</span><span style="font-family: 宋体;">目录下啊！解决不了，唔知点解！就只好在</span><span style="font-family: Times New Roman;">win7</span><span style="font-family: 宋体;">下安装了</span><span style="font-family: Times New Roman;">windows</span><span style="font-family: 宋体;">版本。注意要勾选上装&nbsp;</span><span style="font-family: Times New Roman;">ant</span><span style="font-family: 宋体;">，如果你的系统里之前没有安装</span><span style="font-family: Times New Roman;">ant</span><span style="font-family: 宋体;">的话。装好</span><span style="font-family: Times New Roman;">ant</span><span style="font-family: 宋体;">后还要把</span><span style="font-family: Times New Roman;">ant</span><span style="font-family: 宋体;">的路径添加入环境变量里。</span>
  </p>
  
  <p>
    如何安装<span style="font-family: Times New Roman;">Android&nbsp;SDK</span><span style="font-family: 宋体;">开发包？</span>
  </p>
  
  <p>
    去官网下载了然后安装。简单地令人发指！！！哥不能讲怎么安装它，免得说我侮辱你的智慧。
  </p>
  
  <p>
    <a href="http://developer.android.com/sdk/index.html">http://developer.android.com/sdk/index.html</a>
  </p>
  
  <p>
    <strong>开始开发</strong>
  </p>
  
  <p>
    运行在安卓上的Qt<span style="font-family: 宋体;">程序被编译成共享对象</span><span style="font-family: Times New Roman;">(shared&nbsp;objects)</span><span style="font-family: 宋体;">。一个</span><span style="font-family: Times New Roman;">Java&nbsp;Launcher</span><span style="font-family: 宋体;">，已经集成在</span><span style="font-family: Times New Roman;">necessitas&nbsp;sdk</span><span style="font-family: 宋体;">里，会加载这个</span><span style="font-family: Times New Roman;">shared&nbsp;objects</span><span style="font-family: 宋体;">。当然，对于应用开发者，这个</span><span style="font-family: Times New Roman;">Java&nbsp;Launcher</span><span style="font-family: 宋体;">是完全透明的。要注意的是，</span><span style="font-family: Times New Roman;">Qt</span><span style="font-family: 宋体;">包含了很多互相引用的库，只有</span><span style="font-family: Times New Roman;">Android&nbsp;V1.6</span><span style="font-family: 宋体;">以上才支持这个</span><span style="font-family: Times New Roman;">functionality</span><span style="font-family: 宋体;">。</span>
  </p>
  
  <p>
    &nbsp;
  </p>
  
  <p>
    哈。最最重要的。尝试第一个将被部署到<span style="font-family: Times New Roman;">android</span><span style="font-family: 宋体;">上的</span><span style="font-family: Times New Roman;">Qt</span><span style="font-family: 宋体;">应用。用安装好的&nbsp;</span><span style="font-family: Times New Roman;">Necessitas&nbsp;Qt&nbsp;Creator</span><span style="font-family: 宋体;">创建了一个</span><span style="font-family: Times New Roman;">GUI</span><span style="font-family: 宋体;">程序。运行。。。运行。报错了！！！哭啊。</span>
  </p>
  
  <p>
    <span style="color: #800080;">ma-make:&nbsp;***&nbsp;[install_target]&nbsp;Error&nbsp;2</span>
  </p>
  
  <p>
    <span style="color: #800080;">The&nbsp;process&nbsp;"D:\necessitas\QtCreator\bin\ma-make.exe"&nbsp;exited&nbsp;with&nbsp;code&nbsp;2.</span>
  </p>
  
  <p>
    <span style="color: #800080;">Error&nbsp;while&nbsp;building&nbsp;project&nbsp;4android&nbsp;(target:&nbsp;Android)</span>
  </p>
  
  <p>
    <span style="color: #800080;">When&nbsp;executing&nbsp;build&nbsp;step&nbsp;'Copy&nbsp;application&nbsp;data'</span>
  </p>
  
  <p>
    用<span style="font-family: Times New Roman;">"</span>When&nbsp;executing&nbsp;build&nbsp;step&nbsp;'Copy&nbsp;application&nbsp;data'"google<span style="font-family: 宋体;">了一下。木有得到有价值的信息。不知道如何解决啊。哈</span><span style="font-family: Times New Roman;">~~</span><span style="font-family: 宋体;">那就不管了！！！</span>
  </p>
  
  <p>
    copyright ykyi.net
  </p>
  
  <p>
    &nbsp;
  </p>
</div>

&nbsp;