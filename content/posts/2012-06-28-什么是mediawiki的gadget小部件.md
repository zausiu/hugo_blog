---
title: 什么是MediaWiki的Gadget(小部件)
author: kamus
date: 2012-06-28T02:52:41+00:00
wpid: 812
meta_description:
  - MediaWiki的Gadget(小部件)
categories:
  - Tech Articles
tags:
  - MediaWiki

---
&nbsp;

<div>
  <p>
    译自MediaWiki的官网，URL：&nbsp;<a href="http://www.mediawiki.org/wiki/Extension:Gadgets">http://www.mediawiki.org/wiki/Extension:Gadgets</a>
  </p>
  
  <p>
    <strong>Gadget简介：</strong>
  </p>
  
  <p>
    MediaWiki，为用户提供了一种方法，使用户方便使用其它用户基于Javascript或者CSS创建的小部件Gadget.
  </p>
  
  <p>
    &nbsp;
  </p>
  
  <p>
    Gadget是由Javascript或者CSS代码片断组成的，被放置在MediaWiki名字空间里(对于MediaWiki的名字空间的概念请参看其它文章)。每一个Gadget都在MediaWiki:Gadgets-definition中占用一行，用来定义这个gadget。定义包括这个Gadget的名字，和描述以及组成这个Gadget的Javascript和CSS代码。
  </p>
  
  <p>
    &nbsp;
  </p>
  
  <p>
    因为Gadget被放置在MediaWiki名字空间里，只有系统管理员可以编辑Gadget。这很容易理解：只有充分被信任的用户才可以编辑被其它更多用户使用的Javascript代码。Javascript代码是把双刃剑，如果被用来做坏事，会很容易被用来实现劫持账号或者监视用户的功能。
  </p>
  
  <p>
    &nbsp;
  </p>
  
  <p>
    <strong>下载Gadget：</strong>
  </p>
  
  <p>
    从https://gerrit.wikimedia.org/r/gitweb?p=mediawiki/extensions/Gadgets.git;a=tree&nbsp;可以下载到Gadget，或者也可以用git工具clone一份gadget，如下：
  </p>
  
  <p>
    git&nbsp;clone&nbsp;https://gerrit.wikimedia.org/r/p/mediawiki/extensions/Gadgets.git
  </p>
  
  <p>
    &nbsp;
  </p>
  
  <p>
    <strong>如何安装：</strong>
  </p>
  
  <p>
    把Gadget目录复制到你安装MediaWiki的扩展目录(Extensions&nbsp;Folder)。然后在localSetting.php文件中，接近文件末尾的地方加上一行：
  </p>
  
  <p>
    require_once(&nbsp;"$IP/extensions/Gadgets/Gadgets.php"&nbsp;);
  </p>
  
  <p>
    &nbsp;
  </p>
  
  <p>
    <strong>使用Gadget:</strong>
  </p>
  
  <p>
    可以使用的Gadget定义在MediaWiki:Gadgets-definion。只要有一个有效的Gadget在MediaWiki:Gadgets-define被定义，就能在每个用户的Special:Preference的Gadgets节选择是否启用这个Gadget(小部件)。在Special:Gadgets也能浏览Gadgets的列表，并有链接指向各自的系统消息(System&nbsp;Message)，以方便编辑。
  </p>
  
  <p>
    &nbsp;
  </p>
  
  <p>
    <strong>定义Gadget的格式：</strong>
  </p>
  
  <p>
    在MediaWiki:Gadgets-definition中的每个Gadget的定义都以一个或者多个"*"开始，必须符合下面的格式定义。
  </p>
  
  <p>
    &nbsp;*&nbsp;Gadget的名字&nbsp;[&nbsp;选项(可以忽略)&nbsp;]&nbsp;|&nbsp;页名字
  </p>
  
  <p>
    &nbsp;(*&nbsp;gadget_name&nbsp;[options&nbsp;(can&nbsp;be&nbsp;omitted)]&nbsp;|&nbsp;page&nbsp;names)
  </p>
  
  <p>
    第一个域，Gadget的名字指的是gadget的内部名字。这隐含了一个系统消息的引用(System&nbsp;Message)。此例中，如果你定义了内部名为&nbsp;my_gadget_name&nbsp;这样一个gadget，则在MediaWiki:Gadget-my_gadget_name有一个使用wiki语法的关于这个gadget的简短描述。
  </p>
  
  <p>
    &nbsp;
  </p>
  
  <p>
    注意，gadget的内部命令规则：必须以字母起头，后面可以接26个字母的大小写或者数字，以及连字符&ldquo;-&rdquo;，下划线&ldquo;_&rdquo;，冒号&ldquo;:&rdquo;，点号&ldquo;.&rdquo;。
  </p>
  
  <p>
    &nbsp;
  </p>
  
  <p>
    <strong>选项的格式：</strong>
  </p>
  
  <p>
    [option1&nbsp;|&nbsp;option2&nbsp;|&nbsp;&#8230;&nbsp;optionN]
  </p>
  
  <p>
    空格将被忽略。每一个选项可以包括一个选项名，或者选项名还能被赋值，这些值以逗号隔开。如：&nbsp;option&nbsp;=&nbsp;value1,&nbsp;value2,&nbsp;value3
  </p>
  
  <p>
    &nbsp;
  </p>
  
  <p>
    举一些Gadget定义的例子：
  </p>
  
  <p>
    &nbsp;*&nbsp;mygadget|mygadget.js|mygadget.css
  </p>
  
  <p>
    or
  </p>
  
  <p>
    &nbsp;*&nbsp;mygadget[ResourceLoader]|mygadget.js|mygadget.css
  </p>
  
  <p>
    or
  </p>
  
  <p>
    *&nbsp;mygadget[rights=foo,bar]|mygadget.js|mygadget.css
  </p>
  
  <p>
    or
  </p>
  
  <p>
    *&nbsp;mygadget[&nbsp;ResourceLoader&nbsp;|&nbsp;rights=foo,&nbsp;bar&nbsp;]&nbsp;|&nbsp;mygadget.js&nbsp;|&nbsp;mygadget.css
  </p>
  
  <p>
    &nbsp;
  </p>
  
  <p>
    <strong>选项的说明:</strong>
  </p>
  
  <table>
    <tr>
      <td style="width:68px;">
        <p>
          选项名
        </p>
      </td>
      
      <td style="width:150px;">
        <p>
          参数
        </p>
      </td>
      
      <td style="width:359px;">
        <p>
          描述
        </p>
      </td>
    </tr>
    
    <tr>
      <td style="width:68px;">
        <p>
          ResourceLoader
        </p>
      </td>
      
      <td style="width:150px;">
        <p>
          None
        </p>
      </td>
      
      <td style="width:359px;">
        <p>
          注明Gadget与ResourceLoader兼容。
        </p>
      </td>
    </tr>
    
    <tr>
      <td style="width:68px;">
        <p>
          dependencies
        </p>
      </td>
      
      <td style="width:150px;">
        <p>
          用逗号分隔开的ResourceLoader模块名
        </p>
      </td>
      
      <td style="width:359px;">
        <p>
          这里有<a href="http://www.mediawiki.org/wiki/ResourceLoader/Default_modules">默认依赖的模块列表</a>.如果当前的gadget没有与ResourceLoader兼容的资源，这个选项将失效。
        </p>
      </td>
    </tr>
    
    <tr>
      <td style="width:68px;">
        <p>
          rights
        </p>
      </td>
      
      <td style="width:150px;">
        <p>
          用逗号分隔开的权限名
        </p>
      </td>
      
      <td style="width:359px;">
        <p>
          权限名列表在这里&nbsp;<a href="http://www.mediawiki.org/wiki/Manual:User_rights#List_of_permissions">privileges</a>.
        </p>
      </td>
    </tr>
    
    <tr>
      <td style="width:68px;">
        <p>
          skins
        </p>
      </td>
      
      <td style="width:150px;">
        <p>
          用逗号分隔开的皮肤名
        </p>
      </td>
      
      <td style="width:359px;">
        <p>
          皮肤名列表在这里&nbsp;<a href="http://www.mediawiki.org/wiki/Manual:Skins">skins</a>.
        </p>
      </td>
    </tr>
    
    <tr>
      <td style="width:68px;">
        <p>
          default
        </p>
      </td>
      
      <td style="width:150px;">
        <p>
          无
        </p>
      </td>
      
      <td style="width:359px;">
        <p>
          注明对每个用户，包括匿名用名默认启用的gadget。不过注册用户仍然可以在它们的使用偏好设定中禁用gadget.
        </p>
      </td>
    </tr>
  </table>
  
  <p>
    你可以为你的gadget指定额外的依赖，如：
  </p>
  
  <p>
    *&nbsp;mygadget[ResourceLoader|dependencies=jquery.ui,&nbsp;jquery.effects.clip]|mygadget.js|mygadget.css
  </p>
  
  <p>
    &nbsp;
  </p>
  
  <p>
    此例中，我们请求RescourceLoader与mygadget一起加载jquery.ui和jquery.effects.clip模块。注意只有在ResourceLoader中注册中的模块可以被设置成依赖项。
  </p>
  
  <p>
    &nbsp;
  </p>
  
  <p>
    下面是设定gadget只对有某些权限的用户生效：
  </p>
  
  <p>
    *&nbsp;ImprovedDeletion&nbsp;[rights=delete]&nbsp;|&nbsp;ImprovedDeletion.js&nbsp;
  </p>
  
  <p>
    此例中，我们设定gadget只有对有权限删除页面的用户有效。注意权限指点是这里的&nbsp;<a href="http://www.mediawiki.org/wiki/Manual:User_rights#List_of_permissions">permissions</a>,&nbsp;而不是像&nbsp;<a href="http://www.mediawiki.org/wiki/Manual:Administrators">administrators</a>&nbsp;一样的用户组。下面再给出一些例子：
  </p>
  
  <p>
    *&nbsp;<a href="http://en.wikipedia.org/wiki/MediaWiki:Gadget-modrollback">modrollback</a>[ResourceLoader|rights=<a href="http://www.mediawiki.org/wiki/Manual:Administrators#Rollback">rollback</a>]|<a href="http://www.mediawiki.org/wiki/MediaWiki:Gadget-modrollback.js">modrollback.js</a>
  </p>
  
  <p>
    *&nbsp;<a href="http://en.wikipedia.org/wiki/MediaWiki:Gadget-UTCLiveClock">UTCLiveClock</a>[ResourceLoader|rights=<a href="http://www.mediawiki.org/wiki/Manual:Purge">purge</a>]|<a href="http://www.mediawiki.org/wiki/MediaWiki:Gadget-UTCLiveClock.js">UTCLiveClock.js</a>
  </p>
  
  <p>
    *&nbsp;<a href="http://meta.wikimedia.org/wiki/User:Pathoschild/Scripts/Ajax_sysop">Ajax_sysop</a>[ResourceLoader|rights=<a href="http://www.mediawiki.org/wiki/Help:Patrolling">patrol</a>,<a href="http://www.mediawiki.org/wiki/Manual:Administrators#Rollback">rollback</a>,<a href="http://www.mediawiki.org/wiki/Manual:Administrators#Rollback">markbotedits</a>,<a href="http://www.mediawiki.org/wiki/Manual:Administrators#Deletion">delete</a>]|<a href="http://meta.wikimedia.org/wiki/User:Pathoschild/Scripts/Ajax_sysop.js">Ajax_sysop.js</a>
  </p>
  
  <p>
    &nbsp;
  </p>
  
  <p>
    <span style="font-size:16px;"><strong>ResourceLoader:</strong></span>
  </p>
  
  <p>
    所有的gadget的css总是通过ResourceLoader被加载的。但是，一些老旧的javascript写法经常与ResourceLoader不兼容，所以每一个gadget必须被显式地注明兼容性才能被ResourceLoader加载。
  </p>
  
  <p>
    否则，会使用旧式的写法&nbsp;<script&nbsp;src="/w/index.php?title=MediaWiki:Gadget-gadget_name.js&action=raw">&nbsp;。
  </p>
  
  <p>
    &nbsp;
  </p>
  
  <p>
    <span style="font-size:16px;"><strong>页面：</strong></span>
  </p>
  
  <p>
    Gadget的定义行后面部分提定了组成gadget的Javascript或者css代码的文件，这些代码文件被放置在系统消息中(System Message)。所以的文件都必须以.js或者.css为扩展名。每个gadget都可以使用任意多个系统消息。一些共用的功能可以被多个Gadget使用。如下：
  </p>
  
  <p>
    &nbsp;*&nbsp;frobinator|commonStuff.js|frob.js|frob.css|pretty.css
  </p>
  
  <p>
    &nbsp;*&nbsp;l33t|commonStuff.js|tools.js|l33t.js
  </p>
  
  <p>
    &nbsp;
  </p>
  
  <p>
    <span style="font-size:16px;">节(Sections)：</span>
  </p>
  
  <p>
    定义在MediaWiki:Gadgets-definition中的gadget列表可以被分成多个节。每个节用两个或者多个"="号起头和结尾，&ldquo;=&rdquo;中间指定节的名字。如：
  </p>
  
  <p>
    &nbsp;==&nbsp;interface-gadgets&nbsp;==
  </p>
  
  <p>
    这样就定义了一个节(Section)，标题在&nbsp;<a href="http://www.mediawiki.org/wiki/MediaWiki:Gadget-section-interface-gadgets">MediaWiki:Gadget-section-interface-gadgets</a>&nbsp;页面中定义。
  </p>
  
  <p>
    copyright ykyi.net
  </p>
  
  <p>
    &nbsp;
  </p>
</div>

&nbsp;