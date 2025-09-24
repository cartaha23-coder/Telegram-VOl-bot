# Telegram Volume Bot

A simple Telegram bot that receives TradingView webhook alerts and sends them to your Telegram.

## Setup

1. Add environment variables in Render:
   - BOT_TOKEN
   - CHAT_ID
   - WEBHOOK_SECRET

2. Deploy on Render.

3. In TradingView, set webhook URL:
   https://<your-app>.onrender.com/webhook

And message JSON:
```json
{"passphrase":"<your-secret>"}
```
