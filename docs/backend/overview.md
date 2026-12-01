# API Overview

The Dungeon M-AI-nd API is built with FastAPI. All endpoints are documented below with auto-generated references from source code docstrings.

## Base URL

```
http://localhost:8000
```

## WebSocket Endpoint

```
ws://localhost:8000/ws/players
```

## Sessions

The backend runs one session at a time. Clients read its key from `GET /session/current`
and send it as `session_id` with timeline, map, transcription and question requests.
Requests that write answer `409 Conflict` when the key is not the active session.
See [Session API](routers/session.md).

## Leader-only endpoints

Map generation, map deletion and all map edits are for the leader (Dungeon Master) only.
The frontend sends the leader's player id in the `X-Player-Id` header and as the
`actor_id` query parameter. Other players get `403 Forbidden`.

## WebSocket events

Besides the player presence events (`player_joined`, `player_left`, `player_updated`),
the backend publishes `map_updated` with the new map graph after `POST /map/generate`,
`DELETE /map` and every map edit, so all open Map and Timeline pages update without a refresh.

## OpenAPI

Interactive API documentation is available at:

- **Swagger UI**: `http://localhost:8000/docs`
- **ReDoc**: `http://localhost:8000/redoc`
