---
title: 设置变量GIT_CURL_VERBOSE可以帮助调试git出错
author: kamus
date: 2013-11-27T04:43:22+00:00
wpid: 1055
categories:
  - Uncategorized
tags:
  - git

---
今天操作git的时候又出错了:

error: Failed connect to github.com:8080; No route to host while accessing https://github.com/zausiu/gryphon/info/refs  
fatal: HTTP request failed

&nbsp;

之前用公司的http代理上git,&nbsp;

#git config -l

http.proxy=http://web-proxy.oa.com:8080

&nbsp;

设置变量GIT\_CURL\_VERBOSE可以看到详细的出错情况：

#export GIT\_CURL\_VERBOSE=1

\# git pull  
* Couldn't find host github.com in the .netrc file; using defaults  
* About to connect() to proxy web-proxy.oa.com port 8080 (#0)  
* &nbsp; Trying 10.14.36.100&#8230;  
* 0x23d67b0 is at send pipe head!  
* STATE: CONNECT => WAITCONNECT handle 0x23df5f0; (connection #0)&nbsp;  
* No route to host  
* Failed connect to github.com:8080; No route to host  
* Closing connection #0  
* Couldn't find host github.com in the .netrc file; using defaults  
* About to connect() to proxy web-proxy.oa.com port 8080 (#0)  
* &nbsp; Trying 10.14.36.100&#8230;  
* 0x23d67b0 is at send pipe head!  
* STATE: CONNECT => WAITCONNECT handle 0x23df5f0; (connection #0)&nbsp;  
* No route to host  
* Failed connect to github.com:8080; No route to host  
* Closing connection #0  
error: Failed connect to github.com:8080; No route to host while accessing https://github.com/zausiu/gryphon/info/refs  
fatal: HTTP request failed

<span style="color: rgb(0, 0, 0); font-family: Verdana, Geneva, sans-serif; font-size: 16px; line-height: 22px;">copyright ykyi.net</span>

&nbsp;

&nbsp;

&nbsp;