# StatusLabel

A list status as a dot and a word in the status colour: the one way a status is ever drawn.

## When to use
- Wherever a list status is shown and not edited: rows, profile activity, the calendar, cards. To change a status, use the StatusPicker.

## What the consumer provides
- `<span class="st" style="--c: var(--st-CURRENT)">Watching</span>`: the status colour in `--c` and the status word as text (anime says Watching / Rewatching, manga Reading / Rereading). Without `--c` it is neutral.

## Behaviour
- 22px tall, 0 8px, `radius-key` (6px) corners, 13px / 600; the word in the status colour on a 13% fill of it, with an inset edge at 30%. The dot is 6px at `radius-dot`, a rounded square, never a circle.
- The colour is never the only signal: the word is always there. Dropped stays pink, always.

## Accessibility
- In dark the word reads at 5.7:1 or better on `bg`, `surface` and `surface-overlay`. In light the word reads at 4.5:1 or better on every surface up to `surface-3` and on its own tint.

## Source

Static rendition hand-written from `src/app.css (.st)`. The live component is Svelte 5; the preview uses the same class names and values through `components/bundle.css`.
