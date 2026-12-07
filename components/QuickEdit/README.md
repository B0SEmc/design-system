# QuickEdit

The right-click menu of a title: its status, episodes and score, and the ways into it, without opening anything.

## When to use
- On a right-click on any cover card or list row, and from the options button a card shows on hover (a long press on touch). It is the fast path; the edit dialog holds everything else.

## What the consumer provides
- `openQuickEdit(event, media)` on `contextmenu`, or `openQuickEditAt(element, media)` from a button. The menu reads the list entry itself.

## Behaviour
- A 380px glass menu (`glass` over `glass-filter`, `shadow-float`, `radius` corners, 6px padding), placed at the pointer and kept inside the window. On a phone it becomes a sheet at the bottom of the screen.
- Head: a 32px cover thumbnail (`radius-key`), the title on one line and "Anime · TV" under it in `fg-3`, over a `line` hairline.
- **Menu rows**: a mark on the left, the label, a tick or a key on the right. `ctl-sm` (32px) tall, 15px / 500 in `fg-2`; hover `surface-2` and `fg`.
- Statuses: the six, in two columns, each with its dot; the current one is tinted 14% with its colour, at 600, with a check in that colour.
- Episodes and score sit side by side as two plain Steppers; the "/ 24" and the score colour say which is which.
- Actions, in two columns: Edit… (E), Details (D), Full page (F), AniList; each with a 16px icon in `fg-3` and its one-letter shortcut as a key. The keys work while the menu is open.
- **Remove from list** spans both columns in `bad`, and happens in one click: the toast offers Undo. No confirmation box.
- Rows slide in one after another as the menu opens (16ms apart). Escape, a click outside, a scroll or a resize closes it.

## Source

Static rendition hand-written from `src/lib/components/QuickEdit.svelte`. The live component is Svelte 5; the preview uses the same class names and values through `components/bundle.css`.
