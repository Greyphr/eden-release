# 2026-12-29: faster streaming on slow or unreliable connections

Source change only. The version is unchanged and the installer has not been rebuilt.

## Why
- A new connection to a streaming site costs about 0.4 s more than a reused one, and some never open.
- The anime bridge opened a new connection for every video segment and allowed 30 s for it to connect.
- For TV, the log showed only VidLink answering, and it was in the third group of sources tried.
- VidLink needs an id from `enc-dec.app`, which either answers in about 4-5 s or hangs (5 of 10 calls).

## Changes
- `services/anime_bridge/main.py`: requests share one connection pool. Headers and cookies stay separate per request.
  The public-host and redirect checks are unchanged. Source lookup time is logged.
- `services/shows_bridge/main.py`: idle connections are kept for 60 s (was 5 s). VidLink is asked first for TV.
  Sources that worked in the last 6 h go first; ones that miss 3 times in a row go last for 15 min, but are still tried.
  A slow id request is overlapped by another after 6 s (3 at most, about 22 s in total). Source and subtitle times are logged.
- Both bridges: a connection gets 4 s to open, then one retry. A POST is never repeated once it may have been sent.
- Both bridges and `eden/api.py`: a stream is always released when the viewer leaves early. It could leak before.
- With a system proxy set, httpx still handles it as before, so pooling and the fast retry are off.

## Measured (old and new code, same connection)
| Test | Old | New |
|---|---|---|
| 15 small downloads (anime bridge) | 31.8 s, 1 failed | 9.8 s, 0 failed |
| TV lookup, title 1668 | 28.1 s | 11.2 s |
| TV lookup, title 60574 | over 48 s | 27.2 s |
| TV lookup, title 60059 | over 48 s | 18.8 s |
| TV lookup, title 1399 | 10.0 s | 7.4 s |
| TV lookup, title 1418 | over 48 s | over 48 s (before the 22 s cap; not re-timed) |

Single runs against a service that varies a lot, so treat these as a guide.

# Part 2: Phases 2 to 4

## Changes
- Subtitles for shows and films have their own request (`/subtitles` in the shows bridge, `/api/shows/subtitles` in Eden).
  The video starts without them. The anime tab's borrowed subtitles use it too, so no stream has to be found first.
- Anime servers, HiAnime's sub and dub, and AllAnime links are checked at the same time. The preferred server still wins.
- With auto-next on, the next episode's stream is looked up during the last 2 minutes.
- The player keeps about 90 s (or 90 MB) ready. It was hls.js's default of 30 s or 60 MB. HLS streams only.
- Background loading of Manga, Anime, Books and Shows waits while a video is starting or playing.
- New `eden/disk_cache.py`: anime and show covers (7 days) and title details (6 h) are kept in `<data>/cache/media`,
  200 MB at most. Details up to 30 days old are used only when the site cannot be reached.
- Desktop: scripts and styles are compressed and kept by the browser, which checks a content hash each time.
- `admin/Caddyfile`: the same for scripts and styles. `no-store` is now a default, so covers keep Eden's own cache time.
- `hls.min.js` is fetched when something is first played. `three.min.js` still loads with the page: the orb is on the
  first screen.

## Checked in a browser (test copy of Eden, stand-in video site with fixed delays)
- Stream lookup 2 s, subtitles 7 s: playing at 3.4 s, subtitles added at 7.6 s, 96 s of video buffered.
- Episode 2 was looked up ahead and started about 0.5 s after episode 1 ended.
- Main page files on a first visit: about 410 KB compressed.
- Fixed on the way: the browser switched on every late subtitle track, showing two languages at once.

## Tests
- New: `test_bridge_connections.py`, `test_page_files.py`, `test_disk_cache.py`, `test_anime_parallel_servers.py`, and more
  cases in `test_shows_bridge_sources.py`.
- Changed: the `test_shows_bridge_sources.py` fixture stubs VidLink, which is now in the first group and would reach the
  network. `test_subs_bridge.py` and one case in `test_shows_bridge_movies.py` use the new subtitle request.
- Full suite: 1498 passed, 3 skipped, 0 failed (the desktop tray file run by itself, because its 0.4 s start-up check fails under heavy load).

## Not checked
- Real sites with the Part 2 changes, and playback in the installed desktop app.
- The Caddyfile change: Docker was not running, so Caddy has not loaded it.
- The memory of which sources work is kept in RAM, so it resets when Eden restarts.
