# EmptyState

A friendly "nothing here" block: an icon in a soft accent tile, a line saying why, and what to do next.

## When to use
- Any list, grid, feed or panel with nothing to show: no matches, an empty list, a private list, nothing announced yet. Use `compact` inside popovers and side panels.

## What the consumer provides
- `title` (required: says what is empty, in plain words), optional `text` (why, or what will appear here), an `icon` from the Icon set (default `sparkles`), and optional children: the next action as `.btn`s.

## Behaviour
- Panel: 56px 24px padding (compact 28px 16px), `radius` (12px) corners, a `surface`-to-transparent fade with an inset `line`.
- Icon: a 56px rounded-square tile (40 compact) at `radius-sq`, in `accent-soft`, glyph in `accent-2` at 26px (20 compact). Never a disc.
- Title 17px / `w-strong` (15 compact) in `fg`; text 15px (14 compact) in `fg-2`, at most 460px wide. It rises in on mount.

## Writing
- The title states the fact ("This list is empty.", "Nothing announced yet"); the text suggests the way out ("Add titles to your list and they will appear here."). No blame, no exclamation marks.

## Source

Static rendition hand-written from `src/lib/components/EmptyState.svelte`. The live component is Svelte 5; the preview uses the same class names and values through `components/bundle.css`.
