# Architecture Overview

<!-- WIKI-CONTEXT:START -->
## Wiki context
**Page role:** This is a topic guide for understanding ownership boundaries, dependencies, and design choices before changing implementation.

**Use this page when:** Use it when you need to understand ownership boundaries, dependencies, and design choices before changing implementation.

**Keep in sync with:** `README.md`, `docs/README.md`, `docs/architecture/system-overview.md`, `docs/workflows/core-workflows.md`.

**Related pages:** [Wiki Home](../Getting%20Started.md), [Project Overview home](Project%20Overview.md), [Feature Showcase](Feature%20Showcase.md), [Getting Started](Getting%20Started.md), [Project Overview](Project%20Overview.md), [Technology Stack](Technology%20Stack.md), [API Reference](../API%20Reference/API%20Reference.md), [Troubleshooting](../Troubleshooting%20and%20FAQ.md).
<!-- WIKI-CONTEXT:END -->

ChordMiniApp is a layered system with a browser UI, a Next.js BFF/API layer, a Python backend for heavier audio processing, and Firebase-backed persistence.

## High-level system layout

```mermaid
flowchart LR
    A[Browser UI] --> B[Next.js App Router]
    B --> C[Next.js API routes]
    C --> D[Flask backend]
    C --> E[Gemini / Music.AI / YouTube providers]
    B --> F[Firebase Firestore + Storage]
    D --> G[Beat, chord, lyrics, SongFormer services]
```

## Major layers

### 1. Next.js UI layer

The UI lives under `src/app` and `src/components`.

Important entry points:

- `src/app/page.tsx` — homepage / search entry
- `src/app/analyze/[videoId]/page.tsx` — core analysis experience
- `src/app/settings/page.tsx` — key / service configuration UI
- `src/app/providers.tsx` — app-wide provider registration

### 2. Next.js API layer

`src/app/api` acts as a backend-for-frontend layer.

It does three kinds of work:

1. validate and normalize browser requests,
2. proxy to the Python backend or third-party services,
3. centralize UI-facing behavior such as translation, chatbot, lyrics transcription, and segmentation orchestration.

### 3. Python backend

The Flask backend is created in `python_backend/app_factory.py`.

Current registered blueprint groups:

- `health`
- `docs`
- `beats`
- `chords`
- `lyrics`
- `SongFormer`
- `debug` (non-production only)

The app also initializes a service container under `app.extensions['services']`.

### 4. Firebase persistence layer

Firebase is used for:

- cached audio references,
- cached analysis/transcription records,
- cached lyrics,
- cached lyric translations,
- segmentation job persistence.

The analysis page both calls Next.js API routes **and** reads Firebase-backed caches directly through frontend services.

## The main request flow

### Search to analysis

1. The user searches from the homepage.
2. `src/app/api/search-youtube/route.ts` chooses a development or production search strategy.
3. The user opens `/analyze/[videoId]`.
4. The analysis page checks Firebase-backed caches before extracting audio.
5. Audio extraction is routed through `/api/extract-audio`.
6. Beat / chord analysis runs through backend-facing routes or the combined extraction+analysis route.
7. The UI computes derived views (grid layout, playback state, Roman numerals, lyrics alignment, segmentation state).

## Where the orchestration really lives

The analysis page is the center of gravity for the product today:

- `src/app/analyze/[videoId]/page.tsx`

That page coordinates:

- cache checks,
- extraction and analysis,
- lyrics loading,
- key detection / Roman numerals,
- segmentation toggling,
- playback and loop behavior,
- dynamic loading of heavy UI panels.

## State model

State is split across providers, page-local state, and Zustand stores.

### Providers

Registered in `src/app/providers.tsx`:

- `HeroUIProvider`
- `ToastProvider`
- `ProcessingProvider`
- `ThemeProvider`

### Zustand stores

- `src/stores/analysisStore.ts` — analysis, model, cache, lyrics, key state
- `src/stores/playbackStore.ts` — playback time, beat indices, video-follow UI
- `src/stores/uiStore.ts` — tabs, Roman numerals, segmentation toggle, loop state, pitch shift, panel state

## Service boundaries worth remembering

- **Beat / chord ML:** primarily delegated to Flask backend routes
- **Key detection / Roman numerals:** handled in frontend services and cached back into transcription records
- **Lyrics transcription:** Next.js route + Music.AI + Firestore cache
- **Segmentation:** Next.js route normalizes results, SongFormer backend performs segmentation
- **Chatbot / translation:** Next.js Gemini-based routes

## Design implications for contributors

- Many “frontend” features are actually cross-layer features.
- Changes to analysis flows usually touch `src/app/analyze/[videoId]/page.tsx`, one or more hooks, and at least one API/service boundary.
- Firebase failures are often handled gracefully, so “nothing happened” in the UI can still mean a cache path failed under the hood.
- Not every backend in play is fully self-contained in this repo; SongFormer can depend on a separately available runtime path or deployment.
