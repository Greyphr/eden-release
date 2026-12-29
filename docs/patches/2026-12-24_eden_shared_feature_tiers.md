# Shared feature tiers and generator scripts (1.0.9)

## What changed
- **Single source of truth for tier features.** `eden/licensing.py` now defines `TIER_FEATURES` (basic, standard, premium, beta, developer, admin) including the `shows` and `files` (Analytics) features; `eden/authenticator.py` builds its `Feature` tier map from it instead of keeping a duplicate hard-coded list.
- **Tier defaults in offline key generation.** `scripts/license_tool.py issue` now accepts `--tier` choices from `TIER_FEATURES`, uses the tier's feature set when `--features` is omitted, keeps `--features` as an override, and requires `--features` for `custom`.
- **Generator help text updated** in `scripts/gen_serial_key.py`, `scripts/gen_edn1_key.ps1`, `scripts/gen_key.bat`, and `scriptsgen_edn1_key.bat` to list the current tiers/features (`shows`, `files`, YouTube via `music`, Code via `code`).

## Search timeline hover preview (front end)
- `web/app.js` adds `formatTimelineTime` and `attachTimelinePreview` and wires them into the Anime and Shows players: hovering the native timeline band shows a floating 240x135 scene thumbnail plus timestamp, rendered on demand by a lazy muted second video into a canvas (HLS via a low-level hls.js instance when needed). Preview is torn down in `animeStopHls` / `showsStopHls`.
- `web/style.css` adds `.media-scrub`, `.media-scrub[hidden]`, `.media-scrub-img`, `.media-scrub-time` (pointer-events: none, CSP-safe positioning via classes/no inline styles).
- Tests added in `tests/test_web_panel.py`.

## Tests
- `python -m ruff check eden/authenticator.py eden/licensing.py scripts/gen_serial_key.py scripts/license_tool.py tests/test_license.py tests/test_web_panel.py` — pass.
- `node --check web/app.js` — pass.
- `python -m pytest -q tests/test_license.py tests/test_web_panel.py` — 84 passed.
- New tests in `tests/test_license.py`: tier feature coverage vs `ALL_FEATURES`, `license_tool.py` tier defaults/override/custom rejection.

## Notes
- Version remains `1.0.9`; installer rebuild note for 1.0.9 is included in `docs/patches/2026-12-24_eden_1.0.9_installer_rebuild.md`.
