# Creasion MCP Server

Hosted **Streamable HTTP** Model Context Protocol (MCP) server for [Creasion](https://creasionapp.com) — a headless social publishing layer. Connect your social accounts once via OAuth in Creasion and let any AI agent publish, schedule, and track posts across 8 platforms without maintaining per-platform developer apps, OAuth token refreshes, or app reviews.

- **Hosted Endpoint:** `https://creasionapp.com/v1/mcp`
- **Transport:** Streamable HTTP (JSON-RPC 2.0, MCP protocol `2025-06-18`)
- **Authentication:** `Authorization: Bearer <YOUR_API_KEY>`
- **API Docs:** [creasionapp.com/docs](https://creasionapp.com/docs)

---

## Supported Platforms

| Platform | Account Ref Format | Notes |
| :--- | :--- | :--- |
| **TikTok** | `tiktok:<open_id>` | Video required (`publish` or `draft` mode, optional `tiktok_video_cover_timestamp_ms`) |
| **Instagram** | `instagram:<ig_id>` | Photo or video Reel required (optional `cover_url`, `thumb_offset`, `share_to_feed`) |
| **LinkedIn** | `linkedin:person:<id>` / `linkedin:org:<id>` | Text, image, video (with optional `linkedin_cover_media_id`), or PDF carousel (`document_title`) |
| **YouTube** | `youtube:<channel_id>` | Video or Shorts required (optional `video_title`, `youtube_thumbnail_media_id`) |
| **X (Twitter)** | `x:<user_id>` | Text, up to 4 media items, or reply (`reply_to_id`); metered prepaid credit ($0.02/post, $0.25 with link) |
| **Threads** | `threads:<threads_user_id>` | Text (max 500 UTF-8 bytes) or 1 media item; optional `topic_tag`, `reply_to_id` |
| **Facebook** | `facebook:page:<page_id>` | Facebook Pages; optional `link` preview |
| **Pinterest** | `pinterest:board:<board_id>` | Image or video Pin required per board; optional `cover_image_url` |

---

## Quick Start

1. Sign up at [creasionapp.com](https://creasionapp.com) and connect your social accounts in the **Dashboard**.
2. Create an API key in your **Dashboard / Settings** (the same Bearer key works for both REST and MCP).
3. Add the hosted MCP server configuration to your AI client below.

---

## Client Configuration

### Claude Code

```bash
claude mcp add --transport http creasion https://creasionapp.com/v1/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

### VS Code / Cursor (`mcp.json`)

```json
{
  "mcpServers": {
    "creasion": {
      "type": "http",
      "url": "https://creasionapp.com/v1/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

### OpenAI Codex (`~/.codex/config.toml`)

```toml
[mcp_servers.creasion]
url = "https://creasionapp.com/v1/mcp"
http_headers = { "Authorization" = "Bearer YOUR_API_KEY" }
```

### Clients that require `stdio` (via `mcp-remote`)

For MCP clients that do not yet natively support remote Streamable HTTP URLs:

```json
{
  "mcpServers": {
    "creasion": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://creasionapp.com/v1/mcp",
        "--header",
        "Authorization:Bearer YOUR_API_KEY"
      ]
    }
  }
}
```

---

## Available MCP Tools

| Tool | Description | Key Arguments |
| :--- | :--- | :--- |
| `list_accounts` | List connected social accounts and their health (`ok` / `needs_reconnect`). | None |
| `list_posts` | List posts newest-first using cursor pagination. | `limit`, `cursor` |
| `publish_post` | Publish immediately to one or more connected accounts (returns post `id` in `queued` state). | `accounts`, `content`, `media`, platform options |
| `schedule_post` | Schedule a post for a future ISO 8601 timestamp (`scheduled_at`). | `accounts`, `content`, `scheduled_at`, `media`, platform options |
| `get_post_status` | Get a post's overall status and per-account results (`platform_post_id`, `url`, or `error`). | `id` |

### Platform-Specific Tool Arguments (`publish_post` / `schedule_post`)

- **TikTok:** `tiktok_post_mode` (`"publish"` | `"draft"`), `tiktok_video_cover_timestamp_ms`
- **Instagram Reels:** `cover_url` or `thumb_offset`, `share_to_feed`
- **LinkedIn:** `document_title` (for PDF carousels), `linkedin_cover_media_id` (for video covers)
- **YouTube:** `video_title`, `youtube_thumbnail_media_id`
- **Threads / X:** `reply_to_id`, `topic_tag` (Threads only)
- **Facebook:** `link`
- **Pinterest:** `cover_image_url`

### Media Uploads

Before referencing `media` handles (`media_...`) in `publish_post` or `schedule_post`, register or upload media through the REST API (`POST https://creasionapp.com/v1/media`):

- **From URL:** `POST /v1/media` with `{ "url": "https://cdn.example.com/video.mp4" }` -> returns a ready `media_...` handle.
- **File upload:** `POST /v1/media` with `{ "filename": "clip.mp4", "content_type": "video/mp4" }`, `PUT` bytes to the returned presigned URL, then call `POST /v1/media/{id}/confirm`.

---

## Plans & Quotas

- **Free:** 2 connected accounts, 30 posts/month (full REST + MCP access included)
- **Paid:** 25 connected accounts, 3,000 posts/month
- **X (Twitter):** Billed per post from prepaid credit (`$0.02`/post, `$0.25` when containing a link)

See [creasionapp.com/pricing](https://creasionapp.com/pricing) and [creasionapp.com/use-cases](https://creasionapp.com/use-cases) for full details.

---

## Links

- Website: [creasionapp.com](https://creasionapp.com)
- API & MCP Docs: [creasionapp.com/docs](https://creasionapp.com/docs)
- Markdown Docs (LLM-friendly): [creasionapp.com/docs/markdown](https://creasionapp.com/docs/markdown)
- Support: `support@creasionapp.com`
