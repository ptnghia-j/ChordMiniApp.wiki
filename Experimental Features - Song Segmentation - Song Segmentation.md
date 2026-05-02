# Song Segmentation

<!-- WIKI-CONTEXT:START -->
## Wiki context
**Page role:** This is a section landing for Song Segmentation. It maps the child pages and clarifies source-of-truth boundaries.

**Use this page when:** Use it first when entering this folder. It tells you which child page to read next and how this section avoids overlap with nearby sections.

**Keep in sync with:** `SongFormer/`, `sheetsage/`, `src/app/api/segmentation/`, `src/app/api/transcribe-sheetsage/route.ts`, `python_backend/blueprints/songformer/`.
**Boundary note:** Use this section for optional or evolving systems. Production-critical setup still belongs in Deployment and Operations.

**Related pages:** [Wiki Home](../../Getting%20Started.md), [Experimental Features home](../Experimental%20Features.md), [Job Management](Job%20Management.md), [Segmentation Algorithm](Segmentation%20Algorithm.md), [SongFormer Integration](SongFormer%20Integration.md), [API Reference](../../API%20Reference/API%20Reference.md), [Troubleshooting](../../Troubleshooting%20and%20FAQ.md).
<!-- WIKI-CONTEXT:END -->

<!-- SECTION-GUIDE:START -->
## Section guide
This page is the map for the **Song Segmentation** section. Start here when you are not sure which deeper page owns the detail you need.

### Pages in this section
| Page | Use it for |
| --- | --- |
| [Job Management](Job%20Management.md) | Understand the experimental features area: optional and evolving capabilities such as SongFormer segmentation and Sheet Sage melody transcription |
| [Segmentation Algorithm](Segmentation%20Algorithm.md) | Understand the experimental features area: optional and evolving capabilities such as SongFormer segmentation and Sheet Sage melody transcription |
| [SongFormer Integration](SongFormer%20Integration.md) | Understand the experimental features area: optional and evolving capabilities such as SongFormer segmentation and Sheet Sage melody transcription |

### Reading paths
- New contributor: start with this section guide, then read the highest-level overview page before opening implementation-specific pages.
- Feature work: find the page that names the feature or subsystem, then follow its source references into `src/`, `python_backend/`, `SongFormer/`, or `sheetsage/`.
- Debugging: pair the topic page with [Troubleshooting](../../Troubleshooting%20and%20FAQ.md) and the relevant API or service page.

### Scope boundary
Use this section for optional or evolving systems. Production-critical setup still belongs in Deployment and Operations.

### Source-of-truth anchors
Keep this section aligned with `SongFormer/`, `sheetsage/`, `src/app/api/segmentation/`, `src/app/api/transcribe-sheetsage/route.ts`, `python_backend/blueprints/songformer/`.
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
This document explains the SongFormer-based song segmentation feature integrated into ChordMiniApp. It covers the SongFormer architecture, the SSL representation extraction pipeline for MuQ and MusicFM models, the segmentation algorithm for structural sections (verses, choruses, bridges, etc.), and the integration with ChordMiniApp’s frontend and backend. It documents the asynchronous job processing, Firebase-backed caching and persistence, configuration options, user workflow, performance characteristics, and troubleshooting guidance.

## Project Structure
The segmentation feature spans three main areas:
- Standalone SongFormer backend (Flask) for structural segmentation
- Python backend service that wraps and initializes SongFormer
- Frontend orchestration and UI integration for asynchronous job processing and result visualization

```mermaid
graph TB
subgraph "Frontend"
UI["React UI<br/>SegmentationToggleButton.tsx"]
Hooks["useSegmentationState.ts"]
AsyncSvc["segmentationAsyncService.ts"]
JobSvc["segmentationJobService.ts"]
Normalize["songSegmentationService.ts"]
end
subgraph "Next.js Backend"
ChatSvc["chatbotService.ts"]
Access["segmentationAccessService.ts"]
end
subgraph "Python Backend"
PyRoutes["blueprints/songformer/routes.py"]
PySvc["services/audio/songformer_service.py"]
end
subgraph "SongFormer Backend"
SFApp["app.py"]
Config["configs/SongFormer.yaml"]
MuQEmb["MuQ embeddings extractor"]
MusicFMEmb["MusicFM embeddings extractor"]
end
UI --> Hooks
Hooks --> AsyncSvc
AsyncSvc --> JobSvc
AsyncSvc --> ChatSvc
ChatSvc --> PyRoutes
PyRoutes --> PySvc
PySvc --> SFApp
SFApp --> MuQEmb
SFApp --> MusicFMEmb
SFApp --> Config
SFApp --> Normalize
```

**Diagram sources**
- [app.py:549-687](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/app.py#L549-L687)
- [routes.py:14-42](https://github.com/ptnghia-j/ChordMiniApp/blob/main/python_backend/blueprints/songformer/routes.py#L14-L42)
- [songformer_service.py:118-140](https://github.com/ptnghia-j/ChordMiniApp/blob/main/python_backend/services/audio/songformer_service.py#L118-L140)
- [segmentationAsyncService.ts:120-162](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/api/segmentationAsyncService.ts#L120-L162)
- [segmentationJobService.ts:147-179](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/firebase/segmentationJobService.ts#L147-L179)
- [songSegmentationService.ts:162-181](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/lyrics/songSegmentationService.ts#L162-L181)
- [SongFormer.yaml:1-186](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/src/SongFormer/configs/SongFormer.yaml#L1-L186)
- [get_embeddings.py:1-203](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/src/data_pipeline/obtain_SSL_representation/MuQ/get_embeddings.py#L1-L203)
- [get_embeddings_mp.py:1-215](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/src/data_pipeline/obtain_SSL_representation/MusicFM/get_embeddings_mp.py#L1-L215)

**Section sources**
- [README.md:1-170](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/README.md#L1-L170)
- [app.py:549-687](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/app.py#L549-L687)
- [routes.py:1-53](https://github.com/ptnghia-j/ChordMiniApp/blob/main/python_backend/blueprints/songformer/routes.py#L1-L53)
- [songformer_service.py:1-140](https://github.com/ptnghia-j/ChordMiniApp/blob/main/python_backend/services/audio/songformer_service.py#L1-L140)

## Core Components
- SongFormer backend (Flask): Provides health checks, info, and segmentation endpoints. Handles model initialization, audio ingestion, SSL embedding extraction (MuQ and MusicFM), downstream inference, and result caching.
- Python backend service: Wraps the SongFormer runtime, manages model loading, and executes segmentation for given audio URLs.
- Frontend orchestration: Asynchronous job creation and polling, progress reporting, and result normalization for UI consumption.
- Firebase job store: Persistent job lifecycle tracking, TTL-based cleanup, and deduplication by request hash.
- SSL representation extractors: Batched extraction of hidden states from MuQ and MusicFM for training/inference.

**Section sources**
- [app.py:562-687](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/app.py#L562-L687)
- [songformer_service.py:21-140](https://github.com/ptnghia-j/ChordMiniApp/blob/main/python_backend/services/audio/songformer_service.py#L21-L140)
- [segmentationAsyncService.ts:101-261](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/api/segmentationAsyncService.ts#L101-L261)
- [segmentationJobService.ts:29-336](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/firebase/segmentationJobService.ts#L29-L336)
- [get_embeddings.py:1-203](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/src/data_pipeline/obtain_SSL_representation/MuQ/get_embeddings.py#L1-L203)
- [get_embeddings_mp.py:1-215](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/src/data_pipeline/obtain_SSL_representation/MusicFM/get_embeddings_mp.py#L1-L215)

## Architecture Overview
The end-to-end flow:
1. User initiates segmentation from the UI.
2. Frontend creates a segmentation job and polls status asynchronously.
3. Backend validates access code and forwards the request to the Python backend.
4. Python backend initializes SongFormer and calls the SongFormer backend.
5. SongFormer extracts SSL embeddings from MuQ and MusicFM, runs inference, and returns normalized segments.
6. Frontend normalizes raw segments and renders them in the analysis UI.

```mermaid
sequenceDiagram
participant User as "User"
participant UI as "SegmentationToggleButton.tsx"
participant Hook as "useSegmentationState.ts"
participant FE as "segmentationAsyncService.ts"
participant FB as "segmentationJobService.ts"
participant Next as "chatbotService.ts"
participant Py as "songformer_service.py"
participant SF as "SongFormer app.py"
User->>UI : Click toggle
UI->>Hook : runSegmentation(songContext)
Hook->>FE : requestSegmentation(songContext)
FE->>FB : createSegmentationJob(songContext, audioUrl)
FE->>Next : POST /api/segmentation/jobs
Next->>Py : segment_audio_url(audioUrl)
Py->>SF : process_audio(file_or_url)
SF->>SF : extract SSL (MuQ/MusicFM)<br/>run inference
SF-->>Py : segments + metadata
Py-->>Next : result
FE->>FB : poll job status
FE-->>Hook : SegmentationResult
Hook-->>UI : render segments
```

**Diagram sources**
- [SegmentationToggleButton.tsx:18-85](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/components/analysis/SegmentationToggleButton.tsx#L18-L85)
- [useSegmentationState.ts:39-82](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/lyrics/useSegmentationState.ts#L39-L82)
- [segmentationAsyncService.ts:120-196](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/api/segmentationAsyncService.ts#L120-L196)
- [segmentationJobService.ts:147-179](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/firebase/segmentationJobService.ts#L147-L179)
- [chatbotService.ts:265-284](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/api/chatbotService.ts#L265-L284)
- [songformer_service.py:118-140](https://github.com/ptnghia-j/ChordMiniApp/blob/main/python_backend/services/audio/songformer_service.py#L118-L140)
- [app.py:597-687](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/app.py#L597-L687)

## Detailed Component Analysis

### SongFormer Backend (Flask)
- Endpoints:
  - Health: optional warmup to preload models
  - Info: runtime and environment details
  - Segment: accepts audioUrl or multipart file; supports async callback
- Device selection:
  - Auto-selects CPU for production; CUDA or MPS for local dev; MPS fallback can be enabled experimentally
- Caching:
  - In-memory result cache with TTL and max entries
- Embedding extraction:
  - Uses MuQ and MusicFM to produce hidden states from 420s windows; optional batching for 30s chunks
- Post-processing:
  - Rule-based cleaning and formatting into labeled segments

**Section sources**
- [README.md:5-170](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/README.md#L5-L170)
- [app.py:562-687](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/app.py#L562-L687)
- [SongFormer.yaml:1-186](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/src/SongFormer/configs/SongFormer.yaml#L1-L186)

### Python Backend Service Wrapper
- Loads SongFormer runtime dynamically from a configurable root
- Initializes models (MuQ, MusicFM, SongFormer) once
- Downloads remote audio or reads local files, then delegates to SongFormer
- Returns structured segments with model/device metadata

**Section sources**
- [songformer_service.py:21-140](https://github.com/ptnghia-j/ChordMiniApp/blob/main/python_backend/services/audio/songformer_service.py#L21-L140)

### Frontend Orchestration and Job Management
- Asynchronous job creation and polling with adaptive delays based on song duration
- Browser worker invokes SongFormer backend directly with async callback
- Firebase-backed job store tracks created/processing/completed/failed states with TTLs
- Access code validation enforced in production

```mermaid
flowchart TD
Start(["Initiate Segmentation"]) --> CreateJob["Create Job in Firestore"]
CreateJob --> Poll["Poll Job Status"]
Poll --> Completed{"Completed?"}
Completed --> |No| Backoff["Adaptive Delay"] --> Poll
Completed --> |Yes| Normalize["Normalize Raw Segments"]
Normalize --> Render["Update UI State"]
Render --> End(["Done"])
```

**Diagram sources**
- [segmentationAsyncService.ts:164-196](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/api/segmentationAsyncService.ts#L164-L196)
- [segmentationJobService.ts:147-179](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/firebase/segmentationJobService.ts#L147-L179)
- [songSegmentationService.ts:162-181](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/lyrics/songSegmentationService.ts#L162-L181)

**Section sources**
- [segmentationAsyncService.ts:101-261](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/api/segmentationAsyncService.ts#L101-L261)
- [segmentationJobService.ts:29-336](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/firebase/segmentationJobService.ts#L29-L336)
- [segmentationAccessService.ts:9-64](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/api/segmentationAccessService.ts#L9-L64)

### SSL Representation Extraction Pipeline (MuQ and MusicFM)
- MuQ:
  - Loads pretrained model, iterates 420s windows with 420s hop, saves hidden states from a specific layer
  - Multi-process with GPU assignment and slow start to avoid GPU overload
- MusicFM:
  - Loads model with stats and weights, computes hidden states similarly
  - Parallelized with GPU utilization and periodic cache clearing

**Section sources**
- [get_embeddings.py:1-203](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/src/data_pipeline/obtain_SSL_representation/MuQ/get_embeddings.py#L1-L203)
- [get_embeddings_mp.py:1-215](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/src/data_pipeline/obtain_SSL_representation/MusicFM/get_embeddings_mp.py#L1-L215)

### Segmentation Algorithm and Normalization
- SongFormer produces ordered boundary-time plus label tuples; normalization:
  - Clamp times to effective duration
  - Merge adjacent segments of identical type/label
  - Fill gaps with inferred labels (e.g., intro/outro)
  - Build normalized result with metadata and analysis summary

**Section sources**
- [app.py:384-421](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/app.py#L384-L421)
- [songSegmentationService.ts:71-143](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/lyrics/songSegmentationService.ts#L71-L143)

### Integration with ChordMiniApp UI
- Toggle button controls visibility of segmentation overlay
- Hook validates prerequisites (beat data, accessible audio URL) and triggers segmentation
- UI toast informs about access code requirements

**Section sources**
- [SegmentationToggleButton.tsx:18-85](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/components/analysis/SegmentationToggleButton.tsx#L18-L85)
- [useSegmentationState.ts:39-82](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/lyrics/useSegmentationState.ts#L39-L82)

## Dependency Analysis
- Frontend depends on:
  - Async service for job orchestration
  - Firebase job service for persistence
  - Normalization service for raw segments
  - Access service for code validation
- Backend depends on:
  - SongFormer runtime and models
  - SSL extractors for training/inference
- Data types define the contract between frontend and backend

```mermaid
graph LR
FE["segmentationAsyncService.ts"] --> FB["segmentationJobService.ts"]
FE --> Next["chatbotService.ts"]
Next --> Py["songformer_service.py"]
Py --> SF["SongFormer app.py"]
SF --> CFG["SongFormer.yaml"]
SF --> MUQ["MuQ extractor"]
SF --> MF["MusicFM extractor"]
FE --> NORM["songSegmentationService.ts"]
FE --> TYPES["chatbotTypes.ts"]
```

**Diagram sources**
- [segmentationAsyncService.ts:101-261](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/api/segmentationAsyncService.ts#L101-L261)
- [segmentationJobService.ts:147-179](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/firebase/segmentationJobService.ts#L147-L179)
- [chatbotService.ts:265-284](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/api/chatbotService.ts#L265-L284)
- [songformer_service.py:118-140](https://github.com/ptnghia-j/ChordMiniApp/blob/main/python_backend/services/audio/songformer_service.py#L118-L140)
- [app.py:597-687](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/app.py#L597-L687)
- [SongFormer.yaml:1-186](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/src/SongFormer/configs/SongFormer.yaml#L1-L186)
- [get_embeddings.py:1-203](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/src/data_pipeline/obtain_SSL_representation/MuQ/get_embeddings.py#L1-L203)
- [get_embeddings_mp.py:1-215](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/src/data_pipeline/obtain_SSL_representation/MusicFM/get_embeddings_mp.py#L1-L215)
- [songSegmentationService.ts:162-181](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/lyrics/songSegmentationService.ts#L162-L181)
- [chatbotTypes.ts:93-126](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/types/chatbotTypes.ts#L93-L126)

**Section sources**
- [chatbotTypes.ts:93-126](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/types/chatbotTypes.ts#L93-L126)

## Performance Considerations
- Device selection:
  - Production defaults to CPU; local dev may use CUDA or MPS (with caveats)
  - Experimental MPS fallback can be enabled via environment variables
- Memory and GPU:
  - SongFormer is heavier than lighter models; prefer CPU for testing and GPU only when latency demands it
  - Torch thread counts and device cache clearing are logged during processing
- Processing time estimation:
  - Initial delay scales with song duration for long songs; polling intervals are adaptive
- Caching:
  - SongFormer result cache reduces repeated processing for identical audio sources

**Section sources**
- [README.md:93-170](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/README.md#L93-L170)
- [app.py:117-154](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/app.py#L117-L154)
- [app.py:184-218](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/app.py#L184-L218)
- [segmentationAsyncService.ts:52-99](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/api/segmentationAsyncService.ts#L52-L99)

## Troubleshooting Guide
Common issues and resolutions:
- Model loading failures:
  - Verify SONGFORMER_ROOT points to a valid SongFormer installation
  - Ensure required model assets (MuQ/MusicFM/SongFormer) are present
- Embedding extraction errors:
  - Confirm SSL extractor scripts have proper GPU availability and permissions
  - Check input lists and output directories for write permissions
- Segmentation quality problems:
  - Validate audio URL accessibility and duration
  - Ensure beat data is available before segmentation
  - Review normalized segments for gaps or mislabeled regions
- Access code errors:
  - In production, missing or invalid access code will block requests; request or configure the code appropriately

**Section sources**
- [songformer_service.py:24-44](https://github.com/ptnghia-j/ChordMiniApp/blob/main/python_backend/services/audio/songformer_service.py#L24-L44)
- [get_embeddings.py:1-203](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/src/data_pipeline/obtain_SSL_representation/MuQ/get_embeddings.py#L1-L203)
- [get_embeddings_mp.py:1-215](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/src/data_pipeline/obtain_SSL_representation/MusicFM/get_embeddings_mp.py#L1-L215)
- [useSegmentationState.ts:46-57](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/lyrics/useSegmentationState.ts#L46-L57)
- [segmentationAccessService.ts:26-64](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/api/segmentationAccessService.ts#L26-L64)

## Conclusion
The SongFormer integration provides robust, asynchronous song segmentation with a clear separation of concerns across frontend, backend, and model layers. The system leverages SSL embeddings from MuQ and MusicFM, applies a rule-based post-processor, and normalizes results for seamless UI integration. With Firebase-backed job management and adaptive polling, it delivers a reliable user experience for structural analysis.

## Appendices

### Configuration Options
- SongFormer backend:
  - Environment variables for device selection, MPS fallback, result cache, and batching
  - Model name, checkpoint, and config paths
- Frontend:
  - Access code enforcement and request email for support
  - Base URL for API calls

**Section sources**
- [README.md:43-91](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/README.md#L43-L91)
- [app.py:54-64](https://github.com/ptnghia-j/ChordMiniApp/blob/main/SongFormer/app.py#L54-L64)
- [segmentationAccessService.ts:13-24](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/api/segmentationAccessService.ts#L13-L24)

### User Workflow
1. Ensure beat data is available and audio URL is accessible
2. Click the segmentation toggle to initiate processing
3. Observe progress and receive normalized segments in the analysis UI
4. Toggle overlay visibility or reset state as needed

**Section sources**
- [useSegmentationState.ts:39-82](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/lyrics/useSegmentationState.ts#L39-L82)
- [SegmentationToggleButton.tsx:18-85](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/components/analysis/SegmentationToggleButton.tsx#L18-L85)
