---
title: 使用Git的submodule功能管理第三方库
author: kamus
date: 2014-01-16T06:40:00+00:00
wpid: 1128
categories:
  - Tech Articles
tags:
  - git

---
<p align="left">
  <span style="font-size:14px;"><span style="font-family:arial,helvetica,sans-serif;">用Git的Submodule功能来管理代码中使用的其它库，还是满方便的。主要用到三个命令:</span></span>
</p>

<p align="left">
  <span style="font-size:14px;"><span style="font-family:arial,helvetica,sans-serif;">Git submodule add, git submodule init, git submodule update.</span></span>
</p>

<p align="left">
  <span style="font-size:14px;"><span style="font-family:arial,helvetica,sans-serif;">git submodule init to initialize your local configuration file and git submodule update to fetch all the data from that project and check out the appropriate commit listed in your superproject.</span></span>
</p>

<p align="left">
  <span style="font-size:14px;"><span style="font-family:arial,helvetica,sans-serif;">还有两个查看相关信息的命令git submodule summary,和 git submodule status.</span></span>
</p>

<p align="left">
  <span style="font-size:14px;"><span style="font-family:arial,helvetica,sans-serif;">Git的submodule功能带来的好处和坏处都很多，网上有大量的贴子反对使用git submodule。</span></span>
</p>

<p align="left">
  <span style="font-size:14px;"><span style="font-family:arial,helvetica,sans-serif;">我觉有限制地，在以下场景用git submodule管理第三方库的代码还是很不错。</span></span>
</p>

<p align="left" style="margin-left:18pt;">
  <span style="font-size:14px;"><span style="font-family:arial,helvetica,sans-serif;">1.&nbsp;&nbsp;&nbsp; 你使用的第三方库更新非常慢，甚至不更新，它的接口很稳定。比如：管理vim的插件们。</span></span>
</p>

<p align="left" style="margin-left:18pt;">
  <span style="font-size:14px;"><span style="font-family:arial,helvetica,sans-serif;">2.&nbsp;&nbsp;&nbsp; 第三方库以比较固定的周期更新。于是，过一段时间再把上游的代码拉到submodule上来。</span></span>
</p>

<p align="left" style="margin-left:18pt;">
  <span style="font-size:14px;"><span style="font-family:arial,helvetica,sans-serif;">3.&nbsp;&nbsp;&nbsp; 第三方库虽然更新很快，但我过一段时间才拉取上游代码也无所谓。</span></span>
</p>

<p align="left" style="margin-left:18pt;">
  <span style="font-size:14px;"><span style="font-family:arial,helvetica,sans-serif;">如果单开一个git clone管理第三方库，与自己的项目平行，当然也是可以的。但这样有个问题是，别人git clone了你的项目，还需要再git clone一次你的项目依赖的项目，并放在适当的相对路径上。而使用git submodule *时，你的项目和你依赖的库是层级关系，有条理得多。</span></span>
</p>

<p align="left" style="margin-left:18pt;">
  &nbsp;
</p>

<p align="left" style="margin-left:18pt;">
  <span style="font-size:14px;"><span style="font-family:arial,helvetica,sans-serif;">还有一种方式是把第三方库的代码合并到自己的代码中。这样做的坏处是显而易见的，如果你要合并上游代码的FIX或功能加强，都非常的麻烦。大多数人是不会去做这个同步的，于是代码会被手动复制，越来越多的细微改动分散在各个不同的项目的相同/相近代码中。一片混乱&hellip;.</span></span>
</p>

<p align="left">
  <span style="font-size:14px;"><strong>使用Git Submodule时忽略Submodule的改动：</strong></span>
</p>

<p align="left">
  如果submodule中有生成新文件。在父工程(superproject)中用git status，就总会提醒你git submodule子模块有还没被跟踪的文件。
</p>

<p align="left">
  比如：一次make会生成很多.o，.dep文件。比如用git submodule管理vim插件会生成各种临时文件。你不想让git status提醒你，这多么烦人啊。
</p>

<p align="left">
  如下，git status总提醒我cpp-iniparser子模块有未跟踪的文件：
</p>

<p align="left" style="margin-left: 40px;">
  root@vicarious:/home/kamus/projs/horoscope# git status<br /> # On branch dev<br /> # Changes not staged for commit:<br /> # &nbsp; (use "git add <file>&#8230;" to update what will be committed)<br /> # &nbsp; (use "git checkout &#8212; <file>&#8230;" to discard changes in working directory)<br /> # &nbsp; (commit or discard the untracked or modified content in submodules)<br /> #<br /> #&nbsp;&nbsp; &nbsp;modified: &nbsp; configuration.cpp<br /> #&nbsp;&nbsp; &nbsp;modified: &nbsp; configuration.h<br /> #&nbsp;&nbsp; &nbsp;modified: &nbsp; cpp-iniparser (untracked content)
</p>

<p align="left">
  如何让git忽略到这个提醒呢，解决方法是编辑父工程中的.gitmodules文件。加入 ignore = dirty。如下：
</p>

<p align="left" style="margin-left: 40px;">
  [submodule &#8220;cpp-iniparser&#8221;]<br /> &nbsp;&nbsp; &nbsp;path = cpp-iniparser<br /> &nbsp;&nbsp; &nbsp;url = https://github.com/zausiu/cpp-iniparser<br /> &nbsp;&nbsp; &nbsp;ignore = dirty
</p>

<p style="margin-left: 40px;">
  &nbsp;
</p>

<p align="left">
  <span style="font-size:18px;"><strong style="font-size: 14px; line-height: 1.6em;">git clone的代码里面有submodule，目录是空的。怎么clone子模块submodule的代码</strong></span>
</p>

对于git 1.6.5以后的版本，使用clone的&#8211;recursive，如下：

git clone &#8211;recursive git://github.com/foo/bar.git

对于老旧的git，可以使用git submodule init和git submodule update

比如：

git clone git://github.com/foo/bar.git

// 此处可以要先cd到子模块的目录，较新的git则不需要cd  
git submodule init  
git submodule update

<strong style="font-size: 13px; line-height: 1.6em;"><span style="font-size: 14px;"><span style="font-family: arial, helvetica, sans-serif;">git submodule status显示的HASH代码前的横杠-是什么意思</span></span></strong>

<span style="font-size: 14px;"><span style="font-family: arial, helvetica, sans-serif;">表示对应的子模块submodule还没有下载到本地。</span></span>

<strong style="font-size: 13px; line-height: 1.6em;"><span style="font-size: 14px;"><span style="font-family: arial, helvetica, sans-serif;">git怎么删除一个子模块submodule</span></span></strong>

<span style="font-size: 14px;"><span style="font-family: arial, helvetica, sans-serif;">step 1: 删除.gitmodules文件中子模块的对应项</span></span>

<span style="font-size: 14px;"><span style="font-family: arial, helvetica, sans-serif;">step 2: 删除.git/config文件中子模块的对应项</span></span>

<span style="font-size: 14px;"><span style="font-family: arial, helvetica, sans-serif;">step 3:git rm &#8230;</span></span>

**<span style="font-size: 14px;"><span style="font-family: arial, helvetica, sans-serif;">git submoduler的160000什么意思？</span></span>**

<font face="arial, helvetica, sans-serif"><span style="font-size: 14px; line-height: 14.9333333969116px;">当在包含有submodule的父工程中git commit以后，会有类似create mode 160000 submoduleName 的提示，这个160000的意思是：this is a special mode in git that basically means you're recording a commit as a commit as a directory entry rather than a subdirectory or a file.</span></font>

**<font face="arial, helvetica, sans-serif"><span style="font-size: 14px; line-height: 14.9333333969116px;">其它有用的git submodule命令:</span></font>**

git diff &#8211;submodule: you can see that the submodule was updated and get a list of commits that were added to it

git submodule update &#8211;remote means: git goes into your submodules and fetch(git fetch) and update(git merge origin/master) for you.

git submodule update &#8211;remote &#8211;merge or &#8211;rebase

git submodule foreach 'git stash'; git submodule foreach 'git checkout -b featureA'

<p align="left">
  <strong style="line-height: 1.6em;"><span style="font-size:14px;"><span style="font-family:arial,helvetica,sans-serif;">使用Git Submodules需要注意的地方：GOTCHA</span></span></strong>
</p>

<p align="left" style="margin-left:18pt;">
  <span style="font-size:14px;"><span style="font-family:arial,helvetica,sans-serif;">1.&nbsp;&nbsp;&nbsp; 如果你修改了submodule的代码，那必须先commit submodule的这些修改，再到父工程(superproject)中提交commit。</span></span>
</p>

<p align="left" style="margin-left:18pt;">
  <span style="font-size:14px;"><span style="font-family:arial,helvetica,sans-serif;">2.&nbsp;&nbsp;&nbsp; Git 在父工程中用git update会覆盖子模块的未提交的更新。</span></span>
</p>

<p align="left" style="margin-left:18pt;">
  <span style="font-size:14px;"><span style="font-family:arial,helvetica,sans-serif;">3.&nbsp;&nbsp;&nbsp; 如果手动修改了父工程目录下的.gitmodules文件，那么需要用git submodule sync来更新.git/config文件中的配置。</span></span>
</p>

<p align="left" style="margin-left:18pt;">
  <span style="font-size:14px;"><span style="font-family:arial,helvetica,sans-serif;">4. When run git submodule update, If your forget the &#8211;rebase or &#8211;merge.&nbsp;Git will just update the submodule to whatever is on the server and reset your project to a detached HEAD state.</span></span>
</p>

<p align="left" style="margin-left:18pt;">
  <span style="font-size:14px;"><span style="font-family:arial,helvetica,sans-serif;">copyright ykyi.net</span></span>
</p>