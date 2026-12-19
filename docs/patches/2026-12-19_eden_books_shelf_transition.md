# Eden Books shelf focus transition (2026-12-19)

## Change
- Strengthened the Books shelf's focused-book resize animation in `web/style.css`:
  - `.bk-item` width now animates over `.42s` with a smooth spring-like curve (`cubic-bezier(.22, 1, .36, 1)`) instead of the previous `.28s ease`.
  - Focused covers get a matching shadow/glow transition and lifted shadow state.
  - Caption/title/author colors transition smoothly when focus changes.
  - Reduced-motion media query now disables all the new shelf transitions too.
- Added a static regression test in `tests/test_web_panel.py` checking the width transition, focused width, cover shadow transition, and reduced-motion override.

## Verification
- `python -m pytest -q --tb=short tests/test_web_panel.py` — all passed.
- `python -m ruff check tests/test_web_panel.py` — passed.
