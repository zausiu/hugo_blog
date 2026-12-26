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
