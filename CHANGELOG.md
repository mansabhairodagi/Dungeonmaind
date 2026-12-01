# Changelog

## v0.4.0 — unreleased (Release 4, in progress)

### Overview

Release 4 completes the Geographic Mapping feature. A session's transcript, timeline and map
are part of a saved session and survive saving, loading and a backend restart. The map is
built from the timeline and from spatial relationships spoken in the transcript, the DM can
correct it, every player sees changes live, and a place on the map plays the recording from
where it was mentioned.

### Added

- **Session files** (`backend/app/functions/export_import/session_files.py`)
  - A saved session folder now also contains `transcript.json`, `timeline.json` and `map.json`
  - `transcript.json` holds `start`, `end`, `text` and `speaker` for each transcribed segment
  - `timeline.json` holds the timeline events; `map.json` holds the map locations and edges
  - Sessions saved before v0.4 still load; the missing files count as empty

- **Transcript store** (`backend/app/domain/transcript_store.py`)
  - In-memory, per-session list of transcribed segments, filled during transcription

- **Session re-keying** (`timeline_store.py`, `map_store.py`, `transcript_store.py`)
  - `rename_session` moves a session's data from the `unsaved` key to `campaign/session`
    when it is saved, so the timeline and map no longer look empty after saving

- **Backend tests** (`backend/tests/`, run with `python -m pytest tests/ -v`)
  - `test_session_files.py`: session files round trip, all-or-nothing save, older saves,
    malformed files, re-keying
  - `test_export_import_router.py`: export, import and campaign listing over HTTP
  - `test_timeline_router.py`, `test_process_audio_router.py`: timeline and audio upload
    endpoints over HTTP
  - `test_recording_to_saved_session.py`: end-to-end flow from audio upload to timeline, map,
    save, restart and load, with the speech models and the LLM replaced by fakes
  - `test_event_extraction_llm.py`: event extraction with a faked Ollama reply
  - `test_session_stores.py`: timeline, transcript and map stores
  - `test_known_bugs.py`: expected-failure tests for open bugs B1, B3 and B9 of the roadmap

- **Frontend tests**
  - Unit tests (Vitest, `npm run test:unit -- --run`) for the session key, the map and timeline
    API clients, the map, timeline and session stores, and `mapFromTimeline`
  - Browser test (Playwright, `npm run test:e2e`) for the timeline and map journey against a
    mocked backend: `frontend/e2e/timeline-map.spec.ts`

- **DM map corrections** (`backend/app/functions/geo/map_overrides.py`, `frontend/src/views/MapEditPanel.vue`)
  - `map_overrides.json` stores renames, merges, splits and connection edits per session;
    a renamed place keeps its old name as an alias
  - `POST /map/generate` rebuilds the map from the latest timeline, drops places that are no
    longer in it and reapplies the saved corrections
  - A place mentioned again reuses its id, so earlier visits stay on the same place
  - Leader sidebar on `/map` to rename, merge, split (choosing which events move),
    connect (travel or near) and disconnect places

- **Leader-only editing and live map**
  - Map generate, delete and every edit are leader-only (`403` for other players); the edit
    panel and generate buttons are hidden from members
  - The backend publishes `map_updated` with the new graph on the player WebSocket after
    `POST /map/generate`, `DELETE /map` and every edit; the frontend keeps the socket open on every page
    (`frontend/src/composables/usePlayerPresence.ts`), so Map and Timeline update without a refresh

- **Generate controls** (`MapView.vue`, `TimelineView.vue`)
  - Generate Events on the map page and Generate Map (leader only) on the timeline page, so both
    actions are on one screen
  - The button reads "Regenerate map" once the map has places
  - "Map API unavailable" is shown once, and only when the API is really down; the map store
    tracks this in `apiStatus`

- **Spatial relationships** (`backend/app/functions/geo/spatial_relations.py`)
  - Map edges can be `near`, `inside`, `north_of` or `east_of` besides travel; "south of" and
    "west of" are stored as the reversed edge
  - Phrases such as "Oakwood lies north of Silver Lake" or "the cellar inside the Keep" are read
    from the transcript and saved as typed edges with the transcript times they came from
  - Leader panel (`frontend/src/components/MapRelationshipTagger.vue`) to tag or remove a
    relationship on the transcript line where it was said; tags are saved in
    `map_overrides.json` and survive regenerating
  - `relationshipLayout` (`frontend/src/utils/mapLayout.ts`) lays the map out from these
    relationships, deterministic and without overlaps; maps without relationships keep the
    journey layout

- **Map-to-recording link**
  - Clicking a place plays the session recording from its first mention; the sidebar lists every
    mention (canonical name or alias)
  - Playback store (`frontend/src/stores/playback.ts`) keeps the audio sent for transcription in
    the browser and turns a session time into a clip and offset

- **Tests**
  - Backend: map overrides, regenerate, every edit endpoint, split ids after a merge, leader-only
    access, inactive leaders, `map_updated` broadcasts, typed edges, spatial relations,
    relationship tags, mentions, session clock and `audio_offset`, and that regenerating events
    and the map never runs Whisper
  - Frontend: map store `apiStatus`, MapView and TimelineView generate buttons,
    relationship layout and playback store

### Added (API)

- `GET /session/current`: key and save state of the session the backend is running. Clients
  send this key with every timeline, map, transcription and question request
- `POST /session/new`: start a new, empty session; the previous one keeps its data
- `POST /llm/run` accepts an optional `session_id`; answers only use that session's transcript
- Saved session files carry a `session_uid`
- `GET /map/locations/{id}/mentions`: transcript moments that name a place
- `GET /map/transcript`: transcript lines with the places each line names
- `POST /map/overrides/rename`, `/merge`, `/split`, `/connect`, `/disconnect`: DM corrections
- `POST /map/relationships`, `DELETE /map/relationships`: tag or remove a spatial relationship
- `POST /processAudioData/transcribeAudioFile` returns `audio_offset`, where the chunk starts
  on the session clock

### Changed

- `POST /exportImport/export`
  - Accepts an optional `source_session_id` (the key the transcript, timeline and map are
    currently stored under; defaults to the active session)
  - The save is all-or-nothing: everything is written to a hidden staging folder and moved
    into place only when every part succeeded. A failed save leaves an older save untouched
    and returns an error
- `POST /exportImport/import` validates the three session files before changing anything,
  then loads them under the `campaign/session` key
- `GET /exportImport/getCampaigns` and `getSessions` ignore hidden folders
- `frontend/src/views/HomeView/HomeHeader.vue` sends the current session key when saving
- `.github/workflows/ci.yml` runs the frontend unit tests (Vitest) again
- **Transcript times use one clock per session.** Each chunk is placed after the audio
  already received and the voiceprint intro is removed, so a transcript time points to the
  right moment in the recording
- **Generate Events reads saved data.** It uses the saved transcript instead of running
  Whisper again, reuses the entities saved during embedding (one LLM call less per chunk)
  and rebuilds the saved map afterwards
- Login finds returning players by player id instead of name, so leaders and members can
  rejoin with their existing records
- An inactive leader (left Home but not kicked) can still edit the map. Map writes send the
  leader id as `X-Player-Id` and `actor_id`, trimmed before the check (fixes Safari)
- Formatting only: `process_audio_data.py`, `timeline_store.py` and `transcribe_audio.py`
  now pass `ruff format --check`

### Fixed

- **Sessions no longer share data.** A new game showed the transcript, timeline and map of
  earlier games, for two reasons that are both fixed:
  - Every unsaved game used the same session key (`unsaved`), so their events, map and
    transcript were appended to one shared in-memory bucket. The backend now owns one active
    session with a unique key (`draft-<random>` until saved, `campaign/session` afterwards).
    A new key is created when the backend starts, when a new leader joins and when a saved
    session is loaded. The legacy key `unsaved` now means "the active session"
  - Transcript chunks in ChromaDB carried no session (`session_id: 'none'`), so "Generate
    Events" and the question box read the recordings of every game. Chunks are now tagged with
    a permanent session uid, and `POST /timeline/generate`, `embedding_search` and
    `get_all_transcription_documents` are restricted to one session
  - No stored data is deleted. Untagged chunks from older versions stay in the database and
    are simply never matched. When a session saved by an older version is loaded, the untagged
    chunks in its own database copy are assigned to it
- The frontend takes its session key from the backend (`GET /session/current`) instead of
  computing `unsaved`, and the timeline and map stores drop their data as soon as the session
  changes, so a previous session is never shown
- `TimelineEvent.timestamp` defaulted to an empty string, which made `GET /timeline/events`
  fail with a server error for any event created without a timestamp. It now defaults to `0.0`

- **Session isolation, round two.** An independent review of Release 4 found six ways two
  sessions could still mix. Each is fixed and each has a regression test that fails without
  the fix (`backend/tests/test_session_isolation.py`):
  - Any client could write into any session by sending its key, so a browser tab left open on
    the previous game kept recording into it. Recording, `POST /timeline/generate`,
    `POST /map/generate`, clearing or deleting events, deleting the map and `POST
    /exportImport/export` now answer `409 Conflict` unless the key is the session the backend
    is running (`backend/app/api/session_guard.py`). The recorder shows that message at once
    instead of failing silently
  - Loading a session saved before Release 4 claimed *every* untagged chunk in the restored
    database, including other campaigns' recordings. Only the chunks whose text is in that
    session's own `transcript.json` are adopted now (`retag_transcriptions`, which replaces
    `adopt_legacy_transcriptions`)
  - "Delete transcriptions" on the Configuration page emptied every campaign at once, and
    "Clear chat" cleared every session's conversation. Both are limited to the running session
  - Session uids were held in memory only, so a restart gave every saved session a new uid and
    orphaned its recordings in ChromaDB. They are persisted in `backend/data/sessions.json`
    (git-ignored) and read back on startup
  - Saving one game under two names gave both saves the same uid, so each showed the other's
    transcript. A uid that already belongs to another session is replaced by a fresh one, and
    the session's own chunks are re-tagged to it
  - Chat history was kept per player only, so questions and answers followed a player from one
    campaign into the next. It is now kept per session and player
  - Still deliberately open: reading another session's timeline or map over HTTP is not
    refused, only writing is

- **Map edits need the active session.** The override and relationship endpoints accepted any
  session key, so a stale tab could change a session the backend is not running. They now
  answer `409 Conflict` like `POST /map/generate`
- **DM corrections are kept when a session is saved.** Saving moves the session from its draft
  key to `campaign/session`; the map corrections now move with it instead of staying behind
- Transcription uploads use the resolved session id again (a rebase left an undefined name
  that made every upload fail)
- The session registry file path is read from settings on each access, so test runs no longer
  write `backend/data/sessions.json` into the repository
- A split place no longer reuses an id from a merge, so it is not merged back into the original

### Technical Notes

- Timeline, map and transcript are still held in memory while a session is running; they
  are written to disk when the session is saved.
- Segment times in `transcript.json` are on one clock per session (see Changed).
- The backend does not keep audio. Jumping to a mention works only for audio held by the
  browser tab that recorded or uploaded it.

## v0.0.1 — 2026-07-09

### Overview

Dungeon M-AI-nd is a locally running, AI-assisted web application for Dungeons & Dragons
players and Dungeon Masters. It records sessions via browser audio, transcribes speech
using WhisperX, stores transcriptions in a vector database (ChromaDB), and enables
semantic Q&A via a local LLM (Ollama). All processing runs locally — no cloud services.

This release introduces the **Interactive Timeline**, the core feature for Release 2,
which extracts significant events from transcribed session audio and displays them on
a visual timeline in the frontend.

### Added

- **Timeline event data model** (`backend/app/domain/models.py`)
  - `TimelineEventType` enum: combat, discovery, dialogue, travel, rest, quest, other
  - `TimelineEvent` dataclass with full serialization (`to_dict` / `from_dict`)
  - Fixed missing `@dataclass` decorator on `Group` class (resolved `AttributeError`)

- **Pydantic API schemas** (`backend/app/base_models/timeline_base_models.py`)
  - `TimelineEventOut`, `TimelineEventListResponse`, `TimelineGenerateRequest/Response`, `TimelineDeleteResponse`

- **In-memory timeline store** (`backend/app/domain/timeline_store.py`)
  - Async thread-safe CRUD: add, list, get, delete events
  - Session-scoped event storage (in-memory; not persisted across restarts)

- **Domain-to-API mapper** (`backend/app/api/mappers/timeline_mapper.py`)
  - Converts domain `TimelineEvent` to Pydantic `TimelineEventOut`

- **LLM-based event extraction** (`backend/app/functions/llm/event_extractor.py`)
  - System prompt for extracting D&D events from transcribed dialogue
  - Single-chunk and batch extraction via Ollama
  - Robust JSON parsing from LLM output with fallback handling
  - Automatic attachment of temporal and location entities

- **Timeline REST API** (`backend/app/api/routers/timeline.py`)
  - `GET /timeline/events` — list events for a session
  - `GET /timeline/events/{event_id}` — get single event
  - `DELETE /timeline/events/{event_id}` — delete an event
  - `DELETE /timeline/events` — clear all events for a session
  - `POST /timeline/generate` — trigger LLM extraction from transcriptions

- **Auto-generation on transcription** (`backend/app/functions/process_audio_data/transcribe_audio.py`)
  - After transcription and embedding, automatically calls `extract_events_from_transcriptions`
  - Graceful diarization model fallback when `HF_TOKEN` is not set
  - Patched `lightning_fabric.cloud_io._load` for PyTorch 2.6+ `weights_only` compatibility

- **Frontend timeline API client** (`frontend/src/api/timelineAPI.ts`)
  - TypeScript interfaces and fetch functions for all timeline endpoints

- **Frontend Pinia store** (`frontend/src/stores/timeline.ts`)
  - State: events, loading, generating, error
  - Computed: `eventCount`, `eventsByType` (grouped for filter display)
  - Actions: fetch, generate, remove, clear

- **Interactive timeline UI** (`frontend/src/views/TimelineView.vue`)
  - Vertical timeline with colored event cards and type badges
  - Filter bar to show/hide event types
  - Modal detail view for individual events
  - Generate Events and Clear All buttons
  - Loading, empty, and error states

- **Timeline route and navigation** (`frontend/src/router/index.ts`, `frontend/src/views/HomeView/HomeHeader.vue`)
  - `/timeline` route with authentication guard
  - Timeline button in the home header

- **Auto-generated code documentation site** (`mkdocs.yml`, `docs/`)
  - MkDocs site with Material theme, dark/light mode, and Mermaid diagrams
  - Auto-generated backend API reference from Google-style docstrings (via mkdocstrings)
  - JSDoc-style docstrings for all frontend TypeScript/Vue modules
  - Architecture page with C4 system diagrams, sequence diagrams, and component trees
  - Run locally with `mkdocs serve` from the project root

- **Project documentation and CI/CD**
  - `README.md`: Added Quick Start (end-to-end run guide for manual and Docker setups)
  - `CHANGELOG.md`: This file
  - `pyproject.toml`: ruff configuration for Python linting and formatting
  - `.pre-commit-config.yaml`: Pre-commit hooks for ruff, ESLint, Prettier, and vue-tsc
  - `.github/workflows/ci.yml`: GitHub Actions workflow for automated checks on push/PR
  - `.editorconfig`: Cross-editor formatting standards (2-space indent, LF, UTF-8)

### Changed

- `backend/app/main.py` — Registered timeline router at `/timeline` prefix
- `frontend/src/config/config.ts` — Added `TIMELINE_EVENTS` and `TIMELINE_GENERATE` endpoints

### Technical Notes

- **Storage**: Timeline events are stored in-memory only. Events are lost on server restart.
  Database persistence is planned for a future release.
- **LLM dependency**: Event extraction requires Ollama running with the Ministral-3B model.
  If Ollama is unavailable, the extractor returns an empty list.
- **Speaker diarization**: Optional. Requires a HuggingFace token (`HF_TOKEN` in `.env`)
  and acceptance of pyannote/speaker-diarization-3.1 terms.
- **PyTorch 2.6+**: The `lightning_fabric` checkpoint loader is patched to use
  `weights_only=False` for compatibility with pyannote checkpoint files.
