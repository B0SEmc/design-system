# Switch

An on/off setting that applies at once: a capsule track with a round knob.

## When to use
- A setting with two states that takes effect as soon as it flips (Private, Hide from status lists, Airing now). For a choice among several, use a SegmentedControl; for ticking items of a set, a checkbox chip.

## What the consumer provides
- A `<label>` holding the text and `<span class="switch"><input type="checkbox"><span></span></span>`. In a settings row the name sits on the left (with an optional hint under it in `fg-3`) and the switch on the right; the whole row is the label.

## Behaviour
- Track: 38 × 22px, `surface-3` off, `accent` on (it carries no text, so `accent`, not `accent-fill`). Knob: 16px, `on-media` white, sliding 16px over `t-med` with `ease-out`, no bounce.
- **Round on purpose**: with the notification bubble and loading spinners, the switch is one of the three round exceptions to the "never a circle" rule.
- Focus: the 2px `accent` ring around the track.

## Source

Static rendition hand-written from `src/lib/components/EntryEditor.svelte (.switch), ListPage.svelte (.switch)`. The live component is Svelte 5; the preview uses the same class names and values through `components/bundle.css`.
