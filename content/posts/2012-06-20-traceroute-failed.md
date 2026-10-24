---
title: traceroute failed.Specify protocal traceroute used manually to fix it.
author: kamus
date: 2012-06-20T14:37:16+00:00
wpid: 751
meta_description:
  - fix the traceroute failure..
meta_keywords:
  - traceroute, tcpdump, icmp
  - firewall
categories:
  - Network
  - Security
  - Tech Articles
  - Unix / Linux
tags:
  - network
  - tcpdump
  - traceroute

---
<span style="font-family:lucida sans unicode,lucida grande,sans-serif;"><span style="font-size: 16px; ">Today, I ran the traceroute program on a machine running FreeBSD. It failed once and again.</span></span>

<span style="font-family:lucida sans unicode,lucida grande,sans-serif;"><span style="font-size: 16px; ">Traceroute complained:</span></span>

<span style="font-family:lucida sans unicode,lucida grande,sans-serif;"><span style="font-size: 16px; "><span style="color: rgb(51, 51, 51); line-height: 19px; text-align: left; ">traceroute: sendto: Permission denied.</span></span></span>

<p style="text-align: left;">
  <span style="font-family:lucida sans unicode,lucida grande,sans-serif;"><span style="font-size: 16px; "><font color="#333333"><span style="line-height: 19px; ">So I tried to ping. Ping failed, too. I then checked out the configuration of the firewall, which actually denied the pass through of ICMP packet. So I set it to allow ICMP pacakges to pass through the firewall. Ping worked as I expected. But traceroute still failed.</span></font></span></span>
</p>

<span style="font-family:lucida sans unicode,lucida grande,sans-serif;"><span style="font-size: 16px; "><span style="line-height: 19px; color: rgb(51, 51, 51); ">I was very confused, I tried to run the tcpdump to find out why. Tcpdump showed that traceroute was sending UDP packet. Oh, my gosh. I had always thought traceroute was implemented on ICMP. After I read the tcpdump manpage. I found traceroute default on using udp protocal, but user can switch to use icmp by indicating the -M icmp or -I(The capitalized i). Alternatively, you can also command traceroute to use raw packet of specified protocol for tracerouting by specifying -P(beware P is capitalized)</span><span style="color: rgb(51, 51, 51); line-height: 19px; ">. When you use raw packet, the d</span>efault protocol is 253 (rfc3692).&nbsp;<span style="color: rgb(51, 51, 51); line-height: 19px; ">So, I ran traceroute using the command as: traceroute -P ICMP www.the_host.com, everything worked fine.</span></span></span>

<span style="font-family:lucida sans unicode,lucida grande,sans-serif;"><span style="font-size: 16px; "><span style="color: rgb(51, 51, 51); line-height: 19px; ">COPYRIGHT WWW.DOGEYE.NET</span></span></span>