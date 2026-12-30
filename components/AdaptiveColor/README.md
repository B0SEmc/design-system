# Adaptive colour

One accent carries the whole interface, and the night behind it follows that accent when it is cool.

## When to use
- Whenever the accent changes: a preset picked in Settings, a preview of one. Components do nothing: they already read `accent*`, `on-accent` and the surfaces.

## What the consumer provides
- One preset name. The app sets the accent tokens and the eleven `nuit` steps, plus the grounds of popups and boxes, on the root element.

## Behaviour
- **One accent at a time**, the same on every page. Changing section never changes the colour.
- **The accent family** follows the preset: `accent` and `accent-fill` take it as is; `on-accent` is the page's `bg` or white, whichever contrasts more; `accent-2`, `accent-soft`, `accent-soft-2` and `accent-alt` are mixed from it (README › The accent).
- **The night follows a cool accent** (oklch hue 185 to 320, cyan to violet): same lightness steps, the accent's hue, three quarters of the blue ramp's chroma. The reference blue keeps its full chroma.
- **A warm accent never tints the night** (red, orange, yellow, green, pink): the ramp becomes a cool slate, hue 268 at half the chroma. Tinted warm, a dark ground reads as earth; pure grey reads green or brown beside a red.
- **What never follows the accent**: roles, statuses, scores and third-party colours. Watching stays blue under every accent.
- Only the blue brings the two page glows. In light, the surfaces keep their cool values whatever the accent.

## Source

`nightRamp()` in `web/src/lib/css.ts` and the accent effect of `web/src/routes/+layout.svelte` (Fairy-Jeux/cine). The preview holds the dark values worked out with that rule for six presets.
