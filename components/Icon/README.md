# Icon

Seventy-five icons on a 24×24 grid, drawn with round caps and joins at one optical stroke and coloured by the text around them.

## When to use
- Every icon of the interface comes from this set: navigation, menus, controls, the player, empty and error states. Only logos and a few animated marks are drawn in place.
- Draw − + ← → × with these paths, never as text: a text glyph sits off-centre in the interface font.

## What the consumer provides
- `name`, a `size` of 16, 20 or 24 (default 24), and an optional `class`. Colour comes from `currentColor`; the icon is `aria-hidden`, so the control around it needs a label.

## Behaviour
- **One optical stroke: 1.6px on screen whatever the size.** The component sets `stroke-width` to 1.6 × 24 ÷ size: 2.4 at 16px, 1.92 at 20px, 1.6 at 24px. A 16px icon never looks heavier than a 24px one. Pass `stroke` only to break that rule on purpose.
- Solid shapes are filled and have no stroke: `play-fill`, `pause-fill`, `next`, `previous`, `more`, `star-fill`, `heart-fill`, `bookmark-fill`.
- In a line of text, add the `.ii` class so the icon sits on the baseline (−0.2em), not above it.

## Notes
- The set is the app's own; no icon font or library. The files in Assets › Icons are the same paths at 24px with a fixed `fg-3` ink for use as images.

## Source

Static rendition hand-written from `web/src/lib/components/Icon.svelte` (Fairy-Jeux/cine). The live component is Svelte 5; the preview uses the same class names and values through `components/bundle.css`.
