# Kbd

A keyboard key: a small cap with a darker bottom lip.

## When to use
- To show a shortcut beside what it triggers: in the "Go to…" field of the bar (Ctrl K), at the end of a menu row (E, D, F), in a tooltip (`data-kbd`), in the keyboard-shortcuts sheet.

## What the consumer provides
- `<span class="kbd">Ctrl K</span>` (or `<kbd class="k">`). Write the key as printed on a keyboard: Esc, Ctrl ↵, /.

## Behaviour
- 20px tall and at least 20px wide, 0 6px, `radius-key` (6px) corners, `surface-3` with an inset bottom lip in `line-2`, 12px / `w-strong` in `fg-3`.
- `fg-3` on `surface-3` reads at 4.5:1 in dark and 5.0:1 in light.

## Source

Static rendition hand-written from `src/app.css (.kbd)`. The live component is Svelte 5; the preview uses the same class names and values through `components/bundle.css`.
