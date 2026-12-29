# Cinejoy shows source integration

- Added `Cinejoy` as a first-class shows-bridge provider in `services/shows_bridge/main.py`.
- Provider flow: fetch/pin Cinejoy `crush.wasm` (SHA-256 checked), seal requests via `services/shows_bridge/cinejoy_seal.mjs` (Node + WebAssembly), call `api.wing.st/g`, decrypt AES-GCM envelope, extract HLS/direct candidates, validate, then proxy through existing `/media` token flow.
- Wired Cinejoy into provider selection: added to `API_HOSTS`, `PROVIDERS`, and the auto-fallback chain (first in wave order, before HydraHD).
- Added Docker support for the Node helper by installing `nodejs` in `services/shows_bridge/Dockerfile` and copying `cinejoy_seal.mjs`.
- Updated `tests/test_shows_bridge_sources.py` to account for Cinejoy being first in the provider wave.

Notes:
- Cinejoy integration uses the public resolver endpoints observed from `cinejoy.pk` / `api.wing.st` and a pinned encoder hash (fail-closed on hash mismatch).
- Existing TMDB-based catalog/search in Eden remains unchanged; Cinejoy is used as a stream source provider.
