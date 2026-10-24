---
title: 中大sicily 1426. Phone List 解题报告
author: kamus
date: 2011-12-11T15:50:04+00:00
wpid: 280
categories:
  - Tech Articles
tags:
  - 算法

---
<div>
  <p>
    &nbsp;
  </p>
  
  <div>
    1.原题中文大意;
  </div>
  
  <div>
    &nbsp;
  </div>
  
  <div>
    给出一组数字，最多一万个，判断这组数字中是否存在一个数字是其它一个数字的前缀。
  </div>
  
  <div>
    &nbsp;
  </div>
  
  <div>
    2.算法思想及解题用到的主要数据结构;
  </div>
  
  <div>
    &nbsp;
  </div>
  
  <div>
    每读入一个数字字符串，则把该数字串从高位到低位分解成一个个数字字符。然后开始以最高位数字为树的根，第二个数字为根的子孙结点，第三个数字为第二个数字的子孙结点。如果碰到最后一个数字，如果这组数字符合要求的话则最后一个数字字符一定是叶子结点。不断的加入新的数字字符串到树中，如果在加入的过程中使以前的叶子结点变成了非叶子结点，或者新加入的数字字符串的最后一个数字在树中不是一个叶子结点，则报告这组数字字符串不符合要求。反之，则符合要求。
  </div>
  
  <div>
    &nbsp;
  </div>
  
  <div>
    3.逐步求精算法描述（含过程及变量说明）;
  </div>
  
  <div>
    &nbsp;
  </div>
  
  <div>
    每个结点记下关键信息,一个数字字符。再加上一个指向其它信息的指针. 这个指针指向一个node_data_t结构。结构体中放置了一个tag标签，记字是不是一个数字字符串的最后一个数字；以及一个指向STL的set容器，容器中放置了所有子孙结点。如下代码描述。
  </div>
  
  <div>
    &nbsp;
  </div>
  
  <div>
    struct node_t
  </div>
  
  <div>
    &nbsp;
  </div>
  
  <div>
    {
  </div>
  
  <div>
    &nbsp;
  </div>
  
  <div>
    char _ch;
  </div>
  
  <div>
    &nbsp;
  </div>
  
  <div>
    node_data_t* _data;
  </div>
  
  <div>
    &nbsp;
  </div>
  
  <div>
    };
  </div>
  
  <div>
    &nbsp;
  </div>
  
  <div>
    struct node_data_t
  </div>
  
  <div>
    &nbsp;
  </div>
  
  <div>
    {
  </div>
  
  <div>
    &nbsp;
  </div>
  
  <div>
    set<node_t, node_comp> &nbsp;_nodes;
  </div>
  
  <div>
    &nbsp;
  </div>
  
  <div>
    bool _terminal;
  </div>
  
  <div>
    &nbsp;
  </div>
  
  <div>
    };
  </div>
  
  <div>
    &nbsp;
  </div>
  
  <div>
    剩下的逻辑便是分析数字字符串，把每个字符拆出加入树中。
  </div>
  
  <div>
    &nbsp;
  </div>
  
  <div>
    4.程序注释清单
  </div>
  
  <div>
    &nbsp;
  </div>
  
  <div>
    <pre class="brush:cpp">#include &lt;set&gt;

#include &lt;algorithm&gt;

#include &lt;cstring&gt;

#include &lt;cstdlib&gt;

#include &lt;cstdio&gt;



using namespace std;



struct node_comp;

struct node_data_t;



struct node_t

{

char _ch;

node_data_t* _data;

};



struct node_comp  // 给STL的set容器的排序算子。

{

bool operator()(const node_t& left, const node_t& right)const

{

return left._ch &lt; right._ch;

}

};
http://ykyi.net zausiu&#39;s blog
struct node_data_t

{

set&lt;node_t, node_comp&gt;  _nodes;

bool _terminal;  // 标记是不是一个电话号码的终点字符了。

};



typedef set&lt;node_t, node_comp&gt; nodes_set;



nodes_set top_nodes;



// 如果已经可以判断电话号码不满足要求就返回false.

// 递归调用该函数。

bool odyssey(nodes_set& nodes, const char* num)

{

if ( 0 == *num )

{

return true;

}

//

node_t node;

node._ch = *num;

node._data = new node_data_t;

node._data-&gt;_terminal = !num[1];



pair&lt;nodes_set::iterator, bool&gt; retval = nodes.insert(node);

if ( retval.second )  // 还没有这个数字的结点.新插入的.

{

bool b;

b = odyssey(retval.first-&gt;_data-&gt;_nodes, num+1);

return b;

}

else  // 已经存在

{

delete node._data;

// 并且已经是之前一个数字串的最后一个数字字符.或者现在这个字符是最后一个.

if ( retval.first-&gt;_data-&gt;_terminal || !num[1] )

{

return false;

}

else if ( !num[1] )

{

retval.first-&gt;_data-&gt;_terminal = true;

return true;

}

else

{

retval.first-&gt;_data-&gt;_terminal = false;

bool b;

b = odyssey(retval.first-&gt;_data-&gt;_nodes, num+1); // 递归

return b;

}

}

}

// 释放内存.

void free_mem(nodes_set& nodes)

{

for ( nodes_set::const_iterator ite = nodes.begin();

ite != nodes.end();

++ite )

{

free_mem(ite-&gt;_data-&gt;_nodes);

delete ite-&gt;_data;

}

nodes.clear();

}



int main(int argc, char* argv[])

{

int case_count;   // 有多少个case

int phone_num_count;    // 多少个电话霖巴

char phone_num_str[11];   // 存电话霖巴

bool successed;  // 一组数字字符串是否符合要求



scanf("%d", &case_count);

for ( int i = 0; i &lt; case_count; i++ )

{

scanf("%d", &phone_num_count);



successed = true;

for ( int j = 0; j &lt; phone_num_count; j++ )

{

scanf("%s", phone_num_str);



if ( successed )

{

successed = odyssey(top_nodes, phone_num_str);

}

}

if ( successed )

{

printf("YES\n");

}

else

{

printf("NO\n");

}



free_mem(top_nodes);

}



return 0;

}
</pre>

<p>
  &nbsp;
</p></p>
</div>

<div>
  &nbsp;
</div>

<div>
  5.测试数据
</div>

<div>
  &nbsp;
</div>

<div>
  用简单的脚本帮助生成测试数据.
</div>

<div>
  &nbsp;
</div>

<div>
  #!/bin/bash
</div>

<div>
  &nbsp;
</div>

<div>
  INDEX=0
</div>

<div>
  &nbsp;
</div>

<div>
  if [ -e $1 ];then
</div>

<div>
  &nbsp;
</div>

<div>
  COUNT=200
</div>

<div>
  &nbsp;
</div>

<div>
  else
</div>

<div>
  &nbsp;
</div>

<div>
  COUNT=$1
</div>

<div>
  &nbsp;
</div>

<div>
  fi
</div>

<div>
  &nbsp;
</div>

<div>
  while [ $INDEX -lt $COUNT ];do
</div>

<div>
  &nbsp;
</div>

<div>
  let "INDEX=$INDEX+1"
</div>

<div>
  &nbsp;
</div>

<div>
  echo $RANDOM
</div>

<div>
  &nbsp;
</div>

<div>
  done
</div>

<div>
  &nbsp;
</div>

<div>
  6.对时间复杂度，空间复杂度方面的分析.
</div>

<div>
  &nbsp;
</div>

<div>
  本算法的时间复杂度的空间复杂度一般都介于O(logN)和O(N)之间。
</div>

<div>
  &nbsp;
</div>

<div>
  //////////////// 原题 &nbsp;//////////////
</div>

<div>
  &nbsp;
</div>

<div>
  1426. Phone List
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  Description
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  Given a list of phone numbers, determine if it is consistent in the sense that no number is the pre?x of another. Let&rsquo;s say the phone catalogue listed these numbers:
</div>

<div>
  ? Emergency 911
</div>

<div>
  ? Alice 97 625 999
</div>

<div>
  ? Bob 91 12 54 26
</div>

<div>
  In this case, it&rsquo;s not possible to call Bob, because the central would direct your call to the emergency line as soon as you had dialled the ?rst three digits of Bob&rsquo;s phone number. So this list would not be consistent.
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  Input
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  The ?rst line of input gives a single integer, 1 &le; t &le; 40, the number of test cases. Each test case starts with n, the number of phone numbers, on a separate line, 1 &le; n &le; 10000. Then follows n lines with one unique phone number on each line. A phone number is a sequence of at most ten digits.
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  Output
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  For each test case, output &ldquo;YES&rdquo; if the list is consistent, or &ldquo;NO&rdquo; otherwise.
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  Sample Input
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  2
</div>

<div>
  3
</div>

<div>
  911
</div>

<div>
  97625999
</div>

<div>
  91125426
</div>

<div>
  5
</div>

<div>
  113
</div>

<div>
  12340
</div>

<div>
  123440
</div>

<div>
  12345
</div>

<div>
  98346
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  Sample Output
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>

<div>
  NO
</div>

<div>
  YES
</div>

<div>
  &nbsp;
</div>

<div>
  &nbsp;
</div>
</div>

&nbsp;