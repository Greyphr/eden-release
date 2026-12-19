# Eden document reading (2026-12-19)

## Change
- Added `eden/document_reader.py`, a bounded, lazy-importing text extractor supporting:
  - PDF (text-based PDFs; encrypted/blank/scanned files get clear errors)
  - Word `.docx`
  - Excel `.xlsx`/`.xlsm` (all sheets, bounded rows/columns)
  - PowerPoint `.pptx` (slides in order)
  - OpenDocument `.odt`/`.ods`/`.odp`
  - RTF, HTML, EPUB, and text formats (TXT, Markdown, CSV, JSON, XML, YAML, code/logs, etc.)
  - Legacy `.doc`/`.xls`/`.ppt` files return a clear message asking to save as a newer format or PDF.
- Chat attachments (`web/app.js`):
  - PDFs and office documents are now sent raw to `POST /api/attachments/extract`; Eden extracts the text for the current chat turn without saving the file bytes.
  - Small text files still read instantly in the browser; larger text files can use the server extractor.
  - Attachment preview shows reading state, format, shortened/failed states, and the extracted snippet before sending.
  - `web/index.html` document picker also accepts `.epub`.
- Added `POST /api/attachments/extract` in `eden/api.py`:
  - Logged-in + CSRF protected, rate-limited, supports raw bodies up to 25 MB, returns extracted text capped at the existing `ATTACH_TEXT_MAX` (20k chars), with format/chars/truncated/pages metadata.
  - Updated `admin/Caddyfile` (`max_size 26MB`) and `eden/desktop.py` (`ATTACH_BODY_LIMIT`) body limits for this endpoint.
- Added a `read_document` PolicyGateway tool in `eden/tools/documents.py` for stored/generated/converted files, supporting offset paging for long documents; registered under the `files` feature in `eden/api.py`.
- Added `tests/test_document_reader.py` covering all supported formats, truncation/errors, the extract endpoint, the `read_document` tool, and frontend/Caddy/desktop wiring.

## Verification
- `node --check web/app.js` — passed.
- `python -m pytest -q --tb=short tests/test_document_reader.py tests/test_documents.py tests/test_documents_fallback.py tests/test_api.py tests/test_tool_features.py tests/test_desktop.py tests/test_web_panel.py` — 126 passed.
- `python -m ruff check eden/document_reader.py eden/tools/documents.py tests/test_document_reader.py` — passed.
- Full `pytest` suite: 1111 passed, 39 warnings.
