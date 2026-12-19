# Eden Books: reader controls arranged in one horizontal row (2026-12-19)

## Changes
- Fixed the Books reader toolbar (`#books-reader .bk-reader-bar`) right-side controls so they no longer stack vertically:
  - `.t-actions` is now a proper flex row (`display: flex; flex-wrap: nowrap; justify-content: flex-end; align-items: center`) with consistent 8px gaps.
  - Removed the inherited block margins from the font `<label>` inside the toolbar.
  - Kept every control (`EPUB` badge, `A- / 100% / A+` zoom group, font selector, layout toggle, Bold, Fullscreen) on one horizontal line, aligned to matching 34px heights and `white-space: nowrap`.
  - Font label and zoom label now use flex alignment so their contents stay vertically centered.
- Added a responsive breakpoint at `max-width: 1180px`: the toolbar wraps to its own row and wraps its controls cleanly on narrower screens.

## Files changed
- `web/style.css`
- `tests/test_web_panel.py`

## Verification
- `python -m ruff check tests/test_web_panel.py` passed.
- Focused `tests/test_web_panel.py`: 60 passed.
- Full `pytest` suite: **1119 passed, 39 warnings**.

No commit, push, or installer rebuild was performed.
