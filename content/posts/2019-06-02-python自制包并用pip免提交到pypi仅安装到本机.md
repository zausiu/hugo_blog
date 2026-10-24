---
title: python自制包并用pip免提交到pypi仅安装到本机
author: kamus
date: 2019-06-02T14:31:10+00:00
wpid: 1588
categories:
  - Tech Articles
tags:
  - python

---
不得不说python的自制包的相关工具真是多且混乱，什么setuptools,什么distutils，什么wheel，什么egg！！怎么有这么多啊？？

而且我的需求且且是创建一个自制包管理自己常用的代码，也必不想提交到PyPI，仅仅只需要安装到本机就行。

下面就是几个关键步骤。

  1. 文件目录布局  
    ├── package1  
    │ └──-├── **init**.py  
    | |── mod1.py  
    │ └── mod2.py  
    ├── setup.py  
    |── README.md
  2. 编写setup.py文件，类似如下：

<pre><code class="language-python ">from setuptools import setup, find_packages

setup(
    name="kamustools",
    version="1.0.1",
    author="Kamuszhou",
    author_email="zausiu@gmail.com",
    description="tools used by kamuszhou exclusively.",
    license="BSD",
    keywords="kamus",
    url="https://ykyi.net",
    packages=find_packages(),
    long_description="Long descrition is actually short...",
    classifiers=[
        "Development Status :: 3 - Alpha",
        "Topic :: Utilities",
        "License :: OSI Approved :: BSD License",
    ],
)
</code></pre>

<ol start="3">
  <li>
    python3 setup.py sdist bdist_wheel
  </li>
  <li>
    pip install ./dist/kamustools-1.0.1.tar.gz
  </li>
</ol>

就这四步，其他各种功能，以后要用了再慢慢看吧，实在太庞杂了。满足我自己需求的这四个简单步骤就记录在这里。