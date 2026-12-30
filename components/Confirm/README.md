# Confirm

The one question dialog: a title that asks, one line at most, then Cancel and the named action.

## When to use
- Only for an action that cannot be undone, or that reaches further than it seems. An action that can be undone (removing a title from a list) asks nothing: it happens at once and its Toast offers Undo.
- Never the browser's own `confirm()`.

## What the consumer provides
- `ask({ title, text?, action, danger? })`, which resolves to true or false. The title is the question; `action` names what happens ("Clear history"), never "OK" or "Yes".

## Behaviour
- 440px wide at most, `surface-overlay`, `shadow-pop`, `radius` corners, 24px padding, centred over `veil-soft` with `blur-backdrop`, on layer `z-picker`.
- Title 17px / `w-strong`; text 15px in `fg-2`, one line at most.
- Buttons on the right, the action last: Cancel is `.ghost`; the action is `.primary`, or `.danger` when it destroys.
- A click beside the dialog does not answer: only Cancel, Escape or the action do. Cancel has the focus when the action destroys, the action otherwise.

## Source

Static rendition hand-written from `web/src/lib/components/ConfirmDialog.svelte` (Fairy-Jeux/cine). The live component is Svelte 5; the preview uses the same class names and values through `components/bundle.css`.
