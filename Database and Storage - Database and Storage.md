# Database and Storage

<!-- WIKI-CONTEXT:START -->
## Wiki context
**Page role:** This is a section landing for Database and Storage. It maps the child pages and clarifies source-of-truth boundaries.

**Use this page when:** Use it first when entering this folder. It tells you which child page to read next and how this section avoids overlap with nearby sections.

**Keep in sync with:** `src/services/firebase/`, `src/config/firebase.ts`, `Firebase/`, `docs/database/`.

**Related pages:** [Wiki Home](../Getting%20Started.md), [Data Models and Collections](Data%20Models%20and%20Collections.md), [Firebase Integration](Firebase%20Integration.md), [Storage Management](Storage%20Management.md), [API Reference](../API%20Reference/API%20Reference.md), [Troubleshooting](../Troubleshooting%20and%20FAQ.md).
<!-- WIKI-CONTEXT:END -->

<!-- SECTION-GUIDE:START -->
## Section guide
This page is the map for the **Database and Storage** section. Start here when you are not sure which deeper page owns the detail you need.

### Pages in this section
| Page | Use it for |
| --- | --- |
| [Data Models and Collections](Data%20Models%20and%20Collections.md) | Work with model selection, loading, inference, training, or detector behavior |
| [Firebase Integration](Firebase%20Integration.md) | Change cache keys, Firestore/storage behavior, or cache-backed feature flow |
| [Storage Management](Storage%20Management.md) | Debug cached audio, Firestore documents, Firebase storage, or temporary offload behavior |

### Reading paths
- New contributor: start with this section guide, then read the highest-level overview page before opening implementation-specific pages.
- Feature work: find the page that names the feature or subsystem, then follow its source references into `src/`, `python_backend/`, `SongFormer/`, or `sheetsage/`.
- Debugging: pair the topic page with [Troubleshooting](../Troubleshooting%20and%20FAQ.md) and the relevant API or service page.

### Scope boundary
Keep this section focused on its named responsibility and link to nearby sections rather than duplicating their details.

### Source-of-truth anchors
Keep this section aligned with `src/services/firebase/`, `src/config/firebase.ts`, `Firebase/`, `docs/database/`.
<!-- SECTION-GUIDE:END -->

Firebase is a core part of the current application behavior. It is used for more than “optional persistence”; several user flows become much faster or more resilient when cache data is available.

## What is cached today

### 1. Analysis / transcription cache

File: `src/services/firebase/firestoreService.ts`

- Collection: `transcriptions`
- Document ID pattern: `${videoId}_${beatModel}_${chordModel}`

This cache stores analysis-related data such as:

- beats / downbeats
- chords / synchronized chords
- beat + chord model identifiers
- title / channel / thumbnail metadata
- key signature
- chord corrections
- Roman numeral analysis

This is the primary cache the analysis page checks after audio is ready.

### 2. Lyrics cache

File: `src/app/api/transcribe-lyrics/route.ts`

- Collection: `lyrics`
- Document ID: `videoId`

The lyrics route is explicitly cache-first:

1. check Firestore for `lyrics/{videoId}`
2. if present, return cached data
3. otherwise call Music.AI and write the result back

### 3. Key detection cache

File: `src/app/api/detect-key/route.ts`

- Collection: `keyDetections`
- Document ID: hash of chord progression + request flags

This cache stores:

- detected key
- modulation data
- enharmonic correction output
- sequence corrections
- Roman numeral analysis

### 4. Translation cache

Files: translation route handlers and Firebase config

The app includes cached translation support for lyric translation responses. Translation storage is part of the Firebase-backed persistence model and should be assumed to exist when reading translation features.

### 5. Segmentation jobs

Files: segmentation job routes and Firebase config / services

Async segmentation is persisted through a dedicated Firestore-backed job store so the UI can poll for completion.

### 6. Audio storage

Audio extraction also uses Firebase Storage-backed reuse paths in the current app flow. The analysis page checks for cached audio before attempting fresh extraction.

## Current Firestore behavior in the frontend

The frontend is intentionally tolerant of Firebase failures.

Examples already in code:

- cache checks wrapped in connection checks
- graceful fallback when Firestore is unavailable
- session-level disabling after repeated network/CORS failures in some paths

This means a missing cache hit is not always the same thing as “there is no cache data”; it can also mean Firebase access failed.

## Why this matters to contributors

### Cache keys affect user-visible behavior

The analysis cache is keyed by `videoId + beatModel + chordModel`. If you change model identifiers or how the page chooses them, you will change cache-hit behavior.

### Firebase is part of the orchestration path

The analysis page does not just persist data after the fact. It uses Firebase during the live page flow to decide:

- whether extraction can be skipped,
- whether analysis can be skipped,
- whether lyrics should auto-load,
- whether corrections / Roman numerals can be restored.

## Common collections to know

- `transcriptions`
- `lyrics`
- `keyDetections`
- translation cache collection(s)
- segmentation job collection(s)

## Failure modes to expect

- **CORS / network failures:** cache paths silently degrade
- **Missing Firebase config:** app still runs, but cache-backed features do less
- **Document-shape drift:** old cache records may not match the newest expected fields
- **Oversized documents:** especially relevant to long lyric payloads or expanded analysis data

## Recommended debugging order for cache-related issues

1. Check whether Firebase initialized successfully.
2. Confirm the expected cache key / document ID.
3. Verify whether the page is using `checkCacheOnly` or full processing mode.
4. Check for model-name mismatches that force cache misses.
5. Inspect whether the UI swallowed a cache-access failure and fell back silently.
