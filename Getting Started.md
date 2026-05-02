# ChordMini Wiki Home

<!-- WIKI-CONTEXT:START -->
## Wiki context
**Page role:** This is the front door for the published wiki. It gives readers the reading paths, section map, and complete page index before they dive into setup or implementation details.

**Use this page when:** Start here to choose the right section, find a feature owner, or confirm where a page belongs in the wiki.

**Keep in sync with:** `README.md`, `docs/README.md`, the `.qoder/repowiki/en/content` page tree, and the maintained source-of-truth docs listed in `docs/README.md`.

**Related pages:** [Project Overview](Project%20Overview/Project%20Overview.md), [Getting Started](Project%20Overview/Getting%20Started.md), [Architecture and Design](Architecture%20and%20Design/Architecture%20and%20Design.md), [API Reference](API%20Reference/API%20Reference.md), [Troubleshooting and FAQ](Troubleshooting%20and%20FAQ.md).
<!-- WIKI-CONTEXT:END -->

Welcome to the published ChordMini wiki. This page is the directory, reading guide, and maintenance contract for the full `.qoder/repowiki/en/content` documentation set.

ChordMini is a split-runtime music analysis application. It combines a Next.js UI and backend-for-frontend layer, a Flask ML backend, Firebase-backed persistence, provider integrations, and optional SongFormer and Sheet Sage services.

## How to use this wiki
- New contributors should read [Project Overview](Project%20Overview/Project%20Overview.md), then [Getting Started](Project%20Overview/Getting%20Started.md), then [Architecture and Design](Architecture%20and%20Design/Architecture%20and%20Design.md).
- Frontend contributors should start with [Frontend Application](Frontend%20Application/Frontend%20Application.md), then jump to [Visualization and User Interface](Visualization%20and%20User%20Interface/Visualization%20and%20User%20Interface.md) for analysis surfaces.
- Backend contributors should start with [Backend Services](Backend%20Services/Backend%20Services.md), then use [API Reference](API%20Reference/API%20Reference.md) to trace route contracts.
- Model and audio contributors should pair [Machine Learning Models](Machine%20Learning%20Models/Machine%20Learning%20Models.md) with [Audio Processing and Analysis](Audio%20Processing%20and%20Analysis/Audio%20Processing%20and%20Analysis.md).
- Debugging work should start with [Troubleshooting and FAQ](Troubleshooting%20and%20FAQ.md), then follow the specific feature page named in the issue.

## Documentation principles
This overhaul follows three external documentation practices:

- [Divio's documentation system](https://docs.divio.com/documentation-system/) separates tutorials, how-to guides, reference, and explanation so pages do not all try to do the same job.
- [Google's developer documentation style guide](https://developers.google.cn/style/highlights) emphasizes active voice, second person, descriptive links, code formatting, and accessible organization.
- [Microsoft's writing style guidance](https://learn.microsoft.com/en-us/windows/apps/design/style/writing-style) favors friendly, helpful, concise, action-first text.

For this wiki, that means each page now has a role, a use case, source-of-truth anchors, and related pages before the generated detail begins.

## Directory guide
| Section | What it owns | Entry page |
| --- | --- | --- |
| [API Reference](API%20Reference/API%20Reference.md) | Browser-facing and Flask-facing HTTP contracts, route ownership, request formats, and integration flow | [Start here](API%20Reference/API%20Reference.md) |
| [Architecture and Design](Architecture%20and%20Design/Architecture%20and%20Design.md) | Cross-system design decisions, runtime boundaries, frontend/backend architecture, and deployment topology | [Start here](Architecture%20and%20Design/Architecture%20and%20Design.md) |
| [Audio Processing and Analysis](Audio%20Processing%20and%20Analysis/Audio%20Processing%20and%20Analysis.md) | Audio ingestion, extraction, timing, beat/chord processing, playback, and YouTube-oriented analysis flow | [Start here](Audio%20Processing%20and%20Analysis/Audio%20Processing%20and%20Analysis.md) |
| [Backend Services](Backend%20Services/Backend%20Services.md) | Flask blueprints, Python service containers, detector services, lyrics providers, and backend runtime behavior | [Start here](Backend%20Services/Backend%20Services.md) |
| [Database and Storage](Database%20and%20Storage/Database%20and%20Storage.md) | Firebase, Firestore collections, Storage reuse paths, cache keys, data ownership, and cache failure behavior | [Start here](Database%20and%20Storage/Database%20and%20Storage.md) |
| [Deployment and Operations](Deployment%20and%20Operations/Deployment%20and%20Operations.md) | Docker, production deployment, environment variables, service health, and operational procedures | [Start here](Deployment%20and%20Operations/Deployment%20and%20Operations.md) |
| [Development Guidelines](Development%20Guidelines.md) | Contributor workflow, debugging strategy, test commands, and validation expectations | [Start here](Development%20Guidelines.md) |
| [Experimental Features](Experimental%20Features/Experimental%20Features.md) | Optional and evolving capabilities such as SongFormer segmentation and Sheet Sage melody transcription | [Start here](Experimental%20Features/Experimental%20Features.md) |
| [Frontend Application](Frontend%20Application/Frontend%20Application.md) | Next.js app router surfaces, React components, hooks, Zustand stores, and frontend service boundaries | [Start here](Frontend%20Application/Frontend%20Application.md) |
| [Lyrics and Text Processing](Lyrics%20and%20Text%20Processing/Lyrics%20and%20Text%20Processing.md) | Lyrics retrieval, transcription, synchronization, translation, and chatbot context handling | [Start here](Lyrics%20and%20Text%20Processing/Lyrics%20and%20Text%20Processing.md) |
| [Machine Learning Models](Machine%20Learning%20Models/Machine%20Learning%20Models.md) | Beat, chord, key, segmentation, and melody model families plus model loading and evaluation notes | [Start here](Machine%20Learning%20Models/Machine%20Learning%20Models.md) |
| [Project Overview](Project%20Overview/Project%20Overview.md) | Product purpose, feature tour, technology stack, architecture summary, and contributor quick start | [Start here](Project%20Overview/Project%20Overview.md) |
| [Security and Privacy](Security%20and%20Privacy.md) | API keys, App Check, Firebase access, CORS, rate limits, and privacy boundaries | [Start here](Security%20and%20Privacy.md) |
| [Troubleshooting and FAQ](Troubleshooting%20and%20FAQ.md) | Common failure modes, cache confusion, service availability, and debugging order | [Start here](Troubleshooting%20and%20FAQ.md) |
| [Visualization and User Interface](Visualization%20and%20User%20Interface/Visualization%20and%20User%20Interface.md) | Analysis UI, chord grid, playback controls, guitar diagrams, piano visualizer, and sheet music surfaces | [Start here](Visualization%20and%20User%20Interface/Visualization%20and%20User%20Interface.md) |

## Source-of-truth order
When docs disagree, resolve conflicts in this order:

1. Live source code and configuration.
2. Maintained repository docs listed in [docs/README.md](https://github.com/ptnghia-j/ChordMiniApp/blob/main/docs/README.md).
3. This `.qoder` wiki.
4. Older docs under archival folders in `docs/`.

## Maintenance checklist
When a feature changes, update the page that owns the feature and the section landing page if navigation changed. Also update this home page if you add, remove, or rename wiki pages.

Before publishing, scan for:

- stale route names or endpoint ownership
- duplicated setup instructions that should point to Project Overview -> Getting Started
- pages that summarize a feature but do not link to its implementation files
- cache, model, or environment behavior that changed but was not reflected in troubleshooting notes

## Complete page index
### API Reference
- [API Reference/API Integration Guide.md](API%20Reference/API%20Integration%20Guide.md) - Trace a request or response contract across the frontend BFF, Flask backend, or optional services.
- [API Reference/API Reference.md](API%20Reference/API%20Reference.md) - Section map for API Reference, with links to deeper pages and source-of-truth boundaries.
- [API Reference/Backend API.md](API%20Reference/Backend%20API.md) - Trace a request or response contract across the frontend BFF, Flask backend, or optional services.
- [API Reference/Frontend API.md](API%20Reference/Frontend%20API.md) - Trace a request or response contract across the frontend BFF, Flask backend, or optional services.
### Architecture and Design
- [Architecture and Design/Architecture and Design.md](Architecture%20and%20Design/Architecture%20and%20Design.md) - Section map for architecture and design, with links to deeper pages and source-of-truth boundaries.
- [Architecture and Design/Backend Architecture/Backend Architecture.md](Architecture%20and%20Design/Backend%20Architecture/Backend%20Architecture.md) - Section map for backend architecture, with links to deeper pages and source-of-truth boundaries.
- [Architecture and Design/Backend Architecture/Blueprint Organization/Audio Blueprint.md](Architecture%20and%20Design/Backend%20Architecture/Blueprint%20Organization/Audio%20Blueprint.md) - Understand route ownership, validators, request handling, and service handoff for this backend blueprint.
- [Architecture and Design/Backend Architecture/Blueprint Organization/Beats Blueprint.md](Architecture%20and%20Design/Backend%20Architecture/Blueprint%20Organization/Beats%20Blueprint.md) - Understand route ownership, validators, request handling, and service handoff for this backend blueprint.
- [Architecture and Design/Backend Architecture/Blueprint Organization/Blueprint Organization.md](Architecture%20and%20Design/Backend%20Architecture/Blueprint%20Organization/Blueprint%20Organization.md) - Section map for blueprint organization, with links to deeper pages and source-of-truth boundaries.
- [Architecture and Design/Backend Architecture/Blueprint Organization/Chords Blueprint.md](Architecture%20and%20Design/Backend%20Architecture/Blueprint%20Organization/Chords%20Blueprint.md) - Understand route ownership, validators, request handling, and service handoff for this backend blueprint.
- [Architecture and Design/Backend Architecture/Blueprint Organization/Docs Blueprint.md](Architecture%20and%20Design/Backend%20Architecture/Blueprint%20Organization/Docs%20Blueprint.md) - Understand route ownership, validators, request handling, and service handoff for this backend blueprint.
- [Architecture and Design/Backend Architecture/Blueprint Organization/Health Blueprint.md](Architecture%20and%20Design/Backend%20Architecture/Blueprint%20Organization/Health%20Blueprint.md) - Understand route ownership, validators, request handling, and service handoff for this backend blueprint.
- [Architecture and Design/Backend Architecture/Blueprint Organization/Lyrics Blueprint.md](Architecture%20and%20Design/Backend%20Architecture/Blueprint%20Organization/Lyrics%20Blueprint.md) - Understand route ownership, validators, request handling, and service handoff for this backend blueprint.
- [Architecture and Design/Backend Architecture/Blueprint Organization/YouTube Blueprint.md](Architecture%20and%20Design/Backend%20Architecture/Blueprint%20Organization/YouTube%20Blueprint.md) - Understand route ownership, validators, request handling, and service handoff for this backend blueprint.
- [Architecture and Design/Backend Architecture/Error Handling and Logging.md](Architecture%20and%20Design/Backend%20Architecture/Error%20Handling%20and%20Logging.md) - Understand ownership boundaries, dependencies, and design choices before changing implementation.
- [Architecture and Design/Backend Architecture/Flask Application Factory.md](Architecture%20and%20Design/Backend%20Architecture/Flask%20Application%20Factory.md) - Understand ownership boundaries, dependencies, and design choices before changing implementation.
- [Architecture and Design/Backend Architecture/Machine Learning Integration/BTC Model Variants.md](Architecture%20and%20Design/Backend%20Architecture/Machine%20Learning%20Integration/BTC%20Model%20Variants.md) - Understand ownership boundaries, dependencies, and design choices before changing implementation.
- [Architecture and Design/Backend Architecture/Machine Learning Integration/Beat-Transformer Model.md](Architecture%20and%20Design/Backend%20Architecture/Machine%20Learning%20Integration/Beat-Transformer%20Model.md) - Understand ownership boundaries, dependencies, and design choices before changing implementation.
- [Architecture and Design/Backend Architecture/Machine Learning Integration/Chord-CNN-LSTM Model.md](Architecture%20and%20Design/Backend%20Architecture/Machine%20Learning%20Integration/Chord-CNN-LSTM%20Model.md) - Understand ownership boundaries, dependencies, and design choices before changing implementation.
- [Architecture and Design/Backend Architecture/Machine Learning Integration/Machine Learning Integration.md](Architecture%20and%20Design/Backend%20Architecture/Machine%20Learning%20Integration/Machine%20Learning%20Integration.md) - Section map for machine learning integration, with links to deeper pages and source-of-truth boundaries.
- [Architecture and Design/Backend Architecture/Machine Learning Integration/Model Loading and Initialization.md](Architecture%20and%20Design/Backend%20Architecture/Machine%20Learning%20Integration/Model%20Loading%20and%20Initialization.md) - Understand ownership boundaries, dependencies, and design choices before changing implementation.
- [Architecture and Design/Backend Architecture/Service Layer Architecture/Audio Processing Services.md](Architecture%20and%20Design/Backend%20Architecture/Service%20Layer%20Architecture/Audio%20Processing%20Services.md) - Understand ownership boundaries, dependencies, and design choices before changing implementation.
- [Architecture and Design/Backend Architecture/Service Layer Architecture/Detector Services.md](Architecture%20and%20Design/Backend%20Architecture/Service%20Layer%20Architecture/Detector%20Services.md) - Understand ownership boundaries, dependencies, and design choices before changing implementation.
- [Architecture and Design/Backend Architecture/Service Layer Architecture/Lyrics Synchronization Services.md](Architecture%20and%20Design/Backend%20Architecture/Service%20Layer%20Architecture/Lyrics%20Synchronization%20Services.md) - Understand ownership boundaries, dependencies, and design choices before changing implementation.
- [Architecture and Design/Backend Architecture/Service Layer Architecture/Service Layer Architecture.md](Architecture%20and%20Design/Backend%20Architecture/Service%20Layer%20Architecture/Service%20Layer%20Architecture.md) - Section map for service layer architecture, with links to deeper pages and source-of-truth boundaries.
- [Architecture and Design/Backend Architecture/Service Layer Architecture/YouTube Integration Services.md](Architecture%20and%20Design/Backend%20Architecture/Service%20Layer%20Architecture/YouTube%20Integration%20Services.md) - Understand ownership boundaries, dependencies, and design choices before changing implementation.
- [Architecture and Design/Deployment Architecture.md](Architecture%20and%20Design/Deployment%20Architecture.md) - Understand ownership boundaries, dependencies, and design choices before changing implementation.
- [Architecture and Design/Frontend Architecture/App Router Configuration.md](Architecture%20and%20Design/Frontend%20Architecture/App%20Router%20Configuration.md) - Understand ownership boundaries, dependencies, and design choices before changing implementation.
- [Architecture and Design/Frontend Architecture/Component Architecture.md](Architecture%20and%20Design/Frontend%20Architecture/Component%20Architecture.md) - Understand ownership boundaries, dependencies, and design choices before changing implementation.
- [Architecture and Design/Frontend Architecture/Frontend Architecture.md](Architecture%20and%20Design/Frontend%20Architecture/Frontend%20Architecture.md) - Section map for frontend architecture, with links to deeper pages and source-of-truth boundaries.
- [Architecture and Design/Frontend Architecture/Performance Optimization.md](Architecture%20and%20Design/Frontend%20Architecture/Performance%20Optimization.md) - Understand ownership boundaries, dependencies, and design choices before changing implementation.
- [Architecture and Design/Frontend Architecture/State Management.md](Architecture%20and%20Design/Frontend%20Architecture/State%20Management.md) - Understand ownership boundaries, dependencies, and design choices before changing implementation.
- [Architecture and Design/Frontend Architecture/TypeScript Configuration.md](Architecture%20and%20Design/Frontend%20Architecture/TypeScript%20Configuration.md) - Understand ownership boundaries, dependencies, and design choices before changing implementation.
### Audio Processing and Analysis
- [Audio Processing and Analysis/Audio Pipeline.md](Audio%20Processing%20and%20Analysis/Audio%20Pipeline.md) - Understand the audio processing and analysis area: audio ingestion, extraction, timing, beat/chord processing, playback, and YouTube-oriented analysis flow.
- [Audio Processing and Analysis/Audio Playback System.md](Audio%20Processing%20and%20Analysis/Audio%20Playback%20System.md) - Change audio playback, chord playback, metronome, pitch shift, or timing behavior.
- [Audio Processing and Analysis/Audio Processing and Analysis.md](Audio%20Processing%20and%20Analysis/Audio%20Processing%20and%20Analysis.md) - Section map for audio processing and analysis, with links to deeper pages and source-of-truth boundaries.
- [Audio Processing and Analysis/Real-time Audio Analysis.md](Audio%20Processing%20and%20Analysis/Real-time%20Audio%20Analysis.md) - Understand the audio processing and analysis area: audio ingestion, extraction, timing, beat/chord processing, playback, and YouTube-oriented analysis flow.
- [Audio Processing and Analysis/YouTube Integration.md](Audio%20Processing%20and%20Analysis/YouTube%20Integration.md) - Understand the audio processing and analysis area: audio ingestion, extraction, timing, beat/chord processing, playback, and YouTube-oriented analysis flow.
### Backend Services
- [Backend Services/Backend Services.md](Backend%20Services/Backend%20Services.md) - Section map for backend services, with links to deeper pages and source-of-truth boundaries.
- [Backend Services/Blueprint Services/Audio Blueprint.md](Backend%20Services/Blueprint%20Services/Audio%20Blueprint.md) - Understand route ownership, validators, request handling, and service handoff for this backend blueprint.
- [Backend Services/Blueprint Services/Beats Blueprint.md](Backend%20Services/Blueprint%20Services/Beats%20Blueprint.md) - Understand route ownership, validators, request handling, and service handoff for this backend blueprint.
- [Backend Services/Blueprint Services/Blueprint Services.md](Backend%20Services/Blueprint%20Services/Blueprint%20Services.md) - Section map for blueprint services, with links to deeper pages and source-of-truth boundaries.
- [Backend Services/Blueprint Services/Chords Blueprint.md](Backend%20Services/Blueprint%20Services/Chords%20Blueprint.md) - Understand route ownership, validators, request handling, and service handoff for this backend blueprint.
- [Backend Services/Blueprint Services/Docs Blueprint.md](Backend%20Services/Blueprint%20Services/Docs%20Blueprint.md) - Understand route ownership, validators, request handling, and service handoff for this backend blueprint.
- [Backend Services/Blueprint Services/Health Blueprint.md](Backend%20Services/Blueprint%20Services/Health%20Blueprint.md) - Understand route ownership, validators, request handling, and service handoff for this backend blueprint.
- [Backend Services/Blueprint Services/Lyrics Blueprint.md](Backend%20Services/Blueprint%20Services/Lyrics%20Blueprint.md) - Understand route ownership, validators, request handling, and service handoff for this backend blueprint.
- [Backend Services/Blueprint Services/SongFormer Blueprint.md](Backend%20Services/Blueprint%20Services/SongFormer%20Blueprint.md) - Understand route ownership, validators, request handling, and service handoff for this backend blueprint.
- [Backend Services/Blueprint Services/YouTube Blueprint.md](Backend%20Services/Blueprint%20Services/YouTube%20Blueprint.md) - Understand route ownership, validators, request handling, and service handoff for this backend blueprint.
- [Backend Services/External Integrations.md](Backend%20Services/External%20Integrations.md) - Change service-layer orchestration, external calls, or cross-module behavior.
- [Backend Services/Flask Application Architecture.md](Backend%20Services/Flask%20Application%20Architecture.md) - Understand ownership boundaries, dependencies, and design choices before changing implementation.
- [Backend Services/Machine Learning Services/Audio Processing Services.md](Backend%20Services/Machine%20Learning%20Services/Audio%20Processing%20Services.md) - Change service-layer orchestration, external calls, or cross-module behavior.
- [Backend Services/Machine Learning Services/Detector Implementations.md](Backend%20Services/Machine%20Learning%20Services/Detector%20Implementations.md) - Change service-layer orchestration, external calls, or cross-module behavior.
- [Backend Services/Machine Learning Services/Machine Learning Services.md](Backend%20Services/Machine%20Learning%20Services/Machine%20Learning%20Services.md) - Section map for machine learning services, with links to deeper pages and source-of-truth boundaries.
- [Backend Services/Machine Learning Services/Model Management.md](Backend%20Services/Machine%20Learning%20Services/Model%20Management.md) - Change service-layer orchestration, external calls, or cross-module behavior.
- [Backend Services/Machine Learning Services/Performance Optimization.md](Backend%20Services/Machine%20Learning%20Services/Performance%20Optimization.md) - Change service-layer orchestration, external calls, or cross-module behavior.
### Database and Storage
- [Database and Storage/Data Models and Collections.md](Database%20and%20Storage/Data%20Models%20and%20Collections.md) - Work with model selection, loading, inference, training, or detector behavior.
- [Database and Storage/Database and Storage.md](Database%20and%20Storage/Database%20and%20Storage.md) - Section map for database and storage, with links to deeper pages and source-of-truth boundaries.
- [Database and Storage/Firebase Integration.md](Database%20and%20Storage/Firebase%20Integration.md) - Change cache keys, Firestore/storage behavior, or cache-backed feature flow.
- [Database and Storage/Storage Management.md](Database%20and%20Storage/Storage%20Management.md) - Debug cached audio, Firestore documents, Firebase storage, or temporary offload behavior.
### Deployment and Operations
- [Deployment and Operations/Deployment and Operations.md](Deployment%20and%20Operations/Deployment%20and%20Operations.md) - Section map for deployment and operations, with links to deeper pages and source-of-truth boundaries.
- [Deployment and Operations/Docker Configuration.md](Deployment%20and%20Operations/Docker%20Configuration.md) - Configure runtime environments, containers, ports, service URLs, or production operations.
- [Deployment and Operations/Operational Procedures.md](Deployment%20and%20Operations/Operational%20Procedures.md) - Configure runtime environments, containers, ports, service URLs, or production operations.
- [Deployment and Operations/Production Deployment.md](Deployment%20and%20Operations/Production%20Deployment.md) - Configure runtime environments, containers, ports, service URLs, or production operations.
### Development Guidelines
- [Development Guidelines](Development%20Guidelines.md) - Contributor workflow, debugging strategy, test commands, and validation expectations.
### Experimental Features
- [Experimental Features/Experimental Feature Management.md](Experimental%20Features/Experimental%20Feature%20Management.md) - Understand the experimental features area: optional and evolving capabilities such as SongFormer segmentation and Sheet Sage melody transcription.
- [Experimental Features/Experimental Features.md](Experimental%20Features/Experimental%20Features.md) - Section map for experimental features, with links to deeper pages and source-of-truth boundaries.
- [Experimental Features/Melody Transcription/API Integration.md](Experimental%20Features/Melody%20Transcription/API%20Integration.md) - Trace a request or response contract across the frontend BFF, Flask backend, or optional services.
- [Experimental Features/Melody Transcription/Deployment Configuration.md](Experimental%20Features/Melody%20Transcription/Deployment%20Configuration.md) - Configure runtime environments, containers, ports, service URLs, or production operations.
- [Experimental Features/Melody Transcription/Melody Transcription.md](Experimental%20Features/Melody%20Transcription/Melody%20Transcription.md) - Section map for melody transcription, with links to deeper pages and source-of-truth boundaries.
- [Experimental Features/Melody Transcription/Sheet Sage Algorithm.md](Experimental%20Features/Melody%20Transcription/Sheet%20Sage%20Algorithm.md) - Understand the experimental features area: optional and evolving capabilities such as SongFormer segmentation and Sheet Sage melody transcription.
- [Experimental Features/Song Segmentation/Job Management.md](Experimental%20Features/Song%20Segmentation/Job%20Management.md) - Understand the experimental features area: optional and evolving capabilities such as SongFormer segmentation and Sheet Sage melody transcription.
- [Experimental Features/Song Segmentation/Segmentation Algorithm.md](Experimental%20Features/Song%20Segmentation/Segmentation%20Algorithm.md) - Understand the experimental features area: optional and evolving capabilities such as SongFormer segmentation and Sheet Sage melody transcription.
- [Experimental Features/Song Segmentation/Song Segmentation.md](Experimental%20Features/Song%20Segmentation/Song%20Segmentation.md) - Section map for song segmentation, with links to deeper pages and source-of-truth boundaries.
- [Experimental Features/Song Segmentation/SongFormer Integration.md](Experimental%20Features/Song%20Segmentation/SongFormer%20Integration.md) - Understand the experimental features area: optional and evolving capabilities such as SongFormer segmentation and Sheet Sage melody transcription.
### Frontend Application
- [Frontend Application/API Integration and Service Layer/API Integration and Service Layer.md](Frontend%20Application/API%20Integration%20and%20Service%20Layer/API%20Integration%20and%20Service%20Layer.md) - Section map for API integration and service layer, with links to deeper pages and source-of-truth boundaries.
- [Frontend Application/API Integration and Service Layer/Audio Processing Service.md](Frontend%20Application/API%20Integration%20and%20Service%20Layer/Audio%20Processing%20Service.md) - Trace a request or response contract across the frontend BFF, Flask backend, or optional services.
- [Frontend Application/API Integration and Service Layer/Chord Analysis Service.md](Frontend%20Application/API%20Integration%20and%20Service%20Layer/Chord%20Analysis%20Service.md) - Trace a request or response contract across the frontend BFF, Flask backend, or optional services.
- [Frontend Application/API Integration and Service Layer/Chord Playback Service.md](Frontend%20Application/API%20Integration%20and%20Service%20Layer/Chord%20Playback%20Service.md) - Trace a request or response contract across the frontend BFF, Flask backend, or optional services.
- [Frontend Application/API Integration and Service Layer/Core API Service.md](Frontend%20Application/API%20Integration%20and%20Service%20Layer/Core%20API%20Service.md) - Trace a request or response contract across the frontend BFF, Flask backend, or optional services.
- [Frontend Application/API Integration and Service Layer/Firebase Service.md](Frontend%20Application/API%20Integration%20and%20Service%20Layer/Firebase%20Service.md) - Trace a request or response contract across the frontend BFF, Flask backend, or optional services.
- [Frontend Application/API Integration and Service Layer/Lyrics Service.md](Frontend%20Application/API%20Integration%20and%20Service%20Layer/Lyrics%20Service.md) - Trace a request or response contract across the frontend BFF, Flask backend, or optional services.
- [Frontend Application/API Integration and Service Layer/Parallel Pipeline Service.md](Frontend%20Application/API%20Integration%20and%20Service%20Layer/Parallel%20Pipeline%20Service.md) - Trace a request or response contract across the frontend BFF, Flask backend, or optional services.
- [Frontend Application/Component Library and UI System/Analysis Interface Components.md](Frontend%20Application/Component%20Library%20and%20UI%20System/Analysis%20Interface%20Components.md) - Modify React components or understand how a visible UI surface is assembled.
- [Frontend Application/Component Library and UI System/Chatbot Interface Component.md](Frontend%20Application/Component%20Library%20and%20UI%20System/Chatbot%20Interface%20Component.md) - Modify React components or understand how a visible UI surface is assembled.
- [Frontend Application/Component Library and UI System/Chord Analysis Components.md](Frontend%20Application/Component%20Library%20and%20UI%20System/Chord%20Analysis%20Components.md) - Modify React components or understand how a visible UI surface is assembled.
- [Frontend Application/Component Library and UI System/Chord Playback Components.md](Frontend%20Application/Component%20Library%20and%20UI%20System/Chord%20Playback%20Components.md) - Modify React components or understand how a visible UI surface is assembled.
- [Frontend Application/Component Library and UI System/Common Components.md](Frontend%20Application/Component%20Library%20and%20UI%20System/Common%20Components.md) - Modify React components or understand how a visible UI surface is assembled.
- [Frontend Application/Component Library and UI System/Component Library and UI System.md](Frontend%20Application/Component%20Library%20and%20UI%20System/Component%20Library%20and%20UI%20System.md) - Section map for component library and UI system, with links to deeper pages and source-of-truth boundaries.
- [Frontend Application/Component Library and UI System/Homepage and Landing Components.md](Frontend%20Application/Component%20Library%20and%20UI%20System/Homepage%20and%20Landing%20Components.md) - Modify React components or understand how a visible UI surface is assembled.
- [Frontend Application/Component Library and UI System/Layout and Utility Components.md](Frontend%20Application/Component%20Library%20and%20UI%20System/Layout%20and%20Utility%20Components.md) - Modify React components or understand how a visible UI surface is assembled.
- [Frontend Application/Component Library and UI System/Lyrics Display Components.md](Frontend%20Application/Component%20Library%20and%20UI%20System/Lyrics%20Display%20Components.md) - Modify React components or understand how a visible UI surface is assembled.
- [Frontend Application/Component Library and UI System/Piano Visualizer Components.md](Frontend%20Application/Component%20Library%20and%20UI%20System/Piano%20Visualizer%20Components.md) - Modify React components or understand how a visible UI surface is assembled.
- [Frontend Application/Component Library and UI System/Settings and Configuration Components.md](Frontend%20Application/Component%20Library%20and%20UI%20System/Settings%20and%20Configuration%20Components.md) - Modify React components or understand how a visible UI surface is assembled.
- [Frontend Application/Frontend Application.md](Frontend%20Application/Frontend%20Application.md) - Section map for frontend application, with links to deeper pages and source-of-truth boundaries.
- [Frontend Application/Next.js Application Architecture.md](Frontend%20Application/Next.js%20Application%20Architecture.md) - Understand ownership boundaries, dependencies, and design choices before changing implementation.
- [Frontend Application/State Management and Data Flow/Context Providers and React Hooks.md](Frontend%20Application/State%20Management%20and%20Data%20Flow/Context%20Providers%20and%20React%20Hooks.md) - Change state ownership, derived data, or synchronization behavior in the analysis experience.
- [Frontend Application/State Management and Data Flow/Data Flow and State Synchronization.md](Frontend%20Application/State%20Management%20and%20Data%20Flow/Data%20Flow%20and%20State%20Synchronization.md) - Change state ownership, derived data, or synchronization behavior in the analysis experience.
- [Frontend Application/State Management and Data Flow/Global State Stores.md](Frontend%20Application/State%20Management%20and%20Data%20Flow/Global%20State%20Stores.md) - Change state ownership, derived data, or synchronization behavior in the analysis experience.
- [Frontend Application/State Management and Data Flow/State Management and Data Flow.md](Frontend%20Application/State%20Management%20and%20Data%20Flow/State%20Management%20and%20Data%20Flow.md) - Section map for state management and data flow, with links to deeper pages and source-of-truth boundaries.
### Lyrics and Text Processing
- [Lyrics and Text Processing/Chatbot Integration.md](Lyrics%20and%20Text%20Processing/Chatbot%20Integration.md) - Debug lyric lookup, transcription, synchronization, translation, or chatbot context.
- [Lyrics and Text Processing/Lyrics Services.md](Lyrics%20and%20Text%20Processing/Lyrics%20Services.md) - Change service-layer orchestration, external calls, or cross-module behavior.
- [Lyrics and Text Processing/Lyrics and Text Processing.md](Lyrics%20and%20Text%20Processing/Lyrics%20and%20Text%20Processing.md) - Section map for lyrics and text processing, with links to deeper pages and source-of-truth boundaries.
- [Lyrics and Text Processing/Text Processing Pipeline.md](Lyrics%20and%20Text%20Processing/Text%20Processing%20Pipeline.md) - Debug lyric lookup, transcription, synchronization, translation, or chatbot context.
### Machine Learning Models
- [Machine Learning Models/Adding New Models.md](Machine%20Learning%20Models/Adding%20New%20Models.md) - Work with model selection, loading, inference, training, or detector behavior.
- [Machine Learning Models/Beat Detection Models/Audio Preprocessing Pipeline.md](Machine%20Learning%20Models/Beat%20Detection%20Models/Audio%20Preprocessing%20Pipeline.md) - Work with model selection, loading, inference, training, or detector behavior.
- [Machine Learning Models/Beat Detection Models/Beat Detection Models.md](Machine%20Learning%20Models/Beat%20Detection%20Models/Beat%20Detection%20Models.md) - Section map for beat detection models, with links to deeper pages and source-of-truth boundaries.
- [Machine Learning Models/Beat Detection Models/Beat-Transformer Architecture.md](Machine%20Learning%20Models/Beat%20Detection%20Models/Beat-Transformer%20Architecture.md) - Understand ownership boundaries, dependencies, and design choices before changing implementation.
- [Machine Learning Models/Beat Detection Models/Beat-Transformer Integration.md](Machine%20Learning%20Models/Beat%20Detection%20Models/Beat-Transformer%20Integration.md) - Work with model selection, loading, inference, training, or detector behavior.
- [Machine Learning Models/Beat Detection Models/Training and Evaluation.md](Machine%20Learning%20Models/Beat%20Detection%20Models/Training%20and%20Evaluation.md) - Work with model selection, loading, inference, training, or detector behavior.
- [Machine Learning Models/Chord Recognition Models/BTC Model Training and Distillation.md](Machine%20Learning%20Models/Chord%20Recognition%20Models/BTC%20Model%20Training%20and%20Distillation.md) - Work with model selection, loading, inference, training, or detector behavior.
- [Machine Learning Models/Chord Recognition Models/Chord Recognition Models.md](Machine%20Learning%20Models/Chord%20Recognition%20Models/Chord%20Recognition%20Models.md) - Section map for chord recognition models, with links to deeper pages and source-of-truth boundaries.
- [Machine Learning Models/Chord Recognition Models/Chord-CNN-LSTM Architecture.md](Machine%20Learning%20Models/Chord%20Recognition%20Models/Chord-CNN-LSTM%20Architecture.md) - Understand ownership boundaries, dependencies, and design choices before changing implementation.
- [Machine Learning Models/Chord Recognition Models/Model Comparison and Evaluation.md](Machine%20Learning%20Models/Chord%20Recognition%20Models/Model%20Comparison%20and%20Evaluation.md) - Work with model selection, loading, inference, training, or detector behavior.
- [Machine Learning Models/Machine Learning Models.md](Machine%20Learning%20Models/Machine%20Learning%20Models.md) - Section map for machine learning models, with links to deeper pages and source-of-truth boundaries.
- [Machine Learning Models/Model Management.md](Machine%20Learning%20Models/Model%20Management.md) - Work with model selection, loading, inference, training, or detector behavior.
- [Machine Learning Models/Model Training and Evaluation.md](Machine%20Learning%20Models/Model%20Training%20and%20Evaluation.md) - Work with model selection, loading, inference, training, or detector behavior.
### Project Overview
- [Project Overview/Architecture Overview.md](Project%20Overview/Architecture%20Overview.md) - Understand ownership boundaries, dependencies, and design choices before changing implementation.
- [Project Overview/Feature Showcase.md](Project%20Overview/Feature%20Showcase.md) - Understand the project overview area: product purpose, feature tour, technology stack, architecture summary, and contributor quick start.
- [Project Overview/Getting Started.md](Project%20Overview/Getting%20Started.md) - Understand the project overview area: product purpose, feature tour, technology stack, architecture summary, and contributor quick start.
- [Project Overview/Project Overview.md](Project%20Overview/Project%20Overview.md) - Section map for project overview, with links to deeper pages and source-of-truth boundaries.
- [Project Overview/Technology Stack.md](Project%20Overview/Technology%20Stack.md) - Understand the project overview area: product purpose, feature tour, technology stack, architecture summary, and contributor quick start.
### Security and Privacy
- [Security and Privacy](Security%20and%20Privacy.md) - API keys, App Check, Firebase access, CORS, rate limits, and privacy boundaries.
### Troubleshooting and FAQ
- [Troubleshooting and FAQ](Troubleshooting%20and%20FAQ.md) - Common failure modes, cache confusion, service availability, and debugging order.
### Visualization and User Interface
- [Visualization and User Interface/Chord Analysis Interface.md](Visualization%20and%20User%20Interface/Chord%20Analysis%20Interface.md) - Understand the visualization and user interface area: analysis UI, chord grid, playback controls, guitar diagrams, piano visualizer, and sheet music surfaces.
- [Visualization and User Interface/Chord Playback Controls.md](Visualization%20and%20User%20Interface/Chord%20Playback%20Controls.md) - Change audio playback, chord playback, metronome, pitch shift, or timing behavior.
- [Visualization and User Interface/Piano Visualizer.md](Visualization%20and%20User%20Interface/Piano%20Visualizer.md) - Understand the visualization and user interface area: analysis UI, chord grid, playback controls, guitar diagrams, piano visualizer, and sheet music surfaces.
- [Visualization and User Interface/Sheet Music Display.md](Visualization%20and%20User%20Interface/Sheet%20Music%20Display.md) - Understand the visualization and user interface area: analysis UI, chord grid, playback controls, guitar diagrams, piano visualizer, and sheet music surfaces.
- [Visualization and User Interface/Visualization and User Interface.md](Visualization%20and%20User%20Interface/Visualization%20and%20User%20Interface.md) - Section map for visualization and user interface, with links to deeper pages and source-of-truth boundaries.
