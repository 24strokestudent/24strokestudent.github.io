---
title: "英文精读做成了 Android 版"
description: "从本地网页小站，到用 Rust 和 Jetpack Compose 重写的 Android 应用"
date: 2026-12-31T21:30:00+08:00
lastmod: 2026-12-31T21:30:00+08:00
draft: false
categories: [项目]
tags: [Android, Rust, 英文精读]
math: false
mermaid: false
---

原来的英文精读是一个本地小站，后端用 Python FastAPI，页面是原生网页。后来我把它做成了 Android 版。

这一版的核心逻辑用 Rust 重写，界面是原生的 Jetpack Compose，不依赖原来的 Python 服务，也不是用 WebView 套一层网页。代码放在公开仓库 [english-close-reading-android](https://github.com/24strokestudent/english-close-reading-android)，协议是 MIT。

## 发布过程

先发了一个测试版 `v0.1.0-beta.1`，随后发布正式版 `v1.0.0`。正式版的界面按设计师的 v1 定稿重做，底色是暖纸色，主色是松绿，适合长时间逐句看文章。

之后又发了两个补丁。`v1.0.1` 修的是键盘弹出时，输入框和按钮被裁切的问题。`v1.0.2` 修的是设置页底部导航栏盖住「本地演练」一行。现在的最新正式版是 `v1.0.2`。

## 能做什么

把一篇英语文章贴进去，或者载入示例，就可以按句看原文、中文译文和结构说明。译文和结构说明可以分别开关。

点句子里的单词，可以查本地词库，看到音标、词性和中文义项，也可以把这个词收进生词本。生词本可以加入、移出，数据留在设备上。

译文需要配置模型。支持 OpenAI 兼容接口，也支持本机或局域网里的 Ollama。没有配置模型时，分句和查词仍然可以用，页面会提示先填写接口。

## 还想记下的

这是从本地网页走到手机上的一次重写。界面和两处显示问题是发布之后才补上的，后面如果还有使用中的问题，我会继续改。
