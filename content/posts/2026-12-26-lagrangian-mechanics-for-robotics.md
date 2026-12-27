---
title: 面向机器人的拉格朗日力学（中英对照完整教程）
author: kamus
date: 2026-12-26T22:30:00+08:00
categories: [Tech Articles]
tags: [Lagrangian, 力学, 机器人, 物理, 教程]
showToc: false
summary: 从约束、广义坐标到达朗贝尔原理与三类拉格朗日方程的中英对照教程，含 MathJax 公式、SVG 推导图、斜面交互实验台与自测题。已合并为单页，可在页内切换双语 / 英文 / 中文与深色模式。
---

<style>html, body { overflow-x: hidden; }</style>

最近整理了一份**面向机器人的拉格朗日力学**教程，把原本分散的四个页面合并成了一个单页，方便连续阅读。内容覆盖约束与广义坐标、达朗贝尔原理、三类拉格朗日方程的推导，以及在机器人控制中的优势与局限。

教程本身是中英对照排版（左英右中），公式用 MathJax 渲染，配有 SVG 推导图、一个可拖动滑块的**斜面交互实验台**，和文末的**自测题**。在教程顶部的工具栏里可以切换 **Bilingual / EN / 中文**，以及深色模式。

下面是这份教程的内容导读，帮助你在打开完整教程前快速了解结构。

## 为什么机器人学需要拉格朗日力学

机器人是典型的受约束多体系统：关节减少了自由度，电机施加广义力，运动方程必须同时满足动力学与约束。牛顿-欧拉方法需要逐个隔离体做受力分析、显式处理约束力；拉格朗日力学则从能量出发，用标量的拉格朗日函数 \(L=T-V\)（动能 \(T\) 减势能 \(V\)）推导，天然适合串联机械臂、并联机构、移动机器人等自由度较多的系统，也便于直接接入计算力矩控制、逆动力学等机器人控制算法。

## 基础篇：约束、广义坐标与达朗贝尔原理

教程先讲**约束**（constraint）——限制系统位形或速度的条件，分为完整约束（holonomic，可积分成位形等式）与非完整约束（nonholonomic，如轮子无滑动滚动，只在速度层成立）。接着引入**广义坐标** \(q_1,\dots,q_d\)：能唯一确定系统位形的任意独立参数，不必是笛卡尔坐标。教程以斜面滑块和小车-倒摆两个经典例子演示如何为同一系统选取不同的广义坐标。最后是**达朗贝尔原理**（d'Alembert's principle）：在任意虚位移下，主动力与惯性力的虚功之和为零，它是从牛顿力学过渡到拉格朗日方程的核心桥梁。

## 三类拉格朗日方程

- **第一类**（Lagrange's first formulation）：使用冗余坐标加拉格朗日乘子，能处理闭链、接触、非完整约束，但需要联立求解约束方程。
- **第二类**（second formulation）：约束完整且理想时，选取 \(d\) 个独立广义坐标，约束力自动消去，得到标准的欧拉-拉格朗日方程 \(\frac{d}{dt}\frac{\partial L}{\partial \dot q_j}-\frac{\partial L}{\partial q_j}=0\)。
- **第三类**（third formulation，矩阵/Christoffel 形式）：写成 \(M(q)\ddot q + C(q,\dot q)\dot q + g(q)=\tau\)，其中 \(M\) 为质量矩阵、\(C\) 为科里奥利与离心项、\(g\) 为重力项，这是机器人控制中最常用的表达形式。

## 斜面实例与交互实验台

三类方程都用「斜面上的质点」这同一个系统完整推导，最终得到完全一致的加速度 \(\ddot s=g\sin\alpha\)；加入粘性阻尼后为 \(\ddot s=g\sin\alpha-(c/m)\dot s\)。教程内置一个**斜面交互实验台**：拖动滑块调整倾角 \(\alpha\)、质量 \(m\) 和阻尼 \(c\)，动画会实时积分运动方程，三组读数分别显示三类公式的计算结果，直观验证三种拉格朗日方程彼此等价。

## 优势、局限与机器人控制管线

拉格朗日方法的优势在于：自动消去理想约束力、与坐标选取无关、易于推广到多自由度系统、能量表述便于构造数值积分与李雅普诺夫分析。它的局限也如实列出：朴素符号推导复杂度约为 \(O(n^4)\)，闭形式数值求值为 \(O(n^3)\)；遇到非完整约束时需回到第一类方程。教程还对比了牛顿-欧拉与拉格朗日两条建模路线，并以小车-倒摆为例给出从物理建模到控制器的完整管线：由 \(M(q)\ddot q + C(q,\dot q)\dot q + g(q)=\tau\) 出发设计计算力矩控制律。

## 中英对照与阅读方式

全文中英对照排版（左英右中），逐段对齐，公式用 MathJax 渲染，关键推导配有 SVG 矢量图。顶部工具栏可在 **Bilingual / EN / 中文** 三种模式间切换，并支持深色模式；文末附有**自测题**，点击选项即可获得即时反馈。桌面端建议在新标签页打开完整教程，以获得最佳的双栏排版与交互体验。

如果嵌入区域显得太窄，或想获得最佳阅读体验，建议：[在新标签页打开完整教程 →](/tutorial/lagrangian/){:target="_blank"}

<div style="position:relative; left:50%; transform:translateX(-50%); width:calc(100vw - 12px); max-width:100%;">
<iframe id="lagrangian-frame" src="/tutorial/lagrangian/" style="width:100%; height:24000px; border:0; display:block; background:#f7f8fb;" loading="lazy" title="Lagrangian mechanics for robotics — bilingual tutorial"></iframe>
</div>

<script>
window.addEventListener('message', function(e){
  if (e.data && typeof e.data.lagrangianHeight === 'number') {
    var f = document.getElementById('lagrangian-frame');
    if (f) { f.style.height = (e.data.lagrangianHeight + 24) + 'px'; }
  }
});
</script>
