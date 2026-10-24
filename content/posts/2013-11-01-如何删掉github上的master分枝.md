---
title: 如何删掉github上的master分枝.
author: kamus
date: 2013-11-01T04:53:26+00:00
wpid: 1027
categories:
  - Tech Articles
tags:
  - git

---
<p style="text-align: justify; line-height: 20px; color: rgb(0, 0, 0); font-family: sans-serif; font-size: 16px;">
  假设，代码已经被clone到了本地。第一步要做的就是创建一个新的分支，比如placeholder，然后用-D从本地删除master分支。
</p>

<div class="highlight-python" style="color: rgb(0, 0, 0); font-family: sans-serif; font-size: 16px; line-height: normal;">
  <pre style="overflow-x: auto; overflow-y: hidden; padding: 5px; background-color: rgb(238, 255, 204); color: rgb(51, 51, 51); line-height: 15px; border-top-width: 1px; border-bottom-width: 1px; border-style: solid none; border-top-color: rgb(170, 204, 153); border-bottom-color: rgb(170, 204, 153);">git branch placeholder
git checkout placeholder
git branch -D master</pre>
</div>

<p style="text-align: justify; line-height: 20px; color: rgb(0, 0, 0); font-family: sans-serif; font-size: 16px;">
  如果现在删除github上的master，会报错：
</p>

<div class="highlight-python" style="color: rgb(0, 0, 0); font-family: sans-serif; font-size: 16px; line-height: normal;">
  <pre style="overflow-x: auto; overflow-y: hidden; padding: 5px; background-color: rgb(238, 255, 204); color: rgb(51, 51, 51); line-height: 15px; border-top-width: 1px; border-bottom-width: 1px; border-style: solid none; border-top-color: rgb(170, 204, 153); border-bottom-color: rgb(170, 204, 153);">git push origin :master</pre>
</div>

<p style="text-align: justify; line-height: 20px; color: rgb(0, 0, 0); font-family: sans-serif; font-size: 16px;">
  报错结果大概是这样：
</p>

<div class="highlight-python" style="color: rgb(0, 0, 0); font-family: sans-serif; font-size: 16px; line-height: normal;">
  <pre style="overflow-x: auto; overflow-y: hidden; padding: 5px; background-color: rgb(238, 255, 204); color: rgb(51, 51, 51); line-height: 15px; border-top-width: 1px; border-bottom-width: 1px; border-style: solid none; border-top-color: rgb(170, 204, 153); border-bottom-color: rgb(170, 204, 153);">remote: error: refusing to delete the current branch: refs/heads/master
To git@github.com:matthew-brett/datarray.git
! [remote rejected] master (deletion of the current branch prohibited)
error: failed to push some refs to &#39;git@github.com:matthew-brett/datarray.git&#39;</pre>
</div>

<p style="text-align: justify; line-height: 20px; color: rgb(0, 0, 0); font-family: sans-serif; font-size: 16px;">
  正确地做法是先checkout到新建的placeholder分支。然后把placeholder推送到github上。
</p>

<div class="highlight-python" style="color: rgb(0, 0, 0); font-family: sans-serif; font-size: 16px; line-height: normal;">
  <pre style="overflow-x: auto; overflow-y: hidden; padding: 5px; background-color: rgb(238, 255, 204); color: rgb(51, 51, 51); line-height: 15px; border-top-width: 1px; border-bottom-width: 1px; border-style: solid none; border-top-color: rgb(170, 204, 153); border-bottom-color: rgb(170, 204, 153);">git checkout placeholder # if not on placeholder already
git push origin placeholder</pre>
</div>

<p style="text-align: justify; line-height: 20px; color: rgb(0, 0, 0); font-family: sans-serif; font-size: 16px;">
  从github的web端入到工程的setting界面，有个地方可以更改默认的分支，用另一个分支做默认分支，而不是master。现在就可以从删掉master了
</p>

<div class="highlight-python" style="color: rgb(0, 0, 0); font-family: sans-serif; font-size: 16px; line-height: normal;">
  <pre style="overflow-x: auto; overflow-y: hidden; padding: 5px; background-color: rgb(238, 255, 204); color: rgb(51, 51, 51); line-height: 15px; border-top-width: 1px; border-bottom-width: 1px; border-style: solid none; border-top-color: rgb(170, 204, 153); border-bottom-color: rgb(170, 204, 153);">git push origin :master</pre>
</div>

另，怎么给github上一个tag更名等:

<pre style="margin-top: 0px; margin-bottom: 10px; padding: 5px; border: 0px; font-size: 14px; vertical-align: baseline; background-color: rgb(238, 238, 238); font-family: Consolas, Menlo, Monaco, 'Lucida Console', 'Liberation Mono', 'DejaVu Sans Mono', 'Bitstream Vera Sans Mono', 'Courier New', monospace, serif; overflow: auto; width: auto; max-height: 600px; word-wrap: normal; color: rgb(0, 0, 0); line-height: 18px;"><span style="color: rgb(68, 68, 68); font-family: 'Open Sans', 'Helvetica Nueue', sans-serif; font-size: 15px; line-height: 22px;">1) 删除本地的一个tag:&nbsp;</span><code style="border: 0px; font-family: Consolas, 'Andale Mono', 'DejaVu Sans Mono', monospace; font-size: 14px; margin: 0px; outline: 0px; padding: 0px; vertical-align: baseline; line-height: normal; color: rgb(68, 68, 68);">git tag -d v0.4</code>
<span style="color: rgb(68, 68, 68); font-family: 'Open Sans', 'Helvetica Nueue', sans-serif; font-size: 15px; line-height: 22px;">2) 删除GitHub上一个tag (这会删除掉下载链接):&nbsp;</span><code style="border: 0px; font-family: Consolas, 'Andale Mono', 'DejaVu Sans Mono', monospace; font-size: 14px; margin: 0px; outline: 0px; padding: 0px; vertical-align: baseline; line-height: normal; color: rgb(68, 68, 68);">git push origin :v0.4</code>
<span style="color: rgb(68, 68, 68); font-family: 'Open Sans', 'Helvetica Nueue', sans-serif; font-size: 15px; line-height: 22px;">3) 给当前branch打标签:&nbsp;</span><code style="border: 0px; font-family: Consolas, 'Andale Mono', 'DejaVu Sans Mono', monospace; font-size: 14px; margin: 0px; outline: 0px; padding: 0px; vertical-align: baseline; line-height: normal; color: rgb(68, 68, 68);">git tag -a v0.5 -m "Version 0.5 Stable"</code>
<span style="color: rgb(68, 68, 68); font-family: 'Open Sans', 'Helvetica Nueue', sans-serif; font-size: 15px; line-height: 22px;">4) 把所有tag推上github(two dashes):&nbsp;</span><code style="border: 0px; font-family: Consolas, 'Andale Mono', 'DejaVu Sans Mono', monospace; font-size: 14px; margin: 0px; outline: 0px; padding: 0px; vertical-align: baseline; line-height: normal; color: rgb(68, 68, 68);">git push --tags</code></pre>

<span style="color: rgb(0, 0, 0); font-family: Verdana, Geneva, sans-serif; font-size: 16px; line-height: 22px;">copyright ykyi.net</span>