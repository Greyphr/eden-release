# Eden chat: copy icon on Eden replies (2026-12-19)

## Change
- Added a copy action directly inside every Eden reply bubble (`.msg.eden > .msg-copy`):
  - Normal Eden replies now get the copy icon on the message bubble, not only research reports.
  - Copying uses the existing `dataset.raw` message text and clipboard fallback.
  - Research reports keep the "Copy report" label; other replies use "Copy message".
- Centralised Eden reply painting in `paintEdenMessage` so the copy icon is preserved when:
  - loading chat history,
  - replacing a reply after inline editing,
  - updating live voice transcripts.
- Styled the Eden copy button with the existing `msg-action` icon button look, aligned inside the bubble.

## Verification
- `node --check web/app.js` — passed.
- `python -m pytest -q --tb=short tests/test_web_panel.py tests/test_chat_edit.py tests/test_chat_stream.py` — 63 passed.
- `python -m ruff check tests/test_web_panel.py` — passed.
- Updated `test_replies_are_rendered_as_markdown_from_dom_nodes_only` to follow live transcripts through `setEdenMessage(live.node, ...)`, which uses the DOM-only `renderMd(node, text)` helper and now also preserves the copy button.
- Full `pytest` suite: 1118 passed, 39 warnings.
