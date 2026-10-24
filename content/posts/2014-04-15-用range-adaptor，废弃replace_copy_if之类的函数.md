---
title: 用Range Adaptor，废弃replace_copy_if之类的函数
author: kamus
date: 2014-04-15T12:22:48+00:00
wpid: 1242
categories:
  - Uncategorized
tags:
  - boost
  - c++

---
看看replace\_copy\_if的一个简单的例子：

std::vector<int> vec;

boost::replace\_copy\_if(rng, std::back\_inserter(vec), pred, new\_value);

对于这种写法，如果使用Range Adaptor的话，则可以写成：

std::vector<int> vec;

boost::push\_back(vec, rng | boost::adaptors::replaced\_if(pred, new_value));

第二种写法有什么好处呢，

1. 更高效率。因为std::back_inserter有额外的内存分配开销。

2. 更灵活。因为第二种写法可以应用更多的适配器，比如： boost::push\_back(vec, rng | boost::adaptors::replaced\_if(pred, new_value) | boost::adaptors::reversed);

3. 更安全。因为第二种写法没有用unbounded output iterator。