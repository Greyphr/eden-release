# Eden Books: CBZ comic archive import and reader (2026-12-19)

## Change
- **CBZ import**
  - Added `.cbz` to the Books file picker (`web/index.html`).
  - `eden/books.py` now reads CBZ metadata from `ComicInfo.xml` (`Title`, `Writer`/`Author`/`Penciller`, `Summary`/`Description`), extracts the first image as the cover, and lists image pages in natural page order (e.g. `p2` before `p10`), skipping non-image files and `__MACOSX` metadata.
  - Page count is capped at 500 and individual page size at 12 MB; invalid/out-of-range pages return clear errors.
- **CBZ reader**
  - Added API endpoints `GET /api/books/{id}/pages` (page count) and `GET /api/books/{id}/pages/{index}` (image page response with same-origin/no-script CSP headers).
  - Added a CBZ image reader to `web/app.js`: paginated spread view, thumbnail strip, scroll view, keyboard/touch navigation, fullscreen, and saved reading position.
  - Added CBZ page/thumbnail/scroll styles in `web/style.css`.

## Files changed
- `eden/books.py`, `eden/api.py`
- `web/index.html`, `web/app.js`, `web/style.css`
- `tests/test_books.py`, `tests/test_web_panel.py`

## Verification
- `node --check web/app.js` - passed.
- `python -m ruff check eden/books.py eden/api.py tests/test_books.py tests/test_web_panel.py` - passed.
- Focused pytest (`tests/test_books.py tests/test_web_panel.py`) - 74 passed.
- Full `pytest` suite - 1120 passed, 39 warnings.
