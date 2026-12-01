# WebSocket

Player presence socket. Clients connect with their player id and receive
`player_joined`, `player_left` and `player_updated` events. After `POST /map/generate`,
`DELETE /map` and every map edit, the backend also sends `map_updated` with the new map graph. The frontend keeps this
socket open for the whole logged-in session, including the Map and Timeline pages.

## Router

::: app.api.routers.ws_players
