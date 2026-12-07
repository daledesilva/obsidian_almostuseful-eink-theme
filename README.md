# Almost Useful E-Ink

An e-ink focused theme for Obsidian, engineered to eliminate flickering, dithering shimmer, and ghosting on e-ink devices such as Onyx Boox.

Forked from [Mono High Contrast](https://github.com/manuelcoca/obsidian-mono-high-contrast-theme) by Manuel Coca.

## E-Ink Design Principles

- **Strict 1-bit default (`#FFFFFF` / `#000000`):** Zero alpha transparency and no near-white greys (`#eee`) that oscillate on Boox contrast/whitening thresholds.
- **Zero flicker:** Globally removes box shadows, focus glows, fade-out gradient masks, and backdrop blurs that trigger dithering shimmer and BSR/Regal cleanup pulses.
- **Zero ghosting:** Disables CSS animations, transitions, and the blinking editor cursor so UI interactions snap cleanly in a single refresh.
- **Crisp integer geometry:** All borders are `1px`–`4px solid` (no `0.5px` hairlines) with `0px` corner radii to eliminate antialiased grey edge pixels.
- **Touch & stylus friendly:** Links are always underlined (solid internal, dashed external, dotted unresolved), interactive controls have explicit borders, and active/selected states use pure black/white inversion instead of hover tints.
- **CodeMirror 6 ready:** Proper CM6 selection inversion and static cursor styling.

## Style Settings Options

Install the **Style Settings** community plugin to customize:

- **Carta Greyscale Mode** *(off by default)* — Enables intentional solid greys (`#e5e5e5` / `#444444`) for Regal/HD modes.
- **Hard Offset Shadows** *(off by default)* — Adds crisp zero-blur `3px 3px 0` offset shadows to modals, menus, popovers, and tooltips.
- **Allow Blinking Cursor** *(off by default)* — Re-enables the native blinking editor caret.
- **Extra Touch Target Padding** *(off by default)* — Enlarges tap targets for tablet/stylus use.
- **Body Font Weight** *(default `450`)* — Choose between `400`, `450`, or `500` to suit your panel.

## Recommended Onyx Boox Settings

- Use **Light Mode** in Obsidian (dark mode causes significantly heavier ghosting on e-ink).
- In Boox **E-Ink Center** (per-app optimization for Obsidian):
  - **Regal / HD** for reading & note-taking clarity (pairs well with *Carta Greyscale Mode*).
  - **Balanced / Speed / A2** for fast scrolling & typing (pairs best with the default *Strict 1-bit Mode*).

## License

MIT License — see [LICENSE](LICENSE) for details.
