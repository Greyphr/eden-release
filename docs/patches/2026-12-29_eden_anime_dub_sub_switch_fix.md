# Eden — Anime Sub↔Dub version switch fix (2026-12-29)

## Summary

Fixed the anime player's Sub↔Dub version switcher. The switch UI and backend API worked correctly, but switching audio did not actually change the stream because ZokoAnime serves the **same HLS manifest URL for both Dub and Sub** versions of an episode. The frontend loaded the identical manifest regardless of audio selection, so the browser played the default audio track (usually Sub) even when Dub was selected.

## Root cause

- `web/app.js` `loadHls()` loaded the HLS manifest via `hls.loadSource(source.url)` but never selected a specific audio track from the manifest.
- For ZokoAnime, Dub and Sub sources both resolve to the same `kaa-hls:` token → same `/api/anime/hls?u=` URL → same manifest.
- Hls.js plays the default audio track (usually the original language/Sub), so selecting "Dub" in the version picker changed the UI label but not the actual audio.

## Fix

In `web/app.js` `loadHls()`, after the `MANIFEST_PARSED` event, inspect `hls.audioTracks` and select the matching audio track:

- **Dub**: select the first English/dub audio track that is not the default (default is usually the original language).
- **Sub**: select the first Japanese/original audio track; fall back to auto/default if none matches.

Only applied when `hls.audioTracks.length > 1` (manifests with a single audio track need no selection). Native HLS (Safari, non-Hls.js path) is not affected — the browser handles audio track selection natively there.

## Verification

- All 125 anime tests pass (64 panel + 61 bridge), including 4 new Dub/Sub switch tests:
  - `test_dub_switch_sub_then_dub_then_sub` — full Sub→Dub→Sub flow through the API
  - `test_dub_switch_cache_keys_differ_no_collision` — Sub and Dub use separate cache keys
  - `test_dub_switch_no_dub_available_falls_back_to_sub` — graceful fallback when no Dub exists
  - `test_frontend_pick_logic_selects_dub_when_wanted` — frontend `pick()` logic selects Dub when wanted

## Recommended next step

Ask the user to test the rebuilt installer with **Tower of God** and **Witch Hat Atelier** to confirm the Dub switch now changes the audio. Also test other titles on different sources (HiAnime, KAA, AllAnime) to confirm the switch works across the catalogue.
