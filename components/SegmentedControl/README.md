# SegmentedControl

A track of options with one thumb that glides to the chosen one; also the shape of every tab bar.

## When to use
- Switching between 2–6 views of the same content (Covers / Rows, Anime / Manga, search kinds, the three Animations levels). Use `.fill` to stretch it with equal segments.

## What the consumer provides
- A `.pills` container with `<button>`s or `<a>`s; mark the chosen one with `.on` (or `aria-current="page"` / `aria-pressed="true"`). Add `data-glide` and the app's `glide` attachment to animate the thumb.

## Behaviour
- Track: `seg-track` (= `surface-2`), 4px padding, 2px gap, `radius` (12px) corners: the same corner as the options inside, no smaller inner corner and no capsule.
- Options: `ctl-inner` (30px) tall, 0 14px, 14px / `w-medium`, `fg-2`, hover `fg`.
- Thumb: `seg-thumb` (= `surface`) with `seg-thumb-shadow`, `radius` corners. With `data-glide`, one absolutely positioned `.glide` element slides edge by edge over 300ms `ease-out`, keeping its colour while it moves; it never bounces.
- On phones a track that is too long scrolls sideways rather than push the page wider.

## Source

Static rendition hand-written from `src/app.css (.pills, [data-glide]) and src/lib/attach.ts (glide)`. The live component is Svelte 5; the preview uses the same class names and values through `components/bundle.css`.
