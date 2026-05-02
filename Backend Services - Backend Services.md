# Backend Services

<!-- WIKI-CONTEXT:START -->
## Wiki context
**Page role:** This is a section landing for Backend Services. It maps the child pages and clarifies source-of-truth boundaries.

**Use this page when:** Use it first when entering this folder. It tells you which child page to read next and how this section avoids overlap with nearby sections.

**Keep in sync with:** `python_backend/app_factory.py`, `python_backend/blueprints/`, `python_backend/services/`, `docs/api/flask-backend.md`.
**Boundary note:** Use this section for Python runtime behavior. Architecture and Design keeps the cross-system picture; API Reference keeps route contracts.

**Related pages:** [Wiki Home](../Getting%20Started.md), [External Integrations](External%20Integrations.md), [Flask Application Architecture](Flask%20Application%20Architecture.md), [API Reference](../API%20Reference/API%20Reference.md), [Troubleshooting](../Troubleshooting%20and%20FAQ.md).
<!-- WIKI-CONTEXT:END -->

<!-- SECTION-GUIDE:START -->
## Section guide
This page is the map for the **Backend Services** section. Start here when you are not sure which deeper page owns the detail you need.

### Pages in this section
| Page | Use it for |
| --- | --- |
| [Blueprint Services/Audio Blueprint](Blueprint%20Services/Audio%20Blueprint.md) | Understand route ownership, validators, request handling, and service handoff for this backend blueprint |
| [Blueprint Services/Beats Blueprint](Blueprint%20Services/Beats%20Blueprint.md) | Understand route ownership, validators, request handling, and service handoff for this backend blueprint |
| [Blueprint Services/Blueprint Services](Blueprint%20Services/Blueprint%20Services.md) | Section map for blueprint services, with links to deeper pages and source-of-truth boundaries |
| [Blueprint Services/Chords Blueprint](Blueprint%20Services/Chords%20Blueprint.md) | Understand route ownership, validators, request handling, and service handoff for this backend blueprint |
| [Blueprint Services/Docs Blueprint](Blueprint%20Services/Docs%20Blueprint.md) | Understand route ownership, validators, request handling, and service handoff for this backend blueprint |
| [Blueprint Services/Health Blueprint](Blueprint%20Services/Health%20Blueprint.md) | Understand route ownership, validators, request handling, and service handoff for this backend blueprint |
| [Blueprint Services/Lyrics Blueprint](Blueprint%20Services/Lyrics%20Blueprint.md) | Understand route ownership, validators, request handling, and service handoff for this backend blueprint |
| [Blueprint Services/SongFormer Blueprint](Blueprint%20Services/SongFormer%20Blueprint.md) | Understand route ownership, validators, request handling, and service handoff for this backend blueprint |
| [Blueprint Services/YouTube Blueprint](Blueprint%20Services/YouTube%20Blueprint.md) | Understand route ownership, validators, request handling, and service handoff for this backend blueprint |
| [External Integrations](External%20Integrations.md) | Change service-layer orchestration, external calls, or cross-module behavior |
| [Flask Application Architecture](Flask%20Application%20Architecture.md) | Understand ownership boundaries, dependencies, and design choices before changing implementation |
| [Machine Learning Services/Audio Processing Services](Machine%20Learning%20Services/Audio%20Processing%20Services.md) | Change service-layer orchestration, external calls, or cross-module behavior |
| [Machine Learning Services/Detector Implementations](Machine%20Learning%20Services/Detector%20Implementations.md) | Change service-layer orchestration, external calls, or cross-module behavior |
| [Machine Learning Services/Machine Learning Services](Machine%20Learning%20Services/Machine%20Learning%20Services.md) | Section map for machine learning services, with links to deeper pages and source-of-truth boundaries |
| [Machine Learning Services/Model Management](Machine%20Learning%20Services/Model%20Management.md) | Change service-layer orchestration, external calls, or cross-module behavior |
| [Machine Learning Services/Performance Optimization](Machine%20Learning%20Services/Performance%20Optimization.md) | Change service-layer orchestration, external calls, or cross-module behavior |

### Reading paths
- New contributor: start with this section guide, then read the highest-level overview page before opening implementation-specific pages.
- Feature work: find the page that names the feature or subsystem, then follow its source references into `src/`, `python_backend/`, `SongFormer/`, or `sheetsage/`.
- Debugging: pair the topic page with [Troubleshooting](../Troubleshooting%20and%20FAQ.md) and the relevant API or service page.

### Scope boundary
Use this section for Python runtime behavior. Architecture and Design keeps the cross-system picture; API Reference keeps route contracts.

### Source-of-truth anchors
Keep this section aligned with `python_backend/app_factory.py`, `python_backend/blueprints/`, `python_backend/services/`, `docs/api/flask-backend.md`.
<!-- SECTION-GUIDE:END -->

ChordMiniApp’s backend work is split between the Next.js API layer and a Flask application in `python_backend/`.

This page focuses on the Flask side, because that is where the heavier audio-analysis services live.

## Flask application structure

The current backend entry points are:

- `python_backend/app.py` — startup entry
- `python_backend/app_factory.py` — application factory and service registration

The app factory is the most important architectural file.

## Blueprint registration

`python_backend/app_factory.py` currently registers these blueprints:

- `health`
- `docs`
- `beats`
- `chords`
- `lyrics`
- `SongFormer`
- `debug` (only when not in production mode)

## Service container

The Flask app stores initialized services in:

- `app.extensions['services']`

Current service keys initialized by the factory:

- `beat_detection`
- `chord_recognition`
- `lyrics`
- `SongFormer`

The factory is defensive: if a service fails to initialize, it stores `None` rather than crashing startup outright.

## Backend directories worth knowing

### Blueprints

- `python_backend/blueprints/beats`
- `python_backend/blueprints/chords`
- `python_backend/blueprints/lyrics`
- `python_backend/blueprints/songformer`
- `python_backend/blueprints/health`
- `python_backend/blueprints/debug`

### Services

- `python_backend/services/audio/beat_detection_service.py`
- `python_backend/services/audio/chord_recognition_service.py`
- `python_backend/services/audio/songformer_service.py`
- `python_backend/services/audio/time_signature.py`
- `python_backend/services/lyrics/orchestrator.py`
- `python_backend/services/lyrics/genius_service.py`
- `python_backend/services/lyrics/lrclib_service.py`

## What the backend is responsible for

### Beat detection

The beat blueprint exposes beat-oriented routes and diagnostics. The corresponding service layer handles model-backed beat analysis and time-signature related logic.

### Chord recognition

Chord recognition routes and services live under the `chords` blueprint and `services/audio/chord_recognition_service.py`.

### Lyrics sources and orchestration

The Flask backend still owns lyrics-source orchestration such as Genius / LRCLib retrieval and related helpers, while the Next.js layer owns Music.AI transcription and translation flows.

### SongFormer segmentation

The Flask backend includes a `SongFormer` blueprint with `/api/songformer/segment` and `/api/songformer/info`.

The service adapter in `python_backend/services/audio/songformer_service.py` expects a SongFormer runtime path and can:

- segment `/audio/...` inputs,
- download remote `http(s)` audio,
- invoke the packaged SongFormer runtime.

This means segmentation is **not just a frontend concern**. The Next.js route is the UI-facing gateway, but the actual segmentation work is backed by Flask-side SongFormer service code.

## Startup and environment behavior

- Compatibility patches are applied early for NumPy / SciPy / librosa / madmom issues.
- Model availability is checked lazily where possible.
- Debug routes are intentionally skipped in production.
- The backend is built to survive partial ML-service availability during startup.

## Relationship to the Next.js API layer

The frontend generally does **not** call Flask directly from browser components. Instead:

1. browser components call Next.js route handlers,
2. Next.js route handlers validate / reshape requests,
3. those handlers call Flask routes when ML or backend-owned behavior is needed.

Examples:

- `/api/extract-and-analyze` forwards to the Flask backend
- beat/chord routes proxy or coordinate backend analysis
- `/api/segmentation` calls the SongFormer backend route and normalizes the response for the UI

## What is not fully local to this repo

The SongFormer adapter expects a runtime path (`SONGFORMER_ROOT`) and references a `SongFormer` directory at the repository root by default. In other words, segmentation support may depend on local environment setup beyond the main Next.js and Flask services.

## Best starting points for backend contributors

- App wiring: `python_backend/app_factory.py`
- HTTP entry: `python_backend/app.py`
- Beat endpoints: `python_backend/blueprints/beats/routes.py`
- Chord endpoints: `python_backend/blueprints/chords/routes.py`
- Lyrics source endpoints: `python_backend/blueprints/lyrics/routes.py`
- Segmentation endpoints: `python_backend/blueprints/songformer/routes.py`
