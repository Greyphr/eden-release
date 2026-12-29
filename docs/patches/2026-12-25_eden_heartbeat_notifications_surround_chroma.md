# Heartbeat notifications, dated reminders, 5.1.4 surround, Razer Chroma, and Electron popups (1.0.9)

## What changed

### Dated reminders and heartbeat notices
- **Dated reminders.** `todos` gained `due_at` (schema version 23, with migration from 21/22). `eden/reminders.py` adds `parse_due` (ISO date+time, local date-only rejected, past rejected with a 60s grace, naive times read in Eden's timezone) and `format_due`. The panel's `POST /api/todos` and system prompt now carry the due time; `GET /api/notifications` exposes `due_at` and a formatted due label; the panel converts the picker value to ISO (`toISOString`) before posting.
- **Reminder dedupe with dates.** `TodoStore.add_once` treats the same text at a different time as a distinct reminder, and adds the date to an existing undated open reminder instead of duplicating it. `add_reminder` / `list_reminders` accept/return `due`.
- **Reminder safety net runs after the model turn.** `ChatAgent` now saves an automatic reminder from the text only when the model did not call `add_reminder`, so a dated model-saved reminder is not duplicated by an undated heuristic copy. Offline fallback still saves it.
- **Heartbeat** (`eden/heartbeat.py`): a background loop every 30s checks due reminders (once, within 24h) and serious system alerts (once a day per alert, excluding update alerts) and records notices in the new `notices` table (unique per user/key, 30-day retention). Manga watch runs on a separate 15-minute cadence, checks up to 40 stale followed titles per pass, records `New chapter` notices, and respects household/manga feature settings. `enabled` false suppresses all popups; quiet hours hold everything except reminders. Notices are only delivered once and reminders are suppressed if the todo was completed first.
- **API.** New `GET /api/notices`, `POST /api/notices/{notice_id}/delivered`, `GET /api/notify-settings`, `PUT /api/notify-settings` (CSRF/mutating; switches + quiet hours validated 0–23). Heartbeat starts/stops with the app lifespan in `eden/api.py`.
- **Notify tools.** `get_notification_settings` and `set_notification_settings` registered through the PolicyGateway (`eden/tools/notify.py`), documented in `docs/EDEN_TOOLS_AND_FUNCTIONS.md`.
- **Panel settings.** Settings › General has a "Desktop popups" row (enabled, reminders, new chapters, system problems for owner, quiet start/end selects). The panel polls `/api/notices` every 20s even while hidden in the tray and posts delivered back after showing.

### Desktop popups and Razer Chroma
- **Electron notifications.** `electron/main.js` handles `notice:show` (trusted renderer only, title/body length-capped, click focuses/restores the main window, keeps Notification references alive) exposed as `window.edenDesktop.notify` via `preload.js`.
- **Razer Chroma lighting.** New `electron/chroma.js` talks to the local Razer Synapse Chroma SDK REST endpoint, opens a session on demand, sends a 22×6 video-sampled keyboard grid plus static colours for mouse/mousepad/headset/keypad/chromalink, validates pixels, enforces localhost-only returned session URIs, throttles retries, releases the session on idle or app quit, and is wired through `chroma:show` / `chroma:stop` IPC (trusted renderer only). `electron/package.json` includes `chroma.js` in build files.
- **Panel toggles.** Anime and Shows player action bars gained "Razer lights" (desktop only) and "5.1.4 surround" buttons; preferences persist in `pref`.

### Virtual 5.1.4 surround + EQ (Anime/Shows players)
- Added a Web Audio graph (`buildSurround`) for headphone playback: stereo input upmixed to ten virtual positions (front/surround/top front/top rear/centre) via HRTF panners with small delays and high-pass filters, a low-passed "`.1`" channel, a compressor, a four-band EQ and headroom gain. Only applied to same-origin/blob media and created on first use; drops closed players from the map.

## Tests
- `python -m ruff check eden/agent.py eden/api.py eden/db.py eden/persona.py eden/reminders.py eden/todos.py eden/tools/builtin.py eden/heartbeat.py eden/tools/notify.py tests/test_analytics_store.py tests/test_api.py tests/test_memory_receipts.py tests/test_reminders.py tests/test_tool_features.py tests/test_heartbeat.py tests/test_reminder_due.py` — pass.
- `node --check` on `web/app.js`, `electron/main.js`, `electron/preload.js`, `electron/chroma.js`, `electron/discord.js` — pass.
- `python -m pytest -q tests/test_heartbeat.py tests/test_reminder_due.py tests/test_reminders.py tests/test_tool_features.py tests/test_memory_receipts.py tests/test_analytics_store.py tests/test_api.py` — 91 passed.
- `python -m pytest -q tests/test_web_panel.py tests/test_autonomy.py tests/test_electron.py` — 89 passed.
- New tests: `tests/test_heartbeat.py` (quiet hours, due reminder once/delivered once, completed reminder suppressed, quiet-hour filtering and switches, cross-user delivery protection, new manga chapter once, running loop start/stop), `tests/test_reminder_due.py` (parse_due validation/timezone, store dedupe/dates, checkin count, tool due time, model dated reminder no duplicate, old DB migration). Updated schema-version assertions and reminder/open-tool tests for the new fields and tools.
- New tests in `tests/test_api.py`: dated reminder round-trip through `/api/todos` and `/api/notifications`, notify settings + notices endpoints.

## Notes / follow-ups
- Version remains `1.0.9`; no installer rebuild performed for this batch; full pytest not rerun (targeted suites above).
- Reminder popups require the desktop app (`window.edenDesktop.notify`); the panel only polls notices in the desktop shell.
- Razer lighting requires Razer Synapse running with the Chroma SDK enabled; the panel shows a one-time hint if it cannot connect.
- 5.1.4 surround is headphone virtualisation, not Dolby Atmos decoding, and does not affect Spotify/YouTube inside their own frames.
