# Creasion n8n Workflow Templates

Ready-to-import n8n workflows using Creasion's REST API (`https://creasionapp.com/v1`).

## Templates

### 1. `airtable-content-queue.json` (Production Content Queue)
A full Airtable → Creasion content pipeline with pre-flight platform validation, media registration, 30s status polling, partial-failure tracking (so retries never double-post), and Airtable write-back.

**Reference Airtable Base:** [View / Copy Structure](https://airtable.com/apppozS4bfQTaOVuN/tbliI7mPWT546JCpw/viwB2wW5oYtO5rBfD?blocks=hide)

**Required Airtable Columns:**
| Column | Type | Values / Notes |
| :--- | :--- | :--- |
| `Content` | Long text | Post caption/text |
| `Media` | Attachment | Images, videos, or PDF |
| `Platforms` | Multiple select | `Instagram`, `Tik Tok`, `Linkedin`, `Threads`, `You Tube`, `X`, `Pinterest`, `Facebook` |
| `Post Time` | Date & time | Scheduled publish time |
| `Status` | Single select | `On Review`, `Ready`, `Published`, `Failed` |
| `Published At` | Date & time | Auto-filled on success |
| `Error` | Long text | Auto-filled on failure (also tracks `Already published:` accounts for safe retries) |

**Setup after import:**
1. Create an **HTTP Header Auth** credential named `Creasion API` (`Authorization`: `Bearer YOUR_API_KEY`).
2. Connect your **Airtable Personal Access Token** credential.
3. Replace `YOUR_AIRTABLE_BASE_ID` and `YOUR_AIRTABLE_TABLE_ID` in `Find Ready Content`, `Mark Published`, and `Mark Failed`.

---

### 2. `cross-post-video-reels.json` (30-Second Quickstart)
No Airtable needed. Register a video URL via `POST /v1/media`, cross-post to TikTok, Instagram Reels, and YouTube in one call (`POST /v1/posts`), wait 10s, and check per-platform status.

### 3. `schedule-text-post.json` (Simple Text Scheduler)
List connected accounts (`GET /v1/accounts`) and schedule a multi-platform text post (`POST /v1/posts` with `scheduled_at`) for LinkedIn, Threads, or X.
