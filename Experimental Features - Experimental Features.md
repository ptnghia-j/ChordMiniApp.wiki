# Experimental Features

<!-- WIKI-CONTEXT:START -->
## Wiki context
**Page role:** This is a section landing for Experimental Features. It maps the child pages and clarifies source-of-truth boundaries.

**Use this page when:** Use it first when entering this folder. It tells you which child page to read next and how this section avoids overlap with nearby sections.

**Keep in sync with:** `SongFormer/`, `sheetsage/`, `src/app/api/segmentation/`, `src/app/api/transcribe-sheetsage/route.ts`.
**Boundary note:** Use this section for optional or evolving systems. Production-critical setup still belongs in Deployment and Operations.

**Related pages:** [Wiki Home](../Getting%20Started.md), [Experimental Feature Management](Experimental%20Feature%20Management.md), [API Reference](../API%20Reference/API%20Reference.md), [Troubleshooting](../Troubleshooting%20and%20FAQ.md).
<!-- WIKI-CONTEXT:END -->

<!-- SECTION-GUIDE:START -->
## Section guide
This page is the map for the **Experimental Features** section. Start here when you are not sure which deeper page owns the detail you need.

### Pages in this section
| Page | Use it for |
| --- | --- |
| [Experimental Feature Management](Experimental%20Feature%20Management.md) | Understand the experimental features area: optional and evolving capabilities such as SongFormer segmentation and Sheet Sage melody transcription |
| [Melody Transcription/API Integration](Melody%20Transcription/API%20Integration.md) | Trace a request or response contract across the frontend BFF, Flask backend, or optional services |
| [Melody Transcription/Deployment Configuration](Melody%20Transcription/Deployment%20Configuration.md) | Configure runtime environments, containers, ports, service URLs, or production operations |
| [Melody Transcription/Melody Transcription](Melody%20Transcription/Melody%20Transcription.md) | Section map for melody transcription, with links to deeper pages and source-of-truth boundaries |
| [Melody Transcription/Sheet Sage Algorithm](Melody%20Transcription/Sheet%20Sage%20Algorithm.md) | Understand the experimental features area: optional and evolving capabilities such as SongFormer segmentation and Sheet Sage melody transcription |
| [Song Segmentation/Job Management](Song%20Segmentation/Job%20Management.md) | Understand the experimental features area: optional and evolving capabilities such as SongFormer segmentation and Sheet Sage melody transcription |
| [Song Segmentation/Segmentation Algorithm](Song%20Segmentation/Segmentation%20Algorithm.md) | Understand the experimental features area: optional and evolving capabilities such as SongFormer segmentation and Sheet Sage melody transcription |
| [Song Segmentation/Song Segmentation](Song%20Segmentation/Song%20Segmentation.md) | Section map for song segmentation, with links to deeper pages and source-of-truth boundaries |
| [Song Segmentation/SongFormer Integration](Song%20Segmentation/SongFormer%20Integration.md) | Understand the experimental features area: optional and evolving capabilities such as SongFormer segmentation and Sheet Sage melody transcription |

### Reading paths
- New contributor: start with this section guide, then read the highest-level overview page before opening implementation-specific pages.
- Feature work: find the page that names the feature or subsystem, then follow its source references into `src/`, `python_backend/`, `SongFormer/`, or `sheetsage/`.
- Debugging: pair the topic page with [Troubleshooting](../Troubleshooting%20and%20FAQ.md) and the relevant API or service page.

### Scope boundary
Use this section for optional or evolving systems. Production-critical setup still belongs in Deployment and Operations.

### Source-of-truth anchors
Keep this section aligned with `SongFormer/`, `sheetsage/`, `src/app/api/segmentation/`, `src/app/api/transcribe-sheetsage/route.ts`.
<!-- SECTION-GUIDE:END -->

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Dependency Analysis](#dependency-analysis)
7. [Performance Considerations](#performance-considerations)
8. [Troubleshooting Guide](#troubleshooting-guide)
9. [Conclusion](#conclusion)
10. [Appendices](#appendices)

## Introduction
This document explains the experimental features in ChordMiniApp: Sheet Sage melody transcription and SongFormer song segmentation. It covers the underlying algorithms, integration patterns, performance characteristics, limitations, configuration, deployment, and roadmap considerations. Both features are marked as experimental and subject to change.

## Project Structure
The experimental features span three layers:
- Frontend (Next.js): UI toggles, orchestration hooks, and playback utilities
- Backend (Python): Route handlers and service adapters
- Standalone ML backends: Sheet Sage and SongFormer

```mermaid
graph TB
subgraph "Frontend"
UI1["MelodicTranscriptionToggle.tsx"]
UI2["SegmentationToggleButton.tsx"]
Hook1["useSheetSageBackendAvailability.ts"]
Hook2["useAnalyzePageViewModel.ts"]
Hook3["useMelodicTranscriptionPlayback.ts"]
Utils["sheetSagePlayback.ts"]
Types["sheetSage.ts"]
end
subgraph "Frontend API Layer"
FEAPI["/api/config (route.ts)"]
FEConf["publicConfig.ts"]
end
subgraph "Backend (Python)"
BP["blueprints/songformer/routes.py"]
SVC["services/audio/songformer_service.py"]
CFG["python_backend/config.py"]
end
subgraph "ML Backends"
SS["sheetsage/app.py"]
SF["SongFormer/app.py"]
end
UI1 --> Hook2
UI2 --> Hook2
Hook1 --> UI1
Hook2 --> Hook3
Hook3 --> Utils
Utils --> Types
FEAPI --> FEConf
Hook2 --> BP
BP --> SVC
SVC --> SF
Hook2 --> SS
```

**Diagram sources**
- [src/components/analysis/MelodicTranscriptionToggle.tsx:1-208](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/components/analysis/MelodicTranscriptionToggle.tsx#L1-L208)
- [src/components/analysis/SegmentationToggleButton.tsx:1-85](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/components/analysis/SegmentationToggleButton.tsx#L1-L85)
- [src/hooks/sheetsage/useSheetSageBackendAvailability.ts:1-60](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/sheetsage/useSheetSageBackendAvailability.ts#L1-L60)
- [src/app/analyze/[videoId]/_hooks/useAnalyzePageViewModel.ts](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/app/analyze/[videoId]/_hooks/useAnalyzePageViewModel.ts#L751-L793)
- [src/hooks/chord-playback/useMelodicTranscriptionPlayback.ts:50-83](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/chord-playback/useMelodicTranscriptionPlayback.ts#L50-L83)
- [src/utils/sheetSagePlayback.ts:1-365](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/utils/sheetSagePlayback.ts#L1-L365)
- [src/types/sheetSage.ts:1-19](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/types/sheetSage.ts#L1-L19)
- [src/app/api/config/route.ts:1-87](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/app/api/config/route.ts#L1-L87)
- [src/config/publicConfig.ts:1-218](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/config/publicConfig.ts#L1-L218)
- [python_backend/blueprints/songformer/routes.py:1-53](https://github.com/ptnghia-j/ChordMiniApp/blob/main/python_backend/blueprints/songformer/routes.py#L1-L53)
- [python_backend/services/audio/songformer_service.py:1-140](https://github.com/ptnghia-j/ChordMiniApp/blob/main/python_backend/services/audio/songformer_service.py#L1-L140)
- [python_backend/config.py:1-215](https://github.com/ptnghia-j/ChordMiniApp/blob/main/python_backend/config.py#L1-L215)
- [sheetsage/app.py:1-175](https://github.com/ptnghia-j/ChordMiniApp/blob/main/sheetsage/app.py#L1-L175)
- [SongFormer/app.py:1-698](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/app.py#L1-L698)

**Section sources**
- [src/components/analysis/MelodicTranscriptionToggle.tsx:1-208](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/components/analysis/MelodicTranscriptionToggle.tsx#L1-L208)
- [src/components/analysis/SegmentationToggleButton.tsx:1-85](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/components/analysis/SegmentationToggleButton.tsx#L1-L85)
- [src/hooks/sheetsage/useSheetSageBackendAvailability.ts:1-60](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/sheetsage/useSheetSageBackendAvailability.ts#L1-L60)
- [src/app/analyze/[videoId]/_hooks/useAnalyzePageViewModel.ts](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/app/analyze/[videoId]/_hooks/useAnalyzePageViewModel.ts#L751-L793)
- [src/hooks/chord-playback/useMelodicTranscriptionPlayback.ts:50-83](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/chord-playback/useMelodicTranscriptionPlayback.ts#L50-L83)
- [src/utils/sheetSagePlayback.ts:1-365](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/utils/sheetSagePlayback.ts#L1-L365)
- [src/types/sheetSage.ts:1-19](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/types/sheetSage.ts#L1-L19)
- [src/app/api/config/route.ts:1-87](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/app/api/config/route.ts#L1-L87)
- [src/config/publicConfig.ts:1-218](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/config/publicConfig.ts#L1-L218)
- [python_backend/blueprints/songformer/routes.py:1-53](https://github.com/ptnghia-j/ChordMiniApp/blob/main/python_backend/blueprints/songformer/routes.py#L1-L53)
- [python_backend/services/audio/songformer_service.py:1-140](https://github.com/ptnghia-j/ChordMiniApp/blob/main/python_backend/services/audio/songformer_service.py#L1-L140)
- [python_backend/config.py:1-215](https://github.com/ptnghia-j/ChordMiniApp/blob/main/python_backend/config.py#L1-L215)
- [sheetsage/app.py:1-175](https://github.com/ptnghia-j/ChordMiniApp/blob/main/sheetsage/app.py#L1-L175)
- [SongFormer/app.py:1-698](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/app.py#L1-L698)

## Core Components
- Sheet Sage (melody transcription): Standalone Flask service exposing POST /transcribe. Returns note events, beats, tempo, and beats-per-measure. Integrates with frontend via multipart upload or offloaded uploads.
- SongFormer (song segmentation): Standalone Flask service exposing POST /api/songformer/segment. Accepts audioUrl or multipart file, returns labeled segments. Backend Python route proxies to a packaged runtime and caches results.
- Frontend integration: UI toggles, availability checks, orchestration hooks, and playback utilities. Uses typed results and normalization helpers for segmentation.

**Section sources**
- [sheetsage/app.py:124-156](https://github.com/ptnghia-j/ChordMiniApp/blob/main/sheetsage/app.py#L124-L156)
- [SongFormer/app.py:597-686](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/app.py#L597-L686)
- [python_backend/blueprints/songformer/routes.py:14-42](https://github.com/ptnghia-j/ChordMiniApp/blob/main/python_backend/blueprints/songformer/routes.py#L14-L42)
- [src/services/sheetsage/sheetSageTranscriptionClient.ts:41-78](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/sheetsage/sheetSageTranscriptionClient.ts#L41-L78)
- [src/services/lyrics/songSegmentationService.ts:162-181](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/lyrics/songSegmentationService.ts#L162-L181)

## Architecture Overview
The experimental features follow a layered integration pattern:
- Frontend triggers computation via Next.js API routes or direct fetches
- Backend routes validate inputs and delegate to service adapters
- Service adapters invoke standalone ML backends (either packaged runtime or external services)
- Results are normalized and returned to the UI

```mermaid
sequenceDiagram
participant UI as "MelodicTranscriptionToggle.tsx"
participant Hook as "useAnalyzePageViewModel.ts"
participant FE as "Frontend Fetch"
participant PY as "blueprints/songformer/routes.py"
participant SVC as "songformer_service.py"
participant SF as "SongFormer/app.py"
UI->>Hook : Toggle melody
Hook->>FE : requestSheetSageTranscription(...)
FE->>PY : POST /api/songformer/segment {audioUrl}
PY->>SVC : segment_audio_url(audioUrl)
SVC->>SF : process_audio(...) via packaged runtime
SF-->>SVC : segments
SVC-->>PY : formatted segments
PY-->>FE : {success, data}
FE-->>Hook : result
Hook-->>UI : update UI state
```

**Diagram sources**
- [src/components/analysis/MelodicTranscriptionToggle.tsx:1-208](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/components/analysis/MelodicTranscriptionToggle.tsx#L1-L208)
- [src/app/analyze/[videoId]/_hooks/useAnalyzePageViewModel.ts](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/app/analyze/[videoId]/_hooks/useAnalyzePageViewModel.ts#L751-L793)
- [src/services/sheetsage/sheetSageTranscriptionClient.ts:41-78](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/sheetsage/sheetSageTranscriptionClient.ts#L41-L78)
- [python_backend/blueprints/songformer/routes.py:14-42](https://github.com/ptnghia-j/ChordMiniApp/blob/main/python_backend/blueprints/songformer/routes.py#L14-L42)
- [python_backend/services/audio/songformer_service.py:118-140](https://github.com/ptnghia-j/ChordMiniApp/blob/main/python_backend/services/audio/songformer_service.py#L118-L140)
- [SongFormer/app.py:597-686](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/app.py#L597-L686)

## Detailed Component Analysis

### Sheet Sage Melody Transcription
- Algorithm and behavior: Receives audio via multipart/form-data, optionally offloaded, and returns note events with onset/offset/pitch/velocity, plus beat times, tempo, and beats-per-measure. The upstream model supports optional Jukebox enhancement for improved quality under GPU constraints.
- Frontend integration:
  - Availability check via GET /api/transcribe-sheetsage?health=1
  - Transcription request via multipart POST /api/transcribe-sheetsage
  - Optional offload upload path for large files
  - Playback utilities convert note events to scheduled notes and apply dynamics
- UI toggle: Provides a “BETA” indicator and volume controls for melody playback

```mermaid
sequenceDiagram
participant FE as "Frontend"
participant AV as "useSheetSageBackendAvailability.ts"
participant CL as "sheetSageTranscriptionClient.ts"
participant API as "sheetsage/app.py"
participant PP as "sheetSagePlayback.ts"
FE->>AV : health check GET /api/transcribe-sheetsage?health=1
AV-->>FE : available/unavailable
FE->>CL : requestSheetSageTranscription(...)
CL->>API : POST /transcribe (multipart)
API-->>CL : {noteEvents, beatTimes, tempoBpm, beatsPerMeasure}
CL-->>FE : SheetSageResult
FE->>PP : buildPreparedSheetSageMelodyNotes(...)
PP-->>FE : scheduled notes for playback
```

**Diagram sources**
- [src/hooks/sheetsage/useSheetSageBackendAvailability.ts:21-46](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/sheetsage/useSheetSageBackendAvailability.ts#L21-L46)
- [src/services/sheetsage/sheetSageTranscriptionClient.ts:41-78](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/sheetsage/sheetSageTranscriptionClient.ts#L41-L78)
- [sheetsage/app.py:124-156](https://github.com/ptnghia-j/ChordMiniApp/blob/main/sheetsage/app.py#L124-L156)
- [src/utils/sheetSagePlayback.ts:230-329](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/utils/sheetSagePlayback.ts#L230-L329)
- [src/types/sheetSage.ts:8-18](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/types/sheetSage.ts#L8-L18)

**Section sources**
- [sheetsage/app.py:124-156](https://github.com/ptnghia-j/ChordMiniApp/blob/main/sheetsage/app.py#L124-L156)
- [src/services/sheetsage/sheetSageTranscriptionClient.ts:41-78](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/sheetsage/sheetSageTranscriptionClient.ts#L41-L78)
- [src/hooks/sheetsage/useSheetSageBackendAvailability.ts:21-46](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/sheetsage/useSheetSageBackendAvailability.ts#L21-L46)
- [src/utils/sheetSagePlayback.ts:230-329](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/utils/sheetSagePlayback.ts#L230-L329)
- [src/types/sheetSage.ts:1-19](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/types/sheetSage.ts#L1-L19)
- [src/components/analysis/MelodicTranscriptionToggle.tsx:1-208](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/components/analysis/MelodicTranscriptionToggle.tsx#L1-L208)

### SongFormer Song Segmentation
- Algorithm and behavior: Accepts audioUrl or multipart file, downloads or reads local audio, computes structural segments, applies post-processing rules, and returns labeled segments. Includes result caching and async callback support for long-running jobs.
- Backend integration:
  - Next.js route validates payload and delegates to a service adapter
  - Service adapter loads the packaged runtime and executes inference
  - Results are normalized to UI-friendly segments with type inference and gap filling

```mermaid
sequenceDiagram
participant FE as "Frontend"
participant BP as "blueprints/songformer/routes.py"
participant SVC as "songformer_service.py"
participant SF as "SongFormer/app.py"
FE->>BP : POST /api/songformer/segment {audioUrl}
BP->>SVC : segment_audio_url(audioUrl)
SVC->>SF : initialize_models(...)
SVC->>SF : process_audio(file_path)
SF-->>SVC : msa_output -> segments
SVC-->>BP : normalized segments
BP-->>FE : {success, data}
```

**Diagram sources**
- [python_backend/blueprints/songformer/routes.py:14-42](https://github.com/ptnghia-j/ChordMiniApp/blob/main/python_backend/blueprints/songformer/routes.py#L14-L42)
- [python_backend/services/audio/songformer_service.py:118-140](https://github.com/ptnghia-j/ChordMiniApp/blob/main/python_backend/services/audio/songformer_service.py#L118-L140)
- [SongFormer/app.py:332-381](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/app.py#L332-L381)
- [src/services/lyrics/songSegmentationService.ts:162-181](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/lyrics/songSegmentationService.ts#L162-L181)

**Section sources**
- [SongFormer/app.py:597-686](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/app.py#L597-L686)
- [python_backend/blueprints/songformer/routes.py:14-42](https://github.com/ptnghia-j/ChordMiniApp/blob/main/python_backend/blueprints/songformer/routes.py#L14-L42)
- [python_backend/services/audio/songformer_service.py:118-140](https://github.com/ptnghia-j/ChordMiniApp/blob/main/python_backend/services/audio/songformer_service.py#L118-L140)
- [src/services/lyrics/songSegmentationService.ts:162-181](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/lyrics/songSegmentationService.ts#L162-L181)

### UI Integration and Orchestration
- Availability and toggles: UI components surface “BETA” indicators and provide user controls for enabling/disabling experimental features.
- Orchestration hooks: ViewModel and playback hooks coordinate fetching, caching, and playback of results.
- Configuration exposure: Runtime configuration endpoint serves public environment variables to the frontend.

```mermaid
flowchart TD
Start(["User clicks toggle"]) --> CheckAvail["Check backend availability"]
CheckAvail --> Avail{"Available?"}
Avail --> |No| ShowError["Show error message"]
Avail --> |Yes| Compute["Compute transcription/segmentation"]
Compute --> CacheCheck["Check cache (Sheet Sage)"]
CacheCheck --> CacheHit{"Cache hit?"}
CacheHit --> |Yes| UseCache["Use cached result"]
CacheHit --> |No| InvokeBackend["Invoke backend"]
UseCache --> Normalize["Normalize result"]
InvokeBackend --> Normalize
Normalize --> Playback["Build scheduled notes / overlay"]
Playback --> End(["UI updates"])
```

**Diagram sources**
- [src/components/analysis/MelodicTranscriptionToggle.tsx:74-82](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/components/analysis/MelodicTranscriptionToggle.tsx#L74-L82)
- [src/components/analysis/SegmentationToggleButton.tsx:34-42](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/components/analysis/SegmentationToggleButton.tsx#L34-L42)
- [src/hooks/sheetsage/useSheetSageBackendAvailability.ts:21-46](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/sheetsage/useSheetSageBackendAvailability.ts#L21-L46)
- [src/app/analyze/[videoId]/_hooks/useAnalyzePageViewModel.ts](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/app/analyze/[videoId]/_hooks/useAnalyzePageViewModel.ts#L751-L793)
- [src/services/sheetsage/sheetSageCacheClient.ts:3-16](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/sheetsage/sheetSageCacheClient.ts#L3-L16)

**Section sources**
- [src/components/analysis/MelodicTranscriptionToggle.tsx:1-208](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/components/analysis/MelodicTranscriptionToggle.tsx#L1-L208)
- [src/components/analysis/SegmentationToggleButton.tsx:1-85](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/components/analysis/SegmentationToggleButton.tsx#L1-L85)
- [src/hooks/sheetsage/useSheetSageBackendAvailability.ts:1-60](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/sheetsage/useSheetSageBackendAvailability.ts#L1-L60)
- [src/app/analyze/[videoId]/_hooks/useAnalyzePageViewModel.ts](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/app/analyze/[videoId]/_hooks/useAnalyzePageViewModel.ts#L751-L793)
- [src/services/sheetsage/sheetSageCacheClient.ts:1-17](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/sheetsage/sheetSageCacheClient.ts#L1-L17)

## Dependency Analysis
- Frontend depends on typed results and playback utilities; Sheet Sage results feed directly into melody playback and sheet music rendering.
- Backend routes depend on service adapters that encapsulate runtime initialization and inference.
- Standalone backends expose health/info endpoints and enforce upload limits and timeouts.

```mermaid
graph LR
Types["sheetSage.ts"] --> Utils["sheetSagePlayback.ts"]
Utils --> UI["MelodicTranscriptionToggle.tsx"]
Hook["useMelodicTranscriptionPlayback.ts"] --> Utils
Hook2["useAnalyzePageViewModel.ts"] --> UI
Hook3["useSheetSageBackendAvailability.ts"] --> UI
FEConf["publicConfig.ts"] --> FEAPI["/api/config (route.ts)"]
BP["blueprints/songformer/routes.py"] --> SVC["songformer_service.py"]
SVC --> SF["SongFormer/app.py"]
CL["sheetSageTranscriptionClient.ts"] --> SS["sheetsage/app.py"]
```

**Diagram sources**
- [src/types/sheetSage.ts:1-19](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/types/sheetSage.ts#L1-L19)
- [src/utils/sheetSagePlayback.ts:1-365](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/utils/sheetSagePlayback.ts#L1-L365)
- [src/components/analysis/MelodicTranscriptionToggle.tsx:1-208](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/components/analysis/MelodicTranscriptionToggle.tsx#L1-L208)
- [src/hooks/chord-playback/useMelodicTranscriptionPlayback.ts:50-83](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/chord-playback/useMelodicTranscriptionPlayback.ts#L50-L83)
- [src/app/analyze/[videoId]/_hooks/useAnalyzePageViewModel.ts](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/app/analyze/[videoId]/_hooks/useAnalyzePageViewModel.ts#L751-L793)
- [src/hooks/sheetsage/useSheetSageBackendAvailability.ts:1-60](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/sheetsage/useSheetSageBackendAvailability.ts#L1-L60)
- [src/config/publicConfig.ts:1-218](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/config/publicConfig.ts#L1-L218)
- [src/app/api/config/route.ts:1-87](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/app/api/config/route.ts#L1-L87)
- [python_backend/blueprints/songformer/routes.py:1-53](https://github.com/ptnghia-j/ChordMiniApp/blob/main/python_backend/blueprints/songformer/routes.py#L1-L53)
- [python_backend/services/audio/songformer_service.py:1-140](https://github.com/ptnghia-j/ChordMiniApp/blob/main/python_backend/services/audio/songformer_service.py#L1-L140)
- [SongFormer/app.py:1-698](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/app.py#L1-L698)
- [src/services/sheetsage/sheetSageTranscriptionClient.ts:1-79](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/sheetsage/sheetSageTranscriptionClient.ts#L1-L79)
- [sheetsage/app.py:1-175](https://github.com/ptnghia-j/ChordMiniApp/blob/main/sheetsage/app.py#L1-L175)

**Section sources**
- [src/types/sheetSage.ts:1-19](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/types/sheetSage.ts#L1-L19)
- [src/utils/sheetSagePlayback.ts:1-365](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/utils/sheetSagePlayback.ts#L1-L365)
- [src/components/analysis/MelodicTranscriptionToggle.tsx:1-208](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/components/analysis/MelodicTranscriptionToggle.tsx#L1-L208)
- [src/hooks/chord-playback/useMelodicTranscriptionPlayback.ts:50-83](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/chord-playback/useMelodicTranscriptionPlayback.ts#L50-L83)
- [src/app/analyze/[videoId]/_hooks/useAnalyzePageViewModel.ts](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/app/analyze/[videoId]/_hooks/useAnalyzePageViewModel.ts#L751-L793)
- [src/hooks/sheetsage/useSheetSageBackendAvailability.ts:1-60](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/sheetsage/useSheetSageBackendAvailability.ts#L1-L60)
- [src/config/publicConfig.ts:1-218](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/config/publicConfig.ts#L1-L218)
- [src/app/api/config/route.ts:1-87](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/app/api/config/route.ts#L1-L87)
- [python_backend/blueprints/songformer/routes.py:1-53](https://github.com/ptnghia-j/ChordMiniApp/blob/main/python_backend/blueprints/songformer/routes.py#L1-L53)
- [python_backend/services/audio/songformer_service.py:1-140](https://github.com/ptnghia-j/ChordMiniApp/blob/main/python_backend/services/audio/songformer_service.py#L1-L140)
- [SongFormer/app.py:1-698](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/app.py#L1-L698)
- [src/services/sheetsage/sheetSageTranscriptionClient.ts:1-79](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/sheetsage/sheetSageTranscriptionClient.ts#L1-L79)
- [sheetsage/app.py:1-175](https://github.com/ptnghia-j/ChordMiniApp/blob/main/sheetsage/app.py#L1-L175)

## Performance Considerations
- Sheet Sage
  - Upload size limit enforced by MAX_CONTENT_LENGTH
  - Health endpoint supports warmup to initialize runtime
  - Processing time included in response for diagnostics
- SongFormer
  - Device selection policy: production defaults to CPU; local development may use CUDA or MPS depending on environment and flags
  - Result caching reduces repeated inference for identical sources
  - Batch processing for 30-second chunks can improve throughput for long tracks
  - Timings logged for each stage (MuQ, MusicFM, MSA inference)
- Frontend
  - Playback utilities smooth dynamics and schedule notes with latency compensation
  - UI toggles guard against disabled states and loading conditions

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Sheet Sage
  - Health check failures: verify backend availability and required assets; inspect error payloads for asset details and runtime info
  - Asset unavailability: ensure required model assets are present; upstream license warning applies
  - Runtime errors: review logs and error messages; temporary files are cleaned up automatically
- SongFormer
  - Missing local assets: backend refuses to fall back to remote downloads; ensure checkpoints and configs exist
  - Device issues: verify CUDA/MPS availability; production defaults to CPU; experimental MPS requires explicit opt-in
  - Async callbacks: failures are retried with exponential backoff; inspect callback payloads for detailed errors
- Frontend
  - Availability checks: handle network errors and show user-friendly messages
  - Playback: ensure audio context is ready and dynamics analyzer is configured

**Section sources**
- [sheetsage/app.py:37-89](https://github.com/ptnghia-j/ChordMiniApp/blob/main/sheetsage/app.py#L37-L89)
- [SongFormer/app.py:562-579](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/app.py#L562-L579)
- [SongFormer/app.py:647-679](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/app.py#L647-L679)
- [src/hooks/sheetsage/useSheetSageBackendAvailability.ts:21-46](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/sheetsage/useSheetSageBackendAvailability.ts#L21-L46)

## Conclusion
Sheet Sage and SongFormer are experimental features integrated into ChordMiniApp to deliver melody transcription and structural segmentation. They rely on standalone ML backends, robust frontend orchestration, and careful performance tuning. Users should expect evolving behavior and plan for potential changes as these features mature.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Configuration Requirements and Deployment
- Environment variables
  - Sheet Sage: SHEETSAGE_MAX_UPLOAD_BYTES, SHEETSAGE_LOG_LEVEL, SHEETSAGE_PRELOAD, PORT
  - SongFormer: SONGFORMER_ROOT, SONGFORMER_MODEL_NAME, SONGFORMER_CHECKPOINT, SONGFORMER_CONFIG, SONGFORMER_DOWNLOAD_TIMEOUT, SONGFORMER_MAX_UPLOAD_BYTES, SONGFORMER_RESULT_CACHE_TTL_SECONDS, SONGFORMER_RESULT_CACHE_MAX_ITEMS, SONGFORMER_ENABLE_30S_BATCHING, SONGFORMER_30S_BATCH_SIZE, SONGFORMER_CALLBACK_TIMEOUT, SONGFORMER_CALLBACK_RETRY_COUNT, SONGFORMER_DEVICE, SONGFORMER_FORCE_LOCAL_ACCELERATION, SONGFORMER_ENABLE_EXPERIMENTAL_MPS, PYTORCH_ENABLE_MPS_FALLBACK
  - Backend rate limits and CORS are configured centrally
- Runtime configuration exposure
  - Public config endpoint filters and serves NEXT_PUBLIC_* variables and selected names
- Deployment
  - Standalone Docker images are provided for Sheet Sage and SongFormer
  - Backend route supports packaged runtime initialization and result caching

**Section sources**
- [sheetsage/app.py:13-175](https://github.com/ptnghia-j/ChordMiniApp/blob/main/sheetsage/app.py#L13-L175)
- [SongFormer/app.py:54-104](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/app.py#L54-L104)
- [SongFormer/app.py:157-177](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/app.py#L157-L177)
- [python_backend/config.py:48-60](https://github.com/ptnghia-j/ChordMiniApp/blob/main/python_backend/config.py#L48-L60)
- [src/app/api/config/route.ts:34-49](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/app/api/config/route.ts#L34-L49)
- [src/config/publicConfig.ts:63-108](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/config/publicConfig.ts#L63-L108)

### API Communication and Data Flow
- Sheet Sage
  - GET /health with optional warmup
  - GET /info for capabilities
  - POST /transcribe with multipart audio
- SongFormer
  - GET /api/songformer/health
  - GET /api/songformer/info
  - POST /api/songformer/segment with audioUrl or multipart file; supports async callback
- Frontend
  - Uses typed SheetSageResult and normalization helpers for segmentation
  - Orchestrates availability checks and caching

**Section sources**
- [sheetsage/app.py:26-122](https://github.com/ptnghia-j/ChordMiniApp/blob/main/sheetsage/app.py#L26-L122)
- [sheetsage/app.py:124-156](https://github.com/ptnghia-j/ChordMiniApp/blob/main/sheetsage/app.py#L124-L156)
- [SongFormer/app.py:554-595](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/app.py#L554-L595)
- [SongFormer/app.py:597-686](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/app.py#L597-L686)
- [src/types/sheetSage.ts:8-18](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/types/sheetSage.ts#L8-L18)
- [src/services/lyrics/songSegmentationService.ts:162-181](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/lyrics/songSegmentationService.ts#L162-L181)

### Limitations and Recommendations
- Sheet Sage
  - Experimental integration; upstream model/data assets are not licensed for unrestricted commercial use
  - Melody timing and accuracy are approximate and may vary by song
- SongFormer
  - Device policy defaults to CPU in production; MPS support is experimental
  - Requires local model assets; remote downloads are intentionally disabled
  - Long audio benefits from 30-second batching and result caching
- Recommendations
  - Prefer local development for GPU acceleration; production uses CPU by default
  - Use caching to reduce repeated computations
  - Monitor processing times and adjust batch sizes for long tracks

**Section sources**
- [sheetsage/app.py:116-121](https://github.com/ptnghia-j/ChordMiniApp/blob/main/sheetsage/app.py#L116-L121)
- [SongFormer/app.py:137-154](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/app.py#L137-L154)
- [SongFormer/app.py:232-239](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/app.py#L232-L239)
- [SongFormer/app.py:358-381](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/app.py#L358-L381)

### Roadmap and Future Improvements
- Sheet Sage
  - Expand supported audio formats and refine transcription quality
  - Improve caching and offload workflows
- SongFormer
  - Enhance structural labeling and quality metrics
  - Investigate MPS stability and broader accelerator support
  - Introduce asynchronous job management and progress reporting
- General
  - Strengthen error handling and observability
  - Provide richer UI overlays and export options

[No sources needed since this section provides general guidance]

### Enabling/Disabling Experimental Features
- UI toggles
  - Melodic transcription toggle: enables/disables melody playback and volume controls
  - Segmentation toggle: enables/disables structural overlay
- Availability checks
  - Health endpoints inform whether features are available
- Backend routing
  - Routes gate access based on environment availability
- Frontend configuration
  - Runtime config endpoint exposes public variables to control feature visibility

**Section sources**
- [src/components/analysis/MelodicTranscriptionToggle.tsx:74-82](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/components/analysis/MelodicTranscriptionToggle.tsx#L74-L82)
- [src/components/analysis/SegmentationToggleButton.tsx:34-42](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/components/analysis/SegmentationToggleButton.tsx#L34-L42)
- [src/hooks/sheetsage/useSheetSageBackendAvailability.ts:21-46](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/sheetsage/useSheetSageBackendAvailability.ts#L21-L46)
- [python_backend/blueprints/songformer/routes.py:14-33](https://github.com/ptnghia-j/ChordMiniApp/blob/main/python_backend/blueprints/songformer/routes.py#L14-L33)
- [src/app/api/config/route.ts:34-49](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/app/api/config/route.ts#L34-L49)

### Additional Audio Separation Context
- Spleeter service demonstrates GPU-aware separation and resource management patterns that complement experimental features.

**Section sources**
- [spleeter_service.py:1-286](https://github.com/ptnghia-j/ChordMiniApp/blob/main/python_backend/services/audio/spleeter_service.py#L1-L286)
