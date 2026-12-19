# Eden Books: local library search, stable profile and Anna's Archive removal (2026-12-19)

## Change
- **Books search now searches the local library**
  - `BookLibrary.search()` matches title, author, description and format terms for the signed-in user only.
  - `GET /api/books/search` and the `books_search` PolicyGateway tool now return saved library books instead of contacting a remote catalogue.
  - The Books search bar filters the shelf live as you type, updates the hero/status counts, and restores the full library when cleared.
  - Removed the archive results shelf/mode and the "Search results" tab.
- **Stable book profile page**
  - `.bk-profile` now has a fixed desktop height (`clamp(620px, 72vh, 720px)`) with a scrollable `.bk-panel`, so long or short descriptions/info no longer resize the page or push actions around.
  - Titles/authors are clamped to keep the profile header stable; actions stay anchored at the bottom.
  - Enlarged the profile cover from 240px to 292px maximum width.
  - Added `#books-profile-backdrop`: a blurred, darkened copy of the book cover behind the profile side panel, replacing the large purple gradient.
- **Reader toolbar cleanup**
  - Removed the reader **Download** and **Delete** buttons (`#books-reader-download`, `#books-reader-delete`) and their JS wiring/messages.
  - Preserved Back, zoom, font, Scroll/Page layout, Bold and Fullscreen controls; Download and Delete remain on the book profile.
- **Removed Anna's Archive integration**
  - Deleted `BooksCatalog`, cookie parsing/import, remote search/details/download routes, `save_book`, `download_from_url`, `books_download` tool and all Anna's Archive host allowlist entries.
  - Removed cookie UI, archive profile paths, Download links UI and Auto-fill references to Anna's Archive.
  - Kept Google Books and Open Library metadata enrichment (`enrich_book_meta`, `/api/books/enrich`, import auto-fill), and updated allowlists/filter for metadata cover hosts.
  - Updated `.env.example`, `README.md` and the tinyproxy filter.

## Files changed
- `eden/books.py`, `eden/api.py`, `eden/config.py`, `eden/services.py`, `eden/tools/books.py`, `eden/persona.py`
- `web/index.html`, `web/app.js`, `web/style.css`
- `services/tinyproxy/filter`, `.env.example`, `README.md`
- `tests/test_books.py`, `tests/test_web_panel.py`

## Verification
- `node --check web/app.js` - passed.
- `python -m ruff check eden/books.py eden/api.py eden/config.py eden/services.py eden/tools/books.py eden/persona.py tests/test_books.py tests/test_web_panel.py` - passed.
- Focused pytest (`tests/test_books.py tests/test_web_panel.py tests/test_tool_features.py`) - 79 passed.
- Full `pytest` suite - 1120 passed, 39 warnings.
