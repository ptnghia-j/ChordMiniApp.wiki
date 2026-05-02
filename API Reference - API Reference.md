# API Reference

<!-- WIKI-CONTEXT:START -->
## Wiki context
**Page role:** This is a section landing for API Reference. It maps the child pages and clarifies source-of-truth boundaries.

**Use this page when:** Use it first when entering this folder. It tells you which child page to read next and how this section avoids overlap with nearby sections.

**Keep in sync with:** `src/app/api/`, `python_backend/blueprints/`, `docs/api/flask-backend.md`, `docs/api/nextjs-route-handlers.md`.
**Boundary note:** Use this section for route-level contracts. Use Architecture and Design for why the boundaries exist and Backend Services for Python implementation details.

**Related pages:** [Wiki Home](../Getting%20Started.md), [API Integration Guide](API%20Integration%20Guide.md), [Backend API](Backend%20API.md), [Frontend API](Frontend%20API.md), [Troubleshooting](../Troubleshooting%20and%20FAQ.md).
<!-- WIKI-CONTEXT:END -->

<!-- SECTION-GUIDE:START -->
## Section guide
This page is the map for the **API Reference** section. Start here when you are not sure which deeper page owns the detail you need.

### Pages in this section
| Page | Use it for |
| --- | --- |
| [API Integration Guide](API%20Integration%20Guide.md) | Trace a request or response contract across the frontend BFF, Flask backend, or optional services |
| [Backend API](Backend%20API.md) | Trace a request or response contract across the frontend BFF, Flask backend, or optional services |
| [Frontend API](Frontend%20API.md) | Trace a request or response contract across the frontend BFF, Flask backend, or optional services |

### Reading paths
- New contributor: start with this section guide, then read the highest-level overview page before opening implementation-specific pages.
- Feature work: find the page that names the feature or subsystem, then follow its source references into `src/`, `python_backend/`, `SongFormer/`, or `sheetsage/`.
- Debugging: pair the topic page with [Troubleshooting](../Troubleshooting%20and%20FAQ.md) and the relevant API or service page.

### Scope boundary
Use this section for route-level contracts. Use Architecture and Design for why the boundaries exist and Backend Services for Python implementation details.

### Source-of-truth anchors
Keep this section aligned with `src/app/api/`, `python_backend/blueprints/`, `docs/api/flask-backend.md`, `docs/api/nextjs-route-handlers.md`.
<!-- SECTION-GUIDE:END -->

This page summarizes the major API surfaces that contributors are most likely to touch.

## API layers in this repo

ChordMiniApp has two HTTP layers:

1. **Next.js route handlers** under `src/app/api`
2. **Flask routes** under `python_backend/blueprints/*`

In most cases the browser calls the Next.js route first, and that route either handles the request directly or proxies to Flask / third-party services.

## Key Next.js routes

### Search and extraction

#### `GET|POST /api/search-youtube`

- File: `src/app/api/search-youtube/route.ts`
- Purpose: environment-aware YouTube search
- Behavior:
  - development: prefers local `yt-dlp` search endpoint
  - production: uses `youtube-search-api`

#### `POST /api/extract-audio`

- File: `src/app/api/extract-audio/route.ts`
- Purpose: audio extraction / reuse for a YouTube video
- Inputs: `videoId`, `forceRedownload`, `getInfoOnly`, optional `videoMetadata`
- Returns: `audioUrl`, `title`, `duration`, `fromCache`, extraction `method`, YouTube embed URL

#### `POST /api/extract-and-analyze`

- File: `src/app/api/extract-and-analyze/route.ts`
- Purpose: delegate full extraction + analysis to the Python backend
- Inputs: `videoId`, `beatDetector`, `chordDetector`, `forceRedownload`
- Notes: uses a shorter Next.js timeout and forwards to Flask for the long-running work

### Analysis-related routes

#### `POST /api/detect-beats`

- Purpose: beat detection proxy / normalization route
- Backend-facing route used by the analysis experience and upload flows

#### `POST /api/recognize-chords`

- Purpose: chord recognition proxy / normalization route

#### `POST /api/synchronize-chords`

- Purpose: align or synchronize chord output to beat timing / lyric timing expectations

#### `POST /api/detect-key`

- File: `src/app/api/detect-key/route.ts`
- Purpose: Gemini-backed key detection, enharmonic correction, and optional Roman numeral analysis
- Caching: stores results in Firestore `keyDetections`
- Notes:
  - supports server-side `GEMINI_API_KEY`
  - supports BYOK via `geminiApiKey`

### Lyrics, translation, and chatbot

#### `POST /api/transcribe-lyrics`

- File: `src/app/api/transcribe-lyrics/route.ts`
- Purpose: cache-first lyrics transcription using Music.AI
- Inputs: `videoId`, `audioPath`, `forceRefresh`, `checkCacheOnly`, `musicAiApiKey`
- Cache: Firestore `lyrics/{videoId}`
- Notes:
  - returns cached lyrics if present
  - `checkCacheOnly` is used by the analysis page for auto-load behavior

#### `POST /api/translate-lyrics`

- Purpose: on-demand lyric translation via Gemini
- Intended for fresh translation requests

#### `POST /api/translate-lyrics-cached`

- Purpose: translation route with Firebase-backed caching behavior
- Used when the app wants repeatable cached translations instead of always re-requesting Gemini

#### `POST /api/chatbot`

- Purpose: Gemini-backed song assistant/chat experience
- Primary input: `songContext`

### Segmentation

#### `POST /api/segmentation`

- File: `src/app/api/segmentation/route.ts`
- Purpose: validate song context, call SongFormer backend, normalize response for UI consumption
- Requirements:
  - beat data must exist
  - audio URL must be remotely accessible to the SongFormer backend

#### `POST /api/segmentation/jobs`

- Purpose: create async segmentation jobs backed by Firestore persistence

#### `GET /api/segmentation/jobs/:jobId`

- Purpose: poll async segmentation job status/result

### Other useful frontend routes

- `/api/genius-lyrics` — lyrics-source helper route
- `/api/status-check` — service readiness / diagnostics helper
- `/api/health` — lightweight health route(s)

## Key Flask routes

### Beats blueprint

- Location: `python_backend/blueprints/beats/routes.py`
- Includes beat-analysis routes and a number of debug / diagnostic endpoints

### Chords blueprint

- Location: `python_backend/blueprints/chords/routes.py`
- Exposes chord-recognition behavior used by the Next.js API layer

### Lyrics blueprint

- Location: `python_backend/blueprints/lyrics/routes.py`
- Owns source-based lyric retrieval/orchestration (for example Genius / LRCLib)

### SongFormer blueprint

- Location: `python_backend/blueprints/songformer/routes.py`
- Important endpoints:
  - `POST /api/songformer/segment`
  - `GET /api/songformer/info`

### Health / docs / debug

- `health` — service availability checks
- `docs` — backend documentation helpers
- `debug` — non-production debug-only routes

## Practical guidance

- If you are changing UI behavior, start at the Next.js route handlers first.
- If the behavior is clearly model-backed or long-running, trace through to the Flask blueprint and service.
- If a feature “sometimes works instantly,” check Firebase caches before assuming the model path is being exercised.
