# Eden anime genre: add Ecchi (2026-12-19)

## Change
- Added **Ecchi** (`ecchi`) to the anime genre lists in:
  - `eden/anime.py` (`GENRES`, exposed by `/api/anime/genres` and `anime_genre` tool).
  - `services/anime_bridge/main.py` (`ANIME_GENRES`, exposed by `/genres` and `/genre`).
- The Anime panel genre shelf and genre picker receive the list dynamically, so Ecchi appears as a chip automatically.
- Updated genre tests to require Ecchi in both the bridge and Eden API lists.

## Verification
- Live bridge check: `genre('ecchi', 1)` returned 30 results and 5 capped pages.
- `python -m pytest -q --tb=short tests/test_anime_bridge.py tests/test_anime_panel.py tests/test_web_panel.py tests/test_tool_features.py` — 169 passed.
- `python -m ruff check eden/anime.py services/anime_bridge/main.py tests/test_anime_bridge.py tests/test_anime_panel.py` — passed.
- `node --check web/app.js` — passed.
- Full `pytest` suite: 1118 passed, 39 warnings.
