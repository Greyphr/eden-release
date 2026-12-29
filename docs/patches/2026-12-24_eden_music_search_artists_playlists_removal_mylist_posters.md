# Music search (artists + playlists), playlist removal, and My List poster backfill (1.0.9)

## What changed

### Music / Spotify panel
- **Search now returns artists and playlists as well as songs.** `GET /api/spotify/search` asks Spotify for `track,artist,playlist` and returns `tracks`, `artists` (`music.shape_artist_card`) and `playlists` (`music.shape_playlist`). The search box placeholder and results view render separate Artists / Songs / Playlists sections, with artist cards (round covers) and playlist cards that can be opened and played.
- **Artist profile page.** New `GET /api/spotify/artist/{artist_id}` returns the shaped artist, songs credited to that artist, and a deduplicated discography grouped by albums/singles/compilations (new `music.shape_album_card`). New panel section `#tab-spotify [data-sec="artist"]` shows a hero (photo/backdrop, genres, Play artist, Copy link), song table, discography filter chips, and a "Latest release" side panel with its track list and play/seek rows. Album ids reuse the playlist/album tracks endpoint (`listKey`/`listPath` branch on `spotifyAlbumId`).
- **Remove playlist.** New `DELETE /api/spotify/playlist/{playlist_id}` removes a playlist from the account library (`DELETE /me/library?uris=spotify:playlist:{id}`), with CSRF/mutating protection, household check, id validation, a rate limit and an audit entry (`spotify.playlist_removed`). The panel shows a trash button on owned playlist cards and in the playlist detail header; removal confirms first, clears the cached playlist and track data, and closes the detail if open. Playlist cards that do not belong to the library (e.g. search hits) keep the plain card; non-owned playlists fall back to `context_uri` playback if Spotify refuses to list their tracks.
- Added `playlist-modify-public` to `OPTIONAL_SCOPES` (comment: removing playlists) and `music.ARTIST_ID`.

### My List posters and navigation
- **Poster backfill without resurrecting removed titles.** `MediaListBody` gained `poster_only`; `POST /api/media/list` with `poster_only=true` updates only the cover of an existing row (`media_list.set_poster`, guarded by `WHERE user_id/kind/media_id`) and never adds or reorders. The front panel now queues missing poster lookups (shows via `/shows/title`, anime via `/anime/details`), converts TMDB image URLs through `/api/shows/image`, saves the resolved `/api/...` poster with `poster_only`, retries on image load error, and renders covers via a shared `mylistCover` helper for the Home My List widget plus the Anime and Shows My List grids.
- **My List navigation fixes.** Opening a title from My List now records that it came from My List, the detail back button returns to the My List view instead of the catalogue (for both Anime and Shows), entering My List stops any playing video and hides the detail back button, and Shows My List membership is keyed by `media_id` (`showsMylistSlugs`) instead of the info key so save/remove state matches the stored rows. Newly saved covers use the item's `poster` field.

## Tests
- `python -m ruff check eden/api.py eden/media_list.py eden/music.py tests/test_api.py tests/test_spotify_panel.py` — pass.
- `python -m pytest -q tests/test_spotify_panel.py tests/test_music.py tests/test_api.py` — 85 passed.
- `python -m pytest -q tests/test_web_panel.py` — 68 passed.
- New tests: `test_media_list_poster_only_fills_a_cover_and_never_adds`, `test_search_returns_artists_and_playlists_and_an_artist_profile_opens`, `test_removing_a_playlist_takes_it_out_of_the_library_and_needs_csrf`.

## Notes / follow-ups
- Version remains `1.0.9`; no installer rebuild performed; full pytest not rerun for this change set (targeted suites above only).
- New panel endpoints (artist profile, remove playlist) are not yet exposed as Eden agent tools through `PolicyGateway` — worth adding if Eden should be able to remove playlists or open artist profiles by voice/chat.
- Removing playlists relies on Spotify's `DELETE /me/library` endpoint with library-modify scope; if accounts still see a permission error, the panel asks the person to reconnect Spotify in Settings.
