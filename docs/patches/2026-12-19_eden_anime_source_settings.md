# Eden anime source settings and profile cleanup (2026-12-19)

## Change
- Removed the duplicate Version and Source controls from the anime profile card in `web/index.html` (`anime-dub-wrap`, `anime-dub`, `anime-source-wrap`, `anime-source-pick`). The card now keeps Watch Now, More Info, and My List.
- Kept the player-generated controls in `web/index.html` (`anime-quality`, `anime-provider`, `anime-version`, `anime-subtitle`, `anime-sub-offset`).
- Added a Preferred source selector (`anime-pref-source`) beside Preferred quality in Settings > Integrations > Anime.
- Updated `web/app.js`:
  - Source preference is now one shared setting (`anime.provider`) used by both the Settings selector and the player's Source picker.
  - Changing either source selector updates both pickers and switches the playing stream when a player is active, rolling back if the source fails.
  - Removed the obsolete profile-card dub/source listeners (`animeFindDub`, `anime-source-pick`).
- Updated `tests/test_anime_panel.py` for the removed profile controls and the new shared Settings/player source selector.

## Verification
- `node --check web/app.js` — passed.
- `python -m pytest -q --tb=short tests/test_anime_panel.py tests/test_web_panel.py` — 100 passed.
- `python -m ruff check tests/test_anime_panel.py` — passed.
- Full `pytest` suite: 1101 passed, 39 warnings.
