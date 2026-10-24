---
title: 使用tailwindcss创建一个全屏模式对话框
author: kamus
date: 2020-08-09T10:42:00+00:00
wpid: 1672
meta_description:
  - 使用tailwindcss创建一个全屏模式对话框
categories:
  - Tech Articles
tags:
  - css
  - tailwind

---
最开始用的css UI库是最常用，历史最悠久的bootstrap。 后来又接触了bulma，bulma也做得很漂亮，不过我没有把bulma用在实战中。前段时间打算改版我的粤语网站[https://ykyi.net][1]{.wp-editor-md-post-content-link}, 调研了多种技术方案，最终选中了[nextjs][2]{.wp-editor-md-post-content-link}。读nextjs官方文档时发现tailwind是nextjs默认配好的css库。这是第一次接触到[tailwindcss][3]{.wp-editor-md-post-content-link}。较之Bulma和bootstrap这些UI库给了开箱即用的很多控件，tailwind只是提供了很多css工具(css类)，用户需要用这些工具自己创建最终使用的控件。一开始会让人有点畏惧，实际使用之后，其实完全自己创建美观的UI控件也并非有那么困难。

今天用tailwind做了一个全屏的模式对话框Modal Dialog。代码实际上是从网上抄下来的。天下代码我抄你，你抄我嘛～～  
HTML代码如下。<pre data-language=HTML>

<code class="language-markup ">&lt;div className="bg-gray-200 flex items-center justify-center h-screen"&gt;
    &lt;button className="modal-open btn btn-green"&gt;Open Modal&lt;/button&gt;

  &lt;div className="modal opacity-0 pointer-events-none fixed w-full h-full top-0 left-0 flex items-center justify-center"&gt;
    &lt;div className="modal-overlay absolute w-full h-full bg-gray-900 opacity-50"&gt;&lt;/div&gt;

    &lt;div className="modal-container bg-white w-11/12 md:max-w-md mx-auto rounded shadow-lg z-50 overflow-y-auto"&gt;
      &lt;div className="modal-content py-4 text-left px-6"&gt;
        &lt;div className="flex justify-between items-center pb-3"&gt;
          &lt;p className="text-2xl font-bold"&gt;Simple Modal!&lt;/p&gt;
          &lt;div className="modal-close cursor-pointer z-50"&gt;
            &lt;svg className="fill-current text-black" xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 18 18"&gt;
              &lt;path d="M14.53 4.53l-1.06-1.06L9 7.94 4.53 3.47 3.47 4.53 7.94 9l-4.47 4.47 1.06 1.06L9 10.06l4.47 4.47 1.06-1.06L10.06 9z"&gt;&lt;/path&gt;
            &lt;/svg&gt;
          &lt;/div&gt;
        &lt;/div&gt;

        &lt;p&gt;Modal content can go here&lt;/p&gt;
        &lt;p&gt;...&lt;/p&gt;
        &lt;p&gt;...&lt;/p&gt;
        &lt;p&gt;...&lt;/p&gt;
        &lt;p&gt;...&lt;/p&gt;

        &lt;div className="flex justify-end pt-2"&gt;
          &lt;button className="btn btn-green m-2"&gt;Action&lt;/button&gt;
          &lt;button className="modal-close btn btn-green m-2"&gt;Close&lt;/button&gt;
        &lt;/div&gt;

      &lt;/div&gt;
    &lt;/div&gt;
  &lt;/div&gt;
</code></pre> 

对应的Javascript代码如下：

<pre><code class="language-javascript ">var openmodal = document.querySelectorAll('.modal-open')
for (var i = 0; i &lt; openmodal.length; i++) {
openmodal[i].addEventListener('click', function(event){
event.preventDefault()
toggleModal()
})
}

var overlay = document.querySelector('.modal-overlay')
overlay.addEventListener('click', toggleModal)

var closemodal = document.querySelectorAll('.modal-close')
for (var i = 0; i &lt; closemodal.length; i++) {
closemodal[i].addEventListener('click', toggleModal)
}

document.onkeydown = function(evt) {
evt = evt || window.event
var isEscape = false
if ("key" in evt) {
isEscape = (evt.key === "Escape" || evt.key === "Esc")
} else {
isEscape = (evt.keyCode === 27)
}
if (isEscape && document.body.classList.contains('modal-active')) {
toggleModal()
}
};


function toggleModal () {
const body = document.querySelector('body')
const modal = document.querySelector('.modal')
modal.classList.toggle('opacity-0')
modal.classList.toggle('pointer-events-none')
body.classList.toggle('modal-active')
}
</code></pre>

让我有点吃惊的时，模式对话框并非使用display:hide达到隐藏的效果。而是使用opacity:0（tailwind的opacity-0类），即不使用模式对话框时，模式对话框在一个全透明的div里面，达到隐藏的效果。当需要展示的时候，删除opacity-0类，即完全不透明，此时模式对话框就展示出来了。

Tailwind这个css工具库还是不错！多用了几次以后，我觉得可以抛弃bootstrap了。想要一个什么UI控件的时候，用tailwind加控件名搜索一下，已经有网友贡献了现成的代码。拿过来理解以后，更方便定制。

 [1]: https://ykyi.net "https://ykyi.net"
 [2]: http://nextjs.org "nextjs"
 [3]: https://tailwindcss.com "tailwindcss"