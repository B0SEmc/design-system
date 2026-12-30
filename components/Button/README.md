# Button

The one button: a cut control on `surface-2`, or the flat accent (`accent-fill` under `on-accent`) for the main action of a screen.

## When to use
- `.btn` for every action. Add `.primary` for the single main action of a screen or dialog (Add to list, Save, Watch); never two primaries side by side.
- `.ghost` for toolbar and secondary actions (Cancel, Filters): no fill until hovered. `.danger` for a destructive action, usually with `.ghost`: a red word, a red fill only on hover.
- `.link` for an action in the middle of text (Show more, Clear filters): `accent-2`, no box, the size of the text around it, underlined on hover.
- `.icon` for a button holding one icon. It is **square**, with the same 12px corner, never round, at every size.
- Three axes, freely combined: size, variant, shape. A class added by a component places the button in its layout, never redraws it.
- Sizes: `.xs` 28px (13px text), `.small` 32px (14px), default 38px (15px), `.big` 48px (16px) for hero actions.
- Icon + label: put a 16px icon before the text; the 8px gap (6px small) is built in. Draw − + ← → × as icon paths, never as text glyphs.

## What the consumer provides
- A `<button>` or `<a>` with `class="btn"` and the variants it needs.
- An `aria-label` on an icon-only button: the site's tooltip shows it, with `data-kbd` for its shortcut.
- `disabled` (or `aria-disabled="true"` on links) for unavailable actions: it fades to 50% and stops the press. When the reason is not visible, its `title` says it.
- `aria-busy="true"` while the action runs: the label keeps its width and hides, a 16px ring turns in its place, clicks wait. Never a "Saving…" label that changes the width.

## Behaviour
- Weight: `w-medium` (500) at every size, so a button never weighs as much as the title of its card (`w-strong`).
- Rest: `surface-2` with `shadow-ctl` (a crisp edge, 1px of light on the top lip, a 1px contact shadow); hover `surface-3`; press scales to 0.97 over `t-fast` with `ease-out`. In a box inside a popup the button rests on `surface-3` and hovers on `surface-4`.
- **A hover never changes colour family**: a neutral button goes one surface step up, it never turns to the solid accent.
- Primary: flat `accent-fill`, never a gradient, text in `on-accent` (with the reference blue, the page's night in dark and white in light), a 1px lip of light (`btn-lip`) and `shadow-btn`; hover brightens 6%, press darkens 6%. No coloured shadow.
- Danger hover: `bad-soft` with a `bad-line` edge.
- Corners: `radius` (12px). Focus: the global 2px `accent` ring, offset 2px.

## Accessibility
- `on-accent` on the primary reads at 6.7:1 in dark and 4.9:1 in light with the reference blue; with another preset it is the night or white, whichever contrasts more.

## Source

Static rendition hand-written from `src/app.css (.btn)`. The live component is Svelte 5; the preview uses the same class names and values through `components/bundle.css`.
