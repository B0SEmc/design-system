# StatusPicker

The list-status button on a title: tinted by the status colour, with its dot, opening a menu of the six AniList statuses.

## When to use
- Wherever a title's list status is shown and can be changed (title popup, title page). A title not on the list shows the solid "Add to list" state.

## What the consumer provides
- `value` (CURRENT, REPEATING, COMPLETED, PAUSED, DROPPED, PLANNING or none), the media `type` (anime says Watching / Rewatching, manga Reading / Rereading), and `onpick`.

## Behaviour
- Each status sets `--dot` to its `st-*` token. The button is `surface-3` tinted 16% with `--dot` (26% on hover: the same family, deeper), with an inset edge of `--dot` at 30% and the `edge-light` lip, `ctl-md` tall, 15px / `w-medium`, with a 9px dot at `radius-dot`. No glow around the dot.
- Empty: `accent-fill` under `on-accent` text (6.7:1 in dark, 4.9:1 in light with the reference blue), never `accent`.
- Menu: the frosted menu of Select, 190px minimum; rows 10px 10px at `w-medium`, hover tints 12% with the row's own status colour; the current status ends with a check in its colour. Rows rise in one after another (22ms stagger).
- Order in the menu: Watching, Rewatching, Completed, Paused, Dropped, Planning.
- The colour is never the only signal: the label always names the status.

## Source

Static rendition hand-written from `src/lib/components/StatusPicker.svelte`. The live component is Svelte 5; the preview uses the same class names and values through `components/bundle.css`.
