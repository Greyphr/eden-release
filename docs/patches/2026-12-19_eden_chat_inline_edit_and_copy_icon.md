# Eden chat inline edit and copy icon update (2026-12-19)

## Change
- **User message actions:** every blue user bubble now has a right-aligned action row beneath it with **Copy** and **Edit** icons (no share button), hidden until hover/focus with the row shown on touch devices.
- **Copy icon:** replaced the old malformed path with the reference-style two overlapping rounded squares icon (`ICONS.copy`). This also updates the research-report copy button in the chat tab.
- **Edit icon:** removed the duplicate `edit` icon definition that made the document-edit shape win; replaced it with a clean diagonal pencil outline matching the reference.
- **Inline editing:**
  - Clicking the pencil turns the user bubble itself into a textarea with **Save** and **Cancel** controls.
  - `Enter` saves, `Shift+Enter` adds a newline, `Esc` cancels; empty messages are rejected inline.
  - Attachments remain attached to the edited message and are resent with the new text.
  - On save, the user bubble and its paired Eden reply are updated in place (the paired reply is regenerated through `/api/chat/stream`).
- **Saved history support:**
  - `eden/memory.py`: `add_message()` now returns the inserted id; `recent_messages()` includes `id` and supports `up_to_id`; added `is_user_message()` and `replace_message_turn()`.
  - `eden/agent.py`: `ChatAgent.handle(..., edit_message_id=...)` edits an existing turn using the conversation prefix through that message, then rewrites the user message and paired assistant reply in place (leaving later turns untouched).
  - `eden/api.py`: `ChatBody.edit_message_id` accepted by `/api/chat` and `/api/chat/stream`; ownership/role validated before running; chat responses include `user_message_id` and `assistant_message_id`.
  - `web/app.js`: history messages store `data-message-id`; normal chat responses store ids too; Home recent-chat mirror and live transcript rendering updated for the new bubble wrapper.
- **Minor test-alignment fixes in existing uncommitted Books UI:** replaced two `innerHTML` uses in `booksAutoFillMeta` with DOM nodes and moved a native `title` tooltip to `data-tip` so strict panel checks pass.

## Verification
- `node --check web/app.js` — passed.
- `python -m pytest -q --tb=short tests/test_chat_edit.py tests/test_chat_stream.py tests/test_web_panel.py tests/test_api.py` — 91 passed.
- Full `python -m pytest -q --tb=short` — **1095 passed, 39 warnings, 0 failed/errors** in 421.98s.
- New tests in `tests/test_chat_edit.py` cover saved message ids, inline/streaming edit replacement, older-turn preserve/prefix context, and cross-user/assistant-message rejection; `tests/test_web_panel.py` covers the new action icons and inline-edit wiring.

## Notes
- No version bump, commit, or push was performed for this change.
