# Loading

Skeletons that hold the shape of what is coming, and a spinner for infinite scroll.

## When to use
- `.skeleton` blocks in the exact shape and size of the content they replace (cover 2:3, title lines) on first load, so nothing jumps when it arrives.
- `.spinner` only at the bottom of an infinite-scroll list, under the `.sentinel`, and where the player buffers.
- Never a full-page spinner.

## What the consumer provides
- Elements with `class="skeleton"` sized by the layout; one `.spinner` (28px, centred, 40px top margin in the app).

## Behaviour
- Skeleton: `radius` corners, a `surface` / `surface-2` / `surface` band sweeping left over 1.4s, linear.
- Spinner: a **round** ring, one of the three round exceptions of the system (with the notification bubble and switches): 3px `surface-3` with an `accent` head, one turn per 800ms.
- With reduced motion both stop moving.

## Source

Static rendition hand-written from `src/app.css (.skeleton, .spinner, .sentinel)`. The live component is Svelte 5; the preview uses the same class names and values through `components/bundle.css`.
