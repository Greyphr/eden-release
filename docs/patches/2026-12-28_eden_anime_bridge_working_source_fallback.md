# Eden 1.1.0 - anime bridge working-source fallback (2026-12-28)

**Date:** 2026-12-28
**Type:** Fix
**Version:** 1.1.0

## Summary

Fixed anime playback regression where the player page opened after ~10 s and then showed "episode not found" even for previously played titles. Search returned "nothing found" and details/episodes returned 502 "the anime source took too long to reply" whenever AniWatch's `/details` endpoint was slow or unreachable.

Also fixed titles (e.g. Tower of God, Witch Hat Atelier) being matched to an AllAnime session (`aa-...`) whose detail/episodes endpoints return no episodes, showing "no episode yet" on the profile page. Cross-source fallback in `/episodes` now searches the title on all sources and returns episodes from the first source that has them.

## Root cause

`services/anime_bridge/main.py` used a single shared `SOURCE_BUDGET_S` (15 s) across all catalogue sources via `asyncio.gather(..., return_exceptions=True)`. Because `gather` waits for every coroutine, one slow upstream (AniWatch `/details` taking 15+ s) consumed the entire budget and discarded results from fast sources (HiAnime, KAA, AllAnime). The result was empty search results and 502s for details/episodes even though other sources had real streams. Live `server.log` showed AniWatch `/details` returning `ReadTimeout` while HiAnime `/episodes` and `/sources` returned 200 OK with real HLS streams — an upstream outage, not a code regression.

The `aa-...` session issue: `PER_SOURCE_BUDGET_S` was initially 14.0 s, shorter than the old 15 s budget. Slow sources (KAA, AniWatch) needing 14–15 s were cut off, so fast-but-incomplete sources like AllAnime won search results for titles they couldn't actually play. Additionally, `/episodes` returned empty rows from AllAnime without falling through to other sources.

## Changes

- `services/anime_bridge/main.py` — added `PER_SOURCE_BUDGET_S = 15.0` and `within_source_budget()`/`try_source()` helpers. Each source now runs under its own independent 15 s timeout; a slow or failing source no longer starves the others. `/search`, `/details`, and `/episodes` fall through to the next source on any exception, with HiAnime → AniWatch → KAA → AllAnime → slug-from fallback ordering.
- `services/anime_bridge/main.py` — `/episodes` no longer returns empty rows from AllAnime; when a source has no episodes for a title, it falls through to the next source (slug-from).
- `services/anime_bridge/main.py` — `/episodes` now accepts a `title` parameter and calls `_episodes_by_title()` as a cross-source fallback: when the session's own source has no episodes, it searches the title on KAA → HiAnime → AniWatch → AllAnime and returns episodes from the first source that has them.
- `web/app.js` — passes `title` to `/anime/episodes` API calls so cross-source fallback can look up titles on other sources when the session's source has none.
- `tests/test_anime_bridge.py` — `test_search_and_details_are_budget_capped` now monkeypatches `PER_SOURCE_BUDGET_S` (read at call time inside `try_source`) and asserts the 502 "too long" response only when every source is slow.

## Verification

- `python -m pytest -q tests/test_anime_bridge.py tests/test_anime_panel.py tests/test_anime_hls_stream.py tests/test_media_retries.py` — 123 passed.
- Full `python -m pytest -q` — 1455 passed, 3 skipped.
- Live upstream check: AniWatch `/watch/` detail pages time out via both `httpx` and `curl_cffi`; HiAnime `/watch/` has 301 redirect loops but `/episodes` and `/sources` return real HLS streams; KAA mirrors are in redirect loops. Per-source fallback means playback works whenever any source is available.

## Output

- `electron/dist/Eden.Setup.1.1.0.exe` — SHA-256 `CE0C2447399582D4AD091E7BBDD29A779CC24BD7C798A0167D51CD88DF6F76F7`, rebuilt via `scripts/build_installer.ps1` (exit 0); smoke test passed; VMP cached signature valid (1297 days left).
- `latest.yml` — version `1.1.0`, releaseDate `2026-12-28T21:29:06.359Z`.

## Not added: anime.nexus

Investigated adding anime.nexus as a source per user request. Direct access to `https://anime.nexus/` returns Cloudflare 403 on `/watch/` routes. No discoverable public API endpoints exist in client-side TSR JavaScript. Could not integrate anime.nexus as a catalogue source without an authenticated/unblocked API. Suggested alternatives: any source without Cloudflare bot protection that exposes a public JSON API.

## Git

- Commit `d04daef` — cross-source fallback in `/episodes` + `title` parameter in frontend
- Commit `3d4c39f` — patch note update
- Pushed to `origin/main`
- Installer rebuilt `B1C9939D2EB7A705997CCE22D7F50B76EEC71D4768EFCC7C0CA95A87BD8F3E5E`
