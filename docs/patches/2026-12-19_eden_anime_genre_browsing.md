# Eden anime genre browsing (2026-12-19)

## Change
- Added **Browse by Genre** to the Anime panel, matching the Shows genre shelf:
  - Genre chips (including **Romance**), a full-width result grid, status text, and a **Load more** button.
  - Remembers the last selected anime genre per browser (`anime.genre` preference).
  - Hides while searching or viewing a title, and returns when going back to the catalogue.
- Added anime genres in `eden/anime.py` and `services/anime_bridge/main.py`:
  - Action, Adventure, Comedy, **Ecchi**, Drama, Fantasy, Horror, Mystery, **Romance**, Sci-Fi, Slice of Life, Sports, Supernatural, Thriller, Mecha, Music, Psychological, Isekai, School.
  - Bridge `/genre` checks AniWatch genre pages first and falls back to HiAnime genre pages; sessions remain native to whichever catalogue supplied the card.
  - Results are paginated and capped at 5 pages; Eden caches genre pages with bounded caches and single-flight coalescing.
- Added Eden API routes:
  - `GET /api/anime/genres` returns the genre list.
  - `GET /api/anime/genre?genre=...&page=...` returns paginated genre results, household-only and rate-limited.
- Added the `anime_genre` PolicyGateway tool under the existing `anime` feature so Eden can list genre picks in chat/voice requests.
- Added tests for bridge genre parsing/fallback/validation, Eden genre endpoint/cache/guards, the `anime_genre` tool, and the panel shelf wiring.

## Verification
- `node --check web/app.js` — passed.
- `python -m pytest -q --tb=short tests/test_anime_bridge.py tests/test_anime_panel.py tests/test_web_panel.py tests/test_tool_features.py` — 168 passed.
- `python -m ruff check eden/anime.py eden/tools/anime.py services/anime_bridge/main.py tests/test_anime_bridge.py tests/test_anime_panel.py` — passed.
- Full `pytest` suite: 1117 passed, 39 warnings.
