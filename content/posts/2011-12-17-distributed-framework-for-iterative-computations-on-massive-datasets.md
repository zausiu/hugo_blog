---
title: Distributed Framework for Iterative Computations on Massive Datasets
author: kamus
date: 2011-12-16T16:14:26+00:00
wpid: 300
categories:
  - Life and Others
tags:
  - 学术

---
<div>
  I&nbsp;must&nbsp;confess&nbsp;I've&nbsp;only&nbsp;got&nbsp;a&nbsp;few&nbsp;words&nbsp;and&nbsp;a&nbsp;vague&nbsp;skeleton&nbsp;of&nbsp;what&nbsp;the&nbsp;Professer&nbsp;Lixin&nbsp;Gao&nbsp;said&nbsp;due&nbsp;to&nbsp;the&nbsp;language&nbsp;barrier,&nbsp;during&nbsp;the&nbsp;whole&nbsp;speech&nbsp;Ms&nbsp;Gao&nbsp;spoke&nbsp;English,&nbsp;and&nbsp;the&nbsp;topic&nbsp;is&nbsp;so&nbsp;pedantic&nbsp;which&nbsp;is&nbsp;full&nbsp;of&nbsp;the&nbsp;complicated&nbsp;mathematic&nbsp;formulation.Personally<span style="font-family: 宋体;">，我未有涉及过海量数据并行计算以至云计算相关的任何技术，基本上对于海量数据的所有技术都让我觉得非常地</span><span style="font-family: Times New Roman;">cutting-edge</span><span style="font-family: 宋体;">。带着学习开拓眼界拓展知识面的良好愿望参加了</span><span style="font-family: Times New Roman;">Ms.&nbsp;Gao</span><span style="font-family: 宋体;">的学术讲座。</span><span style="font-family: Times New Roman;">Ms.&nbsp;Gao</span><span style="font-family: 宋体;">讲</span><span style="font-family: Times New Roman;">PPT</span><span style="font-family: 宋体;">时全是英文啊。我努力地听，努力地听！！！适当地记些笔记。其实还是很喜欢听英语的。</span>&nbsp;</p> 
  
  <p>
    讲座先列举了一些大型互联网公司的数据显示集群计算的规模。比如谷歌在数据中心有一百万台服务器！！！<span style="font-family: Times New Roman;">Holy&nbsp;gosh</span><span style="font-family: 宋体;">，</span><span style="font-family: Times New Roman;">1,000,000&nbsp;servers</span><span style="font-family: 宋体;">！！！</span>
  </p>
  
  <p>
    然后谈到了很多大规模数据的计算对时间的要求非常地严格。于是谈到了目前流行的算法：<span style="font-family: Times New Roman;">MapReduce</span><span style="font-family: 宋体;">。</span>MapReduce是<span style="font-family: Times New Roman;">google</span><span style="font-family: 宋体;">提倡的</span>一种编程模型，用于大规模数据集（大于<span style="font-family: Times New Roman;">1TB</span><span style="font-family: 宋体;">）的并行运算。</span><span style="font-family: Times New Roman;">&ldquo;Map&rdquo;</span><span style="font-family: 宋体;">和&nbsp;</span><span style="font-family: Times New Roman;">&ldquo;Reduce&rdquo;</span><span style="font-family: 宋体;">，和他们的主要思想，都是从函数式编程语言里</span>继承来的，还有从矢量编程语言里借来的特性。他极大地方便了编程人员在不会分布式并行&nbsp;编程的情况下，将自己的程序运行在分布式系统上。我自己的理解是：map<span style="font-family: 宋体;">索引整个海量数据，生成</span><span style="font-family: Times New Roman;">key-value&nbsp;pair&nbsp;which&nbsp;is&nbsp;used&nbsp;to&nbsp;facilitate&nbsp;the&nbsp;quick&nbsp;query&nbsp;and&nbsp;computing</span><span style="font-family: 宋体;">。而</span><span style="font-family: Times New Roman;">reduce</span><span style="font-family: 宋体;">则是用来分析和统筹基于键值对的中间计算结果，使中间结果迅速向最终的正确结果收敛。</span>
  </p>
  
  <p>
    Ms.&nbsp;Gao&nbsp;<span style="font-family: 宋体;">提出</span><span style="font-family: Times New Roman;">MapReduce</span><span style="font-family: 宋体;">虽然是工业界非常</span><span style="font-family: Times New Roman;">popular</span><span style="font-family: 宋体;">的解决方案，但是不可以以迭代的方式计算。而</span><span style="font-family: Times New Roman;">Ms.&nbsp;Gao</span><span style="font-family: 宋体;">所做的工作即是使</span><span style="font-family: Times New Roman;">MapReduce</span><span style="font-family: 宋体;">支持迭代的功能。（</span><span style="font-family: Times New Roman;">A&nbsp;framework&nbsp;that&nbsp;support&nbsp;iterative&nbsp;computing&nbsp;in&nbsp;the&nbsp;cloud.</span><span style="font-family: 宋体;">）从事情一般规律的哲学高度看待这个问题，对于规模相当大或者最终结果是相当不明确的问题，似乎都可以用到</span><span style="font-family: Times New Roman;">'</span><span style="font-family: 宋体;">迭代</span><span style="font-family: Times New Roman;">'</span><span style="font-family: 宋体;">的思想。例如，迭代的软件开发模式则是当今互联网应用的主要开发模式。每一次迭代都使产品向理想中最</span><span style="font-family: Times New Roman;">perfect</span><span style="font-family: 宋体;">的状态接近。</span><span style="font-family: Times New Roman;">Ms.&nbsp;Gao</span><span style="font-family: 宋体;">用迭代的思想处理海量数据应该也是同样的道理罢！</span>
  </p>
  
  <p>
    Ms.&nbsp;Gao<span style="font-family: 宋体;">的解释说改进后支持迭代的</span><span style="font-family: Times New Roman;">iMapReduce</span><span style="font-family: 宋体;">可以使</span><span style="font-family: Times New Roman;">map</span><span style="font-family: 宋体;">后的数据支撑</span><span style="font-family: Times New Roman;">reduce,reduce</span><span style="font-family: 宋体;">的数据亦转而支撑</span><span style="font-family: Times New Roman;">map</span><span style="font-family: 宋体;">，形成一个迭代反复的过程，其中在</span><span style="font-family: Times New Roman;">map</span><span style="font-family: 宋体;">阶段加入</span><span style="font-family: Times New Roman;">static&nbsp;data</span><span style="font-family: 宋体;">。较之原始的</span><span style="font-family: Times New Roman;">MapReduce</span><span style="font-family: 宋体;">，新的算法使得</span><span style="font-family: Times New Roman;">static&nbsp;data</span><span style="font-family: 宋体;">的规模显著地减少。</span><span style="font-family: Times New Roman;">Ms.&nbsp;Gao</span><span style="font-family: 宋体;">展示了几个图表证明改进后增加了迭代功能的</span><span style="font-family: Times New Roman;">MapReduce(</span><span style="font-family: 宋体;">称之为&nbsp;</span><span style="font-family: Times New Roman;">iMapReduce&nbsp;)</span><span style="font-family: 宋体;">的速度优于原始的</span><span style="font-family: Times New Roman;">MapReduce.</span><span style="font-family: 宋体;">图表中有展示用</span><span style="font-family: Times New Roman;">iMapReduce</span><span style="font-family: 宋体;">计算</span><span style="font-family: Times New Roman;">PageRank</span><span style="font-family: 宋体;">的值。</span><span style="font-family: Times New Roman;">PageRank</span><span style="font-family: 宋体;">？是不是判断网站权重的那个东东啊？哥的网站</span><a href="http://ykyi.net"><span style="font-family: Times New Roman;">http://ykyi.net</span></a><span style="font-family: 宋体;">的</span><span style="font-family: Times New Roman;">PageRank</span><span style="font-family: 宋体;">才</span><span style="font-family: Times New Roman;"></span><span style="font-family: 宋体;">啊！！！才</span><span style="font-family: Times New Roman;"></span><span style="font-family: 宋体;">啊</span><span style="font-family: Times New Roman;">~~</span><span style="font-family: 宋体;">用什么算法可以算成</span><span style="font-family: Times New Roman;">9</span><span style="font-family: 宋体;">啊！</span>
  </p>
  
  <p>
    PPT<span style="font-family: 宋体;">转到计算图的指定两点最短路径的</span><span style="font-family: Times New Roman;">Dijkstra</span><span style="font-family: 宋体;">算法。泪流满面，终于有一个我懂的算法了啊！</span><span style="font-family: Times New Roman;">Ms.&nbsp;Gao</span><span style="font-family: 宋体;">说先找到两个结点间的最短路径，于是赋于这个最短路径经过的结点最高的权重，其它的路径就赋于相对低的权重。提出了</span><span style="font-family: Times New Roman;">PriorityQueue</span><span style="font-family: 宋体;">的数据结构。把权重引入到</span><span style="font-family: Times New Roman;">iMapReduce</span><span style="font-family: 宋体;">算法，称之为</span><span style="font-family: Times New Roman;">pMapReduce</span><span style="font-family: 宋体;">算法。引入权重后的</span><span style="font-family: Times New Roman;">pMapReduce</span><span style="font-family: 宋体;">算法比</span><span style="font-family: Times New Roman;">iMapReduce</span><span style="font-family: 宋体;">算法的速度更快。生活中我们做事情也要优先处理最重要的事情，道理是一样的啊！世间万事万物，无论多么复杂，抽象出来的一般规律其实都是相当地一致。易经中说：形而下者谓之器，形而上者谓之道！</span><span style="font-family: Times New Roman;">Oops,&nbsp;The&nbsp;ancient&nbsp;Tao&nbsp;philosophy&nbsp;is&nbsp;f</span>ull&nbsp;Of&nbsp;Wisdom.
  </p>
  
  <p>
    最后阶段，再次展示了一个图表，<span style="font-family: Times New Roman;">Ms.&nbsp;Gao</span><span style="font-family: 宋体;">完成的建立在</span><span style="font-family: Times New Roman;">Apache</span><span style="font-family: 宋体;">的</span><span style="font-family: Times New Roman;">Hadoop</span><span style="font-family: 宋体;">上的</span><span style="font-family: Times New Roman;">pMapReduce</span><span style="font-family: 宋体;">要明显的优于原始的</span><span style="font-family: Times New Roman;">Hadoop</span><span style="font-family: 宋体;">。并且也优先其它多种解决方案，其它的名字我都没听过啊！在提问阶段，尽管温武少老师积极鼓励同学提问但没有同学提出问题，大概大家都不懂吧！朝红阳老师和另一位研究海量数据的老师谈了一点点。他们提到</span><span style="font-family: Times New Roman;">iterative</span><span style="font-family: 宋体;">的算法在他们的实际应用中效果并不是太明显，不如</span><span style="font-family: Times New Roman;">memory-based</span><span style="font-family: 宋体;">的解决方案。</span><span style="font-family: Times New Roman;">Ms.&nbsp;Gao</span><span style="font-family: 宋体;">调出一张图表，解释说某种</span><span style="font-family: Times New Roman;">memory-based</span><span style="font-family: 宋体;">的解决方案没有迭代的算法快。</span>
  </p>
  
  <p>
    作为众多打酱油的同学中的一员，我最后的心得体会是：学术真是太高深了啊！我还是做工程吧！！！车，我有得拣咩？
  </p>
  
  <p>
    /////////////////////////
  </p>
  
  <p>
    <strong>Topic </strong>
  </p>
  
  <div>
    Distributed Framework for Iterative Computations on Massive Datasets
  </div>
  
  <div>
    &nbsp;
  </div>
  
  <div>
    <strong>Speaker</strong>
  </div>
  
  <div>
    Prof. Lixin Gao
  </div>
  
  <div>
    &nbsp;
  </div>
  
  <div>
    <strong>Abstract</strong>
  </div>
  
  <div>
    Iterative algorithms are pervasive in many applications such as search engine algorithms,machine learning, and recommendation systems. These applications typically involve a dataset of massive scale. Fast iterative computations of the massive datasets are essential for these applications. This is particular important for on-line query such as keyword based search query. In this talk, we present an overview of MapReduce framework, and propose two frameworks, iMapReduce and pMapReduce, that enable fast iterative computations. By providing the support of iterative computations and prioritized execution, we can ensure faster convergence of the iterative process. Both iMapReduce and pMapReduce preserve the MapReduce distributed computing framework and is particularly efficient for online queries such as top-k queries. We implement iMapReduce and pMapReduce based on Apache Hadoop and evaluate its performance. Our evaluation results show that pMapReduce can reduce the computation time by two orders of magnitude comparing to that achieved with MapReduce. At the end of the talk, I will provide an overview of on-going projects in my research group.
  </div>
  
  <div>
    &nbsp;
  </div>
  
  <div>
    <strong>Bio</strong>
  </div>
  
  <div>
    <strong><img loading="lazy" decoding="async" alt="" height="289" src="http://ss.sysu.edu.cn/informationsystem/articlefiles/image001%2830%29.jpg" width="228" /></strong>
  </div>
  
  <div>
    <div>
      Lixin Gao is a professor of Electrical and Computer Engineering at the University of Massachusetts at Amherst. She received her Ph.D. degree in computer science from the University of Massachusetts at Amherst in 1996. Her research interests include social networks, and Internet routing, network virtualization and cloud computing. Between May 1999 and January 2000, she was a visiting researcher at AT&T Research Labs and DIMACS. She was an Alfred P. Sloan Fellow between 2003-2005 and received an NSF CAREER Award in 1999. She won the best paper award from IEEE INFOCOM 2010 and her paper in ACM Cloud Computing 2011 was honored with &ldquo;Paper of Distinction&rdquo;. She received the Chancellor&rsquo;s Award for Outstanding Accomplishment in Research and Creative Activity in 2010, and is a fellow of IEEE.
    </div></p>
  </div>
  
  <div>
    &nbsp;
  </div>
  
  <div>
    <strong>&nbsp;</strong></p> 
    
    <p>
      &nbsp;
    </p>
    
    <div>
      <strong>Date and Venue</strong>
    </div>
    
    <div>
      Dec.16（Friday）13:30pm-14:30pm
    </div>
    
    <div>
      Lecture Theater A101, School of Software, Sun Yat-sen University
    </div></p>
  </div>
</div>

&nbsp;