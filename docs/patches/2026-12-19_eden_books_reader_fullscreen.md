# Eden Books reader fullscreen (2026-12-19)

## Change
- Added a **Fullscreen** button to the Books reader toolbar (`#books-reader-fullscreen`) with `aria-pressed` state.
- Reused/extended the panel's media fullscreen helper for `kind = 'books'`:
  - Requests native fullscreen on `#books-reader`, with the CSS window-filling `.media-fs-fallback` if native fullscreen is unavailable.
  - Updates the button label to **Exit fullscreen** and back.
  - Exits fullscreen cleanly when returning to the book profile/shelf or switching tabs.
  - Re-paginates text/PDF pages after entering/leaving fullscreen so the paper spread fits the larger view.
- Fullscreen CSS fills the viewport, lets the spread grow up to 1320px, and uses the panel's dark theme background.
- **Readability follow-up:**
  - Added **A− / A+** zoom controls with a live percentage (80%–200%, remembered in `books.zoom`).
  - Text pages re-paginate at the new size; PDF pages re-render with zoom and scroll inside the paper (remembered zoom applies to PDFs too).
  - Added a **Bold** toggle (remembered in `books.bold`) and raised default text weight to 500 for easier reading.
  - Hidden the bottom page-thumbnail strip while the reader is in fullscreen.
- Added `test_books_reader_has_fullscreen_control_and_layout` and `test_books_reader_has_zoom_bold_and_hides_thumbnails_in_fullscreen` in `tests/test_web_panel.py`.

## Verification
- `node --check web/app.js` — passed.
- `python -m pytest -q --tb=short tests/test_web_panel.py tests/test_manga_panel.py tests/test_anime_panel.py tests/test_anime_bridge.py tests/test_tool_features.py` — 218 passed.
- `python -m ruff check tests/test_web_panel.py` — passed.
- Full `pytest` suite: 1120 passed, 39 warnings.
