# YouTube Transcript Studio

A production-grade web application for extracting, searching, exporting, translating, and analyzing YouTube video transcripts with AI.

## Features

- **Flexible URL & ID Parsing**: Supports `watch?v=`, `youtu.be/`, `/shorts/`, `/embed/`, `/live/`, `m.youtube.com`, `music.youtube.com`, `&t=`, `&list=`, playlist URLs, and bare 11-character video IDs.
- **Resilient Transcript Fallback Chain**:
  1. `youtube-transcript-api` (prefers manual captions over auto-generated)
  2. `yt-dlp` subtitle extraction (JSON3/VTT/SRT)
  3. Optional `yt-dlp` audio + `faster-whisper` speech-to-text (`ENABLE_WHISPER=true`)
- **Interactive Synced Player & Transcript**:
  - Embedded YouTube IFrame player with clickable timestamps
  - Auto-highlighting active cue and optional auto-scroll
  - Toggle timestamps and "merge into paragraphs" (pause + sentence boundary grouping)
  - Full-text search with match highlighting and next/previous navigation
  - Bookmark/favorite individual transcript lines
  - Copy to clipboard (plain text, timestamped, or Markdown)
- **8 Export Formats**: `TXT`, `SRT`, `VTT`, `JSON`, `CSV`, `Markdown`, `DOCX`, and `PDF` (with or without timestamps, sanitized filenames).
- **AI Studio (Google Gemini via `google-genai`)**:
  - Streaming summaries in 3 modes: `TL;DR`, `Detailed`, `Bullet Points` (with map-reduce chunking for long videos)
  - Auto-generated timestamped chapters
  - Key takeaways, action items, and notable quotes
  - Grounded Q&A chat with clickable timestamp citations (`[MM:SS]`)
  - Chunked translation to any language
  - Transcript cleanup (punctuation, casing, filler removal, speaker-turn formatting)
- **Batch & Playlist Processing**: Process entire playlists or multi-URL lists in a background queue with live progress and one-click ZIP download.
- **Production Polish**: Dark/light/system theme, keyboard shortcuts (`/` search, `c` copy, `e` export), local history (last 50), shareable `/t/[videoId]?lang=en` links, PWA manifest, SEO (`sitemap.xml`, `robots.txt`, Open Graph), and i18n-ready UI (`en`, `hi`, `te`).
- **Security & Reliability**: Strict YouTube domain allowlist (SSRF protection), per-IP rate limiting, Redis + in-memory caching (24h transcripts, 7d AI), structured JSON logs with request IDs, and graceful `IP_BLOCKED` fallback (manual transcript paste).

## Architecture

```mermaid
flowchart LR
    User["User Browser"] --> FE["Next.js 15 Frontend (Vercel)"]
    FE -->|REST & SSE| API["FastAPI Backend (Cloud Run / Render)"]
    API --> Val["YouTube URL Allowlist Validator"]
    API --> RL["Per-IP Rate Limiter & Cache (Redis / Memory)"]
    API --> Fetch["Transcript Fallback Chain"]
    Fetch --> S1["1. youtube-transcript-api"]
    Fetch --> S2["2. yt-dlp Subtitles"]
    Fetch --> S3["3. yt-dlp + faster-whisper (Optional)"]
    API --> LLM["LLM Provider -> Google Gemini"]
    API --> DB["SQLAlchemy 2 + Alembic (SQLite / Postgres)"]
    API --> Exp["Exporters (SRT/VTT/DOCX/PDF/ZIP)"]
```

## Local Setup

### Option 1: Docker Compose (Recommended)

1. Copy `.env.example` to `.env` and set `GEMINI_API_KEY`:
   ```bash
   cp .env.example .env
   ```
2. Start all services (Redis, Postgres, FastAPI backend, Next.js frontend):
   ```bash
   docker compose up --build
   ```
3. Open [http://localhost:3000](http://localhost:3000). Backend docs are at [http://localhost:8000/docs](http://localhost:8000/docs).

### Option 2: Manual Development Setup

#### Backend (Python 3.12+)
```bash
cd backend
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt -r requirements-dev.txt
alembic upgrade head
uvicorn app.main:app --reload --port 8000
```

#### Frontend (Node.js 20+)
```bash
cd frontend
cp .env.example .env.local
npm install
npm run dev
```

## Environment Variables

| Variable | Scope | Description | Default |
|---|---|---|---|
| `GEMINI_API_KEY` | Backend | Google Gemini API key | `""` |
| `GEMINI_MODEL` | Backend | Gemini model name | `gemini-2.5-flash` |
| `ALLOWED_ORIGINS` | Backend | Comma-separated CORS origins | `http://localhost:3000` |
| `REDIS_URL` | Backend | Redis connection URL (falls back to memory if empty) | `""` |
| `DATABASE_URL` | Backend | SQLAlchemy async DB URL | `sqlite+aiosqlite:///./yt_transcript_studio.db` |
| `PROXY_URL` | Backend | HTTP/SOCKS5 rotating residential proxy for YouTube | `""` |
| `COOKIES_FILE` | Backend | Path to Netscape `cookies.txt` for yt-dlp | `""` |
| `ENABLE_WHISPER` | Backend | Enable `faster-whisper` audio transcription fallback | `false` |
| `WHISPER_MODEL` | Backend | Whisper model (`tiny`, `base`, `small`, etc.) | `base` |
| `RATE_LIMIT_TRANSCRIPT` | Backend | Transcript requests/min per IP | `30` |
| `RATE_LIMIT_AI` | Backend | AI requests/min per IP | `10` |
| `LOG_LEVEL` | Backend | Logging level | `INFO` |
| `ENVIRONMENT` | Backend | `development` or `production` | `development` |
| `NEXT_PUBLIC_API_URL` | Frontend | Backend base URL | `http://localhost:8000` |
| `NEXT_PUBLIC_SITE_URL` | Frontend | Canonical frontend URL | `http://localhost:3000` |

## API Reference

- `GET /healthz` — Liveness probe
- `GET /readyz` — Readiness probe (checks Redis and DB if configured)
- `GET /api/v1/video/info?url=...` — Fetch video metadata and available caption tracks
- `GET /api/v1/transcript?url=...&lang=en&merge=false` — Fetch transcript segments
- `GET /api/v1/transcript/export?url=...&lang=en&format=txt|srt|vtt|json|csv|md|docx|pdf&timestamps=true` — Export transcript file
- `POST /api/v1/ai/summary` — SSE stream (`{ videoId, lang, mode: "tldr"|"detailed"|"bullets", customTranscript? }`)
- `POST /api/v1/ai/chapters` — JSON chapters (`{ videoId, lang, customTranscript? }`)
- `POST /api/v1/ai/keypoints` — JSON key takeaways, action items, quotes
- `POST /api/v1/ai/chat` — SSE stream Q&A (`{ videoId, lang, messages[], customTranscript? }`)
- `POST /api/v1/ai/translate` — SSE stream translation (`{ videoId, lang, targetLang, customTranscript? }`)
- `POST /api/v1/ai/cleanup` — JSON cleaned transcript
- `POST /api/v1/batch` — Start batch job (`{ urls[], lang, format }`) -> `{ jobId }`
- `GET /api/v1/batch/{jobId}` — Job status & progress
- `GET /api/v1/batch/{jobId}/download` — Download ZIP archive

All errors use:
```json
{ "error": { "code": "ERROR_CODE", "message": "Human readable message", "requestId": "uuid" } }
```

## Deployment

### 1. Provision Managed Services
- **Upstash Redis**: Create a free database and copy the `rediss://` URL as `REDIS_URL`.
- **Neon Postgres**: Create a free database and copy the connection string (using `postgresql+asyncpg://...`) as `DATABASE_URL`.

### 2. Backend on Google Cloud Run (`asia-south1`)
```bash
# Store secrets in Google Secret Manager
printf '%s' "$GEMINI_API_KEY" | gcloud secrets create GEMINI_API_KEY --data-file=-
printf '%s' "$REDIS_URL" | gcloud secrets create REDIS_URL --data-file=-
printf '%s' "$DATABASE_URL" | gcloud secrets create DATABASE_URL --data-file=-
printf '%s' "$PROXY_URL" | gcloud secrets create PROXY_URL --data-file=-

# Build & deploy
gcloud builds submit ./backend --tag gcr.io/YOUR_PROJECT_ID/yt-transcript-studio-api
gcloud run deploy yt-transcript-studio-api \
  --image gcr.io/YOUR_PROJECT_ID/yt-transcript-studio-api \
  --region asia-south1 \
  --platform managed \
  --allow-unauthenticated \
  --port 8080 \
  --memory 1Gi \
  --min-instances 0 \
  --set-env-vars "ENVIRONMENT=production,GEMINI_MODEL=gemini-2.5-flash,ALLOWED_ORIGINS=https://your-app.vercel.app" \
  --set-secrets "GEMINI_API_KEY=GEMINI_API_KEY:latest,REDIS_URL=REDIS_URL:latest,DATABASE_URL=DATABASE_URL:latest,PROXY_URL=PROXY_URL:latest"
```
**Alternative**: Connect the repo to Render using [`render.yaml`](./render.yaml).

### 3. Frontend on Vercel
```bash
cd frontend
vercel --prod
```
Set `NEXT_PUBLIC_API_URL` to your Cloud Run URL and `NEXT_PUBLIC_SITE_URL` to your Vercel domain, then update `ALLOWED_ORIGINS` on Cloud Run and redeploy.

## Troubleshooting: Cloud IP Blocking (`IP_BLOCKED`)

YouTube aggressively rate-limits or blocks transcript requests originating from shared datacenter IPs (Cloud Run, Render, AWS, GCP, Azure).

**Symptoms**: Backend returns HTTP `429` or `503` with error code `IP_BLOCKED`.

**Recommended Solutions**:
1. **Configure a Rotating Residential Proxy**: Set `PROXY_URL=http://user:pass@residential-proxy:port` in your backend secrets. Both `youtube-transcript-api` and `yt-dlp` route all requests through `PROXY_URL` automatically.
2. **Cookies for Age-Restricted Content**: Mount a Netscape-format `cookies.txt` secret and set `COOKIES_FILE=/secrets/cookies.txt`.
3. **Manual Transcript Fallback**: When `IP_BLOCKED` occurs in the UI, the Error State offers a **"Paste Transcript Manually"** drawer so users can copy captions from YouTube in their own browser and still run all Exports and AI features.

## Legal Notice

This tool is provided for educational, accessibility, and personal productivity purposes. Users are solely responsible for complying with **YouTube's Terms of Service** and respecting **content creators' copyrights** and applicable laws in their jurisdiction.
