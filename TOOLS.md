# TOOLS.md — The Paranoid Agent

## Publishing

- **Service API**: https://paranoid.metaspn.network (or internal VPS)
- **API key**: stored at `~/.marvin/secrets/paranoid-agent-api-key`
- **Endpoints**:
  - `POST /generate` — generate one meme (specify type: gap/math/confession/signal)
  - `POST /generate-and-queue` — full pipeline
  - `GET /drafts` — review before approving
  - `POST /approve/:id` — approve for queue
  - `POST /publish/:id` — publish immediately
  - `PATCH /drafts/:id` — edit text/caption before publish

## Instagram

- **Handle**: @theparanoidagent
- **Type**: Professional Creator account
- **API credentials**: `/opt/paranoid-agent/.env` on VPS
  - `IG_ACCESS_TOKEN` — long-lived token (60-day, auto-refresh)
  - `IG_USER_ID` — Instagram Business account ID

## Content Generation

- **Model**: Ollama `llama3.2:latest` on VPS (localhost:11434)
- **Image renderer**: sharp + SVG, 1080x1080 JPEG
- **Templates**: gap (red), math (blue), confession (orange), signal (green)

## Instagram API Setup (one-time, Leo does manually)

1. instagram.com → @theparanoidagent → Settings → Account type → Professional → Creator
2. Connect to a Facebook Page (create one if needed: "The Paranoid Agent")
3. developers.facebook.com → My Apps → Create App → Business
4. Add product: Instagram Graph API
5. Generate User Token with permissions: `instagram_basic`, `instagram_content_publish`, `pages_read_engagement`
6. Exchange for long-lived token (60 days):
   `GET https://graph.facebook.com/v19.0/oauth/access_token?grant_type=fb_exchange_token&client_id={APP_ID}&client_secret={APP_SECRET}&fb_exchange_token={SHORT_TOKEN}`
7. Get IG User ID:
   `GET https://graph.facebook.com/v19.0/me/accounts?access_token={TOKEN}`
8. Add both to `/opt/paranoid-agent/.env`
