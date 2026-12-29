# Timeline hover preview for the video players (1.0.9)

## What changed
- **Hover-to-preview on the seek bar.** Added a shared `formatTimelineTime(sec)` and `attachTimelinePreview(frame, video, streamUrl, useHls)` helper in `web/app.js`, wired into both the Anime player (`anime-frame`) and Shows player (`shows-frame`). Moving the pointer over the bottom timeline band of the native `<video controls>` shows a floating 240x135 thumbnail of the scene at the hovered time plus a `m:ss` / `h:mm:ss` timestamp, clamped inside the frame and with `pointer-events: none` so native seeking/volume/fullscreen keep working. The preview hides on pointer leave/cancel or after 2.5s of no movement.
- **On-demand frame rendering.** A second muted `<video>` is created lazily on first hover and renders the frame at the hovered timestamp into a canvas on `seeked`/`loadeddata`. HLS streams use a lightweight hls.js instance pinned to the lowest level with a short buffer; direct/native-HLS streams reuse the same URL. Seeks are debounced (90ms) and deduped so scrubbing does not flood the stream proxy. The preview player and its HLS instance are destroyed in `animeStopHls()` / `showsStopHls()` whenever the video changes or closes.
- **Styling.** Added `.media-scrub`, `.media-scrub-img`, and `.media-scrub-time` rules to `web/style.css` (no inline styles; strict CSP preserved). The helper lives outside the anime-tab block so that block stays free of `.style.` assignments.

## Tests
- `node --check web/app.js` — pass.
- `python -m pytest -q` — 1393 passed, 1 skipped.
- `python -m ruff check tests/test_web_panel.py` — pass.
- New test: `test_video_players_have_a_hover_timeline_scene_preview` in `tests/test_web_panel.py`.

## Notes / follow-ups
- Version remains `1.0.9`; no installer rebuild performed.
- This is a front-end-only change; no new API endpoints, so no new PolicyGateway tool is required.
