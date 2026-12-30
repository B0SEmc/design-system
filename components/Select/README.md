# Select

A dropdown with a button-shaped trigger and a frosted menu, used for sort orders and filters.

## When to use
- Choosing one value from about 3–15 options (sort, format, year, season). For 2–5 options that should all stay visible, use a SegmentedControl instead.

## What the consumer provides
- `value`, `options` (`{ value, label }`), a `label` (its accessible name), `onchange`; optional `full` to stretch to the container, `inline` for a quiet trigger in a settings row (`ctl-sm`, no fill at rest, `w-regular`, menu aligned right).

## Behaviour
- Trigger: a control, not a field (`ctl-md`, `surface-2`, `shadow-ctl`, 15px / `w-medium`), with the `chevrons` icon (14px) at 60% opacity; hover `surface-3`; open, it takes a 2px inset `accent` ring.
- Menu: 6px padding, `radius` corners, `glass` over `glass-filter`, `shadow-pop`; at most 320px tall, then scrolls. It lives on the page body, under the trigger or above it near the bottom of the screen, above popups and dialogs (layer `z-picker`).
- Items: 8px 10px, `radius` corners, `fg-2` at `w-medium`; the highlighted one gets `surface-2` and `fg`; the chosen one is `fg` with an `accent` check (14px) at the end.
- Arrow keys move, Enter picks, Escape closes.

## Source

Static rendition hand-written from `src/lib/components/Select.svelte`. The live component is Svelte 5; the preview uses the same class names and values through `components/bundle.css`.
