# Eden Anime player: remove source buttons, keep quality and source selectors (2026-12-19)

## Change
- Removed the `#anime-sources` button strip and its generated source buttons from the Anime player.
- Kept the **Quality** dropdown (`#anime-quality`), the **Source** provider selector (`#anime-provider`), Version, Subtitles, and Sub delay controls.
- Removed the now-unused `.anime-sources` styles.

## Files changed
- `web/index.html`
- `web/app.js`
- `web/style.css`
- `tests/test_anime_panel.py`

## Verification
- `node --check web/app.js` - passed.
- Focused anime/shows/web panel tests - passed.
- Full `pytest` suite - 1120 passed, 39 warnings.
