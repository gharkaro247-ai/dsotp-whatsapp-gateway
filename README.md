# DSotp Baileys Gateway

A small, single-account WhatsApp Web gateway for DSotp. It exposes the `POST /send` contract used by the DSotp backend.

> **Important:** Baileys is an unofficial WhatsApp Web integration, not the official WhatsApp Business Platform. WhatsApp may restrict or disconnect linked accounts, and protocol changes can break the integration. Use a dedicated number you control, send only expected verification messages, and review WhatsApp's terms and policies. For business-critical OTP delivery, prefer the official WhatsApp Business Platform / Cloud API.

## Requirements
- Railway account
- GitHub account connected to Railway
- Node.js 22.13+ for local development
- A dedicated WhatsApp number that you control

## Deploy on Railway
1. Create a **private** GitHub repository named `dsotp-baileys-gateway`.
2. Extract this folder and upload its contents to the repository root.
3. In Railway, choose **New Project → Deploy from GitHub Repo**, then select `dsotp-baileys-gateway`.
4. Open the service's **Variables** tab and add `GATEWAY_API_TOKEN`, `GATEWAY_ADMIN_TOKEN`, `DATA_DIR=/app/data`, and `LOG_LEVEL=warn`.
5. Generate two different random tokens locally. Do not paste them into ChatGPT or commit them.
6. Add a Railway **Volume** mounted at `/app/data` to persist the SQLite WhatsApp session.
7. In **Settings → Networking**, generate a public domain. Railway provides HTTPS automatically.
8. Check `https://YOUR-DOMAIN/health` for `ok: true`.

## Pair WhatsApp
1. Open `https://YOUR-DOMAIN/admin` in a private browser tab.
2. Enter `GATEWAY_ADMIN_TOKEN` and choose **Check connection & show QR**.
3. On your dedicated phone, open WhatsApp → Linked devices → Link a device, then scan the QR.
4. Wait for the page to show `connected`.
5. Never share the QR code, admin token, API token, or SQLite session file.

## Connect DSotp
Set these secrets in DSotp's secure secret manager:
- `WHATSAPP_GATEWAY_URL=https://YOUR-DOMAIN` (no `/send` suffix)
- `WHATSAPP_GATEWAY_TOKEN` (same value as Railway's `GATEWAY_API_TOKEN`)

## API
- `GET /health` — public health check.
- `GET /status` — requires `Authorization: Bearer GATEWAY_API_TOKEN`.
- `POST /send` — same bearer token; JSON body: `{ "to": "+15551234567", "message": "Your DSotp code is 123456" }`.
- `GET /admin` — QR pairing page; its status and QR APIs require `GATEWAY_ADMIN_TOKEN`.

## Local run
```bash
cp .env.example .env
# Set independent random values for both tokens in .env
npm install
npm start
```

Keep `DATA_DIR` persistent and never commit its contents.
