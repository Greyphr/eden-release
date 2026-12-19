# Eden Books reader redesign (2026-12-19)

## Change
- Rebuilt the Books reader in `web/index.html`, `web/style.css`, and `web/app.js` to match the supplied e-reader reference layout:
  - Header bar with back button, `Library / <book>` breadcrumb, title, author/chapter/format/size metadata, page navigation, page count, format badge, Download, and Delete.
  - Open-book paper spread with two facing pages on desktop and a single page on narrow screens.
  - Text/EPUB/Markdown/HTML/JSON/CSV is paginated into measured pages client-side, including chapter-heading detection and paragraph continuation across pages.
  - PDFs are rendered as real page canvases in the same spread using vendored PDF.js (`web/vendor/pdfjs/`, same-origin, CSP-safe, `useWasm: false` so no CSP loosening is needed).
  - Bottom numbered thumbnail strip: text pages show miniature text previews; PDF thumbnails render lazily with `IntersectionObserver`.
  - Previous/next header arrows, edge arrows, thumbnail paging buttons, keyboard navigation (arrows, PageUp/PageDown, Space, Home/End), and touch swipe.
  - Remembered reading position per book in `localStorage` (`eden.books.page.<bookId>`), restored on reopen and mapped proportionally if the page count changes after a resize.
  - Responsive reflow on resize / sidebar layout changes; previous/next state and active thumbnails stay in sync.
  - Reduced-motion mode disables the thumbnail and edge-button transitions too.
- Removed the old iframe/text reader markup (`books-reader-frame`, `books-reader-text`); PDFs and text books now share the new reader.
- Added tests:
  - `tests/test_web_panel.py`: checks the new reader markup, CSS rules, pagination/PDF/saved-position hooks, and vendored PDF.js assets.
  - `tests/test_desktop.py`: checks `.mjs` modules are served as JavaScript under the panel CSP.

## Verification
- `node --check web/app.js` — passed.
- `python -m pytest -q --tb=short tests/test_web_panel.py tests/test_books.py tests/test_desktop.py` — 89 passed.
- `python -m ruff check tests/test_web_panel.py tests/test_desktop.py` — passed.
- Manual browser check against a throwaway local instance:
  - Long TXT book paginated into 63 two-page spreads, chapter metadata shown, step navigation and thumbnail highlight worked, last spread restored after reopening.
  - 8-page PDF rendered both main pages and all 8 thumbnails; spread navigation and saved position worked.
- `python -m pytest -q --tb=short` — 1101 passed, 39 warnings (1 pre-existing Starlette deprecation, 37 cookie warnings, 1 NIM warning).
