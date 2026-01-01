Apprise Notify | [🏠 返回首页](Home) | [📦 查看仓库](https://github.com/sinspired/apprise_vercel) | [⚡️ 1分钟搞定通知渠道设置](快速设置教程)

快速链接: [Telegram](Telegram) · [Discord](Discord) · [Bark](Bark) · [Ntfy](Ntfy) · [钉钉](DingTalk) · [企业微信](WeCom) · [Email](Email)

```bash
curl -X POST "https://您的域名/notify" \
  -H "Content-Type: application/json" \
  -d '{
    "urls": "tgram://BOT_TOKEN/CHAT_ID",
    "title": "测试通知",
    "body": "这是一条来自页脚的示例消息。",
    "type": "info",
    "format": "text"
  }'
```

欢迎反馈问题，交流使用体验！

> Telegram 频道: [关注](https://t.me/sinspired_ai)⁠ 使用交流，功能讨论，issure反馈，新版本通知
