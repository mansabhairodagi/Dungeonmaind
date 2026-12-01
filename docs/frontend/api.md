# API Layer

TypeScript functions for communicating with the backend.

## Players API

Exported functions:

- `joinSession` — POST /players (create player)
- `leaveSession` — DELETE /players/{id}
- `listPlayers` — GET /players
- `updateMaxHp` — PATCH /players/{id}/health/max
- `damagePlayer` — POST /players/{id}/damage
- `healPlayer` — POST /players/{id}/heal
- `patchPlayerAbility` — PATCH /players/{id}
- `kickPlayer` — POST /players/{id}/kick
- `postPlayerVoiceprint` — POST /players/{id}/voiceprint
- `checkPlayerExists` — GET /players/join/check
- `getGroupState` — GET /players

## Timeline API

Exported functions:

- `listEvents` — GET /timeline/events
- `getEvent` — GET /timeline/events/{id}
- `deleteEvent` — DELETE /timeline/events/{id}
- `clearSessionEvents` — DELETE /timeline/events
- `generateEvents` — POST /timeline/generate (reads the saved transcript; does not run Whisper again)

## Map API (`mapAPI.ts`)

Exported functions:

- `getMap` — GET /map/locations + GET /map/edges (builds the graph for one session)
- `generateMap` — POST /map/generate (leader only)
- `renamePlace` — POST /map/overrides/rename
- `mergePlaces` — POST /map/overrides/merge
- `splitPlace` — POST /map/overrides/split
- `connectPlaces` — POST /map/overrides/connect
- `disconnectPlaces` — POST /map/overrides/disconnect
- `getPlaceEvents` — GET /map/locations/{id}/events
- `getPlaceMentions` — GET /map/locations/{id}/mentions
- `getTranscript` — GET /map/transcript
- `tagRelationship` — POST /map/relationships (leader only)
- `untagRelationship` — DELETE /map/relationships (leader only)
- `graphFromLocationsAndEdges`, `toEdgeType` — turn API responses into map nodes and edges

All map writes send the leader's player id in the `X-Player-Id` header and as `actor_id`.

## Session API (`sessionAPI.ts`)

- `getCurrentSession` — GET /session/current (key of the session the backend is running)
- `startNewSession` — POST /session/new

## Backend Config API

Exported functions:

- `fetchConfig` — GET /config/getConfig
- `submitConfig` — POST /config/changeConfig
