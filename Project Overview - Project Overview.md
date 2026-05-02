# Project Overview

<!-- WIKI-CONTEXT:START -->
## Wiki context
**Page role:** This is a section landing for Project Overview. It maps the child pages and clarifies source-of-truth boundaries.

**Use this page when:** Use it first when entering this folder. It tells you which child page to read next and how this section avoids overlap with nearby sections.

**Keep in sync with:** `README.md`, `docs/README.md`, `docs/architecture/system-overview.md`, `docs/workflows/core-workflows.md`.

**Related pages:** [Wiki Home](../Getting%20Started.md), [Architecture Overview](Architecture%20Overview.md), [Feature Showcase](Feature%20Showcase.md), [Getting Started](Getting%20Started.md), [Technology Stack](Technology%20Stack.md), [API Reference](../API%20Reference/API%20Reference.md), [Troubleshooting](../Troubleshooting%20and%20FAQ.md).
<!-- WIKI-CONTEXT:END -->

<!-- SECTION-GUIDE:START -->
## Section guide
This page is the map for the **Project Overview** section. Start here when you are not sure which deeper page owns the detail you need.

### Pages in this section
| Page | Use it for |
| --- | --- |
| [Architecture Overview](Architecture%20Overview.md) | Understand ownership boundaries, dependencies, and design choices before changing implementation |
| [Feature Showcase](Feature%20Showcase.md) | Understand the project overview area: product purpose, feature tour, technology stack, architecture summary, and contributor quick start |
| [Getting Started](Getting%20Started.md) | Understand the project overview area: product purpose, feature tour, technology stack, architecture summary, and contributor quick start |
| [Technology Stack](Technology%20Stack.md) | Understand the project overview area: product purpose, feature tour, technology stack, architecture summary, and contributor quick start |

### Reading paths
- New contributor: start with this section guide, then read the highest-level overview page before opening implementation-specific pages.
- Feature work: find the page that names the feature or subsystem, then follow its source references into `src/`, `python_backend/`, `SongFormer/`, or `sheetsage/`.
- Debugging: pair the topic page with [Troubleshooting](../Troubleshooting%20and%20FAQ.md) and the relevant API or service page.

### Scope boundary
Keep this section focused on its named responsibility and link to nearby sections rather than duplicating their details.

### Source-of-truth anchors
Keep this section aligned with `README.md`, `docs/README.md`, `docs/architecture/system-overview.md`, `docs/workflows/core-workflows.md`.
<!-- SECTION-GUIDE:END -->

ChordMini is an open-source music analysis application that turns a YouTube video or audio source into an interactive workspace for harmony, rhythm, lyrics, playback, and visualization.

## Product purpose
ChordMini helps listeners, musicians, students, educators, and researchers inspect a song through several synchronized views:

- beat and downbeat detection
- chord recognition and chord-grid alignment
- Roman numeral and key analysis
- guitar chord diagrams
- piano visualizer and MIDI export
- lyrics retrieval, transcription, synchronization, and translation
- optional SongFormer segmentation overlays
- optional Sheet Sage melody transcription
- Gemini-backed chatbot assistance

## Runtime shape
The product behaves like one application, but contributors should read it as a split-runtime system:

| Layer | Primary paths | Responsibility |
| --- | --- | --- |
| Browser and React UI | `src/app`, `src/components`, `src/hooks`, `src/stores` | Render the homepage and analysis workspace, manage interaction, and coordinate playback state. |
| Next.js BFF routes | `src/app/api` | Normalize browser requests, mediate Firebase and vendor calls, and proxy backend-owned work. |
| Flask backend | `python_backend` | Run Python-native beat, chord, lyrics-source, and SongFormer services. |
| Persistence | `src/services/firebase`, `firebase` | Cache audio, analysis, lyrics, translations, key detections, and segmentation jobs. |
| Optional services | `SongFormer`, `sheetsage` | Provide segmentation and experimental melody transcription runtimes. |

## Main user workflow
1. Search for a song or provide a YouTube URL from the homepage.
2. Open `/analyze/[videoId]`.
3. Reuse cached audio when possible, or extract audio through the BFF layer.
4. Run beat and chord analysis through backend-facing routes.
5. Synchronize chords onto the beat grid and load optional lyrics/key/segmentation data.
6. Explore the result through the chord grid, guitar diagrams, piano visualizer, lead sheet, lyrics, playback controls, and chatbot.

## Best first pages
- [Getting Started](Getting%20Started.md) for setup and first smoke tests.
- [Architecture Overview](Architecture%20Overview.md) for system boundaries.
- [Feature Showcase](Feature%20Showcase.md) for user-facing capabilities.
- [Technology Stack](Technology%20Stack.md) for framework and service inventory.
- [../Frontend Application/Frontend Application.md](../Frontend%20Application/Frontend%20Application.md) for UI and state ownership.
- [../Backend Services/Backend Services.md](../Backend%20Services/Backend%20Services.md) for Flask runtime ownership.

## Source-of-truth note
If this wiki conflicts with maintained repository documentation, prefer `docs/README.md` and the files it lists as source-of-truth. If those conflict with code, prefer the code and update the wiki as part of the change.
