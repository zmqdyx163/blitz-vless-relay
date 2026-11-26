# blitz-proxy

VLESS over WebSocket relay for blitz.cloud (EU, Hetzner).

- `GET /` -> `layero-proxy ok`
- `GET /generate_204` -> 204
- `GET /flclash.yaml` -> FlClash subscription, host taken from the request `Host` header
- `WS /vless` -> VLESS over WebSocket, UUID auth

Listens on `0.0.0.0:$PORT` (blitz sets `PORT=8080`).
