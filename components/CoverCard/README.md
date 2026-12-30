# CoverCard

A title's cover art with its name, a meta line and the list progress, lifting toward the pointer on hover.

## When to use
- Every grid of titles (`.cards`: lists in Covers view, shelves, search, season). Rows view uses a list row instead.

## What the consumer provides
- The cover image (AniList, 2:3), title, a meta line (format · progress, or the next airing countdown), the progress percentage for the bar, optional chips for the top-left / top-right corners (your score, the AniList average, a status), and an optional action for the bottom-right corner (+1).

## Behaviour
- Cover: `radius` corners, `shadow-cover`; on hover it rises 4px, tilts a few degrees in 3D toward the pointer with a soft `media-fill` sheen, and the image scales to 1.04 over `t-long`. **The lifted shadow stays neutral, never tinted by the cover.** Before the picture arrives the tile shows the title's own colour, muted: the only place a title's colour appears.
- Text sits on a night veil (`veil-soft` to `veil-strong`) in `on-media`: title 15px / `w-strong` clamped to two lines, meta 13px in `on-media-2`.
- Progress: a 4px bar along the bottom edge in `--brand-bar` (flat `accent`, no gradient), on `media-fill`. The status is said by a chip or the list it sits in, not by the bar's colour.
- Chips: 13px / `w-medium`, `on-media` on `veil`, `radius-key` (6px) corners. Your own score, at `w-strong`, is outlined in its tier colour (`score-good`, `score-ok`, `score-bad`) and always written with a point; the AniList average is quieter (`veil-soft`, `on-media-2`, a `score-avg` star) so yours reads first.
- Actions appear on hover in the bottom-right corner: an options button (it opens the right-click menu) and the optional +1, on `surface-2` at 72%, turning `on-media` white with `ink` text under the pointer. A right-click anywhere on the card opens the same menu. On touch screens the +1 stays visible.
- While its popup is open, the card keeps just its cover so the popup can grow out of it: its progress bar sinks into the cover's edge and the title under it rises away, and both come back the same way when the popup lands.
- Columns: `.cards` grid, `minmax(card-min, 1fr)`, gaps 28px × 20px; about three across on a phone.

## Source

Static rendition hand-written from `src/lib/components/CoverCard.svelte, Cover.svelte, MediaCard.svelte`. The live component is Svelte 5; the preview uses the same class names and values through `components/bundle.css`.
