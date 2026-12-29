# Eden PiP pop-out window (outside app)

**Date:** 2026-12-26
**Type:** Feature

## Summary

Made Picture-in-Picture able to exist outside the Eden application window.

## Changes

- `web/index.html`: added `Pop out` buttons (`anime-pip`, `shows-pip`) in Anime/Shows player actions.
- `web/app.js`: added `pipPopout()`; in desktop app opens a real OS PiP window via `window.edenDesktop.pipOpen(...)`, then closes the in-app player owner. Falls back to native video Picture-in-Picture when desktop bridge is unavailable. Added `eden:pip-control` handling for `Back to Eden`/close events.
- `electron/preload.js`: exposed `pipOpen`, `pipControl`, `onPipControl` bridge methods.
- `electron/main.js`: added always-on-top PiP `BrowserWindow` (`pip:open`/`pip:control` IPC), loads a sandboxed data-URL player with the active media URL/time/subtitle cues and sends control events back to main window.

## Notes

- Pop-out is supported in the Electron desktop app (real separate window). Browser mode falls back to native video PiP when supported.
- Media URL is restricted to local/https URLs before opening the PiP window.
