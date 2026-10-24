---
title: 安装MathJax-LaTeX插件，让wordpress显示数学公式
author: kamus
date: 2018-11-13T09:14:27+00:00
excerpt: 安装MathJax-LaTeX插件，让wordpress显示数学公式
wpid: 1483
meta_keywords:
  - wordpress,MathJax-LaTeX,MathJax
categories:
  - Tech Articles
tags:
  - math

---
最近看统计学，涉及很多数学公式。于是，想找到一款wordpress的插件可以显示数学公司。

当然，于是就找到了 **MathJax-LaTex**这个插件。虽然插件名字中有LaTex，但实际上不仅仅可以用LaTex语法描述数学公式，亦可用AsciiMath，以及MathML。  
本以为像其它所有wordpress插件一样，安装很简单，很容易就能上手使用。没想到还是花了一些时间。

MathJax-LaTex插件依赖MathJax这个javascript开源工程。原因貌似是MathJax默认用的CDN在大陆被墙了，还是因为浏览器的同源策略被浏览器禁了??我懒得重现排查真正原因了。总之，我用MathJax-LaTex默认配置没有成功，于是我自己手动下载并安装到自己的服务器，运行OK。

  1. 首先到 <https://github.com/mathjax/MathJax>{.wp-editor-md-post-content-link} 下载源代码。熟悉git的同学可以用git下载，亦可用右边的 _Clone or Dowload_ 按钮下载zip包。
  2. 把zip包上传到自己的服务器，找一个目录解压缩。
  3. 打开MathJax-LaTex的配置web页面，如下图如示，去掉Use MathJax CDN Service 的勾，不要用MathJax自己的CDN；然后，在Custom MathJax location选项中填上自己的路径。假如刚才zip包MathJax解压缩到的目录是/tools，那么就填上 _/tools/MathJax-2.7.5/MathJax.js_ 。  
    [<img decoding="async" src="http://ykyi.net/zausiu/imgs/MathJax-LaTex.png" alt="MathJax-LaTex-Conf" title="MathJax-LaTex-Conf" />][1]{.wp-editor-md-post-content-link}
  4. 然后创建一篇新博文，现在可以录入数学公式啦。装逼必备！比如下面的伯努利分布的公式： [mathjax]

$$b(x;n,p) = {n \choose x} p^k (1-p)^{ n-x}$$

要输入上述方程式，在文章开头输入**[mathJax]** ,这个标志让MathJax-LaTex插件加载显示数学公式相关的javascript代码。然后敲两个美元号 `$$`，敲入公式 b(x;n,p) = {n \choose k} p^k (1-p)^{ n-k}，再敲入两个美元号结尾。即用双美元号`$$`把公式围起来。亦可用`[`latex`][`/latex`]`这对标签把公式围起来。这对标签这里的公式描述用了 asciiMath语法. n choose k即一个组合。在网上搜索相关语法参考。

在这个页面可以看到更多用MathJax显示的数学公式的例子，用浏览器的查看源代码功能(ctrl-u)查看使用的语法：  
使用LaTex语法： <http://ykyi.net/zausiu/MathJax-2.7.5/test/sample.html>{.wp-editor-md-post-content-link}  
使用AsciiMath语法： <http://ykyi.net/zausiu/MathJax-2.7.5/test/sample-asciimath.html>{.wp-editor-md-post-content-link}  
使用MathML语法：<http://ykyi.net/zausiu/MathJax-2.7.5/test/sample-mml.html>{.wp-editor-md-post-content-link}

 [1]: http://ykyi.net/zausiu/imgs/MathJax-LaTex.png "MathJax-LaTex-Conf"