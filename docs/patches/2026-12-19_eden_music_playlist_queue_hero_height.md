# Eden Music: shorter hero carousel and playlist queue playback (2026-12-19)

## Changes
- Reduced the Music Overview hero (`#sp-stage` / `.sp-hero`) height:
  - Desktop `min-height` changed from `clamp(430px, 54vh, 540px)` to `clamp(360px, 44vh, 430px)` with tighter padding and carousel inset.
  - Mobile `min-height` reduced from `clamp(340px, 52vh, 440px)` to `clamp(310px, 44vh, 370px)`.
- Playing a playlist now sends the playlist's ordered tracks (up to 100) as the Spotify playback `uris` list, so the first track plays and the remaining songs are queued automatically instead of only sending a playlist context.
- Playing a track row inside a playlist starts from that track and queues the rest of the playlist after it.
- Carousel now merges the active playlist's upcoming tracks after the current track before appending Spotify's queue tracks, so playlist songs appear on the stage without manual queueing.
- `/api/spotify/play` allows up to 100 `uris` (Spotify's playback API limit).
- `shape_player` now returns the active playback `context` URI (validated playlist/album/artist context) and the panel tracks it for playlist context loading.
- Cleared stale playlist context when playing standalone songs/top tracks so the carousel does not show unrelated tracks from an older playlist.

## Files changed
- `web/app.js`, `web/style.css`
- `eden/api.py`, `eden/music.py`
- `tests/test_spotify_panel.py`, `tests/test_web_panel.py`

## Verification
- `node --check web/app.js` passed.
- `python -m ruff check eden/api.py eden/music.py tests/test_spotify_panel.py tests/test_web_panel.py tests/test_youtube_panel.py` passed.
- Full `pytest` suite: **1118 passed, 39 warnings**.

No commit, push, or installer rebuild was performed.
