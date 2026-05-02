# Machine Learning Models

<!-- WIKI-CONTEXT:START -->
## Wiki context
**Page role:** This is a section landing for Machine Learning Models. It maps the child pages and clarifies source-of-truth boundaries.

**Use this page when:** Use it first when entering this folder. It tells you which child page to read next and how this section avoids overlap with nearby sections.

**Keep in sync with:** `python_backend/models/`, `python_backend/services/detectors/`, `docs/models/ml-models-and-persistence.md`.
**Boundary note:** Use this section for model families and training/evaluation context. Audio Processing pages explain how model output becomes product behavior.

**Related pages:** [Wiki Home](../Getting%20Started.md), [Adding New Models](Adding%20New%20Models.md), [Model Management](Model%20Management.md), [Model Training and Evaluation](Model%20Training%20and%20Evaluation.md), [API Reference](../API%20Reference/API%20Reference.md), [Troubleshooting](../Troubleshooting%20and%20FAQ.md).
<!-- WIKI-CONTEXT:END -->

<!-- SECTION-GUIDE:START -->
## Section guide
This page is the map for the **Machine Learning Models** section. Start here when you are not sure which deeper page owns the detail you need.

### Pages in this section
| Page | Use it for |
| --- | --- |
| [Adding New Models](Adding%20New%20Models.md) | Work with model selection, loading, inference, training, or detector behavior |
| [Beat Detection Models/Audio Preprocessing Pipeline](Beat%20Detection%20Models/Audio%20Preprocessing%20Pipeline.md) | Work with model selection, loading, inference, training, or detector behavior |
| [Beat Detection Models/Beat Detection Models](Beat%20Detection%20Models/Beat%20Detection%20Models.md) | Section map for beat detection models, with links to deeper pages and source-of-truth boundaries |
| [Beat Detection Models/Beat-Transformer Architecture](Beat%20Detection%20Models/Beat-Transformer%20Architecture.md) | Understand ownership boundaries, dependencies, and design choices before changing implementation |
| [Beat Detection Models/Beat-Transformer Integration](Beat%20Detection%20Models/Beat-Transformer%20Integration.md) | Work with model selection, loading, inference, training, or detector behavior |
| [Beat Detection Models/Training and Evaluation](Beat%20Detection%20Models/Training%20and%20Evaluation.md) | Work with model selection, loading, inference, training, or detector behavior |
| [Chord Recognition Models/BTC Model Training and Distillation](Chord%20Recognition%20Models/BTC%20Model%20Training%20and%20Distillation.md) | Work with model selection, loading, inference, training, or detector behavior |
| [Chord Recognition Models/Chord Recognition Models](Chord%20Recognition%20Models/Chord%20Recognition%20Models.md) | Section map for chord recognition models, with links to deeper pages and source-of-truth boundaries |
| [Chord Recognition Models/Chord-CNN-LSTM Architecture](Chord%20Recognition%20Models/Chord-CNN-LSTM%20Architecture.md) | Understand ownership boundaries, dependencies, and design choices before changing implementation |
| [Chord Recognition Models/Model Comparison and Evaluation](Chord%20Recognition%20Models/Model%20Comparison%20and%20Evaluation.md) | Work with model selection, loading, inference, training, or detector behavior |
| [Model Management](Model%20Management.md) | Work with model selection, loading, inference, training, or detector behavior |
| [Model Training and Evaluation](Model%20Training%20and%20Evaluation.md) | Work with model selection, loading, inference, training, or detector behavior |

### Reading paths
- New contributor: start with this section guide, then read the highest-level overview page before opening implementation-specific pages.
- Feature work: find the page that names the feature or subsystem, then follow its source references into `src/`, `python_backend/`, `SongFormer/`, or `sheetsage/`.
- Debugging: pair the topic page with [Troubleshooting](../Troubleshooting%20and%20FAQ.md) and the relevant API or service page.

### Scope boundary
Use this section for model families and training/evaluation context. Audio Processing pages explain how model output becomes product behavior.

### Source-of-truth anchors
Keep this section aligned with `python_backend/models/`, `python_backend/services/detectors/`, `docs/models/ml-models-and-persistence.md`.
<!-- SECTION-GUIDE:END -->

ChordMiniApp combines several different analysis systems rather than relying on one single model stack.

## Core analysis areas

### Beat detection

Beat detection is handled through the backend audio services and related Flask routes.

Relevant areas:

- `python_backend/services/audio/beat_detection_service.py`
- `python_backend/services/audio/time_signature.py`
- `python_backend/blueprints/beats/routes.py`

The beat pipeline is responsible for:

- beats
- downbeats
- time signature support
- beat-position metadata used by the frontend grid and playback layers

### Chord recognition

Chord recognition is handled through backend services and corresponding Next.js / Flask routes.

Relevant areas:

- `python_backend/services/audio/chord_recognition_service.py`
- `python_backend/blueprints/chords/routes.py`
- `src/services/chord-analysis/*`

Frontend code later derives chord-grid structures and synchronized views from this raw output.

### Timing synchronization / chord alignment

After raw beat and chord outputs exist, the app uses synchronization and grid-preparation logic to align chords with beats and render UI-friendly structures.

Relevant areas include:

- `src/app/api/synchronize-chords/route.ts`
- `src/services/chord-analysis/chordGridCalculationService`
- timing/alignment utilities under `src/services/audio` and `src/utils`

### Key detection and Roman numerals

Key detection is currently a Gemini-backed analysis path served by:

- `src/app/api/detect-key/route.ts`
- `src/services/audio/keyDetectionService.ts`

This path can produce:

- primary key
- modulation info
- enharmonic chord corrections
- sequence-level correction metadata
- Roman numeral analysis

Results are cached in Firestore and then written back into the main transcription cache when appropriate.

### Lyrics transcription

Fresh lyrics transcription currently depends on **Music.AI**, not the Flask lyrics blueprint.

Relevant areas:

- `src/app/api/transcribe-lyrics/route.ts`
- `src/services/lyrics/musicAiService.ts`

The route is cache-first and stores results in Firestore.

### Lyrics-source retrieval

The Python backend still owns lyrics-source retrieval/orchestration logic for services like Genius and LRCLib.

Relevant areas:

- `python_backend/services/lyrics/orchestrator.py`
- `python_backend/services/lyrics/genius_service.py`
- `python_backend/services/lyrics/lrclib_service.py`
- `python_backend/blueprints/lyrics/routes.py`

### Song segmentation

Song segmentation is currently a SongFormer-backed workflow.

Relevant areas:

- `src/app/api/segmentation/route.ts`
- `src/services/lyrics/songSegmentationService.ts`
- `python_backend/blueprints/songformer/routes.py`
- `python_backend/services/audio/songformer_service.py`

The Next.js route is responsible for validation and normalization. The SongFormer backend is responsible for the actual segmentation inference.

## How these pieces combine in the UI

The analysis page assembles a `SongContext` that can include:

- beats
- downbeats
- time signature
- chords / synchronized chords
- lyrics / translated lyrics
- audio URL

That context feeds:

- playback helpers,
- chatbot requests,
- segmentation requests,
- Roman numeral display,
- chord grid rendering.

## Important implementation nuances

- Beat/chord recognition is mostly backend-owned.
- Key detection is currently server-side Gemini inference behind a Next.js route.
- Lyrics transcription is separate from backend lyric-source retrieval.
- Segmentation depends on a SongFormer runtime that may be local or remote depending on environment.

## When making changes

If you are modifying analysis behavior, confirm which layer actually owns it:

- **backend ML service**,
- **Next.js route**,
- **frontend orchestration hook/page**, or
- **cache / normalization layer**.

Many bugs in this area come from editing the right concept in the wrong layer.
