# Eden 1.1.0 - anime bridge timeout fix and Western cartoon filter (2026-12-28)

**Date:** 2026-12-28
**Type:** Fix
**Version:** 1.1.0

## Summary

Fixed the "Anime bridge could not be reached." error on `/search` and `/details` and expanded the filter that hides non-anime Western cartoons from anime catalogues.

## Root cause

Live `server.log` showed `/anime-bridge/airing` returning 200 OK while `/anime-bridge/search` and `/anime-bridge/details` timed out at the client's 45 s `BRIDGE_TIMEOUT_S`, producing the generic "Anime bridge could not be reached." message. Unlike `/airing` and `/genre`, `/search` and `/details` had no `within_budget` cap, so slow KAA mirrors (301 redirect chains retried across mirrors) plus AniWatch/HiAnime/AllAnime could outrun the caller.

## Changes

- `services/anime_bridge/main.py` — wrap `/search` (`within_budget(asyncio.gather(...))`) and `/details` (`within_budget(_details(session))`) in the 15 s `SOURCE_BUDGET_S` cap so the bridge returns a clear 502 detail well within the client's 45 s timeout.
- `services/anime_bridge/main.py` — expanded `NOT_ANIME` with additional Western cartoons seen in AniWatch's catalogue (Gravity Falls, Phineas and Ferb, Timon and Pumbaa, Blood of Zeus, Marvel's Hulk), applied `not_anime()` across catalogue parsers and HiAnime search, and restricted AllAnime `/search` to `"countryOrigin": "JP"`.
- `eden/anime.py` — `_bridge_json()` now reports `httpx.TimeoutException` as "The anime source took too long to answer. Try again shortly." without retrying (a second wait would still outlast the browser's 60 s limit); connection failures keep the existing "Anime bridge could not be reached." message.

## Verification

- `python -m pytest -q tests/test_anime_bridge.py tests/test_anime_panel.py` — 119 passed.
- Full `python -m pytest -q` — 1457 passed, 1 skipped, 39 warnings.
- Clean rebuild via `scripts/build_installer.ps1` (`build-installer-2026-12-28c.out.log`, EXIT=0); smoke test passed at `http://127.0.0.1:57144`.
- Clean-env frozen `dist/eden.exe` smoke: `/api/health` 200, `/anime-bridge/health` 200 `{"ok":true,"bases":["https://kaa.lt"]}`.
- VMP cached signature valid (1298 days left); NSIS installer signing skipped.

## Output

- `dist/eden.exe` — 249,749,509 bytes.
- `electron/dist/Eden.Setup.1.1.0.exe` — 364,918,512 bytes, SHA-256 `2DCFB53759749140FA84D5276ADB375F63E4FFDD3C56A4844FF9F615E44DFF11`.
- `electron/dist/Eden.Setup.1.1.0.exe.blockmap` — 379,033 bytes.
- `electron/dist/latest.yml` — version `1.1.0`, size 364918512, sha512 `T7Q8neypcFpvFecODucxaJTtdZ9wH2zgVNW3S3eo18kZfM0nEuqZPQt6UFD0TsvAd6PRhC5lLWY9xs8z0THbVA==`, releaseDate `2026-12-28T14:57:24.350Z`.
