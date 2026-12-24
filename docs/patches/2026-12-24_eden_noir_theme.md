# Eden — Film Noir / Neo Noir colour theme

**Date:** 2026-12-24
**Scope:** UI colour themes (Settings > General)

## Change

Added a `noir` colour theme alongside the existing themes (violet, blue, green, red, orange). Picked in Settings > General and stored as `<html data-theme="noir">`, exactly like the other themes.

## Palette

Deep black glass with chalky off-white text and a single deep-crimson accent, evoking film noir / neo noir high-contrast monochrome:

- Accent (`--c1` / `--v1`): crimson `#b22222` / rgb(160 24 32)
- Backgrounds: near-black tints (`--tint-a`…`--tint-d`) on glass panels
- Orb: chalk off-white (`#f5f0ec`) with crimson main and amber `--orb-alt` (`#e8d8b8`)
- Swatch chip: `#b22222` → `#4d0000`

## Files changed

- `web/style.css` — `html[data-theme="noir"]` variable block + `.theme-swatch[data-swatch="noir"]`
- `web/app.js` — `'noir'` added to `THEMES`
- `web/index.html` — Noir chip added to the theme picker grid

No orb code changes needed: `orb.js` reads `--orb-*` CSS variables live via `getComputedStyle` on the `eden-theme` event, so the orb recolours automatically.
