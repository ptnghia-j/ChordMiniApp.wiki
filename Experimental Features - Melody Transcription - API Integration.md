# API Integration

<!-- WIKI-CONTEXT:START -->
## Wiki context
**Page role:** This is a topic guide for tracing a request or response contract across the frontend BFF, Flask backend, or optional services.

**Use this page when:** Use it when you need to trace a request or response contract across the frontend BFF, Flask backend, or optional services.

**Keep in sync with:** `SongFormer/`, `sheetsage/`, `src/app/api/segmentation/`, `src/app/api/transcribe-sheetsage/route.ts`, `src/services/sheetsage/`.

**Related pages:** [Wiki Home](../../Getting%20Started.md), [Melody Transcription home](Melody%20Transcription.md), [Deployment Configuration](Deployment%20Configuration.md), [Melody Transcription](Melody%20Transcription.md), [Sheet Sage Algorithm](Sheet%20Sage%20Algorithm.md), [API Reference](../../API%20Reference/API%20Reference.md), [Troubleshooting](../../Troubleshooting%20and%20FAQ.md).
<!-- WIKI-CONTEXT:END -->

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

## Introduction
This document explains the Sheet Sage API integration within ChordMiniApp. It covers the SheetsageTranscriptionClient service, the POST /api/transcribe-sheetsage endpoint with prioritized Firebase Storage URL support plus multipart/form-data support for local/file uploads, the SheetSageCacheClient for caching and retrieval, and the frontend availability hook. It also documents the request/response format, including the noteEvents array structure, cache normalization, and the end-to-end workflow from audio sourcing to transcription completion. Practical examples, error handling, rate limiting, timeouts, and performance optimization strategies for large audio files are included.

## Project Structure
The Sheet Sage integration spans three layers:
- Frontend client services: transcription and caching clients
- Next.js API route: request proxy and response forwarding
- Backend Sheet Sage service: inference engine and health checks

```mermaid
graph TB
subgraph "Frontend"
FE_Client["SheetSageTranscriptionClient<br/>resolveSheetSageAudioFile()<br/>requestSheetSageTranscription()"]
FE_Cache["SheetSageCacheClient<br/>getCachedSheetSageMelody()"]
FE_Hook["useSheetSageBackendAvailability()<br/>availability polling"]
FE_Store["analysisStore<br/>SheetSage state actions"]
end
subgraph "Next.js API"
API_Route["/api/transcribe-sheetsage<br/>route.ts"]
end
subgraph "Backend"
SS_Backend["Sheet Sage Backend<br/>/transcribe, /health"]
Firestore["Firestore Cache<br/>melody/{videoId}"]
end
FE_Client --> API_Route
FE_Cache --> API_Route
FE_Hook --> API_Route
API_Route --> SS_Backend
API_Route --> Firestore
FE_Store --> FE_Client
FE_Store --> FE_Hook
```

**Diagram sources**
- [route.ts:132-209](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/app/api/transcribe-sheetsage/route.ts#L132-L209)
- [sheetSageTranscriptionClient.ts:41-78](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/sheetsage/sheetSageTranscriptionClient.ts#L41-L78)
- [sheetSageCacheClient.ts:3-17](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/sheetsage/sheetSageCacheClient.ts#L3-L17)
- [useSheetSageBackendAvailability.ts:4-58](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/sheetsage/useSheetSageBackendAvailability.ts#L4-L58)
- [analysisStore.ts:45-98](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/stores/analysisStore.ts#L45-L98)

**Section sources**
- [route.ts:132-209](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/app/api/transcribe-sheetsage/route.ts#L132-L209)
- [sheetSageTranscriptionClient.ts:41-78](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/sheetsage/sheetSageTranscriptionClient.ts#L41-L78)
- [sheetSageCacheClient.ts:3-17](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/sheetsage/sheetSageCacheClient.ts#L3-L17)
- [useSheetSageBackendAvailability.ts:4-58](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/sheetsage/useSheetSageBackendAvailability.ts#L4-L58)
- [analysisStore.ts:45-98](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/stores/analysisStore.ts#L45-L98)

## Core Components
- SheetsageTranscriptionClient: prioritizes production Firebase Storage audioUrl requests, keeps local/blob/file multipart behavior intact, and supports offloaded uploads via Firebase for browser File inputs.
- SheetSageCacheClient: retrieves cached melody transcription for a given videoId.
- useSheetSageBackendAvailability: polls the Next.js API health endpoint to determine backend availability and errors.
- Next.js API route: validates App Check, extracts audio source data from JSON or form data, forwards URLs or files to Sheet Sage backend, caches normalized results, and handles timeouts and errors.
- Types: SheetSageNoteEvent and SheetSageResult define the response schema.

**Section sources**
- [sheetSageTranscriptionClient.ts:41-78](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/sheetsage/sheetSageTranscriptionClient.ts#L41-L78)
- [sheetSageCacheClient.ts:3-17](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/sheetsage/sheetSageCacheClient.ts#L3-L17)
- [useSheetSageBackendAvailability.ts:4-58](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/sheetsage/useSheetSageBackendAvailability.ts#L4-L58)
- [route.ts:132-209](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/app/api/transcribe-sheetsage/route.ts#L132-L209)
- [sheetSage.ts:1-19](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/types/sheetSage.ts#L1-L19)

## Architecture Overview
The integration uses a thin proxy pattern: the frontend sends either a Firebase Storage URL or multipart file to the Next.js route, which validates requests, forwards URLs directly to the Sheet Sage backend when possible, normalizes and caches results, and returns structured JSON to the client.

```mermaid
sequenceDiagram
participant FE as "Frontend"
participant Client as "SheetSageTranscriptionClient"
participant API as "Next.js /api/transcribe-sheetsage"
participant Backend as "Sheet Sage Backend"
participant Cache as "Firestore Cache"
FE->>Client : requestSheetSageTranscription(audioFile/audioUrl, videoId)
alt Production Firebase audioUrl
Client->>API : POST /api/transcribe-sheetsage<br/>JSON(audioUrl, videoId)
else Offload upload path
Client->>API : POST /api/transcribe-sheetsage<br/>FormData(offload_url, delete_offload, videoId)
else Direct multipart path
Client->>Client : resolveSheetSageAudioFile()
Client->>API : POST /api/transcribe-sheetsage<br/>FormData(file, videoId)
end
API->>Backend : POST /transcribe<br/>JSON(audioUrl) or multipart file
Backend-->>API : {success, data}|{success=false, error}
API->>Cache : setDocument(melody/{videoId}, normalized data)
API-->>Client : {success, data}|{success=false, error}
Client-->>FE : SheetSageResult or throws
```

**Diagram sources**
- [sheetSageTranscriptionClient.ts:41-78](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/sheetsage/sheetSageTranscriptionClient.ts#L41-L78)
- [route.ts:132-209](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/app/api/transcribe-sheetsage/route.ts#L132-L209)
- [offloadUploadService.ts:323-352](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/storage/offloadUploadService.ts#L323-L352)

## Detailed Component Analysis

### SheetsageTranscriptionClient
Responsibilities:
- Resolve audio source from File or external URL.
- Send production Firebase Storage URLs directly to the Next.js API route as JSON.
- Build multipart/form-data for local/blob/file behavior and send to the Next.js API route.
- Support offload upload path for browser File inputs and return normalized results.
- Propagate errors with meaningful messages.

Key behaviors:
- Firebase URL priority: if audioUrl is Firebase Storage, no File is provided, and the app is not using a local backend, post JSON {audioUrl, videoId}.
- Audio resolution fallback: accepts File or external/local audio URL; downloads blob and constructs a File when direct URL processing is not appropriate.
- Offload path: delegates to OffloadUploadService when appropriate; passes videoId for caching.
- Direct multipart: appends file and optional videoId to FormData and posts to /api/transcribe-sheetsage.
- Error handling: throws descriptive errors when response indicates failure.

```mermaid
flowchart TD
Start(["Call requestSheetSageTranscription"]) --> Resolve["Resolve audio source"]
Resolve --> FirebaseUrl{"Production Firebase audioUrl?"}
FirebaseUrl --> |Yes| JsonPost["POST JSON(audioUrl, videoId)"]
FirebaseUrl --> |No| SizeCheck{"Should offload?"}
SizeCheck --> |Yes| Offload["OffloadUploadService.transcribeSheetSageOffloadUpload"]
SizeCheck --> |No| Multipart["Build FormData(file, videoId)"]
Offload --> OffloadResp{"Success?"}
JsonPost --> Post["POST /api/transcribe-sheetsage"]
Multipart --> Post
OffloadResp --> |No| ThrowErr["Throw error"]
OffloadResp --> |Yes| ReturnOffload["Return normalized result"]
Post --> RespOK{"response.ok && payload.success"}
RespOK --> |No| ThrowErr
RespOK --> |Yes| ReturnDirect["Return payload.data"]
```

**Diagram sources**
- [sheetSageTranscriptionClient.ts:41-78](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/sheetsage/sheetSageTranscriptionClient.ts#L41-L78)
- [offloadUploadService.ts:323-352](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/storage/offloadUploadService.ts#L323-L352)

**Section sources**
- [sheetSageTranscriptionClient.ts:41-78](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/sheetsage/sheetSageTranscriptionClient.ts#L41-L78)

### SheetSageCacheClient
Responsibilities:
- Retrieve cached melody transcription for a given videoId via GET /api/melody-cache.
- Normalize and return the cached SheetSageResult or null if not found.

Behavior:
- Sends GET request with videoId query parameter.
- Parses JSON and returns cached data if present; otherwise returns null.
- Throws on non-2xx responses.

**Section sources**
- [sheetSageCacheClient.ts:3-17](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/sheetsage/sheetSageCacheClient.ts#L3-L17)

### useSheetSageBackendAvailability Hook
Responsibilities:
- Poll backend health endpoint to determine availability.
- Update store state for availability, checking flag, and error message.
- Cancel ongoing requests on unmount.

Behavior:
- On enable, sets checking flag, clears previous error, and fetches /api/transcribe-sheetsage?health=1.
- Sets availability and error based on payload; handles network and timeout errors.

**Section sources**
- [useSheetSageBackendAvailability.ts:4-58](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/sheetsage/useSheetSageBackendAvailability.ts#L4-L58)
- [analysisStore.ts:265-291](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/stores/analysisStore.ts#L265-L291)

### Next.js API Route: POST /api/transcribe-sheetsage
Responsibilities:
- Validate App Check token.
- Extract audio from JSON or FormData.
- Forward to Sheet Sage backend with a safe timeout.
- Normalize and cache results in Firestore.
- Return standardized JSON responses.

Key logic:
- App Check verification.
- Audio resolution: supports direct file, production Firebase audioUrl, and offload URL with validation and optional deletion.
- Timeout: uses a configurable proxy timeout for backend requests.
- Caching: normalizes noteEvents and metadata, then persists to Firestore under melody/{videoId}.
- Error mapping: translates fetch failures and timeouts into user-friendly messages.

```mermaid
flowchart TD
ReqStart(["POST /api/transcribe-sheetsage"]) --> Verify["Verify App Check"]
Verify --> FormData["Parse FormData"]
Verify --> JsonData["Parse JSON when content-type is application/json"]
JsonData --> HasRemote{"Has audioUrl/offload_url?"}
FormData --> HasRemote
HasRemote --> |Yes| ValidateOffload["Validate Firebase Storage URL"]
ValidateOffload --> ForwardUrl["POST JSON audioUrl to Sheet Sage /transcribe"]
HasRemote --> |No| UseFile["Use provided file"]
UseFile --> Forward["POST multipart file to Sheet Sage /transcribe (timeout)"]
ForwardUrl --> Ok{"response.ok?"}
Forward --> Ok
Ok --> |No| Err["Return {success:false, error}"]
Ok --> |Yes| Normalize["Normalize result for cache"]
Normalize --> MaybeCache{"videoId valid and data present?"}
MaybeCache --> |Yes| Persist["Persist to Firestore melody/{videoId}"]
MaybeCache --> |No| Skip["Skip cache"]
Persist --> Done["Return {success:true, data}"]
Skip --> Done
```

**Diagram sources**
- [route.ts:132-209](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/app/api/transcribe-sheetsage/route.ts#L132-L209)

**Section sources**
- [route.ts:132-209](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/app/api/transcribe-sheetsage/route.ts#L132-L209)

### Request/Response Format
- Endpoint: POST /api/transcribe-sheetsage
- Content-Type: application/json or multipart/form-data
- Fields:
  - audioUrl: Firebase Storage URL (preferred production path)
  - file: audio file (direct upload)
  - offload_url: signed Firebase Storage URL (offload path)
  - delete_offload: "0"/"false"/"no" to skip deletion after processing
  - videoId: optional YouTube video identifier for caching
- Response:
  - success: boolean
  - data: SheetSageResult
  - error: string (when success is false)

SheetSageResult fields:
- source: string
- sourceName?: string | null
- noteEvents: array of SheetSageNoteEvent
- noteEventCount: number
- beatTimes: number[]
- beatsPerMeasure: number
- tempoBpm: number
- processingTime?: number
- usedJukebox: boolean

SheetSageNoteEvent fields:
- onset: number (seconds)
- offset: number (seconds)
- pitch: number (MIDI note number)
- velocity: number (MIDI velocity)

Note: The API route normalizes noteEvents and metadata before caching.

**Section sources**
- [sheetSage.ts:1-19](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/types/sheetSage.ts#L1-L19)
- [route.ts:84-130](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/app/api/transcribe-sheetsage/route.ts#L84-L130)

### Cache Management
- Retrieval: GET /api/melody-cache?videoId={id} returns cached SheetSageResult or null.
- Persistence: On successful transcription with a valid videoId, the API route normalizes and persists the result to Firestore under melody/{videoId}.
- Normalization: Filters and sorts noteEvents, clamps pitch and velocity to MIDI range, ensures positive offsets, and sets derived fields.

**Section sources**
- [sheetSageCacheClient.ts:3-17](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/sheetsage/sheetSageCacheClient.ts#L3-L17)
- [route.ts:180-188](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/app/api/transcribe-sheetsage/route.ts#L180-L188)
- [route.ts:84-130](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/app/api/transcribe-sheetsage/route.ts#L84-L130)

### Offload Upload Pipeline
- Decision: OffloadUploadService.shouldUseOffloadUpload determines when to offload based on environment and configuration.
- Upload: Uploads File to Firebase Storage and returns a download URL.
- Processing: Posts the offload URL to the Next.js route; deletes the offload file after processing if requested.
- Progress: Provides callbacks for upload and total processing time.

```mermaid
sequenceDiagram
participant FE as "Frontend"
participant Client as "SheetSageTranscriptionClient"
participant Offload as "OffloadUploadService"
participant Firebase as "Firebase Storage"
participant API as "Next.js /api/transcribe-sheetsage"
participant Backend as "Sheet Sage Backend"
FE->>Client : requestSheetSageTranscription(audioFile, videoId)
Client->>Offload : shouldUseOffloadUpload(size)
alt Use offload
Offload->>Firebase : uploadBytesResumable
Firebase-->>Offload : downloadURL
Offload->>API : POST /api/transcribe-sheetsage<br/>offload_url, delete_offload, videoId
API->>Backend : POST /transcribe
Backend-->>API : {success, data}
API->>Firebase : DELETE offload URL (optional)
API-->>Client : {success, data}
else Direct upload
Client->>API : POST /api/transcribe-sheetsage<br/>FormData(file, videoId)
API->>Backend : POST /transcribe
Backend-->>API : {success, data}
API-->>Client : {success, data}
end
```

**Diagram sources**
- [offloadUploadService.ts:323-352](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/storage/offloadUploadService.ts#L323-L352)
- [offloadValidation.ts:32-56](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/utils/offloadValidation.ts#L32-L56)
- [offloadCleanupService.ts:147-160](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/storage/offloadCleanupService.ts#L147-L160)
- [route.ts:44-82](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/app/api/transcribe-sheetsage/route.ts#L44-L82)

**Section sources**
- [offloadUploadService.ts:53-73](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/storage/offloadUploadService.ts#L53-L73)
- [offloadUploadService.ts:323-352](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/storage/offloadUploadService.ts#L323-L352)
- [offloadValidation.ts:32-56](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/utils/offloadValidation.ts#L32-L56)
- [offloadCleanupService.ts:147-160](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/storage/offloadCleanupService.ts#L147-L160)

### Frontend Integration and Store
- Store fields: sheetSageResult, isComputingSheetSage, sheetSageError, isCheckingSheetSageBackend, isSheetSageBackendAvailable, sheetSageBackendError.
- Actions: setters and clearSheetSage for managing Sheet Sage state.
- Hook: useSheetSageBackendAvailability updates availability and error messages.

**Section sources**
- [analysisStore.ts:45-98](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/stores/analysisStore.ts#L45-L98)
- [analysisStore.ts:357-366](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/stores/analysisStore.ts#L357-L366)
- [useSheetSageBackendAvailability.ts:4-58](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/sheetsage/useSheetSageBackendAvailability.ts#L4-L58)

## Dependency Analysis
- Frontend clients depend on Next.js API route for orchestration and on Firebase for offload storage when applicable.
- Next.js route depends on:
  - App Check verification
  - Offload validation and cleanup
  - Sheet Sage backend URL resolution
  - Firestore for caching
- Backend Sheet Sage service is invoked via a proxied POST with a timeout.

```mermaid
graph LR
Client["SheetSageTranscriptionClient"] --> Route["/api/transcribe-sheetsage"]
CacheClient["SheetSageCacheClient"] --> Route
Hook["useSheetSageBackendAvailability"] --> Route
Route --> Backend["Sheet Sage Backend"]
Route --> Firestore["Firestore Cache"]
Route --> Offload["Offload Validation/Cleanup"]
Route --> Config["serverBackend config"]
```

**Diagram sources**
- [sheetSageTranscriptionClient.ts:41-78](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/sheetsage/sheetSageTranscriptionClient.ts#L41-L78)
- [sheetSageCacheClient.ts:3-17](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/sheetsage/sheetSageCacheClient.ts#L3-L17)
- [useSheetSageBackendAvailability.ts:4-58](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/sheetsage/useSheetSageBackendAvailability.ts#L4-L58)
- [route.ts:132-209](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/app/api/transcribe-sheetsage/route.ts#L132-L209)
- [offloadValidation.ts:32-56](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/utils/offloadValidation.ts#L32-L56)
- [offloadCleanupService.ts:147-160](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/storage/offloadCleanupService.ts#L147-L160)
- [serverBackend.ts:43-47](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/config/serverBackend.ts#L43-L47)

**Section sources**
- [route.ts:132-209](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/app/api/transcribe-sheetsage/route.ts#L132-L209)
- [offloadValidation.ts:32-56](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/utils/offloadValidation.ts#L32-L56)
- [offloadCleanupService.ts:147-160](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/storage/offloadCleanupService.ts#L147-L160)
- [serverBackend.ts:43-47](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/config/serverBackend.ts#L43-L47)

## Performance Considerations
- Large audio files:
  - Existing Firebase Storage audioUrl values are prioritized in production to avoid routing full audio through the BFF.
  - Offload upload remains available for browser File inputs when Firebase is configured.
  - URL forwarding reduces serverless request body size and avoids BFF download/re-upload overhead.
- Timeouts:
  - Proxy timeout is configurable via SHEETSAGE_BACKEND_TIMEOUT_MS with a default of 10 minutes.
  - Health checks use a shorter timeout for readiness checks.
- Caching:
  - Normalized results are persisted to Firestore for reuse; retrieval uses a dedicated endpoint.
- Network resilience:
  - Offload deletion is best-effort; failures are logged but do not block the main flow.
- UI responsiveness:
  - Availability polling uses cache-control and cancellation to avoid redundant work.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Backend unreachable:
  - The API maps network failures to a user-friendly message and returns 500.
- Timeout exceeded:
  - The API detects aborted/timeout messages and suggests increasing the proxy timeout or using shorter audio segments.
- Missing upstream assets:
  - Health endpoint normalizes messages mentioning missing upstream assets; the API route surfaces a tailored message.
- Offload URL validation:
  - Invalid or unauthorized offload URLs are rejected early with descriptive errors.
- Firebase audioUrl validation:
  - Only Firebase Storage HTTPS hosts are accepted for direct URL processing.
- Cache retrieval failures:
  - Non-2xx responses during cache retrieval throw errors; verify videoId and backend connectivity.

**Section sources**
- [route.ts:191-208](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/app/api/transcribe-sheetsage/route.ts#L191-L208)
- [route.ts:211-258](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/app/api/transcribe-sheetsage/route.ts#L211-L258)
- [offloadValidation.ts:32-56](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/utils/offloadValidation.ts#L32-L56)
- [sheetSageCacheClient.ts:11-14](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/sheetsage/sheetSageCacheClient.ts#L11-L14)

## Conclusion
The Sheet Sage integration in ChordMiniApp provides a robust, scalable pipeline for melodic transcription. The frontend client prioritizes Firebase Storage URLs so the BFF can forward references instead of full audio bytes, while preserving multipart local/file behavior. The Next.js API route enforces security, manages timeouts, validates remote URLs, and caches normalized results, and the backend Sheet Sage service performs inference. The availability hook and store state enable responsive UI feedback, while offload validation and cleanup ensure reliable processing for file-upload paths.
