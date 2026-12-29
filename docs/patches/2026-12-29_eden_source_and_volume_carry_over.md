# 2026-12-29: source and volume carry over between episodes

Source change only. The version stays at 1.1.0 and the installer has not been rebuilt.

## Why
- With a hand-picked anime source, the bridge searched that source for the title again on every episode.
- If a picked anime source did not have the title, playback stopped with an error.
- Volume was never saved, so every new video started at full volume.

## Changes
- `services/anime_bridge/main.py`: which show a title is on each source is remembered for 6 h. A failure forgets it, so the
  next try searches again.
- `web/app.js`, anime and shows:
  - A picked source is asked first for every episode and title until it is changed. If it has nothing, Auto steps in, the
    player says so, and that source is not asked again for that title for 10 minutes. The saved choice is kept.
  - On Auto, a series starts with the source that played its last episode. If that finds nothing, or takes over 8 s,
    all sources are asked and the first answer wins. For anime, Auto prefers the same server among those found.
  - The last server is remembered for the 60 most recent titles. A show stream that breaks is forgotten.
  - Volume and mute are saved and shared by anime and shows. Other open Eden tabs follow volume, mute and the anime source.
- No new tool: Eden's own play commands use the same player, so they follow the same rules.

## Tests
- New `tests/test_source_carry_over.py` runs the choosing code from `app.js` in Node, plus the bridge's memory.
- `tests/test_anime_bridge.py` clears that memory between tests, so one test cannot answer for the next.
- Browser check on a test copy with stand-in sites: picked source, auto-next, missing title, volume, mute and two tabs.
- Full suite: 1504 passed, 3 skipped, 3 failed, on battery in eco mode with the processor at 100%. The three are timing tests (chat rate limit, two desktop tray start-ups) in code this change does not touch. Their rerun had not finished when this was committed.

## Not checked
- Real streaming sites, and the installed desktop app.
- Saved choices belong to one device; they are not synced through the account.
