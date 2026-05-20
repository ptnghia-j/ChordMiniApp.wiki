# YouTube Integration

## Introduction
ChordMini production YouTube extraction now runs primarily in the user's browser. The browser worker loads Pyodide, installs a pinned yt-dlp wheel, obtains a playable YouTube media URL through yt-dlp, downloads the source bytes through the app proxy, converts them with ffmpeg.wasm to a fixed 192 kbps MP3, uploads a private candidate to Firebase Storage, and asks the backend finalizer to validate and promote the file.

Local development still uses the existing server-side yt-dlp path. `yt-mp3-go` remains in the codebase as a deprecated rollback path behind `NEXT_PUBLIC_AUDIO_STRATEGY=yt-mp3-go`, but it is no longer the normal production strategy or public status dependency.

## Project Structure
```mermaid
graph TB
subgraph "Frontend Service Layer"
AES["audioExtractionSimplified.ts<br/>strategy orchestration"]
BYT["browserYtDlpExtractionService.ts<br/>browser extraction + upload"]
BCFG["browserYtDlpConfig.ts<br/>192k MP3 config"]
WORKER["public/browser-ytdlp-worker.js<br/>Pyodide + yt-dlp"]
end
subgraph "Next.js API Routes"
EXTRACT["/api/extract-audio"]
MEDIA["/api/youtube-media-proxy"]
FINALIZE["/api/audio/finalize-browser-extraction"]
PYODIDE["/api/pyodide-package-proxy/[filename]"]
FFMPEG["/api/ffmpeg-worker/[filename]"]
end
subgraph "Storage"
CANDIDATE["audio-candidates/{uid}/{videoId}/{sha}.mp3"]
PUBLIC["audio/audio_{videoId}_{timestamp}.mp3"]
FIRESTORE["Firestore audio metadata"]
end
AES --> EXTRACT
AES --> BYT
BYT --> WORKER
WORKER --> PYODIDE
BYT --> FFMPEG
WORKER --> MEDIA
BYT --> CANDIDATE
BYT --> FINALIZE
FINALIZE --> CANDIDATE
FINALIZE --> PUBLIC
FINALIZE --> FIRESTORE
```

## Production Browser Extraction Flow
```mermaid
sequenceDiagram
participant UI as "Analyze UI"
participant API as "/api/extract-audio"
participant Browser as "BrowserYtDlpExtractionService"
participant Worker as "browser-ytdlp-worker.js"
participant Proxy as "/api/youtube-media-proxy"
participant FFmpeg as "ffmpeg.wasm"
participant Candidate as "Firebase candidate"
participant Finalizer as "Finalize route"
participant Public as "Public Firebase audio"
UI->>API : POST {videoId, videoMetadata}
API-->>UI : 202 browser extraction required
UI->>Browser : extractAudioWithBrowserYtDlp(video)
Browser->>Worker : extract info for YouTube URL
Worker->>Worker : Pyodide 0.26.2 + yt-dlp 2026.3.17
Worker->>Proxy : YouTube metadata/player/media requests
Worker-->>Browser : source media URL + metadata
Browser->>Proxy : Download source bytes
Browser->>FFmpeg : Convert to MP3 at 192 kbps CBR
Browser->>Candidate : Upload audio-candidates/{uid}/{videoId}/{sha}.mp3
Browser->>Finalizer : POST candidate path + metadata
Finalizer->>Candidate : Validate file, path, auth, and size
Finalizer->>Public : Promote valid MP3
Finalizer-->>Browser : public Firebase audio URL
Browser-->>UI : AudioExtractionResult
```

## Browser Worker Configuration
- Runtime packages:
  - Pyodide: `0.26.2`
  - yt-dlp wheel: `2026.3.17`
  - ffmpeg.wasm core: `@ffmpeg/core@0.12.10`
- yt-dlp options:
  - `extract_flat: false`
  - `format: "best/bestaudio"` so progressive MP4 sources are accepted when YouTube does not expose a separate audio-only URL.
  - `extractor_args.youtube.player_client: ["android"]`
  - `extractor_args.youtube.player_skip: ["webpage", "configs"]`
- Media requests:
  - Browser fetch cannot set restricted headers like `User-Agent`, so the worker sends override headers to `/api/youtube-media-proxy`.
  - The same media proxy is used for the final source download so the URL extracted by yt-dlp and the downloaded bytes follow the same request policy.
- Audio output:
  - `browserYtDlpConfig.ts` fixes production output to MP3 only.
  - ffmpeg arguments are `-vn -c:a libmp3lame -b:a 192k`.
  - No high-quality production option is exposed; this keeps Firebase growth predictable.

## Firebase Candidate Finalization
The browser never writes directly to public `audio/` storage. It uploads to `audio-candidates/{uid}/{videoId}/{sha}.mp3`; the server finalizer then validates and promotes the object.

Validation includes:
- Authenticated user and owner-scoped candidate path.
- Candidate path video ID matches the request video ID.
- Supported MIME/type expectations.
- MP3 parseability and magic/header checks.
- Duration sanity checks.
- Maximum final object size below the existing 50 MB ceiling.

Valid candidates are promoted to `audio/audio_{videoId}_{timestamp}.mp3` and stored in Firebase metadata for downstream beat/chord analysis.

## Rollback And Local Development
- Default production strategy: `browser-ytdlp`.
- Localhost development strategy: server-side `yt-dlp` through the existing `/api/ytdlp/*` routes.
- Deprecated rollback strategy: set `NEXT_PUBLIC_AUDIO_STRATEGY=yt-mp3-go` to route production extraction back through `ytMp3GoService`.
- Direct production `yt-dlp` server extraction should not be used as a silent fallback because it can produce larger files and inherits hosted-server YouTube blocking risk.

## Status And Operations
Client-side extraction is not probed from the public status page. Its success depends on the user's browser, network, YouTube's current response shape, and Firebase finalization; failed attempts already surface as extraction errors in the analyze UI.

The public status cron now probes:
- Beat Detection backend.
- Chord Recognition backend.
- Sheet Sage backend.
- Gemini API generation availability.

To configure status probing:
1. Set `STATUS_PROBES_ENABLED=1`.
2. Set `STATUS_PROBE_ALLOW_LOCAL=1` only for local or manual test runs.
3. Configure `PYTHON_API_URL`, `SHEETSAGE_API_URL`, Firestore admin credentials, and `GEMINI_API_KEY`.
4. Trigger `/api/cron/status-probe` with `Authorization: Bearer ${CRON_SECRET}`.

Gemini probe behavior:
- Success maps to `operational`.
- Overload, 429, 503, quota, or rate-limit errors map to `degraded`.
- Timeout, network, or unexpected auth/client failures map to `outage`.
- Missing `GEMINI_API_KEY` maps to `unknown`.

## Privacy And Browser Caching
The browser may cache Pyodide, the yt-dlp wheel, ffmpeg.wasm assets, and normal application scripts as site assets. No special persistent storage permission or blocking confirmation prompt is required because the app does not request durable browser storage APIs for this pipeline. The user-uploaded candidate audio is still validated server-side before it becomes public Firebase audio.

## Section Sources
- [browserYtDlpExtractionService.ts:1-360](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/audio/browserYtDlpExtractionService.ts#L1-L360)
- [browserYtDlpConfig.ts:1-120](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/audio/browserYtDlpConfig.ts#L1-L120)
- [browser-ytdlp-worker.js:1-260](https://github.com/ptnghia-j/ChordMiniApp/blob/main/public/browser-ytdlp-worker.js#L1-L260)
- [route.ts:1-260](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/app/api/youtube-media-proxy/route.ts#L1-L260)
- [route.ts:1-260](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/app/api/audio/finalize-browser-extraction/route.ts#L1-L260)
- [browserAudioValidation.ts:1-220](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/utils/browserAudioValidation.ts#L1-L220)
- [ytMp3GoService.ts:1-577](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/youtube/ytMp3GoService.ts#L1-L577)
- [ytDlpService.ts:1-236](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/youtube/ytDlpService.ts#L1-L236)
