# Virtual surround modes: 5.1.4 and 7.1.4 (2026-12-25)

## What changed
- **Surround mode selector.** Anime and Shows player action bars now show a **Surround** dropdown (`Off`, `5.1.4 virtual`, `7.1.4 virtual`) in place of the old binary toggle. The chosen mode persists in `pref` (`player.surround`), with the legacy `'1'` value mapped to 5.1.4.
- **Clearer front/centre mix.** Front-left/right and shared centre content (mostly dialogue) bypass HRTF panners and go straight to the merged stereo output (`feed(1.15, 0.2)` / `feed(0.2, 1.15)`), keeping voices clear while written left/right signals remain intact.
- **5.1.4 layout.** Front/centre plus lower-gain surround and top-height speakers (4 heights at 45°), delayed and high-passed as before.
- **7.1.4 layout.** Adds side left/right at ±90° and rear left/right at ±145° alongside the four top-height speakers.
- **Lower headroom and retuned EQ.** `SURROUND_LEVEL` reduced from 0.55 to 0.43; EQ is now low shelf +2 dB @100 Hz, peak −2.5 dB @300 Hz, peak +2.5 dB @3 kHz, high shelf +3 dB @8 kHz.
- **Graph reuse/switch safety.** Audio graph is rebuilt on layout change while keeping the media element source; teardown guards nullable `fx`; closed routes are pruned safely.

## Tests
- `node --check web/app.js` — pass.
- `python -m pytest -q tests/test_web_panel.py tests/test_anime_panel.py` — 126 passed.

## Notes
- Version remains `1.0.9` in the working tree.
- The earlier `docs/patches/2026-12-25_eden_1.1.0_installer_build.md` records the 1.1.0 installer that was built; no installer rebuild was performed for this surround update.
