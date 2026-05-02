# Getting Started

<!-- WIKI-CONTEXT:START -->
## Wiki context
**Page role:** This is a topic guide for understanding the Project Overview area: product purpose, feature tour, technology stack, architecture summary, and contributor quick start.

**Use this page when:** Use it when you need to understand the Project Overview area: product purpose, feature tour, technology stack, architecture summary, and contributor quick start.

**Keep in sync with:** `README.md`, `docs/README.md`, `docs/architecture/system-overview.md`, `docs/workflows/core-workflows.md`.

**Related pages:** [Wiki Home](../Getting%20Started.md), [Project Overview home](Project%20Overview.md), [Architecture Overview](Architecture%20Overview.md), [Feature Showcase](Feature%20Showcase.md), [Project Overview](Project%20Overview.md), [Technology Stack](Technology%20Stack.md), [API Reference](../API%20Reference/API%20Reference.md), [Troubleshooting](../Troubleshooting%20and%20FAQ.md).
<!-- WIKI-CONTEXT:END -->

This page describes the current local-development setup for ChordMiniApp.

## Prerequisites

### Frontend

- Node.js and npm
- A working browser for the Next.js UI

### Python backend

- Python 3
- Virtual environment support
- Native / ML dependencies required by `python_backend/requirements.txt`

### Optional but commonly needed

- Firebase project credentials for cache-backed flows
- Gemini API access for chatbot and translation features
- Music.AI API access for fresh lyrics transcription
- Local or remote SongFormer runtime access for segmentation

## Repository areas you will use first

- Frontend app: `src/app`
- Frontend API routes: `src/app/api`
- Python backend: `python_backend`
- Tests: `__tests__`

## Frontend setup

From the repository root:

```bash
npm install
npm run dev
```

The main app runs on port `3000` by default.

## Python backend setup

From `python_backend/`:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

The frontend expects the Python backend at `http://localhost:5001` unless overridden.

## Important environment variables

### Frontend / server-side Next.js

- `PYTHON_API_URL` — URL for the Flask backend
- `SONGFORMER_API_URL` — SongFormer backend URL
- `LOCAL_SONGFORMER_API_URL` — local SongFormer URL used outside production
- `NEXT_PUBLIC_BASE_URL` — frontend base URL for server-generated links
- `GEMINI_API_KEY` — server-side fallback key for chatbot / translation routes

### Firebase

At minimum, the current Firebase initializer expects the standard public config values such as:

- `NEXT_PUBLIC_FIREBASE_API_KEY`
- `NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN`
- `NEXT_PUBLIC_FIREBASE_PROJECT_ID`
- `NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET`

If these are missing, the app will still render, but Firebase-backed cache features will degrade or no-op.

### Music.AI

Fresh lyrics transcription requires a `musicAiApiKey` in the request path today; in practice this is provided through the app settings flow rather than a hard-coded server environment dependency.

## First local smoke test

Once the frontend and Python backend are both running:

1. Open `/`
2. Search for a YouTube song
3. Open an analysis page at `/analyze/[videoId]`
4. Confirm audio extraction works
5. Run analysis and verify beat / chord results appear

If Firebase is configured, you should also see cache-backed behavior when you repeat the same analysis.

## Useful development commands

From the repository root:

```bash
npm run dev
npm run lint
npm test
npm run test:e2e
npm run build
```

`npm run build` is the most useful final sanity check for frontend changes.

## Test commands

The committed test files live under `__tests__/unit`, `__tests__/integration`, and `__tests__/e2e`.

Useful commands:

- `npm run test:unit`
- `npm run test:integration`
- `npm run test:e2e`
- `npm run test:e2e:ui`

## Common startup issues

- **Frontend works but analysis routes fail:** `PYTHON_API_URL` is missing or backend is not running
- **Segmentation unavailable:** SongFormer backend/runtime is unavailable or inaccessible
- **Lyrics transcription unavailable:** no Music.AI key provided
- **Chatbot / translation unavailable:** no usable Gemini key
- **Caches silently disabled:** Firebase initialization failed or Firestore access was blocked

See [Troubleshooting and FAQ](../Troubleshooting%20and%20FAQ.md) for more detail.
