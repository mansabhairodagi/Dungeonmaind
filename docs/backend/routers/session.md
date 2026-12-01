# Session API

The backend runs one game session at a time and owns its key: `draft-<random>` until the
session is saved, `campaign/session` afterwards. Clients read the key from
`GET /session/current` and send it with every timeline, map, transcription and question
request.

Endpoints that write check the key with `resolve_for_write`. A key that is not the active
session gets `409 Conflict`; the frontend then reads `GET /session/current` and retries once.

## Router

::: app.api.routers.session

## Schemas

::: app.base_models.session_base_models

## Session Guard

::: app.api.session_guard
