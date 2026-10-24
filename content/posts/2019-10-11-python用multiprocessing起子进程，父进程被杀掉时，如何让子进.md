---
title: python用multiprocessing起子进程，父进程被杀掉时，如何让子进程也自动退出
author: kamus
date: 2019-10-11T11:55:07+00:00
wpid: 1612
meta_description:
  - python,父进程退出后子进程不退出
categories:
  - Tech Articles
tags:
  - python

---
最近用python3写了一段代码，代码会起一个子进程做一些辅助的事情。但发现父进程被杀死后，这个子进程变成了孤儿进程，仍然在运行。  
起进程的代码大概如下：

<pre><code class="language-python ">from multiprocessing import Process, Queue
__q = Queue()
__p = Process(target=__run, args=(__q,))
__p.start()
</code></pre>

很不方便，那怎样让父进程退出后，子进程也跟着退出呢。  
一番google之后，原来可以用一行代码解决：

<pre><code class="language-python ">from multiprocessing import Process, Queue
__q = Queue()
__p = Process(target=__run, args=(__q,))
__p.daemon = True    # 加上这一行代码
__p.start()
</code></pre>

设置子进程的daemon属性为True。这样，当在控制台上用ctrl-c，退发送SIGTERM杀掉父进程后，子进程也会跟着退出，不会成为孤儿进程。  
参考python官方的解释：

> daemon  
> The process’s daemon flag, a Boolean value. This must be set before start() is called.  
> The initial value is inherited from the creating process.  
> When a process exits, it attempts to terminate all of its daemonic child processes. 

官方解释的重点是daemon flag必须在start()前被设置。  
还有一个坑人的地方，貌似父进程必须被SIGTERM信号杀死，或者自行自然退出，子进程才会退出，否则还是变成了孤儿进程。在stackoverflow上有人提到了这点:  
https://stackoverflow.com/questions/25542110/kill-child-process-if-parent-is-killed-in-python

> I want to mention, that if parent process was killed using SIGKILL (kill -9) then daemon processes won&#8217;t stop. 

我想，这或许应该是由于-9（SIGKILL）会立刻中止父进程，于是父进程没有机会通知子进程，比如用atexit设置的进程退出时调用的hook函数就没机会执行了。