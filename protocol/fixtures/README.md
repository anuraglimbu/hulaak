# Fixtures

Example payloads for every message type in the [protocol](../README.md). The server, the Android host and the web
client all test against these files, so the three implementations stay in agreement.

- `host/`: host ↔ server. `*.request.json` / `*.response.json` are HTTP bodies; `events.*.json` are SSE events
  written as `{ "id", "event", "data" }`.
- `client/`: client ↔ server, in the same layout.

All phone numbers use the fictional `555-01xx` range, and all tokens are dummies.
When the protocol changes, update the fixtures in the same commit.
