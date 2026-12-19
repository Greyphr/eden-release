# Eden Shows/Movie player: remove quality buttons and add source selector (2026-12-19)

## Change
- Removed the old quality-labeled source buttons (`#shows-sources`) from the Shows player. The **Quality** dropdown (`#shows-quality`) is kept for selecting HLS quality levels (Auto/1080p/720p/etc.), including automatic selection and remembered `shows.quality`.
- Added a separate **Source** dropdown (`#shows-provider`) to the shared Shows/Movie player controls. It lists the available servers from the current source response, groups duplicate servers to their best sorted stream, and switches playback through the normal source loader.
- The source selector works for both TV shows and movies (both use `showsPlay`) and stays in sync when the audio version (Sub/Dub) changes or when playback falls back to another source.
- Updated fallback errors to say "Try another source."

## Files changed
- `web/index.html`
- `web/app.js`
- `tests/test_shows_features.py`

## Verification
- `node --check web/app.js` - passed.
- `python -m ruff check tests/test_shows_features.py` - passed.
- Focused pytest (`tests/test_shows_features.py tests/test_web_panel.py tests/test_shows_bridge_movies.py tests/test_shows_play_match.py tests/test_anime_panel.py`) - 148 passed.
- Full `pytest` suite - 1120 passed, 39 warnings.
