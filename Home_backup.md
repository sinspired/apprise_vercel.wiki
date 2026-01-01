## 📢 Apprise Vercel Notify

欢迎来到项目 Wiki！请先阅读 [[Home]]，然后查看 [[Setup|安装说明]] 和 [[Usage]]。

## 介绍

Apprise Vercel 是一个**无服务器极简通知服务**，它的主要设计目的是消除不同通知服务之间使用上的不一致性。通过利用一个简单的 URL 字符串，你可以向 Telegram、Email、钉钉、企业微信 等 `100+` 目标发送通知。

![Apprise](https://img.shields.io/badge/Apprise-1.9.6-00A98F)
![Runtime](https://img.shields.io/badge/Runtime-Vercel%20Serverless-000000?logo=vercel&logoColor=white)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)

## 🛠️ 部署

点击下方按钮，一键部署到你的 `Vercel` 账户：

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/sinspired/apprise_vercel)

> [!TIP]  
> 部署完成后访问 `https://your-project.vercel.app` 可在前端页面测试 `API` 和通知目标。

## 🔔 通知渠道

支持 `100+` 通知渠道，完整列表请查阅 [Apprise 官方 Wiki](https://github.com/caronc/apprise/wiki)。

常用渠道示例：

- Telegram: `tgram://BOT_TOKEN/CHAT_ID`
- Discord: `discord://WEBHOOK_ID/WEBHOOK_TOKEN`
- 钉钉 (DingTalk): `dingtalk://TOKEN`
- 邮件 (Email): `mailto://user:pass@smtp.example.com:587`
- Bark (iOS): `bark://DEVICE_KEY`
- 企业微信 (WeCom): `wecombot://{botkey}`

更多详细教程请查看 [Wiki](https://github.com/sinspired/apprise_vercel/wiki)。

## 📄 许可证

本项目遵循 GPL-3.0 许可证。
