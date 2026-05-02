# Development Guidelines

<!-- WIKI-CONTEXT:START -->
## Wiki context
**Page role:** This is the contributor guide for everyday development, debugging, and validation.

**Use this page when:** Start here before changing code, tracing a cross-layer bug, or deciding which test/build command should prove a change.

**Keep in sync with:** `CONTRIBUTING.md`, `package.json`, `__tests__/`, and `docs/development/`.

**Related pages:** [Wiki Home](Getting%20Started.md), [Project Overview](Project%20Overview/Project%20Overview.md), [API Reference](API%20Reference/API%20Reference.md), [Security and Privacy](Security%20and%20Privacy.md), [Troubleshooting and FAQ](Troubleshooting%20and%20FAQ.md).
<!-- WIKI-CONTEXT:END -->

This page collects contributor expectations, practical debugging flow, and testing guidance for the current ChordMiniApp codebase.

## Contributing Guide

This guide is for engineers making changes inside the current ChordMiniApp codebase.

## Before you start coding

1. Identify whether the feature lives mainly in:
   - the analysis page,
   - a Next.js API route,
   - the Flask backend,
   - Firebase cache/services,
   - or a third-party integration.
2. Check whether the behavior is cache-hit or cache-miss dependent.
3. Confirm whether the feature requires Gemini, Music.AI, SongFormer, or Firebase access.

## Best entry points by task type

### UI / page work

- `src/app/analyze/[videoId]/page.tsx`
- `src/components/analysis/*`
- `src/components/chord-analysis/*`
- `src/components/lyrics/*`

### Frontend orchestration / state

- `src/hooks/*`
- `src/stores/*`
- `src/services/*`

### API layer changes

- `src/app/api/*`

### Python backend changes

- `python_backend/app_factory.py`
- `python_backend/blueprints/*`
- `python_backend/services/*`

## Working style recommendations

- Prefer tracing the full request path before editing.
- Be careful around the analysis page; it coordinates many features and can have hidden dependencies.
- Treat Firebase-backed data shapes as part of the public contract of the app.
- When changing model identifiers or cache keys, assume you are changing behavior, not just naming.

## Validation expectations

For frontend / Next.js changes, contributors should finish with:

```bash
npm run build
```

Also run the smallest relevant test command first (`npm test`, a targeted Jest run, or `npm run test:e2e` depending on the change).

## Common contributor mistakes

- editing UI state without checking the corresponding Zustand store
- changing an API route but not the frontend service wrapper that calls it
- assuming lyrics are always freshly transcribed instead of cached
- assuming segmentation is a Gemini workflow instead of a SongFormer workflow
- assuming Flask owns every lyric-related feature when Music.AI/Gemini routes live in Next.js

## Good pull request hygiene

- explain whether the change affects cache-hit, cache-miss, or both paths
- note any env vars or external services needed to exercise the change
- include screenshots for UI changes
- include route examples or payload examples for API changes
- mention whether `npm run build` and relevant tests passed

## Development and Debugging

This page focuses on practical debugging in the current repository.

## Where to debug first

### Frontend page bugs

Start with:

- `src/app/analyze/[videoId]/page.tsx`
- the hook used by the affected feature
- the relevant Zustand store

### API bugs

Start with:

- the `src/app/api/.../route.ts` handler
- the matching frontend service client in `src/services`
- then the Flask route/service if the Next.js handler proxies downstream

### Backend bugs

Start with:

- `python_backend/blueprints/.../routes.py`
- the corresponding service in `python_backend/services/...`

## High-value debug questions

When a workflow fails, ask:

1. Did the request ever leave the browser?
2. Did it stop in the Next.js route handler?
3. Did the Flask backend receive the request?
4. Was a Firebase cache hit expected but unavailable?
5. Was an external service key missing?

## Logging and diagnostics already present

The codebase already contains substantial logging, especially around:

- key detection cache behavior
- segmentation requests
- audio extraction
- cache checks
- provider selection and fallbacks

Use those logs before adding new instrumentation.

## Debug-only backend routes

The Flask app registers a `debug` blueprint only outside production. If you are depending on a debug endpoint locally but cannot find it in production, that is intentional.

## Common sources of confusion

### Cache vs live processing

A surprising number of “bugs” are actually cache-path misunderstandings. Verify whether you are looking at:

- cached audio
- cached analysis/transcription
- cached lyrics
- cached key detection
- cached translations

### Local vs production provider differences

YouTube search and SongFormer access can vary by environment. Local and production do not always route through the same provider path.

### Missing remote audio URL for segmentation

SongFormer segmentation expects a remotely accessible audio URL in the current app flow. Local blob/object URLs are not enough for the backend segmentation path.

## Suggested debug sequence for analysis-page issues

1. Reproduce from a clean page load.
2. Confirm whether Firebase is initialized.
3. Inspect cache checks.
4. Inspect the Next.js route response.
5. Inspect the Flask/backend response if applicable.
6. Confirm UI state updates reached the expected store/page state.

## Final sanity checks after a fix

- rerun the smallest relevant test
- manually smoke test the affected page flow
- run `npm run build` for frontend / Next.js changes

## Testing Strategy

This repository has both unit/integration-style tests and Playwright-based end-to-end coverage.

## Current test locations

- `__tests__/unit`
- `__tests__/integration`
- `__tests__/e2e`
- `__tests__/playwright.config.ts`

## Primary commands to use

From the repository root, the safest commands today are:

```bash
npm test
npm run test:coverage
npm run test:e2e
npm run lint
npm run build
```

For Next.js work, `npm run build` is the best final confidence check because it catches syntax and type/build regressions that a narrow unit test may miss.

## Script coverage

The helper scripts in `package.json` are aligned with the `__tests__/...` layout:

- `test:unit` runs `__tests__/unit`
- `test:integration` runs `__tests__/integration`
- `test:e2e:ui` uses `__tests__/playwright.config.ts`

## What to test for common change types

### Frontend UI changes

- relevant Jest tests if they exist
- any affected Playwright flows if the change is page-level
- always `npm run build` before considering the change done

### API route changes

- route-specific unit/integration tests where available
- manual smoke test through the page or direct request
- `npm run build` to ensure server-route compilation still succeeds

### Analysis workflow changes

Because these workflows are cross-layer, aim to validate:

1. cache-hit path
2. cache-miss path
3. degraded third-party / backend path if practical

### Python backend changes

Backend-specific test coverage is less centralized than the frontend test harness. For Flask/backend work, do targeted manual validation against the affected route/service in addition to any available automated tests.

## Practical testing priorities

1. **Targeted fastest test first**
2. **Feature smoke test second**
3. **`npm run build` last for frontend / Next.js changes**

That sequence gives the best signal without burning unnecessary time.

## Suggested future cleanup

The current wiki should document reality, not aspirational structure. Keep test inventory notes updated as suites are added under `__tests__/...`.
