# Troubleshooting and FAQ

<!-- WIKI-CONTEXT:START -->
## Wiki context
**Page role:** This is the first-stop troubleshooting guide for common runtime, cache, service, and environment failures.

**Use this page when:** Start here before adding instrumentation or changing code. It helps separate cache hits, service availability, external keys, and frontend/backend ownership.

**Keep in sync with:** `README.md`, `docs/wiki-planning/Troubleshooting-and-FAQ.md`, `docs/development/local-development-and-debugging.md`, and the current route/service inventory.

**Related pages:** [Wiki Home](Getting%20Started.md), [Development Guidelines](Development%20Guidelines.md), [API Reference](API%20Reference/API%20Reference.md), [Deployment and Operations](Deployment%20and%20Operations/Deployment%20and%20Operations.md), [Security and Privacy](Security%20and%20Privacy.md).
<!-- WIKI-CONTEXT:END -->

## Why does the analysis page sometimes load instantly and sometimes take much longer?

Because the page is heavily cache-aware.

Depending on available data, it may reuse:

- cached audio
- cached analysis/transcription
- cached lyrics
- cached key detection
- cached translations

## Why does segmentation stay disabled?

Common reasons:

- no beat data yet
- no remotely accessible audio URL
- SongFormer backend unavailable
- segmentation request validation failed in `/api/segmentation`

## Why are lyrics missing even though audio analysis worked?

Lyrics and audio analysis are separate flows.

Possible causes:

- no cached lyrics exist
- no Music.AI key was available for fresh transcription
- lyrics route failed but the analysis route succeeded

## Why does key detection fail while chords are visible?

Because key detection is a separate Gemini-backed route.

Check:

- `GEMINI_API_KEY`
- BYOK flow if applicable
- Firestore access for key-detection cache writes/reads

## Why do Firebase problems sometimes look like “nothing happened”?

The app often degrades gracefully when cache access fails. A no-op or silent fallback can still be a Firebase problem.

## Why do some scripts reference `tests/...` while the repo uses `__tests__/...`?

Some historical docs/snippets may still show `tests/...`, but active scripts are aligned with `__tests__/...`.
Use `npm run test:unit`, `npm run test:integration`, and `npm run test:e2e` for current workflows.

## Why does local behavior differ from production?

Because some integrations are environment-aware, especially:

- YouTube search strategy
- SongFormer endpoint selection
- debug-route availability

## What is the single best file to read first for feature work?

Usually:

- `src/app/analyze/[videoId]/page.tsx`

Even when the bug eventually lives elsewhere, this file usually shows how the feature is orchestrated.
