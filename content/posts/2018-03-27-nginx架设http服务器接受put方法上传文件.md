---
title: nginx架设HTTP服务器接受PUT方法上传文件
author: kamus
date: 2018-03-27T08:46:21+00:00
wpid: 1439
meta_description:
  - nginx接受PUT方法
categories:
  - Tech Articles
  - Web
tags:
  - nginx

---
最近用nginx架了个http服务器，通过http上传文件。  
nginx的配置如下：

<pre class="line-numbers prism-highlight" data-start="1"><code class="language-null">        location ~ ^/wraith {
            root /data/tmp;
            dav_methods PUT;
            dav_access user:r group:r all:r;
            create_full_put_path on;

            limit_except GET {
            }
        }
</code></pre>

如上，子目录/wraith将接受PUT方法。

<pre class="line-numbers prism-highlight" data-start="1"><code class="language-null">$curl -XPUT --data-binary @${TAR_PATH} --noproxy '*'  http://xxx.xxx.xxx.xxx/wraith/${TAR_FILE}
</code></pre>

如上用curl通过http上传文件到服务器的/data/tmp目录下，文件命名为${TAR_FILE}