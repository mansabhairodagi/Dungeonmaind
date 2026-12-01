# Map API

The map API builds, serves and edits the geographic map of a session. Places come from
the timeline's location entities; links come from the visit order and from spatial
relationships spoken in the transcript.

All endpoints take a `session_id` (query parameter or JSON body). Reads accept any session.
Generating, deleting and every edit need the **active** session (`409 Conflict` otherwise)
and the **leader** (`403 Forbidden` otherwise). The leader is identified by the
`X-Player-Id` header or the `actor_id` query parameter.

After `POST /map/generate`, `DELETE /map` and every edit, the backend publishes a `map_updated` event with the
new graph on the player WebSocket, so every open Map and Timeline page updates without a
refresh.

| Group | Endpoints |
|-------|-----------|
| Read | `GET /map`, `GET /map/locations`, `GET /map/edges`, `GET /map/locations/{id}/edges`, `GET /map/locations/{id}/events`, `GET /map/events/{id}/location(s)` |
| Recording link | `GET /map/locations/{id}/mentions` (transcript moments that name a place), `GET /map/transcript` (transcript lines with the places they name) |
| Build | `POST /map/generate` (rebuild from the timeline and reapply DM corrections), `DELETE /map` |
| DM corrections | `POST /map/overrides/rename`, `/merge`, `/split`, `/connect`, `/disconnect` |
| Spatial relationships | `POST /map/relationships`, `DELETE /map/relationships` |

## Router

::: app.api.routers.map

## Schemas

::: app.base_models.map_base_models
