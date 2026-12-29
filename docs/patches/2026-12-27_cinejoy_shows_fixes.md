# Eden patch notes — 2026-12-27

## Cinejoy shows source fixes

**Files changed**
- `services/shows_bridge/main.py`:
  - `_cinejoy_seal()`: kills and reaps the per-request `node` subprocess when the 10 s seal timeout fires, instead of abandoning a lingering node process on every hung resolution. Console-hiding flags (`CREATE_NO_WINDOW` + `STARTF_USESHOWWINDOW / SW_HIDE`) were already present and correctly forwarded through asyncio's Windows transport to `CreateProcess`.
  - `_cinejoy_node()`: now also checks common Windows install paths (`C:\Program Files\nodejs\node.exe`, `C:\Program Files (x86)\nodejs\node.exe`, `%LOCALAPPDATA%\Programs\nodejs\node.exe`, `%APPDATA%\npm\node.exe`) when `node` is not on PATH, so the seal subprocess can start even when `node` isn't in the Eden desktop process environment.
  - `_cinejoy_get_wasm()`: on SHA-256 mismatch the error now reports the actual digest alongside the expected pin (`Got {digest}, expected {CINEJOY_WASM_SHA256}`), so you can update the constant if the server's `crush.wasm` changed.
  - `_cinejoy_candidates()`: now accepts `stream`, `streams`, or `results` keys (or a bare list) from the decrypted envelope, instead of only `stream` — the resolver may return streams under a different key, which previously caused empty results even when Cinejoy had the title.
  - `try_server()` (inside `_fetch_cinejoy`): detailed step logging (seal OK, resolve OK, status, data type/keys, candidate count, rows count) so the exact failing substep is visible in the Eden desktop logs when Cinejoy returns empty.
- `web/app.js` — `showsPlay()`: when a hand-picked provider returns no sources, the preference and the provider dropdown now both revert to `opts.previousProvider` (previously only the preference reverted; the dropdown kept showing the failed provider, so the UI lied and the picked source never appeared to take effect).

**Symptoms addressed**
- "Spams cmd windows": each Cinejoy resolution spawns a `node` console process (Cinejoy is first in the source wave, so every Auto player load hits it too). The spawn is flagged hidden; if flashes still appear on a given machine they come from per-request console creation in the sealed-request pipeline, which this code already attempts to suppress. Cinejoy cannot break the other providers — `try_fetch` isolates its failures and the wave falls through to HydraHD etc.
- "Doesn't change sources": picking Cinejoy asks only Cinejoy; if its resolver returns nothing (pinned wasm hash mismatch, `node` unavailable, or `api.wing.st/g` error) the bridge answers 404 "That source doesn't have this one" and the player keeps the current source by design. The picker now consistently reverts on failure instead of showing a mismatched provider.

**Tests**: `tests/test_shows_bridge_sources.py tests/test_shows_bridge_movies.py` — 20 passed.

**Installer rebuild**: `scripts/build_installer.ps1` ran successfully (exit code 0).
- PyInstaller built `dist/eden.exe` (238.2 MB) and smoke test passed (`http://127.0.0.1:55692` — health ok, panel served).
- electron-builder packaged the NSIS installer (signing skipped — no code-signing cert configured; block map written).
- Output: `electron/dist/Eden.Setup.1.1.0.exe` (364,902,574 bytes), sha256 `2ba3a7b071de4c6c87c1e0f2031321d85ca6feb4bb1ed016deba88c8a458097b`; `latest.yml` updated to version 1.1.0, sha512 `mRSnMPn5AH51d/vAbRqZ9zTcJWw/XPzxkjL1v4VnZAsu5yM23fxExHzt6N+06kZXZTZ6Vla+G5zSZHYD1Kcjew==`, releaseDate 2026-12-27T01:53:55.908Z.
- Build log: `build-installer-2026-12-27b.out.log`.

**Not verified end-to-end**: this environment is headless (no console visibility to reproduce) and network access to `api.wing.st` is blocked, so the seal → resolver flow couldn't be exercised live. If Cinejoy still never yields sources, the first things to check are `node` being on PATH in the Eden desktop context and `CINEJOY_WASM_SHA256` matching the downloaded `crush.wasm` (fail-closed on mismatch).
