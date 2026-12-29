# Shared drop-box files for the coding agent + MCP settings tab (1.0.9)

## What changed

### Share Chat drop-box files with the MCP coding agent
- **Owner-only share toggle in the Chat drop box.** `GET /api/voice/files` now returns `can_share` (true only for the owner); the panel shows a "Share with agent" / "Shared with agent · Stop" button on each drop-box row when allowed. New `POST /api/voice/files/{file_id}/share?shared=<bool>` uses `OwnerMutating` (CSRF + owner role), marks the file shared/unshared in `VoiceFileStore.set_shared`, and writes `voice_file.shared` / `voice_file.unshared` audit entries.
- **Only owner-shared files are visible to the agent.** `VoiceFileStore.shared_files()` returns shared files across drop boxes newest first; `VoiceFile.public()` now includes `shared`. New MCP tool `list_shared_files` lists shared files (name, id, format).
- **MCP tools accept `shared` instead of a path.** `describe_image` and `read_document` accept `shared` (name or id from `list_shared_files`), and reject mixing `shared` with `path`/`image`. Shared images use the stored JPEG/bytes; shared documents page through extracted text using the same `_document_page` path as disk documents. `read_document` inputSchema no longer requires `path` since `shared` can be used.
- **Rate limit + docs.** `list_shared_files` is rate-limited with the other bridge tools; `docs/EDEN_TOOLS_AND_FUNCTIONS.md` documents it.

### Settings: MCP tab + voice layout
- **MCP has its own Settings tab** (`data-settings="mcp"`, owner-only), and the coding-agent bridge card moved out of Integrations into it. `showSettings('mcp')` loads bridge + skills. A `#bridge-unavailable` hint shows when the desktop bridge is unavailable.
- **Spoken greeting row moved** next to the wake row in Voice settings; added `.voice-share` button styling in `web/style.css`.

### Test maintenance
- Updated `tests/test_voice_files.py` metadata assertion for the new `shared` field.
- Updated `tests/test_web_panel.py` theme test to the current theme presets (`blue`, `green`, `mono`, `noir`, `orange`, `custom`) following the earlier custom colour wheel commit.

## Tests
- `python -m ruff check eden/agent_bridge.py eden/api.py eden/voice_files.py tests/test_agent_bridge_api.py tests/test_voice_files.py tests/test_web_panel.py` — pass.
- `node --check web/app.js` — pass.
- `python -m pytest -q tests/test_agent_bridge_api.py tests/test_voice_files.py tests/test_web_panel.py` — 91 passed.

## Notes
- Version remains `1.0.9`; full pytest not rerun for this delta.
