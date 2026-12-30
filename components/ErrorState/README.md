# ErrorState

What a page shows when AniList did not answer: what failed, why, and a way to try again.

## When to use
- In place of content that failed to load. Short-lived failures of an action (a save) go to a Toast with `kind: 'error'` instead.

## What the consumer provides
- Optional `title` (default "Something went wrong"), the `error` (its message is shown as is), an `onretry` callback, and `compact` for small panels.

## Behaviour
- Panel: `surface` tinted 7% with `bad`, inset hairline of `bad` at 22%, `radius` (12px) corners, 24px padding (compact 14px 16px, wraps).
- Icon by error kind: `offline` (no connection), `clock` (rate-limited), `lock` (private), `alert` (anything else), in `bad` on a 48px rounded-square tile (36 compact) of `bad` at 16%.
- Title 16px / `w-strong` (15 compact); message 15px (13 compact) in `fg-2`.
- "Try again" is a default `.btn` whose `refresh` icon spins while the retry runs; it is hidden for not-found and private, where retrying cannot help.
- `role="alert"` so screen readers announce it.

## Source

Static rendition hand-written from `src/lib/components/ErrorState.svelte`. The live component is Svelte 5; the preview uses the same class names and values through `components/bundle.css`.
