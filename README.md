# IT HelpDesk Bot

Telegram support for cashiers, built with Cloudflare Workers and a SQLite-backed Durable Object. The interface and troubleshooting guides are in Russian.

## How it works

1. Send `/start` and select a device or service.
2. Choose a symptom and follow the instructions. Some guides include cable diagrams.
3. Tap **Не помогло** to send the issue and your Telegram identity to the administrator.

The administrator can edit guides and photos in a private chat with `/admin`. Requests go directly to Telegram. There is no separate ticket status dashboard.

## Deploy your own instance

Use a new Telegram bot from @BotFather, Node.js with npm and a Cloudflare account. Start a private conversation with the bot from the admin account first.

1. Choose a unique Worker name in `wrangler.json`. Keep the PANEL binding and migration.
2. In the project directory run the following commands. Enter each secret at its prompt.

```sh
npx wrangler login
npx wrangler deploy
npx wrangler secret put BOT_TOKEN
npx wrangler secret put ADMIN_CHAT_ID
npx wrangler secret put WEBHOOK_SECRET
```

Use the BotFather token, the numeric Telegram user ID of the initial owner (also the notification recipient), and a random secret such as 32 random bytes encoded in hex. Keep all three private.

3. Register the HTTPS Worker URL with Telegram. In Bash, set WORKER_URL to the URL printed by Wrangler and provide the same secrets when prompted.

```bash
read -rp "Worker HTTPS URL " WORKER_URL
read -rsp "Bot token " BOT_TOKEN && echo
read -rsp "Webhook secret " WEBHOOK_SECRET && echo
curl -sS -X POST "https://api.telegram.org/bot${BOT_TOKEN}/setWebhook" \
  --data-urlencode "url=${WORKER_URL}" \
  --data-urlencode "secret_token=${WEBHOOK_SECRET}" \
  --data-urlencode 'allowed_updates=["message","callback_query"]'
unset BOT_TOKEN WEBHOOK_SECRET
```

4. Check for an OK response, then test `/start`, a sample escalation and `/admin`.

## Privacy

Anyone who finds the bot can view its guides and submit requests. Keep internal credentials and personal data out of guides. Restrict access before using private company content. The public repository contains no live database.
