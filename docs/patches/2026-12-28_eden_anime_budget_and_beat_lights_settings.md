# Eden - anime catalogue timeout budget and beat lights in Settings (2026-12-28)

**Date:** 2026-12-28
**Version:** 1.1.0

## Summary

Fixes for slow anime catalogue responses and moving the Beat lights toggle from the music player into Settings.

## Files changed

- `eden/anime.py` — do not retry on `httpx.TimeoutException`; a second wait would outlast the browser's 60 s limit.
- `services/anime_bridge/main.py` — add `SOURCE_BUDGET_S = 15.0` and `within_budget()` around catalogue sources (`genre`, `airing`), and `not_anime()` filtering to hide Western cartoons (e.g. Fast & Furious Spy Racers) from anime cards; configurable via `ANIME_HIDE_TITLES`.
- `web/app.js`, `web/index.html`, `web/style.css` — move Beat lights to a Settings switch (`#beat-row`, `#beat-toggle` checkbox), save preference in `player.beat`, and update the `beatLightsSet` note.

## Verification

- `python -m pytest -q` — 1452 passed, 1 skipped (39 warnings).
