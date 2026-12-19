# Eden Books reader scroll view (2026-12-19)

## Change
- Added a **Scroll view / Page view** toggle button (`#books-reader-layout`) to the Books reader toolbar.
- Added a continuous scrolling reader (`#books-reader-scroll` / `#books-reader-scroll-body`):
  - Text/EPUB/MOBI books render as one continuous paper-colored column using the same reader font, zoom, and bold settings.
  - PDF books render lazily as stacked pages using IntersectionObserver and the existing PDF.js renderer.
  - Page arrows, edge arrows, and bottom thumbnails are hidden while in scroll view.
- Layout preference is remembered in `books.layout` (`pages` or `scroll`).
- Switching layouts preserves the approximate reading position, and scroll position is saved in the existing per-book `eden.books.page.<id>` storage.
- Keyboard navigation adapts in scroll view (arrow keys, PageUp/PageDown, Space, Home/End scroll the reading pane).
- Resize handling re-renders PDF scroll pages; fullscreen scroll view fills the screen.

## Verification
- `node --check web/app.js` — passed.
- `python -m pytest -q --tb=short tests/test_web_panel.py tests/test_books.py tests/test_document_reader.py tests/test_api.py` — 117 passed.
- `python -m ruff check eden/api.py eden/books.py tests/test_books.py tests/test_web_panel.py` — passed.
- Full `pytest` suite: 1125 passed, 39 warnings.
