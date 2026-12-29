# Spotify stage swipe, cover preload, optimistic play and album play buttons (1.0.9)

## What changed
- **Touch swipe on now-playing cards.** Both the Overview stage and full-screen carousel (`sp-stage-carousel`, `sp-fs-carousel`) accept a horizontal one-finger swipe (`touchstart`/`touchcancel`/`touchend`, threshold 45px and horizontal dominant) to jump to a random other song in the current playlist context or stage list (`spotifyPlayRandom`); vertical swipes and taps are left alone. `touch-action: pan-y` added to `.sp-carousel` and `.sp-fs-carousel` so horizontal swipes are not cancelled by the browser.
- **Faster cover loading.** `.sp-scroll` now hides its scrollbar (`scrollbar-width: none`). Now-playing cards preload the next stage covers (`preloadStageArt`, first 8 images via `new Image()`) and the main card image no longer uses `loading="lazy"` so changing tracks does not flash blank.
- **Optimistic "play now".** `playTarget` applies the chosen track/cover to the player immediately for non-queue plays and restores the previous state (`undo`) if Spotify returns an error or the request fails; success keeps the immediate state.
- **Play button on album cards.** `mediaCard` now appends the round `.pl-play` button for album cards (artist discography) and routes card clicks through it, matching playlist cards.
- **Background art refresh interval** lowered from 15 to 10 minutes (`SP_ART_REFRESH_MS`); `tests/test_spotify_art_refresh.py` updated to the new constant.

## Tests
- `python -m ruff check tests/test_spotify_art_refresh.py` — pass.
- `node --check web/app.js` — pass.
- `python -m pytest -q tests/test_spotify_art_refresh.py tests/test_web_panel.py tests/test_spotify_panel.py` — 116 passed.

## Notes
- Version remains `1.0.9`; full pytest not rerun for this delta.
