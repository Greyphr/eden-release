# Eden — Custom colour wheel added alongside theme presets

**Date:** 2026-12-24
**Scope:** UI colour themes (Settings > General)

## Change

Added a `custom` colour theme with a built-in colour wheel for peak colour customisation. The built-in themes (violet, blue, green, mono, orange, noir) remain as presets for anyone who doesn't want to customise; picking "Custom" opens the wheel.

## How it works

- Settings > General now has a **Custom** chip next to the preset theme chips.
- Picking Custom reveals a colour wheel panel: click/drag on the wheel to choose hue + saturation, a lightness slider, a native colour picker, and a hex text field.
- Changes apply live as you drag — no separate Apply step.
- The chosen colour is saved to `localStorage` (`eden.theme = custom`, `eden.customColor`) and restored on reopen, including the orb recolouring automatically.
- A full palette (accent, tints, glass, knobs, orb, muted/faint text) is derived programmatically from the single chosen hue via HSL, so any colour produces a coherent look.
- Switching back to a preset theme clears the inline custom variables so the preset CSS colours take over.
- "Reset default" restores the violet-ish starting colour.

## Files changed

- `web/style.css` — `html[data-theme="custom"]` default block, `.theme-swatch[data-swatch="custom"]`, and `.theme-custom` panel styles.
- `web/app.js` — `'custom'` added to `THEMES`; HSL helpers, `customPalette()`, `applyCustomColor()`, colour-wheel canvas drawing, drag/touch handling, slider + picker + hex inputs, reset, and panel show/hide in `applyTheme()`.
- `web/index.html` — Custom chip added to the theme picker grid; `#theme-custom` colour wheel panel added (hidden by default).

No orb code changes needed: `orb.js` reads `--orb-*` CSS variables live via `getComputedStyle` on the `eden-theme` event, so the orb recolours to the custom colour automatically.
