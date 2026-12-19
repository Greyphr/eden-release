# Eden Music: Spotify queue carousel replaces YouTube full-screen hero (2026-12-19)

## Change
- Replaced the Overview hero card (`#sp-stage` / `.sp-hero`) on the Music tab with the queue carousel stage:
  - The currently playing track is the large center card.
  - Up to four songs from the Spotify queue are fanned on the left and right using the carousel layout from the concept mockup.
  - Clicking the center card toggles play/pause; clicking a queue card plays that song.
  - Card art uses the existing same-origin `/api/spotify/art/` proxy, with a graceful fallback when art is missing.
- Added animated transitions between cards: cards are keyed by track and reused, so when playback changes the current card slides/scales to the center while the previous card fades out and queue cards fan into new positions. New cards enter with a scale/fade animation; reduced motion still disables transitions.
- Removed the old full-screen YouTube video player UI and logic (`#npfull`, `#np-expand`, `#npf-*`, `syncVideo`, cue/sync editor, and related CSS). The separate YouTube tab is unchanged.
- Added `GET /api/spotify/queue`, which reads Spotify's `/me/player/queue`, shapes tracks with `music.shape_track_view`, drops the currently playing duplicate and invalid items, and returns up to 30 queue tracks.
- Added queue state (`sp.queue`) and a throttled queue fetch in `app.js`, refreshed on track changes, controls, and opening the Overview section.

## Files changed
- `eden/api.py`
- `web/index.html`, `web/app.js`, `web/style.css`
- `tests/test_spotify_panel.py`, `tests/test_youtube_panel.py`, `tests/test_web_panel.py`

## Verification
- `node --check web/app.js` - passed.
- `python -m ruff check eden/api.py tests/test_spotify_panel.py tests/test_youtube_panel.py tests/test_web_panel.py` - passed.
- Focused pytest (`tests/test_spotify_panel.py tests/test_youtube_panel.py tests/test_web_panel.py tests/test_spotify_art_refresh.py`) - 111 passed.
- Full `pytest` suite - 1118 passed, 39 warnings.
