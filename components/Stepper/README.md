# Stepper

A − value + control for a number you nudge: episodes seen, a score, rewatches.

## When to use
- Any number that goes up and down by a step. On a list or a title popup it carries its label inside (Episodes, Score) and saves at once; in the edit dialog it stands alone on the right of its row and edits the draft.
- A score out of 5 or 3 is not a stepper: it uses stars or faces; a score out of 10 without decimals uses ten pips.

## What the consumer provides
- The value, its `min` and `max`, the `step` and, when there is a finer one, `fine` (the Shift+click step); a `label` (its accessible name); an optional `suffix` such as "/ 28"; `digits` when the field must hold more characters than its maximum.

## Behaviour
- The control is `surface-3` with `shadow-ctl`, `ctl-md` tall, 4px padding: it always sits in a box or a menu, one step above it.
- The − and + are transparent at rest and take `surface-4`, the step above the control, on hover; they shrink to 0.88 on press and fade to 30% at the limit.
- **The field is exactly as wide as its largest value**: as many `ch` as its digits plus 8px, with no spare digit (12 episodes in all: two digits). Under the pointer and on focus it hollows (`bg-inset`) rather than brightening.
- **The score** is tinted 10% by its tier (`good`, `warn` or `bad`) and its value takes that colour. On that changing tint the hover of − and + is not a fixed colour: it inverts slightly what sits behind (`backdrop-filter: invert(0.16)`), so the contrast holds whatever the tint.
- **Shift+click is the fine step**: 1 on a score out of 100, 0.1 on a score out of 10 with decimals. The tooltip of − and + says so ("Higher: 0.5 at a time, Shift+click for 0.1").
- Arrow up and down nudge the focused field; Enter commits it. Scores are written with a point.

## Source

Static rendition hand-written from `src/lib/components/ProgressStepper.svelte, ScoreInput.svelte, NumberStepper.svelte`. The live component is Svelte 5; the preview uses the same class names and values through `components/bundle.css`.
