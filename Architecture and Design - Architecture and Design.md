# Architecture and Design

<!-- WIKI-CONTEXT:START -->
## Wiki context
**Page role:** This is a section landing for Architecture and Design. It maps the child pages and clarifies source-of-truth boundaries.

**Use this page when:** Use it first when entering this folder. It tells you which child page to read next and how this section avoids overlap with nearby sections.

**Keep in sync with:** `docs/architecture/system-overview.md`, `docs/architecture/runtime-and-deployment.md`, `src/app/api/`, `python_backend/app_factory.py`.
**Boundary note:** Use this section for explanations and design tradeoffs. Use API Reference for exact endpoints and Frontend Application or Backend Services for implementation ownership.

**Related pages:** [Wiki Home](../Getting%20Started.md), [Deployment Architecture](Deployment%20Architecture.md), [API Reference](../API%20Reference/API%20Reference.md), [Troubleshooting](../Troubleshooting%20and%20FAQ.md).
<!-- WIKI-CONTEXT:END -->

<!-- SECTION-GUIDE:START -->
## Section guide
This page is the map for the **Architecture and Design** section. Start here when you are not sure which deeper page owns the detail you need.

### Pages in this section
| Page | Use it for |
| --- | --- |
| [Backend Architecture/Backend Architecture](Backend%20Architecture/Backend%20Architecture.md) | Section map for backend architecture, with links to deeper pages and source-of-truth boundaries |
| [Backend Architecture/Blueprint Organization/Audio Blueprint](Backend%20Architecture/Blueprint%20Organization/Audio%20Blueprint.md) | Understand route ownership, validators, request handling, and service handoff for this backend blueprint |
| [Backend Architecture/Blueprint Organization/Beats Blueprint](Backend%20Architecture/Blueprint%20Organization/Beats%20Blueprint.md) | Understand route ownership, validators, request handling, and service handoff for this backend blueprint |
| [Backend Architecture/Blueprint Organization/Blueprint Organization](Backend%20Architecture/Blueprint%20Organization/Blueprint%20Organization.md) | Section map for blueprint organization, with links to deeper pages and source-of-truth boundaries |
| [Backend Architecture/Blueprint Organization/Chords Blueprint](Backend%20Architecture/Blueprint%20Organization/Chords%20Blueprint.md) | Understand route ownership, validators, request handling, and service handoff for this backend blueprint |
| [Backend Architecture/Blueprint Organization/Docs Blueprint](Backend%20Architecture/Blueprint%20Organization/Docs%20Blueprint.md) | Understand route ownership, validators, request handling, and service handoff for this backend blueprint |
| [Backend Architecture/Blueprint Organization/Health Blueprint](Backend%20Architecture/Blueprint%20Organization/Health%20Blueprint.md) | Understand route ownership, validators, request handling, and service handoff for this backend blueprint |
| [Backend Architecture/Blueprint Organization/Lyrics Blueprint](Backend%20Architecture/Blueprint%20Organization/Lyrics%20Blueprint.md) | Understand route ownership, validators, request handling, and service handoff for this backend blueprint |
| [Backend Architecture/Blueprint Organization/YouTube Blueprint](Backend%20Architecture/Blueprint%20Organization/YouTube%20Blueprint.md) | Understand route ownership, validators, request handling, and service handoff for this backend blueprint |
| [Backend Architecture/Error Handling and Logging](Backend%20Architecture/Error%20Handling%20and%20Logging.md) | Understand ownership boundaries, dependencies, and design choices before changing implementation |
| [Backend Architecture/Flask Application Factory](Backend%20Architecture/Flask%20Application%20Factory.md) | Understand ownership boundaries, dependencies, and design choices before changing implementation |
| [Backend Architecture/Machine Learning Integration/BTC Model Variants](Backend%20Architecture/Machine%20Learning%20Integration/BTC%20Model%20Variants.md) | Understand ownership boundaries, dependencies, and design choices before changing implementation |
| [Backend Architecture/Machine Learning Integration/Beat-Transformer Model](Backend%20Architecture/Machine%20Learning%20Integration/Beat-Transformer%20Model.md) | Understand ownership boundaries, dependencies, and design choices before changing implementation |
| [Backend Architecture/Machine Learning Integration/Chord-CNN-LSTM Model](Backend%20Architecture/Machine%20Learning%20Integration/Chord-CNN-LSTM%20Model.md) | Understand ownership boundaries, dependencies, and design choices before changing implementation |
| [Backend Architecture/Machine Learning Integration/Machine Learning Integration](Backend%20Architecture/Machine%20Learning%20Integration/Machine%20Learning%20Integration.md) | Section map for machine learning integration, with links to deeper pages and source-of-truth boundaries |
| [Backend Architecture/Machine Learning Integration/Model Loading and Initialization](Backend%20Architecture/Machine%20Learning%20Integration/Model%20Loading%20and%20Initialization.md) | Understand ownership boundaries, dependencies, and design choices before changing implementation |
| [Backend Architecture/Service Layer Architecture/Audio Processing Services](Backend%20Architecture/Service%20Layer%20Architecture/Audio%20Processing%20Services.md) | Understand ownership boundaries, dependencies, and design choices before changing implementation |
| [Backend Architecture/Service Layer Architecture/Detector Services](Backend%20Architecture/Service%20Layer%20Architecture/Detector%20Services.md) | Understand ownership boundaries, dependencies, and design choices before changing implementation |
| [Backend Architecture/Service Layer Architecture/Lyrics Synchronization Services](Backend%20Architecture/Service%20Layer%20Architecture/Lyrics%20Synchronization%20Services.md) | Understand ownership boundaries, dependencies, and design choices before changing implementation |
| [Backend Architecture/Service Layer Architecture/Service Layer Architecture](Backend%20Architecture/Service%20Layer%20Architecture/Service%20Layer%20Architecture.md) | Section map for service layer architecture, with links to deeper pages and source-of-truth boundaries |
| [Backend Architecture/Service Layer Architecture/YouTube Integration Services](Backend%20Architecture/Service%20Layer%20Architecture/YouTube%20Integration%20Services.md) | Understand ownership boundaries, dependencies, and design choices before changing implementation |
| [Deployment Architecture](Deployment%20Architecture.md) | Understand ownership boundaries, dependencies, and design choices before changing implementation |
| [Frontend Architecture/App Router Configuration](Frontend%20Architecture/App%20Router%20Configuration.md) | Understand ownership boundaries, dependencies, and design choices before changing implementation |
| [Frontend Architecture/Component Architecture](Frontend%20Architecture/Component%20Architecture.md) | Understand ownership boundaries, dependencies, and design choices before changing implementation |
| [Frontend Architecture/Frontend Architecture](Frontend%20Architecture/Frontend%20Architecture.md) | Section map for frontend architecture, with links to deeper pages and source-of-truth boundaries |
| [Frontend Architecture/Performance Optimization](Frontend%20Architecture/Performance%20Optimization.md) | Understand ownership boundaries, dependencies, and design choices before changing implementation |
| [Frontend Architecture/State Management](Frontend%20Architecture/State%20Management.md) | Understand ownership boundaries, dependencies, and design choices before changing implementation |
| [Frontend Architecture/TypeScript Configuration](Frontend%20Architecture/TypeScript%20Configuration.md) | Understand ownership boundaries, dependencies, and design choices before changing implementation |

### Reading paths
- New contributor: start with this section guide, then read the highest-level overview page before opening implementation-specific pages.
- Feature work: find the page that names the feature or subsystem, then follow its source references into `src/`, `python_backend/`, `SongFormer/`, or `sheetsage/`.
- Debugging: pair the topic page with [Troubleshooting](../Troubleshooting%20and%20FAQ.md) and the relevant API or service page.

### Scope boundary
Use this section for explanations and design tradeoffs. Use API Reference for exact endpoints and Frontend Application or Backend Services for implementation ownership.

### Source-of-truth anchors
Keep this section aligned with `docs/architecture/system-overview.md`, `docs/architecture/runtime-and-deployment.md`, `src/app/api/`, `python_backend/app_factory.py`.
<!-- SECTION-GUIDE:END -->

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
