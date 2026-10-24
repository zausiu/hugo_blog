---
title: GCC内联汇编写的memcmp函数 for x86-64
author: kamus
date: 2013-02-17T12:32:07+00:00
wpid: 933
categories:
  - Tech Articles
  - Unix / Linux
tags:
  - Linux
  - 汇编

---
今天写内核代码时要写一个比较两个页框(Page Frame)的函数，想到用内联汇编来写这个功能。下面是代码：

long cmp\_x64(void \*s1, void \*s2, size\_t n)  
{  
&nbsp;&nbsp; &nbsp;size_t num = n / 8;  
&nbsp;&nbsp; &nbsp;register long res;

&nbsp;&nbsp; &nbsp;\_\_asm\_\_ \_\_volatile\_\_  
&nbsp;&nbsp; &nbsp;(  
&nbsp;&nbsp; &nbsp; "testq %3,%3\n\t" &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ; 测试num是不是0  
&nbsp;&nbsp; &nbsp; "repe &nbsp;cmpsq\n\t" &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;; 不停地比较直到cx寄存器为0或比较到差别  
&nbsp;&nbsp; &nbsp; "je &nbsp; &nbsp; &nbsp; &nbsp;1f\n\t" &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;; 两块内存相等，跳出，返回0.  
&nbsp;&nbsp; &nbsp; "sbbq &nbsp; &nbsp; &nbsp;%0,%0\n\t" &nbsp; &nbsp;; sbb是x86的减法指令，会额外地减去CF(借位)的值，这样%0就会是0或者-1  
&nbsp;&nbsp; &nbsp; "orq &nbsp; &nbsp; &nbsp; $1,%0\n" &nbsp; &nbsp; &nbsp; &nbsp; ; 把立即数1或到%0上，这样%0就会是1或者-1.  
&nbsp;&nbsp; &nbsp; "1:"  
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;: "=&a"(res) &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;; &nbsp;传入变量res放入寄存器ax，且这个变量是输出值(=)，不要与其它输入输出共用寄存器(&)  
&nbsp;&nbsp; &nbsp; : "0"(res), "S"(s1), "D"(s2), "c"(num) &nbsp;; 输入列表  
&nbsp;&nbsp; &nbsp; : "cc"); &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; // clobber list 告诉gcc在这段内联汇编中哪些寄存器被显式/隐式修改.<span style="color: rgb(0, 0, 0); font-family: 'Times New Roman'; font-size: medium; line-height: normal;">If our instruction can alter the condition code register, we have to add "cc" to the list of clobbered registers.</span>

&nbsp;&nbsp; &nbsp;return res;  
}