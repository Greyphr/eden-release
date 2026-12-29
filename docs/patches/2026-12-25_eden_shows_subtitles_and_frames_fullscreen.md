# Shows subtitles and shared frame fullscreen (1.0.9)

## What changed
- **Shared subtitle cue placement.** New `placeCues(tracks, off)` in `web/app.js` shifts cues from their original times (never compounding), clamps ends to at least 50ms, and pins every cue to `line = 85` with `snapToLines = false`. The anime player now uses it through `applySubOffset`, and the Shows player calls it on track load, track selection, and delay changes.
- **Shows subtitle defaults + delay.** Shows subtitles default to English when no language has been chosen (`/^en/i` language or `/^english/i` label), while an explicit Off choice is still remembered. New `#shows-sub-offset` delay select (-10s to +10s) in the Shows player, remembered per title/season (`shows.subdelay.<type>.<id>.<season>`), disabled when no subtitle tracks exist.
- **Fullscreen targets the video frame.** Anime/Shows fullscreen (`mediaFullscreenTarget`, `mediaToggleFullscreen`, `mediaAutoFullscreen`, close cleanup) now targets `#anime-frame` / `#shows-frame` instead of the outer player, so subtitles and the hover timeline preview stay visible in fullscreen. Guard covers the frame's hidden parent container.
- **Custom fullscreen button.** `attachTimelinePreview` adds a `.media-fs-btn` fullscreen button on the frame, hides the native video fullscreen button (`controlslist="nofullscreen"` + CSS), reserves control-bar padding for it, supports double-click fullscreen, and removes it/listener on teardown. CSS adds `:fullscreen` and `.media-fs-fallback` rules for the frame and touch-device visibility.
- **Docs:** removed the `get_notification_settings` / `set_notification_settings` rows from `docs/EDEN_TOOLS_AND_FUNCTIONS.md` (as present in the working tree).

## Tests
- `python -m ruff check tests/test_anime_panel.py` — pass.
- `node --check web/app.js` — pass.
- `python -m pytest -q tests/test_anime_panel.py tests/test_web_panel.py` — 126 passed.
- Updated `tests/test_anime_panel.py::test_anime_subtitles_stay_at_a_fixed_raised_height` to assert the shared `placeCues` helper and Shows usage instead of the old anime-only inline `cue.line = 85` check.

## Notes
- Version remains `1.0.9`; full pytest not rerun for this delta.
