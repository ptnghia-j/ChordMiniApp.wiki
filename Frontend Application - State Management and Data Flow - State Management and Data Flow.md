# State Management and Data Flow

<!-- WIKI-CONTEXT:START -->
## Wiki context
**Page role:** This is a section landing for State Management and Data Flow. It maps the child pages and clarifies source-of-truth boundaries.

**Use this page when:** Use it first when entering this folder. It tells you which child page to read next and how this section avoids overlap with nearby sections.

**Keep in sync with:** `src/app/`, `src/components/`, `src/hooks/`, `src/stores/`, `src/services/`.
**Boundary note:** Use this section for React, App Router, hooks, stores, and browser/BFF service composition. Visualization and UI pages focus on user-facing analysis surfaces.

**Related pages:** [Wiki Home](../../Getting%20Started.md), [Frontend Application home](../Frontend%20Application.md), [Context Providers and React Hooks](Context%20Providers%20and%20React%20Hooks.md), [Data Flow and State Synchronization](Data%20Flow%20and%20State%20Synchronization.md), [Global State Stores](Global%20State%20Stores.md), [API Reference](../../API%20Reference/API%20Reference.md), [Troubleshooting](../../Troubleshooting%20and%20FAQ.md).
<!-- WIKI-CONTEXT:END -->

<!-- SECTION-GUIDE:START -->
## Section guide
This page is the map for the **State Management and Data Flow** section. Start here when you are not sure which deeper page owns the detail you need.

### Pages in this section
| Page | Use it for |
| --- | --- |
| [Context Providers and React Hooks](Context%20Providers%20and%20React%20Hooks.md) | Change state ownership, derived data, or synchronization behavior in the analysis experience |
| [Data Flow and State Synchronization](Data%20Flow%20and%20State%20Synchronization.md) | Change state ownership, derived data, or synchronization behavior in the analysis experience |
| [Global State Stores](Global%20State%20Stores.md) | Change state ownership, derived data, or synchronization behavior in the analysis experience |

### Reading paths
- New contributor: start with this section guide, then read the highest-level overview page before opening implementation-specific pages.
- Feature work: find the page that names the feature or subsystem, then follow its source references into `src/`, `python_backend/`, `SongFormer/`, or `sheetsage/`.
- Debugging: pair the topic page with [Troubleshooting](../../Troubleshooting%20and%20FAQ.md) and the relevant API or service page.

### Scope boundary
Use this section for React, App Router, hooks, stores, and browser/BFF service composition. Visualization and UI pages focus on user-facing analysis surfaces.

### Source-of-truth anchors
Keep this section aligned with `src/app/`, `src/components/`, `src/hooks/`, `src/stores/`, `src/services/`.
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

## Introduction
This document explains the state management architecture used in the application, focusing on global state stores built with Zustand, React Context providers, and a comprehensive set of React hooks. It details how data flows between components, services, and stores, and documents specialized hooks for analysis orchestration, chord processing, audio manipulation, and user interactions. It also covers persistence, synchronization strategies, performance optimizations, and memory management for audio-related state.

## Project Structure
The state management system is organized around three primary layers:
- Global state stores (Zustand): analysis, playback, and UI stores
- Context providers: processing and theme contexts
- Hooks: specialized orchestration and UI interaction logic

```mermaid
graph TB
subgraph "Providers"
PC["ProcessingContext"]
TC["ThemeContext"]
end
subgraph "Zustand Stores"
AS["AnalysisStore"]
PS["PlaybackStore"]
US["UIStore"]
end
subgraph "Hooks"
HAP["useAudioProcessing"]
HCDP["useChordDataProcessing"]
HCG["useChordGridLayout"]
HCI["useChordInteractions"]
HCP["useChordPlayback"]
HAPL["useAudioPlayer"]
HPS["usePlaybackState"]
end
subgraph "Services"
APS["AudioProcessingService"]
AAS["AudioAnalysisService"]
CRS["ChordRecognitionService"]
end
PC --> AS
TC --> AS
HAP --> APS
HAP --> AS
HAP --> US
HCP --> PS
HPS --> PS
HAPL --> PS
HCDP --> AS
HCG --> AS
HCI --> AS
HPS --> US
APS --> AAS
AAS --> CRS
```

**Diagram sources**
- [providers.tsx:12-27](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/app/providers.tsx#L12-L27)
- [ProcessingContext.tsx:44-184](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/contexts/ProcessingContext.tsx#L44-L184)
- [ThemeContext.tsx:44-70](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/contexts/ThemeContext.tsx#L44-L70)
- [analysisStore.ts:101-295](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/stores/analysisStore.ts#L101-L295)
- [playbackStore.ts:101-452](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/stores/playbackStore.ts#L101-L452)
- [uiStore.ts:127-434](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/stores/uiStore.ts#L127-L434)
- [useAudioProcessing.ts:16-125](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/audio/useAudioProcessing.ts#L16-L125)
- [useChordPlayback.ts:250-739](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/chord-playback/useChordPlayback.ts#L250-L739)
- [usePlaybackState.ts:77-393](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/chord-playback/usePlaybackState.ts#L77-L393)
- [audioProcessingService.ts:43-468](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/audio/audioProcessingService.ts#L43-L468)
- [audioAnalysisService.ts:1-200](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/audio/audioAnalysisService.ts#L1-L200)
- [chordRecognitionService.ts:14-31](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/chord-analysis/chordRecognitionService.ts#L14-L31)

**Section sources**
- [providers.tsx:12-27](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/app/providers.tsx#L12-L27)
- [ProcessingContext.tsx:44-184](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/contexts/ProcessingContext.tsx#L44-L184)
- [ThemeContext.tsx:44-70](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/contexts/ThemeContext.tsx#L44-L70)

## Core Components
- AnalysisStore: centralizes analysis lifecycle, model selection, cache state, lyrics, key detection, corrections, and SheetSage integration. Exposes typed actions and selector hooks for optimized re-renders.
- PlaybackStore: manages audio/video playback state, master clock coordination, rate synchronization, and seek coordination with cancellation tokens and user-seek fences.
- UIStore: manages UI toggles, editing modes, pitch shift state, loop playback, segmentation, simplification, and shared guitar voicing selections.
- ProcessingContext: provides processing stage, progress, and elapsed time for analysis workflows.
- ThemeContext: provides theme state and toggle using useSyncExternalStore for hydration-safe DOM-based theme.

**Section sources**
- [analysisStore.ts:14-99](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/stores/analysisStore.ts#L14-L99)
- [analysisStore.ts:101-295](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/stores/analysisStore.ts#L101-L295)
- [playbackStore.ts:35-99](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/stores/playbackStore.ts#L35-L99)
- [playbackStore.ts:101-452](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/stores/playbackStore.ts#L101-L452)
- [uiStore.ts:30-125](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/stores/uiStore.ts#L30-L125)
- [uiStore.ts:127-434](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/stores/uiStore.ts#L127-L434)
- [ProcessingContext.tsx:14-28](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/contexts/ProcessingContext.tsx#L14-L28)
- [ProcessingContext.tsx:44-184](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/contexts/ProcessingContext.tsx#L44-L184)
- [ThemeContext.tsx:7-20](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/contexts/ThemeContext.tsx#L7-L20)
- [ThemeContext.tsx:44-70](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/contexts/ThemeContext.tsx#L44-L70)

## Architecture Overview
The architecture follows a unidirectional data flow:
- Services orchestrate analysis and audio operations and update Zustand stores.
- Hooks subscribe to stores and expose typed selectors/actions to components.
- Context providers supply runtime state (processing stage, theme) to the component tree.
- Master clock and coordinated rate management ensure synchronization across YouTube iframe, HTML5 audio, and pitch-shifted audio.

```mermaid
sequenceDiagram
participant UI as "Components"
participant Hook as "useAudioProcessing"
participant Service as "AudioProcessingService"
participant Analysis as "AudioAnalysisService"
participant Store as "AnalysisStore"
UI->>Hook : "extractAudio(videoId)"
Hook->>Service : "extractAudioFromYouTube(...)"
Service-->>Hook : "{audioUrl, fromCache, ...}"
Hook->>Hook : "setState(updateStateForDownloadSuccess)"
UI->>Hook : "analyzeAudio(audioUrl, beatDetector, chordDetector)"
Hook->>Service : "analyzeAudioFile(...)"
Service->>Analysis : "analyzeAudioWithRateLimit(...)"
Analysis-->>Service : "AnalysisResult"
Service-->>Hook : "AnalysisResult"
Hook->>Store : "completeAnalysis(results)"
Hook->>Hook : "setState(updateStateForAnalysisSuccess)"
```

**Diagram sources**
- [useAudioProcessing.ts:31-95](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/audio/useAudioProcessing.ts#L31-L95)
- [audioProcessingService.ts:53-234](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/audio/audioProcessingService.ts#L53-L234)
- [audioAnalysisService.ts:109-200](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/audio/audioAnalysisService.ts#L109-L200)
- [analysisStore.ts:141-150](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/stores/analysisStore.ts#L141-L150)

## Detailed Component Analysis

### Global State Stores

#### AnalysisStore
- Responsibilities: analysis lifecycle, model selection, cache availability, lyrics transcription, key signature detection, chord corrections, SheetSage backend checks.
- Actions: start/complete/fail/reset analysis; set beat/chord detectors; manage lyrics; track key detection; manage SheetSage state.
- Selectors: optimized hooks for partial state to minimize re-renders.

```mermaid
classDiagram
class AnalysisStore {
+analysisResults
+isAnalyzing
+analysisError
+beatDetector
+chordDetector
+modelsInitialized
+cacheAvailable
+cacheCheckCompleted
+cacheCheckInProgress
+lyrics
+showLyrics
+hasCachedLyrics
+isTranscribingLyrics
+lyricsError
+keySignature
+isDetectingKey
+chordCorrections
+showCorrectedChords
+sheetSageResult
+isComputingSheetSage
+sheetSageError
+isCheckingSheetSageBackend
+isSheetSageBackendAvailable
+sheetSageBackendError
+startAnalysis()
+completeAnalysis(results)
+failAnalysis(error)
+resetAnalysis()
+setBeatDetector(detector)
+setChordDetector(detector)
+setModelsInitialized(initialized)
+setCacheAvailable(available)
+setCacheCheckCompleted(completed)
+setCacheCheckInProgress(inProgress)
+startLyricsTranscription()
+completeLyricsTranscription(lyricsData)
+failLyricsTranscription(error)
+toggleLyricsVisibility()
+setLyrics(lyrics)
+setShowLyrics(show)
+setHasCachedLyrics(hasCached)
+setIsTranscribingLyrics(isTranscribing)
+setLyricsError(error)
+setKeySignature(key)
+setIsDetectingKey(detecting)
+setChordCorrections(corrections)
+setShowCorrectedChords(show)
+setSheetSageResult(result)
+setIsComputingSheetSage(computing)
+setSheetSageError(error)
+setIsCheckingSheetSageBackend(checking)
+setIsSheetSageBackendAvailable(available)
+setSheetSageBackendError(error)
+clearSheetSage()
}
```

**Diagram sources**
- [analysisStore.ts:14-99](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/stores/analysisStore.ts#L14-L99)
- [analysisStore.ts:101-295](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/stores/analysisStore.ts#L101-L295)

**Section sources**
- [analysisStore.ts:14-99](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/stores/analysisStore.ts#L14-L99)
- [analysisStore.ts:297-367](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/stores/analysisStore.ts#L297-L367)

#### PlaybackStore
- Responsibilities: unified playback state, master clock coordination, rate synchronization, seek coordination with cancellation tokens, drift correction, and YouTube iframe integration.
- Key mechanisms: seekToken and lastUserSeekAt for conflict-free async coordination; master clock adapter wiring; rate fan-out to YouTube, pitch-shift service, and HTML5 audio.

```mermaid
flowchart TD
Start(["User Seek"]) --> Note["noteUserSeek()<br/>bump seekToken<br/>stamp lastUserSeekAt"]
Note --> Master["youtubeMasterClock.onUserSeek(timestamp)"]
Master --> Store["usePlaybackStore.setCurrentTime(timestamp)"]
Store --> Handlers["Delegated beat click handler or fallback"]
Handlers --> YT["YouTube.seekTo(seconds)"]
Handlers --> HTML5["HTMLAudioElement.currentTime = timestamp"]
Note --> Verify["Drift correction loop sees new seekToken<br/>and skips stale work"]
```

**Diagram sources**
- [playbackStore.ts:360-428](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/stores/playbackStore.ts#L360-L428)
- [playbackStore.ts:487-490](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/stores/playbackStore.ts#L487-L490)

**Section sources**
- [playbackStore.ts:35-99](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/stores/playbackStore.ts#L35-L99)
- [playbackStore.ts:475-490](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/stores/playbackStore.ts#L475-L490)

#### UIStore
- Responsibilities: tab management, panel toggles, editing modes, feature toggles (roman numerals, segmentation, simplification), loop playback, pitch shift state, and shared guitar voicing.
- Notable behaviors: mutual exclusivity of chatbot and lyrics panels; target key recalculation on pitch shift changes; initialization helpers.

```mermaid
classDiagram
class UIStore {
+activeTab
+isChatbotOpen
+isLyricsPanelOpen
+videoTitle
+isEditMode
+editedTitle
+editedChords
+showRomanNumerals
+romanNumeralData
+showSegmentation
+simplifyChords
+isMelodicTranscriptionPlaybackEnabled
+isLoopEnabled
+loopStartBeat
+loopEndBeat
+isPitchShiftEnabled
+isPitchShiftReady
+pitchShiftSemitones
+isProcessingPitchShift
+pitchShiftError
+isFirebaseAudioAvailable
+originalKey
+targetKey
+guitarCapoFret
+guitarSelectedPositions
+setActiveTab(tab)
+toggleChatbot()
+toggleLyricsPanel()
+setVideoTitle(title)
+setIsEditMode(mode)
+setEditedTitle(title)
+setEditedChords(chords)
+setShowRomanNumerals(val)
+updateRomanNumeralData(data)
+setShowSegmentation(val)
+setSimplifyChords(val)
+setIsMelodicTranscriptionPlaybackEnabled(enabled)
+toggleMelodicTranscriptionPlayback()
+setIsLoopEnabled(enabled)
+toggleLoop()
+setLoopStartBeat(beat)
+setLoopEndBeat(beat)
+setLoopRange(start,end)
+togglePitchShift()
+setPitchShiftSemitones(semitones)
+setIsPitchShiftEnabled(enabled)
+setIsPitchShiftReady(ready)
+resetPitchShift()
+setIsProcessingPitchShift(processing)
+setPitchShiftError(error)
+setIsFirebaseAudioAvailable(available)
+setOriginalKey(key)
+setGuitarCapoFret(fret)
+setGuitarSelectedPosition(shapeChordName, positionIndex)
+clearGuitarSelectedPositions()
+resetAnalysisUtilityBarState()
+initializeVideoTitle(title)
+initializeOriginalKey(key)
+initializeFirebaseAudioAvailable(available)
}
```

**Diagram sources**
- [uiStore.ts:30-125](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/stores/uiStore.ts#L30-L125)
- [uiStore.ts:127-434](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/stores/uiStore.ts#L127-L434)

**Section sources**
- [uiStore.ts:127-434](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/stores/uiStore.ts#L127-L434)

### Context Providers
- ProcessingContext: maintains stage, progress, and formatted elapsed time; exposes start/complete/fail/reset and timer lifecycle.
- ThemeContext: reads theme from DOM via useSyncExternalStore and toggles dark/light class on html element.

**Section sources**
- [ProcessingContext.tsx:44-184](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/contexts/ProcessingContext.tsx#L44-L184)
- [ThemeContext.tsx:44-70](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/contexts/ThemeContext.tsx#L44-L70)

### Specialized Hooks

#### Audio Processing Hook
- Orchestrates audio extraction and analysis, updates internal state, and integrates with AnalysisStore and UIStore for title and editing modes.

```mermaid
sequenceDiagram
participant Hook as "useAudioProcessing"
participant Service as "AudioProcessingService"
participant Store as "AnalysisStore/UIStore"
Hook->>Service : "extractAudioFromYouTube(videoId)"
Service-->>Hook : "{audioUrl, fromCache, ...}"
Hook->>Store : "update download state"
Hook->>Service : "analyzeAudioFile(audioUrl, beatDetector, chordDetector)"
Service-->>Hook : "AnalysisResult"
Hook->>Store : "completeAnalysis(results)"
Hook->>Store : "setVideoTitle(title)"
```

**Diagram sources**
- [useAudioProcessing.ts:31-95](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/audio/useAudioProcessing.ts#L31-L95)
- [audioProcessingService.ts:53-234](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/audio/audioProcessingService.ts#L53-L234)
- [analysisStore.ts:141-150](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/stores/analysisStore.ts#L141-L150)

**Section sources**
- [useAudioProcessing.ts:16-125](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/audio/useAudioProcessing.ts#L16-L125)

#### Chord Data Processing Hook
- Computes shifted chords, occurrence maps, and display logic with optional corrections and audio mapping alignment.

**Section sources**
- [useChordDataProcessing.ts:25-87](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/chord-analysis/useChordDataProcessing.ts#L25-L87)
- [chordProcessing.ts:148-200](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/utils/chordProcessing.ts#L148-L200)

#### Chord Grid Layout Hook
- Manages responsive layout, cell sizing, and grouping by measures with ResizeObserver and window resize handling.

**Section sources**
- [useChordGridLayout.ts:8-124](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/chord-analysis/useChordGridLayout.ts#L8-L124)

#### Chord Interactions Hook
- Resolves timestamps for beat clicks, determines clickability, and delegates to provided click handlers.

**Section sources**
- [useChordInteractions.ts:21-64](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/chord-analysis/useChordInteractions.ts#L21-L64)

#### Chord Playback Hook
- Schedules chord events, coordinates foreground/background playback, integrates with audio dynamics, and manages instrument volumes and pitch shift.

```mermaid
flowchart TD
Init["Initialize service and schedule"] --> Ready{"Service ready?"}
Ready --> |No| Retry["setTimeout(checkReadiness)"] --> Ready
Ready --> |Yes| Foreground["rAF-driven playback"]
Ready --> |Yes| Background["setInterval poller (hidden tab)"]
Foreground --> Match["Find scheduled chord match"]
Background --> Match
Match --> Play["playChord(chord, duration, params)"]
Play --> Dynamics["getSignalDynamics + getVelocityMultiplier"]
Dynamics --> Play
Play --> Stop["softStopInstruments on miss grace period"]
```

**Diagram sources**
- [useChordPlayback.ts:342-353](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/chord-playback/useChordPlayback.ts#L342-L353)
- [useChordPlayback.ts:555-665](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/chord-playback/useChordPlayback.ts#L555-L665)
- [useChordPlayback.ts:376-475](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/chord-playback/useChordPlayback.ts#L376-L475)

**Section sources**
- [useChordPlayback.ts:250-739](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/chord-playback/useChordPlayback.ts#L250-L739)

#### Audio Player Hook
- Manages local audio player state and integrates with YouTube player for unified playback controls.

**Section sources**
- [useAudioPlayer.ts:11-94](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/chord-playback/useAudioPlayer.ts#L11-L94)

#### Playback State Hook
- Integrates playbackStore with audio/YouTube sources, manages master clock, rate re-application after seek, and auto-scroll behavior.

**Section sources**
- [usePlaybackState.ts:77-393](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/chord-playback/usePlaybackState.ts#L77-L393)

### Service Layer Integration
- AudioProcessingService: orchestrates extraction, analysis, caching, and error handling; updates UI and store state.
- AudioAnalysisService: coordinates beat detection and chord recognition, handles large files via offload, and synchronizes results.
- ChordRecognitionService: facade delegating to audioAnalysisService for backward compatibility.

**Section sources**
- [audioProcessingService.ts:43-468](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/audio/audioProcessingService.ts#L43-L468)
- [audioAnalysisService.ts:1-200](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/audio/audioAnalysisService.ts#L1-L200)
- [chordRecognitionService.ts:14-31](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/chord-analysis/chordRecognitionService.ts#L14-L31)

## Dependency Analysis
- Stores depend on each other indirectly via hooks and services:
  - AnalysisStore is the primary sink for analysis results and lyrics.
  - PlaybackStore depends on UIStore for pitch shift and follow mode.
  - UIStore depends on AnalysisStore for key and chord data.
- Services depend on each other:
  - AudioProcessingService uses AudioAnalysisService and Firestore services.
  - AudioAnalysisService uses beat detection, chord recognition, and offload services.

```mermaid
graph LR
HAP["useAudioProcessing"] --> APS["AudioProcessingService"]
APS --> AAS["AudioAnalysisService"]
AAS --> CRS["ChordRecognitionService"]
HCP["useChordPlayback"] --> PS["PlaybackStore"]
HPS["usePlaybackState"] --> PS
HPS --> US["UIStore"]
HCDP["useChordDataProcessing"] --> AS["AnalysisStore"]
HCG["useChordGridLayout"] --> AS
HCI["useChordInteractions"] --> AS
```

**Diagram sources**
- [useAudioProcessing.ts:29-95](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/audio/useAudioProcessing.ts#L29-L95)
- [audioProcessingService.ts:111-234](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/audio/audioProcessingService.ts#L111-L234)
- [audioAnalysisService.ts:146-200](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/audio/audioAnalysisService.ts#L146-L200)
- [useChordPlayback.ts:279-364](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/chord-playback/useChordPlayback.ts#L279-L364)
- [usePlaybackState.ts:89-96](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/chord-playback/usePlaybackState.ts#L89-L96)
- [useChordDataProcessing.ts:36-71](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/chord-analysis/useChordDataProcessing.ts#L36-L71)

**Section sources**
- [useAudioProcessing.ts:29-95](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/audio/useAudioProcessing.ts#L29-L95)
- [audioProcessingService.ts:111-234](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/audio/audioProcessingService.ts#L111-L234)
- [useChordPlayback.ts:279-364](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/chord-playback/useChordPlayback.ts#L279-L364)
- [usePlaybackState.ts:89-96](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/chord-playback/usePlaybackState.ts#L89-L96)
- [useChordDataProcessing.ts:36-71](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/chord-analysis/useChordDataProcessing.ts#L36-L71)

## Performance Considerations
- Optimized re-renders: selector hooks return only required slices of state to reduce component updates.
- Memoization: useMemo and useCallback are used extensively in hooks to prevent unnecessary recalculations.
- Background tab handling: useChordPlayback switches to a throttled setInterval poller to avoid wasted CPU cycles.
- Rate fan-out and verification: playbackStore ensures YouTube, pitch-shift service, and HTML5 audio remain synchronized and logs mismatches for debugging.
- Seek coordination: seekToken and lastUserSeekAt prevent race conditions between user-initiated seeks and drift correction loops.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Playback rate mismatch: playbackStore logs and mirrors YouTube’s actual rate to maintain lockstep across surfaces.
- Drift correction fighting user seeks: noteUserSeek bumps seekToken and stamps lastUserSeekAt to abort stale work within the user-seek fence.
- Hidden tab playback: useChordPlayback uses a background poller and recovery routine to resume playback when the tab becomes visible.
- Audio extraction errors: AudioProcessingService attaches suggestions to errors to guide users.
- Memory management for audio: cleanup routines in useChordPlayback stop instruments on unmount; playbackStore reset clears references.

**Section sources**
- [playbackStore.ts:310-351](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/stores/playbackStore.ts#L310-L351)
- [playbackStore.ts:360-428](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/stores/playbackStore.ts#L360-L428)
- [playbackStore.ts:431-448](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/stores/playbackStore.ts#L431-L448)
- [useChordPlayback.ts:376-475](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/chord-playback/useChordPlayback.ts#L376-L475)
- [useChordPlayback.ts:502-540](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/chord-playback/useChordPlayback.ts#L502-L540)
- [audioProcessingService.ts:91-108](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/services/audio/audioProcessingService.ts#L91-L108)
- [useChordPlayback.ts:718-723](https://github.com/ptnghia-j/ChordMiniApp/blob/main/src/hooks/chord-playback/useChordPlayback.ts#L718-L723)

## Conclusion
The state management architecture combines Zustand stores for global state, React Context for runtime concerns, and a rich set of hooks for specialized workflows. The design emphasizes:
- Unidirectional data flow with explicit actions and selectors
- Strong synchronization across audio surfaces via a master clock and coordinated rate management
- Performance-conscious patterns including memoization, background-aware playback, and selective re-renders
- Robust error handling and user guidance through service-layer suggestions and logging

[No sources needed since this section summarizes without analyzing specific files]
