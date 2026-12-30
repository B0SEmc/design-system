# Logo

The mark (three gradient bars on a dark rounded tile) beside the wordmark "Anib0se", whose 0 carries the brand gradient.

## When to use
- The header, at 26px mark and 20px wordmark, linking home ("Anib0se home"). The mark alone is the favicon and app icon.

## What the consumer provides
- Nothing: it has no props. Give the link around it an accessible name; the image is decorative (`alt=""`).

## Rules
- Write the name "Anib0se", as the app, manifest and README do: capital A, then a zero. Only the 0 takes the gradient (`accent` to `accent-alt`, 135°). The design system is named Zéro after it.
- Wordmark: Be Vietnam Pro at 20px / `w-strong` (`text-title`), −0.03em, 10px from the mark, in `fg`. Never heavier than 600.
- The mark keeps its own dark tile (`ink`) in both themes; do not recolour or redraw it. Use the files in Assets › Logos.

## Source

Static rendition hand-written from `src/lib/components/Logo.svelte, src/lib/assets/favicon.svg`. The live component is Svelte 5; the preview uses the same class names and values through `components/bundle.css`.
