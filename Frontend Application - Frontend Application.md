# Frontend Application

<!-- WIKI-CONTEXT:START -->
## Wiki context
**Page role:** This is a section landing for Frontend Application. It maps the child pages and clarifies source-of-truth boundaries.

**Use this page when:** Use it first when entering this folder. It tells you which child page to read next and how this section avoids overlap with nearby sections.

**Keep in sync with:** `src/app/`, `src/components/`, `src/hooks/`, `src/stores/`, `src/services/`.
**Boundary note:** Use this section for React, App Router, hooks, stores, and browser/BFF service composition. Visualization and UI pages focus on user-facing analysis surfaces.

**Related pages:** [Wiki Home](../Getting%20Started.md), [Next.js Application Architecture](Next.js%20Application%20Architecture.md), [API Reference](../API%20Reference/API%20Reference.md), [Troubleshooting](../Troubleshooting%20and%20FAQ.md).
<!-- WIKI-CONTEXT:END -->

<!-- SECTION-GUIDE:START -->
## Section guide
This page is the map for the **Frontend Application** section. Start here when you are not sure which deeper page owns the detail you need.

### Pages in this section
| Page | Use it for |
| --- | --- |
| [API Integration and Service Layer/API Integration and Service Layer](API%20Integration%20and%20Service%20Layer/API%20Integration%20and%20Service%20Layer.md) | Section map for API integration and service layer, with links to deeper pages and source-of-truth boundaries |
| [API Integration and Service Layer/Audio Processing Service](API%20Integration%20and%20Service%20Layer/Audio%20Processing%20Service.md) | Trace a request or response contract across the frontend BFF, Flask backend, or optional services |
| [API Integration and Service Layer/Chord Analysis Service](API%20Integration%20and%20Service%20Layer/Chord%20Analysis%20Service.md) | Trace a request or response contract across the frontend BFF, Flask backend, or optional services |
| [API Integration and Service Layer/Chord Playback Service](API%20Integration%20and%20Service%20Layer/Chord%20Playback%20Service.md) | Trace a request or response contract across the frontend BFF, Flask backend, or optional services |
| [API Integration and Service Layer/Core API Service](API%20Integration%20and%20Service%20Layer/Core%20API%20Service.md) | Trace a request or response contract across the frontend BFF, Flask backend, or optional services |
| [API Integration and Service Layer/Firebase Service](API%20Integration%20and%20Service%20Layer/Firebase%20Service.md) | Trace a request or response contract across the frontend BFF, Flask backend, or optional services |
| [API Integration and Service Layer/Lyrics Service](API%20Integration%20and%20Service%20Layer/Lyrics%20Service.md) | Trace a request or response contract across the frontend BFF, Flask backend, or optional services |
| [API Integration and Service Layer/Parallel Pipeline Service](API%20Integration%20and%20Service%20Layer/Parallel%20Pipeline%20Service.md) | Trace a request or response contract across the frontend BFF, Flask backend, or optional services |
| [Component Library and UI System/Analysis Interface Components](Component%20Library%20and%20UI%20System/Analysis%20Interface%20Components.md) | Modify React components or understand how a visible UI surface is assembled |
| [Component Library and UI System/Chatbot Interface Component](Component%20Library%20and%20UI%20System/Chatbot%20Interface%20Component.md) | Modify React components or understand how a visible UI surface is assembled |
| [Component Library and UI System/Chord Analysis Components](Component%20Library%20and%20UI%20System/Chord%20Analysis%20Components.md) | Modify React components or understand how a visible UI surface is assembled |
| [Component Library and UI System/Chord Playback Components](Component%20Library%20and%20UI%20System/Chord%20Playback%20Components.md) | Modify React components or understand how a visible UI surface is assembled |
| [Component Library and UI System/Common Components](Component%20Library%20and%20UI%20System/Common%20Components.md) | Modify React components or understand how a visible UI surface is assembled |
| [Component Library and UI System/Component Library and UI System](Component%20Library%20and%20UI%20System/Component%20Library%20and%20UI%20System.md) | Section map for component library and UI system, with links to deeper pages and source-of-truth boundaries |
| [Component Library and UI System/Homepage and Landing Components](Component%20Library%20and%20UI%20System/Homepage%20and%20Landing%20Components.md) | Modify React components or understand how a visible UI surface is assembled |
| [Component Library and UI System/Layout and Utility Components](Component%20Library%20and%20UI%20System/Layout%20and%20Utility%20Components.md) | Modify React components or understand how a visible UI surface is assembled |
| [Component Library and UI System/Lyrics Display Components](Component%20Library%20and%20UI%20System/Lyrics%20Display%20Components.md) | Modify React components or understand how a visible UI surface is assembled |
| [Component Library and UI System/Piano Visualizer Components](Component%20Library%20and%20UI%20System/Piano%20Visualizer%20Components.md) | Modify React components or understand how a visible UI surface is assembled |
| [Component Library and UI System/Settings and Configuration Components](Component%20Library%20and%20UI%20System/Settings%20and%20Configuration%20Components.md) | Modify React components or understand how a visible UI surface is assembled |
| [Next.js Application Architecture](Next.js%20Application%20Architecture.md) | Understand ownership boundaries, dependencies, and design choices before changing implementation |
| [State Management and Data Flow/Context Providers and React Hooks](State%20Management%20and%20Data%20Flow/Context%20Providers%20and%20React%20Hooks.md) | Change state ownership, derived data, or synchronization behavior in the analysis experience |
| [State Management and Data Flow/Data Flow and State Synchronization](State%20Management%20and%20Data%20Flow/Data%20Flow%20and%20State%20Synchronization.md) | Change state ownership, derived data, or synchronization behavior in the analysis experience |
| [State Management and Data Flow/Global State Stores](State%20Management%20and%20Data%20Flow/Global%20State%20Stores.md) | Change state ownership, derived data, or synchronization behavior in the analysis experience |
| [State Management and Data Flow/State Management and Data Flow](State%20Management%20and%20Data%20Flow/State%20Management%20and%20Data%20Flow.md) | Section map for state management and data flow, with links to deeper pages and source-of-truth boundaries |

### Reading paths
- New contributor: start with this section guide, then read the highest-level overview page before opening implementation-specific pages.
- Feature work: find the page that names the feature or subsystem, then follow its source references into `src/`, `python_backend/`, `SongFormer/`, or `sheetsage/`.
- Debugging: pair the topic page with [Troubleshooting](../Troubleshooting%20and%20FAQ.md) and the relevant API or service page.

### Scope boundary
Use this section for React, App Router, hooks, stores, and browser/BFF service composition. Visualization and UI pages focus on user-facing analysis surfaces.

### Source-of-truth anchors
Keep this section aligned with `src/app/`, `src/components/`, `src/hooks/`, `src/stores/`, `src/services/`.
<!-- SECTION-GUIDE:END -->

The frontend is a Next.js App Router application with a large analysis surface, a BFF-style API layer, and a feature-oriented component / hook / service split.

## App routes

Current top-level app routes under `src/app` include:

- `page.tsx` — homepage / integrated search entry
- `analyze/` — analysis landing and `/analyze/[videoId]`
- `lyrics/[videoId]` — lyric-focused page flow
- `settings/` — API keys and service configuration
- `status/`, `docs/`, `help/`, `about/`, `changelog/`, `cache-management/`
- legal pages such as `privacy/` and `terms/`

For most product work, the important page is:

- `src/app/analyze/[videoId]/page.tsx`

## UI composition

### Key component folders

- `src/components/analysis` — analysis controls, banners, timelines, utility controls
- `src/components/chord-analysis` — chord grid and related visualizations
- `src/components/chord-playback` — playback, metronome, pitch-shift audio helpers
- `src/components/lyrics` — lyrics rendering and controls
- `src/components/chatbot` — chat UI
- `src/components/homepage` — homepage search and marketing UI
- `src/components/layout` — high-level layout and performance helpers
- `src/components/common` — shared UI primitives and boundaries

## Analysis page structure

`src/app/analyze/[videoId]/page.tsx` is a highly orchestrated client page that:

- dynamically imports heavy components,
- triggers cache checks,
- extracts audio when needed,
- runs or resumes analysis,
- loads lyrics from cache,
- requests key detection / Roman numeral analysis,
- toggles segmentation,
- manages playback, looping, metronome, and pitch shift.

This page is the best place to start when you need to understand how a user-visible feature actually hangs together.

## Hooks by concern

The hooks directory is organized by feature area:

- `src/hooks/audio`
- `src/hooks/chord-analysis`
- `src/hooks/chord-playback`
- `src/hooks/Firebase`
- `src/hooks/lyrics`
- `src/hooks/settings`
- `src/hooks/ui`
- `src/hooks/youtube`

Especially important hooks for the analysis experience:

- `useAudioProcessing`
- `useAudioPlayer`
- `useModelState`
- `useLyricsState`
- `useSegmentationState`
- `usePlaybackState`
- `useLoopPlayback`
- `useTabsAndEditing`
- `useYouTubeSetup`

## State management

### Providers

App-wide providers are registered in `src/app/providers.tsx`:

- `HeroUIProvider`
- `ToastProvider`
- `ProcessingProvider`
- `ThemeProvider`

### Zustand stores

- `analysisStore` — analysis results, model choices, lyrics state, key state, cache state
- `playbackStore` — playback time, player handles, beat/downbeat indices, video follow/minimize state
- `uiStore` — active tab, panel visibility, Roman numerals, segmentation toggle, loop settings, pitch shift, editing state

In practice, the analysis page still uses a mix of Zustand state and page-local state; contributors should expect both.

## Service layer on the frontend

Frontend-side services are grouped under `src/services`.

Important areas:

- `src/services/audio` — extraction, audio processing, key detection, timing sync
- `src/services/chord-analysis` — chord-grid preparation and recognition helpers
- `src/services/firebase` — Firestore / Storage reads and writes
- `src/services/lyrics` — Music.AI, segmentation normalization, lyrics helpers
- `src/services/api` — route clients, async job helpers, chatbot formatting, segmentation access helpers
- `src/services/youtube` — provider-specific YouTube helpers

## Performance patterns already in use

The analysis page uses dynamic imports to keep initial load cost down. Heavy sections such as chord grids, lyrics panels, chatbot UI, and instrument tabs are loaded lazily.

There are also layout/performance helpers under `src/components/layout`, including Firebase initialization helpers and performance monitoring utilities.

## Frontend design realities

- The analysis page is intentionally “fat”; not all orchestration has been fully pushed down into services yet.
- Firebase is used opportunistically and the UI often tolerates cache failures.
- Some feature state is still duplicated across page-local state and store state.
- The API layer is a first-class part of the frontend architecture; many features are not browser-only.

## Best starting points for common tasks

- **Search / homepage work:** `src/app/page.tsx`, `src/components/homepage/*`
- **Analysis UI changes:** `src/app/analyze/[videoId]/page.tsx`, `src/components/analysis/*`
- **Chord grid behavior:** `src/components/chord-analysis/*`, `src/services/chord-analysis/*`
- **Playback changes:** `src/hooks/chord-playback/*`, `src/components/chord-playback/*`, `src/stores/playbackStore.ts`
- **Lyrics behavior:** `src/components/lyrics/*`, `src/hooks/lyrics/*`, `src/services/lyrics/*`
- **Global UI state:** `src/stores/uiStore.ts`
