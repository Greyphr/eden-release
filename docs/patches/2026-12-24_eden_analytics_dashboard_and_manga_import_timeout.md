# Analytics dashboard tab + manga import timeout hardening (1.0.9)

## What changed

### Analytics dashboard (new)
- Added a rule-built survey dashboard (`eden/analytics/dashboard.py`) that turns a cleaned/profiled dataset into cards: chart type chosen by column type (donut/pie/bars/columns/line/compare), timestamp series, coded free-text theme cards when present, personal columns hidden, and small-sample / missing / duplicate / suspicious-row signals. Numbers come from the stored dataset; no row answers are sent to AI.
- Added `eden/analytics/design.py` for the optional "Design with Eden AI" flow. The preview/send payload contains only scrubbed question wording plus per-question metadata (`type`, `answered`, `distinct_answers`, `can_group`, allowed charts) — no answers, no names, no per-answer counts. Personal/hidden terms are scrubbed. Approval is hash-gated (`design_approved` must match the exact preview hash + provider set); the design POST requires the hash and refuses stale previews.
- Added `eden/analytics/timeline.py` to bucket timestamp columns by hour/day/week/month and count empty periods as zero.
- New API routes in `eden/analytics/routes.py`: `GET /api/analytics/datasets/{id}/dashboard`, `GET/POST /api/analytics/datasets/{id}/design`, `PUT /api/analytics/datasets/{id}/layout`. Layout saves only diffs from the automatic/AI layout so future redesigns can still apply.
- New agent tools in `eden/tools/analytics.py`: `analytics_dashboard` (layout-only summary), `analytics_dashboard_edit` (chart/title/hide/wide/position/palette/reset with validation), `analytics_dashboard_design` (refuses unless the person approved the exact preview in the panel).
- Front end: `web/analytics-dash.js` renders the dashboard with DOM/SVG `textContent` (no server HTML injection). Analytics moved from a Settings pane to its own sidebar tab (`web/index.html`, `web/app.js`, `web/style.css`, `web/analytics.js`). Upload name now preserves the file extension so the server detects the file type.

### Manga import (robustness)
- Desktop manga import reads bookmark/history pages 1–30 for reading positions (`eden/api.py` accepts up to 64 page payload entries; reads `history`/`bookmark` + numbered variants). Web manga history now paginates until complete (`/manga/history?limit=200&offset=...`) and the "Continue reading" shelf can expand to show all saved positions.
- Electron manga import (`electron/main.js`) now runs every manga-window `executeJavaScript` through `mangaRun()` with a timeout, adds a 90s overall import deadline, stops still-loading frames before reading, remembers an already-open history page, follows paged history, and uses the MangaFire API script path with timeouts. `MANGA_MAX_PAGES` raised to 30.

## Tests
- `python -m ruff check eden/analytics/timeline.py tests/test_analytics_panel.py eden/analytics/routes.py eden/tools/analytics.py tests/test_analytics_dashboard.py` — pass.
- `python -m pytest -q tests/test_analytics_dashboard.py tests/test_analytics_panel.py tests/test_analytics_tools.py tests/test_manga_panel.py::test_desktop_import_reads_every_history_page tests/test_web_panel.py tests/test_electron.py` — 102 passed.
- `python -m pytest -q tests/test_shows_bridge_sources.py tests/test_shows_bridge_movies.py` — 20 passed.
- Full `pytest` was started before commit; record the final result in the commit/PR context.

## Notes / follow-ups
- No API-route e2e test yet for the new `/dashboard|/design|/layout` endpoints (covered by unit/tool/panel-wiring tests). Worth adding.
- Global `ruff check .` still reports pre-existing issues in committed `tests/test_analytics_e2e.py` and `eden/analytics/clean.py` (not part of this change).
- Version remains 1.0.9. No installer rebuild performed.
