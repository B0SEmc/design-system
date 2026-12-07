# Toast

A short message at the bottom centre of the screen confirming an action, with Undo when the action can be reversed.

## When to use
- After a change the person made (added, removed, moved, saved), and for failures of an action. Never for content that failed to load (ErrorState).
- **In place of a confirmation box**: a removal happens in one click and its toast offers Undo. The browser's `confirm()` is never used.

## What the consumer provides
- `notify(text, { kind: 'info' | 'error', undo?, ms? })`. Name the title and the outcome: "{title} added to {status}", "{title} removed from your list".

## Behaviour
- Stack: fixed 24px above the bottom (above the tab bar on a phone), centred, 8px apart, `role="status"` and `aria-live="polite"`. Toasts fly up 16px in over 220ms and reflow with a 200ms flip.
- Toast: `surface-overlay`, `shadow-float`, `radius` corners, 10px 10px 10px 20px padding, 15px / 600.
- Undo: `ctl-xs` (28px), `accent-2` on `accent-soft`, 600; hover deepens to `accent-soft-2`, the same family, never solid blue.
- Dismiss: a 28px × button in `fg-3`, hover `surface-2` / `fg`.
- `error`: the text turns `bad`.

## Source

Static rendition hand-written from `src/lib/components/Toasts.svelte, src/lib/toast.svelte.ts`. The live component is Svelte 5; the preview uses the same class names and values through `components/bundle.css`.
