---
title: sicily 2014. Dairy Queen 解题报告
author: kamus
date: 2011-12-17T12:05:10+00:00
wpid: 310
categories:
  - Tech Articles
tags:
  - 算法

---
<div>
  <p>
    Sun Yat-sen University ACM 2014. Dairy Queen
  </p>
  
  <p>
    1.&nbsp;原题中文大意<span style="font-family: Times New Roman;">;</span>
  </p>
  
  <p>
    给出一个在&nbsp;<span style="font-family: Times New Roman;">[1,&nbsp;300]&nbsp;</span><span style="font-family: 宋体;">之间的数字</span><span style="font-family: Times New Roman;">N</span><span style="font-family: 宋体;">。然后给出一个集合，这个集合中有</span><span style="font-family: Times New Roman;">C&nbsp;</span><span style="font-family: 宋体;">个数字，</span><span style="font-family: Times New Roman;">C</span><span style="font-family: 宋体;">在</span><span style="font-family: Times New Roman;">[1,&nbsp;8]</span><span style="font-family: 宋体;">之间。该集合中的每个数字在</span><span style="font-family: Times New Roman;">[1,&nbsp;200]</span><span style="font-family: 宋体;">之间。问如何用这个集合中的数字组合（数字可以重复使用），使它们的总和等于</span><span style="font-family: Times New Roman;">N</span><span style="font-family: 宋体;">。</span>
  </p>
  
  <p>
    2.&nbsp;<span style="font-family: 宋体;">解这种题毫不犹豫地想到用动态规划。</span>
  </p>
  
  <p>
    3.&nbsp;<span style="font-family: 宋体;">设一个数组&nbsp;</span><span style="font-family: Times New Roman;">ways[301];&nbsp;ways[n]</span><span style="font-family: 宋体;">表示有多少种方法可以组合成和</span><span style="font-family: Times New Roman;">n</span><span style="font-family: 宋体;">。假设集合中只一个数字</span><span style="font-family: Times New Roman;">x</span><span style="font-family: 宋体;">。那么问题就非常简单，只能取</span><span style="font-family: Times New Roman;">n</span><span style="font-family: 宋体;">个该数字，和的集合为</span><span style="font-family: Times New Roman;">{x,&nbsp;2x,&nbsp;3x}</span><span style="font-family: 宋体;">，即</span><span style="font-family: Times New Roman;">ways[x]=1</span><span style="font-family: 宋体;">，</span><span style="font-family: Times New Roman;">ways[2x]=1,&nbsp;ways[3x]=1&nbsp;&#8230;.</span><span style="font-family: 宋体;">。如果集合中有</span><span style="font-family: Times New Roman;">m</span><span style="font-family: 宋体;">数字，假设我们已经求得了用这</span><span style="font-family: Times New Roman;">m</span><span style="font-family: 宋体;">个数字的组合可以得到的和的数目存到了</span><span style="font-family: Times New Roman;">ways</span><span style="font-family: 宋体;">数组里。即对于</span><span style="font-family: Times New Roman;">m</span><span style="font-family: 宋体;">个数字，已求得&nbsp;</span><span style="font-family: Times New Roman;">ways[1]&nbsp;=&nbsp;?,&nbsp;ways[2]&nbsp;=&nbsp;?,&nbsp;ways[3]&nbsp;=&nbsp;?&nbsp;&#8230;..&nbsp;Ways[300]&nbsp;=&nbsp;?</span><span style="font-family: 宋体;">。&nbsp;那么在此基础上，再加多一个数字，即&nbsp;</span><span style="font-family: Times New Roman;">m+1</span><span style="font-family: 宋体;">个数字的情况会是如何呢。设新加入的这个数字的值是</span><span style="font-family: Times New Roman;">p</span><span style="font-family: 宋体;">，则应该是&nbsp;</span><span style="font-family: Times New Roman;">ways[q]&nbsp;+=&nbsp;ways[q-p]</span><span style="font-family: 宋体;">。（</span><span style="font-family: Times New Roman;">q&nbsp;>&nbsp;p</span><span style="font-family: 宋体;">）</span>
  </p>
  
  <p>
    &nbsp;
  </p>
  
  <p>
    4.&nbsp;程序注释清单.
  </p>
  
  <pre class="brush:cpp">#include &lt;string.h&gt;

#include &lt;stdlib.h&gt;

#include &lt;stdio.h&gt;



int main(int argc, char* argv[])

{

int N, C, coin;  // N为题意中的N，C即题意中的C. coin作临时变量用，不解释，可见下面的代码。

int ways[301] = { 0 };  // 见第三部分的分析。

ways[0] = 1;  // 没有实际意义。为了方便计算.



scanf("%d %d", &N, &C);

for ( int i = 0; i &lt; C; i++)

{

scanf("%d", &coin);

for ( int j = coin; j &lt;= N; j++ )

{

ways[j] += ways[j-coin];  // 见第3部分的分析.

}

}

printf("%d\n", ways[N]);



return 0;

}</pre>

<p>
  &nbsp;
</p>

<p>
  5.时间复杂度，空间复杂度分析。
</p>

<p>
  空间复杂度是确定的常数。时间复杂度是<span style="font-family: Times New Roman;">o(n).&nbsp;n</span><span style="font-family: 宋体;">为有多少种面值的硬币。</span>
</p>

<p>
  <a href="http://ykyi.net">http://ykyi.net</a> zausiu's blog
</p>

<p>
  原题：
</p>

<h1>
  Description
</h1>

<p>
  Bessie, always in need of an income, has decided to leverage her dairy skills by taking a part-time job at the local Dairy Queen restaurant. She is running a special cash register (since she has hooves instead of fingers and thus requires special accommodation). Her job is making change for customers as they make a purchase.
</p>

<p>
  As she was counting out 83 cents in change, she wondered: "How many ways can I count out 83 cents? I can use three quarters and eight pennies, seven dimes and three pennies, 83 pennies&#8230; there must be a zillion ways!"
</p>

<p>
  How many different ways can one make change for N (1 &le; N &le; 300) cents using coins from a set of C (1 &le; C &le; 8) coins of supplied values C_i (1 &le; C_i &le; 200)? "Different" means differing counts of coins.
</p>

<p>
  Thus, 8 cents can be made, in American currency, with 1 five-cent piece + 3 one-cent pieces and also with 8 one-cent pieces. Using 3 one-cent pieces + 1 five-cent piece is the same as 1 five-cent piece + 3 one-cent pieces, so one can create eight cents in just two different ways. Note that some coin systems are poor at making change and result in an answer of '0'.
</p>

<p>
  Coin values in the input file are listed in descending order from largest to smallest. All coin values will be distinct.
</p>

<h1>
  Input
</h1>

<p>
  &nbsp;
</p>

<p>
  Line 1: Two space-separated integers: N and C<br /> Lines 2..C+1: Line i+1 contains a single integer: C_i
</p>

<p>
  &nbsp;
</p>

<h1>
  Output
</h1>

<p>
  Line 1: A single line with a single integer that is the number of ways to create N cents of change using the supplied coins. The answer is guaranteed to fit into a signed 32-bit int
</p>

<p>
  &nbsp;
</p>

<h1>
  Sample Input
</h1>

<pre>83 5
50
25
10
5
1</pre>

<h1>
  Sample Output
</h1>

<pre>159</pre>

<p>
  &nbsp;
</p>

<p>
  copyright ykyi.net
</p>
</div>

&nbsp;