# Field

The text input: a 38px well in `bg-inset` whose hairline turns into a 2px `accent` ring on focus.

## When to use
- Every single-line input (search, dates) and, with `textarea.field`, multi-line notes. A number that is nudged up and down uses the Stepper instead.
- Full width by default; size it with its container.

## What the consumer provides
- `<input class="field">` or `<textarea class="field">`, a visible label or an `aria-label`, and a placeholder that says what to type.

## Behaviour
- **What you type into is a well**: `bg-inset`, a see-through shade a step below whatever contains it, with an inset 1px `border`. A field never looks like a button.
- Focus: inset 2px `accent` (no outline). Corners `radius`. Padding 0 14px (textarea 10px 14px, resizes vertically).
- Placeholder in `fg-4`: a hint, never information that must be read (4.5:1 or better in a field on any ground, in both themes).
- The date picker's icon is masked and painted `fg-2`, `accent-2` on hover, so it stays visible on dark fields.

## Source

Static rendition hand-written from `src/app.css (.field)`. The live component is Svelte 5; the preview uses the same class names and values through `components/bundle.css`.
