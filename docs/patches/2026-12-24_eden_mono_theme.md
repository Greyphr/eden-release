# Eden — Red theme replaced with Black & White (mono)

**Date:** 2026-12-24
**Scope:** UI colour themes (Settings > General)

## Change

Replaced the `red` colour theme with a black & white / monochrome theme (`mono`). It now occupies the same picker slot as the former red theme, so the theme list is: violet, blue, green, mono, orange, noir.

## Palette

Fully grayscale — no hue:

- Accent (`--c1` / `--v1`): gray rgb(160 160 160) / `#a0a0a0`, stepping down to ink `#1a1a1a`
- Panel tints: near-black (`#1a1a1a` … `#121212`) on glass panels
- Text/muted: `#e8e8e8` / `#a0a0a0` / `#707070`
- Orb: paper white (`#f5f5f5`) with gray main and light-gray alt (`#d8d8d8`)
- Swatch chip: `#a0a0a0` → `#333333`

## Files changed

- `web/style.css` — `html[data-theme="mono"]` variable block + `.theme-swatch[data-swatch="mono"]` (replaced the `red` block)
- `web/app.js` — `'red'` → `'mono'` in `THEMES`
- `web/index.html` — picker chip is now `data-theme-pick="mono"` labeled "Black & White"

No orb code changes needed: `orb.js` reads `--orb-*` CSS variables live via `getComputedStyle` on the `eden-theme` event, so the orb recolours automatically.

Note: anyone who previously had `eden.theme = red` saved will fall back to violet (default), since `red` is no longer a valid theme.
