# Eden PiP pop-out fullscreen restore fix

**Date:** 2026-12-26
**Type:** Bug fix

## Summary

Fixed the video player fullscreen control disappearing after using the desktop PiP pop-out and returning to the page.

## Root cause

Pop-out moved playback into a separate OS window by closing the in-app player (`closeShowsPlayer/closeAnimePlayer`), which removed the player/frame state.

## Changes

- `web/app.js`: desktop pop-out now keeps the in-app player mounted and hides only the video element (replaced by a placeholder) while the external window owns playback; on `Back to Eden`/close it restores the video element, time, and playback state, switches to the owning tab, and re-enters fullscreen when it was active before pop-out.
- `electron/main.js`: on `Back to Eden` control, focuses/restores the main Eden window.
- `web/app.js`: clears pop-out state on normal player close.

## Notes

- Native browser PiP fallback path unchanged.
