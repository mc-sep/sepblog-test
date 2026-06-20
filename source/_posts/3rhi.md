---
title: 搞机日记——华为儿童手表3X破解
cover: https://img.mc-sep.top/i/6c01a404-d83c-41de-9197-f220ec4a43ec.webp
categories: 搞机日记
tags:
  - Android
abbrlink: 21069
date: 2025-08-26 09:18:00
ai_text: 这篇帖子记录了博主破解华为儿童手表3X的过程。博主首先列出了破解目标（打开adb调试、自由安装软件、解除BL锁Root）和所需材料，然后详细描述了破解步骤，包括进入开发者模式、安装自定义APK等。虽然成功安装了自定义软件，但最终未能解锁BL锁。 过程中遇到问题，例如安装包版本限制，博主也进行了相应的解决。
---

## 前言
有一段时间没有更新了。学业问题，好久才能更新一次。对不起大家！

回到正题。今天，我偶然发现了家里的老古董：

![](https://img.mc-sep.top/i/f44c8006-96a2-4211-aa4d-7d7546ef146e.webp)
是的，一个特别古老的手表，而今天，我尝试破解这个手表。

## 实操
### 破解目标
1. 打开并成功进入adb调试
2. 自由安装软件
3. 解除BL锁，Root
### 材料
- 一个脑子
- 一个华为儿童手表3X
- 安卓手表ADB实用工具箱（或者WearOS）
- 一根数据线（注意，是带数据传输的，而不是充电线）
- 手机上安装MT管理器
### 开始肘击
1. 老样子看看手表的CPU品牌和安卓版本
![](https://img.mc-sep.top/i/a6934227-56c8-4f95-bae2-7501b40f3084.webp)
2. 这个CPU已经很老了，3700多岁了（口误）
![](https://img.mc-sep.top/i/48394080-0074-4689-9879-df6d5e39411e.webp)
3. 打开设置，连续点击版本号，进入开发者模式。
![](https://img.mc-sep.top/i/5636a4a6-60ae-4d60-825b-3bd8911acbae.webp)
![](https://img.mc-sep.top/i/6880a5c9-471d-4006-8f76-467e19f6f6c4.webp)
4. 打开安卓手表ADB实用工具箱（后简称ADB工具），在手表上选择PTP模式，允许USB调试，出现这个页面就成功了
![](https://img.mc-sep.top/i/7e9d3319-37c7-410b-9645-5bd86a514bcf.webp)
至此，我们的目标1：打开并成功进入adb调试已经顺利完成了，开始我们的下一个目标。

5. 打开ADB工具，修改一下DPI，以后方便操作。（我建议改成200)
![](https://img.mc-sep.top/i/12ca1ef6-4c7c-434c-a37f-248d3dbe077d.webp)
6. 打开你的浏览器，打开[Wear应用库网页版](https://vincent8623.lanzn.com/b00zti91i)来下载应用（这里下载过了，不在演示）

7. 我们选择安装自定义APK，选择文件后安装。
![](https://img.mc-sep.top/i/3b246eef-0720-423a-90e5-cface2545059.webp)
![](https://img.mc-sep.top/i/22c66c6b-2380-4045-bcdc-17f87152a480.webp)
8. Oh man!失败了！！！
![](https://img.mc-sep.top/i/3504f8d4-96c4-48aa-a644-0d7db1ee4ef9.webp)
9. 为什么会失败呢？我让你们装的MT管理器不就来了？来看看安装包！
![](https://img.mc-sep.top/i/7f0579d1-6ac5-47e3-a487-3bbb2b1a838f.webp)
这就是问题。HW的工程师对V1的安装包做了限制。我们只需要改成V2,V3,V2+V3任选一个就可以了。

10. 重新安装
![](https://img.mc-sep.top/i/835e1657-da72-466e-a0be-9b195da9c602.webp)
11. 打开手表确认
![](https://img.mc-sep.top/i/f07aee08-92c1-42eb-a147-fb497be7cd39.webp)
APP测试
![](https://img.mc-sep.top/i/bebc6785-1e3f-4f22-b5db-18e7e14d0278.webp)
![](https://img.mc-sep.top/i/7f43e302-9f9a-48a0-9b28-17c53f35cb9c.webp)
至此，我们的目标2：安装自定义软件已经顺利:check_mark:了，开始我们的下一个目标。

12. adb重启到fastboot模式
```cmd
adb reboot fastboot
```
很可惜，他失败了。BL锁无法解锁，我还要再花时间研究。。。