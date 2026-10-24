---
title: git小技巧，gitignore只忽略当前目录下的某文件等等
author: kamus
date: 2014-07-28T08:09:14+00:00
wpid: 1261
categories:
  - Tech Articles
tags:
  - git

---
<font size="3">#. 编写git的gitignore文件时如何只忽略当前目录下的某文件呢</font>

<font size="3">在文件名前加斜线&nbsp;/ 即可</font>

&nbsp;

<font size="3"># git pull如何从remote中拉下来所有分支</font>

<font size="3">git pull &#8211;all</font>

<font size="3">git branch -a 查看目前所有分支，包括tracking branch</font>

<font size="3">再用 git branch &#8211;track branch_name start_point 开一个本地分支，并且设好该本地分支的upstream</font>

&nbsp;

<font size="3"># git 10小时<strong>免输git密码</strong></font>

<pre style="margin-top: 0px; padding: 5px; border: 0px; overflow: auto; width: auto; max-height: 600px; font-family: Consolas, Menlo, Monaco, 'Lucida Console', 'Liberation Mono', 'DejaVu Sans Mono', 'Bitstream Vera Sans Mono', 'Courier New', monospace, sans-serif; word-wrap: normal; color: rgb(34, 34, 34); background-color: rgb(238, 238, 238);"><code style="margin: 0px; padding: 0px; border: 0px; font-family: Consolas, Menlo, Monaco, 'Lucida Console', 'Liberation Mono', 'DejaVu Sans Mono', 'Bitstream Vera Sans Mono', 'Courier New', monospace, sans-serif; white-space: inherit;">git config --global credential.helper "cache --timeout=36000"</code></pre>

<font size="3">如果需要清空存下来的密码：</font>

git config &#8211;global &#8211;unset credential.helper