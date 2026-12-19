# Eden Books: import and read MOBI (2026-12-19)

## Change
- Added MOBI support to the Books tab alongside existing EPUB support:
  - The **Import file** picker now accepts `.mobi` (`web/index.html`).
  - The reader treats `mobi` as a text-reader format (`BOOK_READER_TEXT` in `web/app.js`).
- Added a bounded MOBI/PalmDOC parser in `eden/books.py`:
  - Reads the PalmDB record table, PalmDOC header and MOBI header.
  - Extracts metadata from the MOBI full name and EXTH records (title, author, description).
  - Extracts the embedded cover image when present.
  - Decompresses PalmDOC (LZ77) text records, strips trailing MOBI data entries, decodes the declared encoding, converts MOBI HTML to readable text, and caps output to the reader limit.
  - Gives clear errors for DRM-protected, damaged, empty, HUFF/CDIC-compressed, or unreadable MOBI files.
  - Download detection now recognizes `.mobi`/`.prc` extensions and the `BOOKMOBI` signature.
- Added tests in `tests/test_books.py` for:
  - MOBI metadata, cover, text extraction and trailing-data stripping.
  - PalmDOC decompression and DRM rejection.
  - MOBI download detection through the library download flow.
  - UI/reader wiring for `.mobi`.

## Verification
- `node --check web/app.js` — passed.
- `python -m pytest -q --tb=short tests/test_books.py tests/test_web_panel.py tests/test_document_reader.py tests/test_api.py` — 115 passed.
- `python -m ruff check eden/books.py tests/test_books.py` — passed.
- Full `pytest` suite: 1123 passed, 39 warnings.
