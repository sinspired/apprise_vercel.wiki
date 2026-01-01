[返回首页](Home) | [查看仓库](https://github.com/sinspired/apprise_vercel)

```Bash
curl -X POST "https://您的域名/notify" \
  -H "Content-Type: application/json" \
  -d '{
    "urls": "tgram://BOT_TOKEN/CHAT_ID, mailto://user:pass@gmail.com",
    "title": "服务器警告",
    "body": "检测到 CPU 使用率过高！",
    "type": "warning",
    "format": "text"
  }'
```

欢迎反馈问题，交流使用体验！

> Telegram 频道: [关注](https://t.me/sinspired_ai)⁠ 使用交流，功能讨论，issure反馈，新版本通知
