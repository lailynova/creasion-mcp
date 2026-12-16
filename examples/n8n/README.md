# Creasion n8n Workflow Templates

Ready-to-import n8n workflows using Creasion's REST API (`https://creasionapp.com/v1`).

## Templates

1. **`cross-post-video-reels.json`** — Register a video URL via `POST /v1/media`, publish to TikTok, Instagram Reels, and YouTube Shorts in one call (`POST /v1/posts`), wait 10s, and check per-platform status (`GET /v1/posts/{id}`).
2. **`schedule-text-post.json`** — List connected accounts (`GET /v1/accounts`) and schedule a multi-platform text post (`POST /v1/posts` with `scheduled_at`) for LinkedIn, Threads, or X.

## How to Import

1. Open n8n → **Workflows** → **Import from File** (or paste the JSON directly into the canvas).
2. Open the **`Config (Edit Here)`** node and replace:
   - `creasion_api_key` with your API key from `https://creasionapp.com/dashboard`
   - `accounts` with your connected account refs (run `List Connected Accounts` or `GET /v1/accounts` to copy exact values like `tiktok:...`, `instagram:...`, `linkedin:person:...`).
3. Click **Test workflow**.
