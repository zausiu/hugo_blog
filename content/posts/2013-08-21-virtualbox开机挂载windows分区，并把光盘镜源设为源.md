---
title: virtualBox开机挂载windows分区，并把光盘镜源设为源
author: kamus
date: 2013-08-21T08:33:59+00:00
wpid: 981
categories:
  - Tech Articles
  - Unix / Linux
tags:
  - Linux
  - virtualbox

---
virtualBox开机挂载windows分区，并把光盘镜源设为源。

设置fstab文件。把windows的d,e,f盘分别开机挂载到了/misc/d <span style="font-size: 13px;">/misc/e&nbsp;/misc/f</span>&nbsp;。/misc是自建的目录，是miscellany的缩写。

\# cat /etc/fstab&nbsp;

\# /etc/fstab: static file system information.  
#  
\# Use 'blkid' to print the universally unique identifier for a  
\# device; this may be used with UUID= as a more robust way to name devices  
\# that works even if disks are added and removed. See fstab(5).  
#  
\# <file system> <mount point> &nbsp; <type> &nbsp;<options> &nbsp; &nbsp; &nbsp; <dump> &nbsp;<pass>  
\# / was on /dev/sda1 during installation  
UUID=590c2b64-87b7-4f92-b32f-7133139be772 / &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ext4 &nbsp; &nbsp;errors=remount-ro 0 &nbsp; &nbsp; &nbsp; 1  
\# swap was on /dev/sda5 during installation  
UUID=1e4e1188-d057-4210-99e7-6f2d1529db80 none &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;swap &nbsp; &nbsp;sw &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;0 &nbsp; &nbsp; &nbsp; 0  
/dev/sr0 &nbsp; &nbsp; &nbsp; &nbsp;/media/cdrom0 &nbsp; udf,iso9660 user,noauto &nbsp; &nbsp; 0 &nbsp; &nbsp; &nbsp; 0  
D_DRIVE &nbsp; &nbsp; &nbsp; &nbsp; /misc/d &nbsp; &nbsp; &nbsp; &nbsp; vboxsf &nbsp; &nbsp; &nbsp;rw,auto &nbsp; &nbsp; &nbsp; &nbsp; 0 &nbsp; &nbsp; &nbsp; 0 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 0  
E_DRIVE &nbsp; &nbsp; &nbsp; &nbsp; /misc/e &nbsp; &nbsp; &nbsp; &nbsp; vboxsf &nbsp; &nbsp; &nbsp;rw,auto &nbsp; &nbsp; &nbsp; &nbsp; 0 &nbsp; &nbsp; &nbsp; 0 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 0  
F_DRIVE &nbsp; &nbsp; &nbsp; &nbsp; /misc/f &nbsp; &nbsp; &nbsp; &nbsp; vboxsf &nbsp; &nbsp; &nbsp;rw,auto &nbsp; &nbsp; &nbsp; &nbsp; 0 &nbsp; &nbsp; &nbsp; 0 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 0  
/misc/d/debian\_ios/debian-7.1.0-amd64-DVD-1.iso /misc/a\_iso udf,iso9660 user,loop,auto 0 0  
/misc/d/debian\_ios/debian-7.1.0-amd64-DVD-2.iso /misc/b\_iso udf,iso9660 user,loop,auto 0 0  
/misc/d/debian\_ios/debian-7.1.0-amd64-DVD-3.iso /misc/c\_iso udf,iso9660 user,loop,auto 0 0

&nbsp;

我的sourcse.lst文件。

<span style="line-height: 1.6em;">deb file:///misc/a_iso stable main contrib</span>

<span style="line-height: 1.6em;">deb file:///misc/b_iso stable main contrib</span>

deb file:///misc/c_iso stable main contrib

&nbsp;

&nbsp;