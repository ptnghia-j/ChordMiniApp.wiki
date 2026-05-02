# External Integrations

<!-- WIKI-CONTEXT:START -->
## Wiki context
**Page role:** This is a topic guide for changing service-layer orchestration, external calls, or cross-module behavior.

**Use this page when:** Use it when you need to change service-layer orchestration, external calls, or cross-module behavior.

**Keep in sync with:** `python_backend/app_factory.py`, `python_backend/blueprints/`, `python_backend/services/`, `docs/api/flask-backend.md`.
**Boundary note:** Use this section for Python runtime behavior. Architecture and Design keeps the cross-system picture; API Reference keeps route contracts.

**Related pages:** [Wiki Home](../Getting%20Started.md), [Backend Services home](Backend%20Services.md), [Backend Services](Backend%20Services.md), [Flask Application Architecture](Flask%20Application%20Architecture.md), [API Reference](../API%20Reference/API%20Reference.md), [Troubleshooting](../Troubleshooting%20and%20FAQ.md).
<!-- WIKI-CONTEXT:END -->

ChordMiniApp depends on several external services. Understanding which feature uses which provider is essential for debugging and onboarding.

## Firebase

Used for:

- Firestore-backed caches
- segmentation job persistence
- lyrics / translation / key-detection caching
- audio storage / reuse paths

Relevant frontend areas:

- `src/services/firebase/*`
- `src/config/firebase.ts`

## Gemini

Used for:

- chatbot responses
- lyric translation
- key detection / enharmonic correction / Roman numeral analysis

Relevant routes:

- `src/app/api/chatbot/route.ts`
- `src/app/api/translate-lyrics/route.ts`
- `src/app/api/translate-lyrics-cached/route.ts`
- `src/app/api/detect-key/route.ts`

## Music.AI

Used for:

- fresh lyrics transcription / alignment

Relevant route:

- `src/app/api/transcribe-lyrics/route.ts`

Important note: this route is cache-first, so Music.AI is not called every time.

## SongFormer

Used for:

- song structure segmentation

Relevant areas:

- `src/app/api/segmentation/route.ts`
- `src/app/api/segmentation/jobs/*`
- `python_backend/blueprints/songformer/routes.py`
- `python_backend/services/audio/songformer_service.py`

SongFormer support may depend on a separate runtime path / deployment in addition to the main app.

## Genius and LRCLib

Used for:

- lyrics-source retrieval and orchestration on the Flask side

Relevant areas:

- `python_backend/services/lyrics/genius_service.py`
- `python_backend/services/lyrics/lrclib_service.py`
- `python_backend/services/lyrics/orchestrator.py`

## YouTube search / extraction providers

Used for:

- homepage search
- video metadata retrieval
- audio extraction support

Important note: the code intentionally uses different strategies in development vs production.

## Integration-specific contributor advice

- Missing keys usually produce degraded behavior rather than a complete app crash.
- Always check whether a cache hit masked the fact that an integration is unavailable.
- If a feature fails only in one environment, verify provider-selection logic before assuming the model/service itself is broken.
