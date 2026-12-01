# Views

## LoginView

The login/join page handles:

- Preflight connection check to backend
- Player join form (name, campaign)
- WebSocket connection on successful join
- Localhost restriction for DM (leader)
- QR code generation for LAN players
- Backend URL configuration

## HomeView

Main game dashboard orchestrating all core gameplay components. Manages WebSocket lifecycle and disconnect handling.

### Sub-components

- **HomeHeader** — Session management: export/import UI, campaign management, rulebook/config dialogs, save/download session, player list
- **SessionOverview** — Simple greeting showing the current player name
- **QuestionSection** — LLM chat interface with streaming response display and markdown rendering
- **RecordingSection** — Audio recording controls with voiceprint readiness check
- **AudioUploadSection** — File-based audio upload for batch transcription
- **RightRail** — Sidebar container
  - **JoinLink** — QR code and join URL for LAN players
  - **DiceWidget** — Dice roller (d4, d6, d8, d10, d12, d20, d100)
  - **AbilitiesSection** — Player abilities display/edit, HP management (damage/heal), voiceprint upload, kick controls

## ConfigView

Configuration page for selecting LLM, transcription, and embedding models. Includes danger zone actions: clear chat, delete transcriptions.

## TimelineView

Interactive timeline event viewer with:

- Filter events by type (combat, exploration, dialog, etc.)
- Event detail expansion
- Generate events from the saved transcript (no new Whisper run); the backend also rebuilds the saved map from the new events
- **Generate Map** button (leader only, disabled until events exist)
- Errors from Generate Events and Generate Map are shown on this page
- Delete individual events or clear all
- Color-coded event categories

## MapView

Schematic map of the places in the current session.

- Loads the map from the backend; falls back to the timeline's location entities when the map API is unavailable
- Shows "Map API unavailable" only when the API is really down
- **Generate Events** button (for every player; for the leader it also rebuilds the map) and **Generate map / Regenerate map** button (leader only); "Regenerate map" once the map has places
- Layout from spatial relationships (`utils/mapLayout.ts`): `north_of` places above, `east_of` places to the right, `inside` places next to their container, `near` places close together, with no overlap. The same graph always draws the same way. Maps without relationships use the journey layout (visit order)
- Selecting a place highlights its links and lists its timeline events and every moment it was mentioned
- Clicking a place plays the session recording from its first mention; each listed mention can be played
- Live updates: applies `map_updated` events from the WebSocket, so changes appear without a refresh

### Sub-components

- **MapEditPanel** — Leader-only DM corrections for the selected place: rename, merge, split (choose which events move to the new place), connect (travel or near) and disconnect
- **MapRelationshipTagger** — Leader-only panel that lists the transcript lines naming the selected place. The leader picks a line, a relationship (near, inside, north/south/east/west) and the other place. Existing relationships can be removed. Tags are saved in `map_overrides.json` and survive regenerating the map

## RulebookView

Interactive rulebook browser with:

- Folder tree navigation
- Markdown content rendering with search highlighting
- Full-text search across rulebook
- Responsive layout

## AboutView

Static about page with project information.
