# EntryEditor

The edit dialog of a list entry: status, score, progress, dates, notes and privacy, saved together.

## When to use
- From Edit… in the right-click menu (E), from a title's popup or page, and for "Add to list" with more than a status. Quick changes (status, +1, score) belong to QuickEdit and the title popup, which save at once.

## What the consumer provides
- `openEditor(media)`. The dialog loads the entry and works on a draft; nothing is saved until Save.

## Behaviour
- Dialog: 600px wide, `surface-overlay`, `shadow-pop`, `radius` corners, over a `veil-soft` backdrop with `blur-backdrop`. On a phone it takes the whole screen, with no corner, its save bar always in reach.
- Head: the title's banner (or a wash of its cover colour) fading into the dialog, a 64px cover, "Anime · TV · 24 episodes" in `fg-2`, and the title in the display serif (`page`, 30px) on one line. Close is a square icon button on `scrim-soft` (Esc).
- **Statuses in a segmented track**: the six as two even rows of three; the chosen one is the raised thumb, tinted 14% with its colour.
- **Settings-style rows in a `surface-box`**: the name on the left, its control on the right, a `line` hairline between rows, 56px tall. Every number is a Stepper (score with its fine step at Shift+click, episodes with "/ 24", rewatches), all the same width so their − and + line up; dates are fields with a Today shortcut; Private is a Switch with its hint under the name.
- Notes: a `textarea.field`, a well like every field.
- It behaves like AniList: choosing Completed fills the progress and the finish date, reaching the last episode proposes Completed, starting sets the start date.
- Foot: Remove from list on the left (a ghost danger button, one click, Undo in the toast), Cancel, and the primary Save (Ctrl ↵), disabled until something changed. Leaving with unsaved changes is asked in the foot itself ("Discard your changes?" · Keep editing · Discard), never in a browser box.

## Source

Static rendition hand-written from `src/lib/components/EntryEditor.svelte, NumberStepper.svelte`. The live component is Svelte 5; the preview uses the same class names and values through `components/bundle.css`.
