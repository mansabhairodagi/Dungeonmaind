# Stores (Pinia)

## Session Store

Core player and session state management.

- `currentPlayer` — Currently logged-in player
- `players` — All players in the session
- `backendUrl` — Configurable backend URL (persisted in localStorage)
- `sessionId`, `activeSessionId` — Key of the session the backend is running (from `GET /session/current`)
- `campaignName`, `sessionName` — Names used when the session is saved
- `isLeader` — Whether the current player is the leader (Dungeon Master)
- `refreshActiveSession` — Reads the active session key again, for example after a `409 Conflict`
- WebSocket message handlers for join/leave/update events
- Merge/patch logic for player state updates

## Timeline Store

Timeline event state.

- `events` — Array of timeline events
- `eventsByType` — Computed property grouping events by type
- `loading`, `generating`, `error` — Status flags
- Actions: `fetchEvents`, `generateEvents`, `removeEvent`, `clearEvents`

## Map Store

Map graph and selection for the current session.

- `nodes`, `edges`, `sessionId` — The map graph and the session it belongs to
- `loading`, `generating`, `saving`, `error` — Status flags
- `apiStatus` — Whether the map API was reachable on the last load (`unknown`, `up`, `down`); a 404 ("no map yet") counts as `up`
- `dataSource` — Whether the graph came from the backend or from the timeline fallback
- `selectedPlaceId`, `selectedEventIds`, `selectedMentions` — The selected place, its timeline events and its recording mentions
- Actions: `fetchMap`, `generateMap`, `selectPlace`, `clearSelection`, `renamePlace`, `mergePlaces`, `splitPlace`, `connectPlaces`, `disconnectPlaces`
- `applyRemoteGraph` — Applies a `map_updated` graph from the WebSocket; ignores other sessions
- Drops its data as soon as the session changes, so a previous session's places are never shown

## Playback Store

Keeps the audio this browser sent for transcription, so the map can play the recording from the moment a place was mentioned.

- `clips` — Recorded or uploaded audio, each anchored at its start on the session clock (`audio_offset` from the backend)
- `locate` — Turns a session time into a clip and an offset inside it
- `addClip`, `updateClip`, `useSession`, `rekey` — Add clips, forget other sessions, and keep clips when a save renames the session
- Audio lives only in the browser tab; the backend does not keep it

## Recorder Store

Audio recording state using the MediaRecorder API.

- `recording` — Recording state flag
- `audioChunks` — Accumulated audio data
- Chunk rotation (30-second intervals) for live streaming
- Upload to backend on stop; each chunk is placed on the session clock using `audio_offset`
- Answers a `409 Conflict` (session not active) with a clear message
- `transcriptionStatus` — Polling status after upload
- Timer display

## Backend Config Store

Selected model configuration.

- `selectedLLM` — Ollama model name
- `transcriptionModel` — WhisperX model size
- `embeddingModel` — Sentence transformer model
- `embeddingTopK` — Number of results for semantic search
