# Eden Books: embedded titles on import and reader font choice (2026-12-19)

## Change
- **Import titles and long filenames:**
  - `eden/api.py` (`BookImportBody`): increased the accepted filename length from 160 to 1024 characters, so long filenames no longer fail validation.
  - `/api/books/import` no longer passes `name` as the title fallback. `save_bytes()` now resolves the title from explicit title → embedded EPUB/MOBI/PDF metadata → cleaned filename stem.
  - Filename stems fall back with `_`/`-` replaced by spaces for readability when no embedded title exists.
  - Added an API test importing long-named EPUB and MOBI files and verifying their embedded titles/authors/descriptions are used.
- **Reader font choice:**
  - Added a `books-reader-font` selector with **Serif**, **Sans**, and **Easy read** (Verdana/Tahoma) options, remembered in `books.font`.
  - Selecting a font re-paginates text pages so column breaks stay accurate; the selector is disabled for PDFs.
  - Applied the selected font through `--reader-font` on `.books-reader`/`.bk-page-body`, with a little extra letter spacing/line height for Easy read.
- Fixed the pre-existing combined `import base64, binascii` line in `eden/api.py` so Ruff is clean on the changed file.

## Verification
- `node --check web/app.js` — passed.
- `python -m pytest -q --tb=short tests/test_books.py tests/test_web_panel.py tests/test_api.py tests/test_tool_features.py` — 118 passed.
- `python -m ruff check eden/api.py eden/books.py tests/test_books.py tests/test_web_panel.py` — passed.
- Full `pytest` suite: 1124 passed, 39 warnings.
