---
title: 还没有域名建站？2026年最新免费域名推荐
cover: 'https://img.mc-sep.top/i/5f04c588-fef5-4aa3-9fa1-1407e17af15a.webp'
categories: 域名
tags:
  - 免费域名
  - 域名
ai_text: >-
  本文介绍免费二级域名注册教程，先讲解DNS作用及Cloudflare优势与绑定步骤，还推荐了多款DNS服务商；接着详细说明DNSHE、Stackryze等七个平台的域名资源、注册方式、限制及能否托管CF等情况，最后以表格总结各平台对比，方便读者选择。
abbrlink: 38300
date: 2026-04-13 18:58:51
---

现在都6202年了，你不会还在用古老的 xxx.github.io 吧？

本期教程我将带你注册免费的二级域名！

## 小介绍：什么是DNS？

DNS 是互联网的域名系统，作用是把好记的网址翻译成电脑能识别的 IP 地址。像 Cloudflare 这类专业 DNS 服务，不仅解析速度快，还采用全球节点就近响应，让网页加载更流畅。同时它具备加密解析、防劫持、防 DDoS 攻击等安全能力，能保护上网隐私和域名安全，既适合个人用来提升上网体验，也能为网站提供稳定可靠的解析与防护，是现代网络中重要的基础服务。

为什么要绑定到Cloudflare？因为这样子你可以设置很多记录。拿我的mc-sep.top举例，本来只能用MC-Sep.top，但是托管后，就可以添加记录了，比如blog.mc-sep.top，可以添加分支。

好了，现在开始正片吧！

## 提示：如何将域名绑定到其他DNS代理商

你懂的就直接跳过就行，这里以Cloudflare为例。

1. 注册Cloudflare账号。（https://dash.cloudflare.com/）

2. 在Dashboard选择添加->连接域。

![image](https://img.mc-sep.top/i/a1dbc555-6fb5-499c-b8e8-277a0b6a3876.webp)

3. 输入你刚注册的域名。点击下一步。

![image](https://img.mc-sep.top/i/5b714ebc-f79f-476b-afd9-632a6bf606c2.webp)

提示：如果出现报错：**Please ensure you are providing the root domain and not any subdomains (e.g., example.com, not subdomain.example.com)** 这就意味着你注册的 这个根域名 已经在cloudflare被注册了，你需要换一家DNS代理商。

4. 选择FREE计划，下一步。

5. 在添加记录那个页面直接点下一步，后续再添加记录，前往激活。

6. 下个页面，你会看到他给你的两个ns服务器，是类似长这样的：

ns1.example.com

ns2.example.com

7. 回到你注册域名的地方，点击“DNS服务器”（或NS服务器等类似的按钮），把其他NS服务器全部删掉，粘贴Cloudflare给你的两个ns服务器，点击应用。

8. 现在可以耐心等待了。不出意外的话，等待几分钟你就会看到域名已经被Cloudflare托管。

9. 如果后续你的域名出现访问时”重定向次数过多“的问题，请前往Cloudflare->你注册的域名的管理->SSL/TLS中，把“灵活”改为其他的（完全/完全严格/关闭）

![image](https://img.mc-sep.top/i/fd6cf11d-d73f-411f-acfd-f5a874a8a651.webp)

其他优秀的DNS：

Google Public DNS | https://developers.google.com/speed/public-dns
Quad9 | https://www.quad9.net/
OpenDNS (Cisco) | https://www.opendns.com/
AdGuard DNS | https://adguard-dns.io/
NextDNS | https://nextdns.io/


## 1. DNSHE

官网：https://www.dnshe.com/

可注册的域名（有时候会变）：cc.cd/cn.mt(需要邀请码，不可绑CF)/ccwu.cc/bbroot.com(需要邀请码)

注册方法：

1. 访问DNSHE官网，选择免费注册。
2. 在下一个页面里填写个人信息。

`Tips: 现在他们只支持Google, Microsoft, Tencent(QQ), NetEase(163,126), Apple, Yahoo, Sina, Sohu, and others注册商的邮箱`

3. 收取验证码验证账号，登录
4. 登陆后在上面的图标那里换成中文。
5. 在左侧选择“免费域名”。

![image](https://img.mc-sep.top/i/5916fe0b-b0b6-4259-917e-8d7bc567868e.webp)

6. 进入新的界面（https://my.dnshe.com/index.php?m=domain_hub），选择“注册新域名”。

7. 输入你想注册的域名。

8. 更改DNS解析商。

9. 如果你觉得5个不够，填写我的邀请码，可以增加1个！（位置：免费域名->邀请好友解锁额度->使用他人邀请码，填写**ZU9EF99929**。（域名注册那个我就不给了，怕有人乱搞）

续费方法：可用日期<=180天时，访问https://my.dnshe.com/index.php?m=domain_hub续费。

`Tips: 有些域名是可以注册3650天的！`

![image](https://img.mc-sep.top/i/a4c912b3-7ab3-4e1a-b09d-8cb1a04304b0.webp)

到这里你已经有4个选择了，别急，还有！

## 2. Stackryze

官网：https://domain.stackryze.com/

可注册：indevs.in/sryze.cc

注册方式是差不多的。只不过他最多可以注册3个域名（2个免费+1个Github加Star）

## 3. Digitalplat

官网：https://dash.domain.digitalplat.org/

可注册：us.kg(要3$)/xx.kg(也要3$)/qzz.io/qd.je/dpdns.org

`Tips: us.kg和xx.kg因为被滥用了，很多非法网站用这个域名，损坏了他们的声誉，所以现在要钱了...`

注意：
- 这个网站对人物身份比较严格，所以你可以访问这个网站来生成假的身份绕过检测：https://www.fakepersongenerator.com/

- 这个网站最多创建一个免费域名，建议换多个邮箱来注册。

## 4. Willin Domains

官网：https://js.cool/

可注册域名：js.cool/憨憨.我爱你/v0.chat/css.fund/kaiyuan.fund（都不可以托管到CF，要更改ns服务器要提issue，可参考上面提到的其他dns代理商）

普通用户可以注册0个，Follow可以注册5个，VIP可以注册20个。

## 5.其他小众的！

### Cloudns

官网：https://cloudns.net

可注册：abrdns.com /cloud-ip.cc

是否可以托管到cloudflare：不可以

### Zabc

官网：zoneabc.net

可注册：webm.cc / zabc.net / sylu.cc / sylu.net / acg.rest / vvvv.ee / ctrl.li

是否可以托管到cloudflare：不可以

### FreeDNS

官网：https://freedns.afraid.org/

可注册：bot.nu / ftp.sh / soon.it / v0x.eu 等

是否可以托管到cloudflare：不可以

## 总结

|   | DNSHE  | Stackryze  |  Digitalplat | Willin Domains  |  Cloudns | Zabc  |  FreeDNS |
| :------------: | :------------: | :------------: | :------------: | :------------: | :------------: | :------------: | :------------: |
| 可注册种类  |  4（有时变化） | 2  |  5 | 5 |  2 | 7  |  4+ |
|  是否可托管cf |  大部分√ |  √ |  √ | ×  |  × |  × |  × |
|  是否能改NS | √  | √  |  √ |  要申请 | ×  | ×  |  × |
|  限制注册数 |  5+5 | 2+1  | 1  | 0+5+15  | 未知  | 未知  |  未知 |
|  时间 | 1年/10年（可续费）  | 1年（可续费）  |  1年（可续费） |  永久 |  永久 | 永久  |  永久 |
|  推荐指数（1-5） |  5 | 4  | 4  |  3 | 1  |  1 |  2 |


