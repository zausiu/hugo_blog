---
title: Let the Universal Access Preferences Taskbar Icon Disappear让统一访问首选项在任务栏上消失
author: kamus
date: 2013-01-02T05:45:27+00:00
wpid: 892
categories:
  - Tech Articles
  - Unix / Linux
tags:
  - Debian Wheezy

---
我用的是Debian Wheezy Stable系统。今天不知道怎么搞得，把任务栏上面弄出个 配置Universal Access Preferences的图标。右链点击也没有让我选择退出的选项。

搜索了一下，知道用 gnome-keyboard-properties 把这个该死的图标去掉。

1. alt+F2&nbsp; 输入 gnome-keyboard-properties

2. 选中Accessibility ，取消 Accessibility features can be toggled with keyboard shortcuts.

这几天调linux内核源代码，好困难好困难。