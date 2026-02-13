# Telegram Form Proxy (Vercel)

## Deploy
1. Create a new Vercel project from this folder or a GitHub repo.
2. Set environment variables:
   - `TELEGRAM_BOT_TOKEN`
   - `TELEGRAM_CHAT_ID`
3. Deploy.

## Endpoint
`POST /api/submit`

Payload:
```json
{ "text": "message" }
```

## Notes
- Keep your bot token in Vercel environment variables.
- This endpoint is meant for small contact form payloads.
