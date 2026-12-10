# QuickEdit

The right-click menu, the same everywhere on the site: for an anime or a manga it holds the status, episodes and score; for a film, a series, a Jellyfin episode, a link or the page it holds the matching actions.

## When to use
- On a right-click anywhere: a cover card or list row of an anime or a manga (any element with `data-media-id`) opens QuickEdit; a film, a series, a Jellyfin episode to resume (`data-jf-item`), a link to a person, a studio or a user, or the page itself opens ContextMenu. Both draw the same `.cm` menu (Marcel, 2026-12-10).
- From the options button a card shows on hover, and a long press on touch. It is the fast path; the edit dialog holds everything else.
- Shift + right click keeps the browser's own menu. A click whose default was already prevented is left alone.

## What the consumer provides
- `openQuickEdit(event, media)` on `contextmenu`, or `openQuickEditAt(element, media)` from a button. The menu reads the list entry itself. ContextMenu listens on the whole page and reads the data attributes.

## Behaviour
- A 360px glass menu (`.cm`: `glass` over `glass-filter`, `shadow-float`, `radius` corners, 6px padding), placed at the pointer and kept inside the window. On a phone it becomes a sheet at the bottom of the screen.
- **Order, on both sides**: the head (a 32px cover in `radius-key`, the title on one line, "type · year · Jellyfin" under it in `fg-3`); Watch or Resume first when the server has the title, in `fg` at 600 with its mark in `jellyfin-watch` and the key W; then two by two Preview (D), Title page (F), New tab, Copy link; then the list; at the foot Edit… (E), AniList, Reset and Remove from list.
- **Menu rows** (`.cm-row`): a mark on the left, the label, a key on the right. `ctl-sm` (32px) tall, 15px / 500 in `fg-2`; hover `surface-2` and `fg`. Rows sit in two columns (`.cm-grid`); `.wide` spans both. Groups are divided by a `line` filet.
- The list, for an anime or a manga: the six statuses in two columns, each with its dot; the current one is tinted 14% with its colour, at 600, with a check in that colour. Episodes and score sit side by side as two plain Steppers. For a film or a series: My list, Watched, Like, each `.on` when set.
- **Reset** takes two clicks: the second says "Confirm". It puts an anime back to Planning at episode 0, and a film or a series back to unseen (in Ciné and on Jellyfin). **Remove from list** is in `bad`, in one click: the toast offers Undo. No confirmation box.
- Labels are short: Preview, Title page, New tab. The hint "Shift + right click for browser menu" closes the menu in `fg-3`.
- Rows slide in one after another as the menu opens (16ms apart). Escape, a click outside, a scroll or a resize closes it.

## Source

Static rendition hand-written from the `.cm` classes of `web/src/app.css`, `web/src/lib/components/QuickEdit.svelte` and `web/src/lib/components/ContextMenu.svelte` (Fairy-Jeux/cine). The live components are Svelte 5; the preview uses the same class names and values through `components/bundle.css`.
