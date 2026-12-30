# Tooltip

The one tooltip of the whole site, in place of the browser's native bubbles: frosted, with the shortcut when there is one.

## When to use
- It is not placed by hand. Any element with a `title` or a `data-tip` gets it, and so does any button or link without text through its `aria-label`, so every icon button explains itself.

## What the consumer provides
- `title="…"` or `data-tip="…"` on the element (the title is moved to `data-tip` so the native bubble never shows), and `data-kbd="Esc"` to show its shortcut as a key.
- Keep the text to a few words, or one short sentence for a control with a fine step ("Higher: 0.5 at a time, Shift+click for 0.1").

## Behaviour
- Shows after 450ms under the pointer or on keyboard focus; once one has shown, the next within 350ms shows at once. Hides on press, on a key, on scroll. Never on touch.
- Placed 8px under its target, centred, or above it near the bottom of the screen; kept 8px inside the window.
- `surface-3` at 88% over `glass-filter`, `shadow-float`, `radius-key` (6px) corners, 6px 10px, 13px / `w-medium` in `fg`, at most 320px wide. It fades in over 120ms with a 3px slide.

## Source

Static rendition hand-written from `src/lib/components/Tooltip.svelte`. The live component is Svelte 5; the preview uses the same class names and values through `components/bundle.css`.
