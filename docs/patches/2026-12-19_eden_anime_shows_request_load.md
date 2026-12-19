# Eden anime/shows request load and responsiveness (2026-12-19)

## Why
Opening an anime/show detail page prefetched stream sources for every episode in the next 12 seconds, and episode hover/focus plus home-banner priming added more background `/sources` calls. That could exceed Eden's per-minute read limits and produce “Too many requests” while simply browsing.

## Change
- Reduced browser-side prefetch storms in `web/app.js`:
  - Removed the all-episodes source-prefetch loops from anime detail and show-season opening. Only the likely start episode is prefetched.
  - Removed per-episode `pointerenter`/`focus` source prefetch listeners on both anime and show episode buttons.
  - Removed `animePrimeHome`/`animePrimeTitle`/`animePrimeSources`/`animeHoverPrefetch` and `showsPrimeHome`/`showsPrimeTitle`/`showsPrimeSources`/`showsHoverPrefetch` background bursts.
  - Shows detail hydration now uses the shared `showsLoadInfo` helper instead of a duplicate raw request.
- Added server-side response caching and in-flight request coalescing:
  - `eden/anime.py`: cached search results and resolved sources; coalesced identical concurrent details/episodes/airing/search/sources requests through `_singleflight`; included new caches in `prune_caches()`.
  - `eden/shows.py`: cached trending/search/genre/title/season/sources responses in a bounded cache with `_singleflight` coalescing and idle pruning.
- Tuned read-only API limits and parallelized `shows/discover`:
  - `anime_limit` default 20 → 30/min, anime image 60 → 120/min.
  - `shows_limit` default 20 → 30/min, shows sources 15 → 30/min, shows image 60 → 120/min.
  - `/api/shows/discover` fetches its three trending candidate pages in parallel with `asyncio.gather`.

## Verification
- `node --check web/app.js` — passed.
- `python -m pytest -q --tb=short tests/test_anime_panel.py tests/test_shows_features.py tests/test_web_panel.py tests/test_memory_limits.py` — 127 passed.
- `python -m ruff check eden/anime.py eden/shows.py tests/test_anime_panel.py tests/test_shows_features.py` — passed.
- Added tests for browser prefetch-storm removal and anime/shows cache/single-flight coalescing.
- Full `pytest` suite after this change: 1105 passed, 39 warnings.
