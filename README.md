Anib0se is an AniList frontend built for UI and UX first: your anime and manga lists by status, restyled, animated and tuned for a desktop screen, plus an airing calendar, discovery and a page for every title, character, staff member and user. Its design system is called Zéro, after the gradient 0 of the logo, and it holds in one sentence: **the chrome stays quiet, the covers carry the colour.**

- **One accent.** A single colour, the blue of the logo's 0 by default and the reader's choice in Settings: the main action of a screen, progress, sync. Nowhere else.
- **One status language.** The six list colours, always drawn the same way: a dot and the word.
- **Everything else is neutral.** Night surfaces that follow a cool accent and never turn earthy, crisp edges, black shadows. Colour comes from the cover art.

Dark is the reference theme. Light is tuned on its own, not inverted, so check every new pair in both.

## Content fundamentals

- **Plain, short, factual.** Say what happened or what is there, then what to do. "Nothing matches these filters" · "Try another format, genre or year, or clear the filters to see your whole list."
- **Sentence case everywhere**: buttons, headings, menu items ("Add to list", "Watch on Jellyfin", "Keyboard shortcuts"). Proper names keep their case: AniList, Jellyfin, Jellyseerr.
- **Address the person as "you"** ("Your lists", "Your best rated"). The interface is in French by default and in English on request (Settings); strings are keyed by their English text. The French uses *vous*: "Vos listes", "Vos mieux notés".
- **Name the title and the outcome** in confirmations: "{title} added to {status}", "{title} removed from your list", "Request sent: {title}".
- **Errors say why and what next**, never blame: "You are offline. Check your connection, then try again." · "AniList is getting too many requests. Wait a minute, then try again."
- **Never a browser confirmation box.** What can be undone asks nothing: a removal happens in one click and its toast offers Undo. What cannot be undone goes through Confirm: a question as the title, one line at most, Cancel, then the named action. Leaving unsaved changes is asked in the foot of the dialog ("Discard your changes?" · Keep editing · Discard).
- **Full sentences end with a period**; labels and titles of states may too when they are a statement ("This list is empty.", "Nothing new."). Use the real ellipsis "…" ("Go to…", "Edit…") and typographic apostrophes in French.
- **Scores are always written with a point**: 8.5, never 8,5.
- **One action, one word**, everywhere it appears ("Clear filters" on every search). A disabled button whose reason is not visible gives it in its `title`.
- **No emoji, no exclamation marks, no marketing words.** A list status is named by its word, not by its colour alone.

## Colour

Two layers. A numbered neutral ramp, `nuit-0` to `nuit-10`, only defines the tokens; components use the semantic tokens below and never a ramp step or a literal colour. Every colour the site shows is named here, pure white and black included (`white`, `black`); the only literals left in the source are the browser theme colour in `app.html` and the manifest, the SVG icons, the hue the colour picker computes, and the 3D library scene. The ramp follows the accent, under the rule of the adaptive night below.

### The contrast ladder

- **A control is always one step lighter than what contains it, and its hover one step more.** On the page: `bg` → `surface` (a card) → `surface-2` (a control) → `surface-3` (its hover). In a popup: `surface-overlay` → `surface-box` (a box) → `surface-3` (a control) → `surface-4` (its hover).
- **Containers stay soft, controls stand out.** A card is a small step above its ground (`surface` on `bg`, `surface-box` on `surface-overlay`, about 1.1:1); a control is a clearer one (1.14:1 on a card, 1.19:1 straight on a popup, 1.31:1 in a box). A container that is too light shouts louder than what it holds.
- **A popup is darker than a card.** `surface-overlay` sits below `surface` in dark, so what is in a popup stands out as much as on the page.
- **What you type into is a well.** Fields take `bg-inset`, a see-through shade, so they read as hollowed on any container; a button is a bump, a field never looks like one.

### Edges and text

- `line` divides, `border` draws the edge of a control, `line-2` and `line-3` outline what is lifted or floats; `edge-light` is the 1px of light on the top lip. Edges are drawn inside the shadow tokens, not as CSS borders.
- Text: `fg` for titles and chosen values, `fg-2` for descriptions and unselected options, `fg-3` for meta, `fg-4` for placeholders and disabled text only. `fg-3` reads at 4.5:1 or better up to `surface-3` and `fg-4` at 4.5:1 in a field on any ground, in both themes. Keep small `fg-3` text off `surface-4`, the hover of a control in a box (3.7:1 in dark).

### The accent

- **One colour for the whole interface**, the same on every page: a section or a kind of content never has a colour of its own. Changing section used to change every tint, fill and glow at once; it read as another site (2026-12-12).
- A component never says "blue": it takes `accent*` and `on-accent`, and follows the choice made in Settings.
- `accent` is the colour that carries no text: focus rings, dots, bars, switches, the spinner. `accent-2` is the accent as text and icons; `accent-soft` tints behind it and deepens to `accent-soft-2` on hover.
- `accent-default` is the reference, a blue (#5894f7): Claude's clay orange turned to hue 260, chroma 0.16. Every value of this system is given for it. Settings offers presets (`preset-*`), not a free colour.
- **A solid accent under text is always `accent-fill` with `on-accent`.** For the blue: a light fill under the page's own night in dark, 6.7:1; a deeper one under white in light, 4.9:1.
- **Another preset replaces the whole family at once**, so the pairs always hold:

| Token | In dark | In light |
| --- | --- | --- |
| `accent`, `accent-fill` | the preset | the preset's light value |
| `on-accent` | the page's `bg` or white, whichever contrasts more | the same rule |
| `accent-2` | the preset 75%, white 25% | the preset 82%, `fg` 18% |
| `accent-soft`, `accent-soft-2` | the preset at 14%, 22% | at 10%, 16% |
| `accent-alt` | 0.08 lighter, hue + 30 (oklch) | same lightness, hue + 30 |

- **No gradient on a button or a bar.** The primary button is flat `accent-fill` with a 1px lip of light (`btn-lip`) and a neutral shadow (`shadow-btn`); progress bars and the sync ring are flat `accent` (`--brand-bar` = `accent`). Gradients remain only on the logo's 0 and the big gradient titles (`accent` to `accent-alt`).
- With the blue, the page carries a soft `bg-glow` in its top-right corner and a cyan `bg-glow-2` in its top-left, on a fixed layer. With any other accent it has no glow.

### The adaptive night

The background adapts to the accent, but never towards earth. The eleven `nuit` steps keep their lightness; only hue and chroma move.

| Accent | Hue of the night | Chroma |
| --- | --- | --- |
| The reference blue | 268 | the full ramp, as in the tokens |
| Any other cool accent (oklch hue 185 to 320, cyan to violet) | the accent's own | three quarters of the ramp |
| A warm accent (red, orange, yellow, green, pink) | 268, a cool slate | half the ramp |

- **Never a red, orange, yellow, green or pink ground.** Even faint, a warm tint on a dark surface reads as earth, and a pure grey beside a red reads green or brown. A hint of blue does not.
- The ground of popups (`surface-overlay`) and boxes (`surface-box`) moves with the ramp. In light, the surfaces keep their cool values whatever the accent.
- The ramp in oklch lightness / chroma, from `nuit-0` to `nuit-10`: 0.114 / 0.007 · 0.135 / 0.007 · 0.182 / 0.011 · 0.244 / 0.020 · 0.302 / 0.029 · 0.358 / 0.034 · 0.439 / 0.035 · 0.601 / 0.033 · 0.673 / 0.033 · 0.754 / 0.027 · 0.952 / 0.010; `surface-overlay` 0.159 / 0.009, `surface-box` 0.210 / 0.012.
- The Adaptive colour card shows the night of six presets.

### Roles and statuses

- `good`, `warn`, `severe`, `bad`, `done`, `pink`: each a colour for text and marks, with a faint fill (`good-soft`, `warn-soft`, `bad-soft`) and a border (`accent-line`, `bad-line`) mixed from it.
- The six statuses (`st-CURRENT`, `st-REPEATING`, `st-COMPLETED`, `st-PAUSED`, `st-DROPPED`, `st-PLANNING`) are always drawn by the StatusLabel: a dot and the word. Dropped stays pink, always.
- **One family.** Roles, statuses, presets and profile colours share the accent's chroma in dark (oklch lightness 0.71 to 0.83, chroma ~0.16; only the hue changes, yellow and orange kept lighter so they never turn brown); in light the same hues go as deep as 4.5:1 requires. Watching is a fixed blue, whatever the accent: a status keeps its hue, and beside a red accent it would otherwise blur with Dropped.
- Roles and statuses are text too (status labels, scores, errors): each reads at 4.5:1 or better on every surface up to `surface-3` and on its own 13% tint, in both themes. In light that makes them deeper (Paused is olive, Planning a burnt orange).
- The score colours on covers (`score-good`, `score-ok`, `score-bad`, `score-avg`) are the same in both themes: a cover is dark whatever the theme.

### Over pictures

Over a cover, a banner, a trailer or the player, whatever the theme, and nothing else:

- text in `on-media`, `on-media-2`, `on-media-3`;
- white glass in `media-fill`, `media-fill-2`, `media-fill-3`;
- black veils in `scrim-soft`, `scrim`, `scrim-strong` (`scrim-full` behind a video);
- the page's own night in `veil-soft`, `veil`, `veil-strong` (captions of cover cards, the backdrop of a dialog);
- scores on a cover in `score-good`, `score-ok`, `score-bad`, `score-avg`; dark type on a bright fill in `ink`.

**The interface never takes a colour from a title** (2026-12-17). Labels, genres, links, hovers and the player used to change hue from one title to the next, and one page mixed the accent, the title's colour and the statuses. What was tinted by a title now takes `accent` (soft fills) or stays neutral (genres, kickers of links, hovers). A cover's own colour only fills its place while the picture loads, brought into the family by `tone()` (`src/lib/css.ts`: `oklch(from c var(--tone-l) min(c, var(--tone-c)) h)`; `tone-l` is 0.78 in dark, 0.5 in light, `tone-c` 0.16). Never place the accent over the art. `jellyfin-1`, `jellyfin-2`, `jellyseerr-1` and `jellyseerr-2` are third-party colours, only on their own marks; the Watch and Request buttons wear `jellyfin-watch` and `jellyseerr`, those hues brought to the accent's lightness and chroma.

## Typography

- **Be Vietnam Pro** (family `ui`) sets the whole interface: labels, buttons, names, numbers, sub-section titles. **Schibsted Grotesk** (family `text`) sets only long reading text (synopses, descriptions, bios, posts) in the `reading` style, with `font-size-adjust: 0.55`. **Instrument Serif** (family `display`) is an editorial accent for big titles only, never dense interface; its single weight is 400, with italic for an emphasised word. **Cabinet Grotesk** (family `mid`) sits between the two: a headline face with more character than the interface font, without being an accent like the serif. It sets every section title (`mid`, 24px, the cards of Settings included; `mid-sm`, 20px, for a lesser one), never below 20px, never stylised (no italics, gradients or stroke), at 500 or 600.
- **Weights follow the role**, and a component names the role, never a number:

| Token | Weight | For |
| --- | --- | --- |
| `w-regular` | 400 | what is read: descriptions, synopses, hints |
| `w-medium` | 500 | controls, labels, chips, statuses, meta |
| `w-strong` | 600 | titles, names and figures |

- A button is at 500 and the title of its card at 600: a control never weighs as much as what it belongs to. In Settings the name of a setting is at 500, under a card title at 600.
- **Never above 600.** Hierarchy comes from size and colour, not from weight. The 600 face covers 600 to 900, so a browser bold stays at 600, and nothing is ever faux-bolded (`font-synthesis-weight: none`).
- **Never a text-stroke.** `-webkit-text-stroke` is a fake bold too: no text is thickened or outlined by a stroke, the serif included (Marcel, 2026-12-10). Instrument Serif stays at its single weight, 400, as drawn.
- **The heading rule.** The page title, one per page, is `display` (Instrument Serif, 54px). Every section title is `mid` (Cabinet Grotesk 600, 24px), on Home as elsewhere; the count beside it stays in Be Vietnam Pro. Sub-section titles inside a popup or a panel stay `title` (Be Vietnam Pro, 20px). The serif never goes lower than the page title, a sheet or dialog title (`page`) or a title's own name (`display-sm`). No kicker above a heading; `eyebrow` only labels a group in a sidebar or a panel.
- Sizes always come from the scale: `text-caption` 12, `text-small` 13, `text-label` 14, `text-body` 15, `text-body-lg` 16, `text-title-sm` 17, `text-title` 20, `text-title-lg` 24, `text-page` 30, `text-display-sm` 40, `text-display` 54, `text-display-lg` 64.
- Headings tighten as they grow (−0.01em to −0.02em) at line height 1.15; display titles sit at 1.05.
- **Two choices for the reader** (Settings): Cabinet Grotesk in place of Instrument Serif on display headings, at `w-strong`; and Schibsted Grotesk in place of Be Vietnam Pro for the interface, at a `size-adjust` of 105% so its capitals match. Components read `--font` and `--font-display` and never name a family.
- **Moving numbers.** The interface font has no tabular figures, so `tabular-nums` does nothing and is not written. A countdown puts each digit in a cell 0.72em wide; a number that counts up reserves the width of its final value from the start.
- Summary figures are written in a line, separated by a hairline (`line-2`), not in boxes.
- **Home has no greeting.** Both Homes, anime and films and series, open on the same head (HomeHead): the date, then the summary figures, in one column at the left, with no box and no serif "Good evening". The page title stays for screen readers only. The Home backdrop sits behind that head and fades out before the first section, so no card ever rests on a loaded picture.

## Spacing and sizes

- **Spacing**: even values up to 16px, then steps of 4 up to 48, then of 8. `sp-1` to `sp-24` name the most used.
- **Control heights**: `ctl-xs` 28, `ctl-sm` 32, `ctl-md` 38 (the default), `ctl-lg` 48; `ctl-inner` 30 for a button inside a control (segments, the − and + of a stepper).
- **A numeric field is exactly as wide as its largest value**: as many `ch` as it has digits, plus 8px, with no spare digit. Twelve episodes in all means two digits.
- The page column is at most `maxw` wide with `gut` gutters (Standard, the default page width, stops at 1920px). Cover grids use `.cards`: `minmax(card-min, 1fr)` columns, 28px row and 20px column gaps.

## Shapes

- **Never a circle, never a sharp corner, never a capsule.** Everything is a rounded rectangle or a rounded square.
- **One corner, `radius` (12px), for nearly everything**, nested elements included: a 12px option sits in a 12px track. Icon buttons are square with that corner, never round.
- `radius-key` (6px) for keys, status labels, chips and tooltips; `radius-mark` (4px) for bars, tracks and checkboxes; `radius-fine` (2px) for the tiniest marks.
- A square element takes a corner in proportion to its size so it never falls back to a circle: `radius-sq` (34%) for avatars, play buttons and icon tiles, `radius-dot` (40%) for colour dots.
- **Three round exceptions**: the notification bubble (an unread count, a dot on an icon), switches (a capsule track, a round knob) and loading spinners.
- No corner at all only for what touches the edge of the screen (full-screen sheets on a phone, banners) and for pictures clipped by a rounded parent.

## Elevation and glass

- Three neutral levels: `shadow-card` for what rests, `shadow-float` for what floats near its anchor (the right-click menu, tooltips, toasts), `shadow-pop` for overlays (popups, dialogs, select menus). `shadow-cover` under cover art, `shadow-lift` under a card the pointer lifts.
- `shadow-ctl` is the cut of a control: a crisp edge, 1px of light on the top lip, a 1px contact shadow. A control looks placed, not painted.
- **Shadows are black, never tinted.** A lifted card never takes the colour of its cover.
- **One glass recipe** for everything that floats: `glass` over `glass-filter` (the bar, menus, selects, popovers). `blur-media` behind a small control on a picture, `blur-backdrop` behind a popup.

## Layers

Eight named layers, bottom to top: `z-nav` 50, `z-popup` 100, `z-menu` 150, `z-sheet` 200, `z-palette` 250, `z-toast` 300, `z-picker` 400, `z-tooltip` 1000. A component never writes a `z-index` above 9; a neighbour of the same layer is `calc(var(--z-…) ± n)`.

## Hover

- **A hover never changes colour family.** A neutral button goes one surface step up (`surface-2` → `surface-3` → `surface-4`) and its text turns `fg`. It never turns to the solid accent or the colour of a score.
- A softly tinted button (`accent-soft`) deepens to `accent-soft-2`, never to solid. The solid accent stays with the primary button, which only brightens by 6%.
- Buttons inside a control (the − and + of a stepper) are transparent at rest and take the step above the control on hover.
- On a tint that changes (the score, coloured by its value), no fixed colour: the hover slightly inverts what sits behind it (`backdrop-filter: invert(0.16)`), which keeps the contrast whatever the tint.
- A stepper's fine step is at Shift+click (1 on a score out of 100, 0.1 on a score out of 10), and its tooltip says so.
- A component placed in a box never shares a class with its wrapper: the wrapper keeps its own name and tunes the component through variables, or the fill spills as a rectangle around the button's corner.

## Motion

- **Motion, not fades** (2026-12-10): what appears or leaves moves. It rises a few pixels, slides in from the side it comes from, or grows out of what opened it; its opacity only follows the move. A fade alone is for light: the veil behind a dialog, a sheen, a picture replacing another in place, a colour or state change. Content inside a container that moves (the popup growing out of its card) may fade in: the container carries the move.
- **Real curves, never a straight line**: every transition names one of `ease-out` (arriving, state changes), `ease-in` (leaving, quicker), `ease-move` (already on screen, A to B), `ease-grow` (growing out of its source: card to popup, cover zoom, player) or `spring` (a critically damped spring for something sliding in place). Never `linear`, the bare `ease` keyword, or a transition with no curve; `linear` stays for loops and for what follows the scroll or a clock.
- Four durations: `t-fast` (140ms) for a state change, `t-med` (260ms) for a move or a reveal, `t-slow` (500ms) for an entrance or a large move, `t-long` (800ms) for a slow settle such as a cover easing back. A new transition takes one of these, never a hand-written duration. Motion stays quick.
- The flying cover (card to popup and back) is a box that crops the picture at every frame, never a stretched image; it shows the picture the card already shows, at the card's zoom and corners, and follows both ends live. The popup's sharper cover waits for the landing.
- **What arrives late never makes the page jump** (2026-12-12). A block known to come holds its place with a skeleton of its height, and its box follows the real height on the `spring`. A block nobody could foresee opens its place, so what is below slides instead of jumping.
- **No bounce anywhere**: nothing overshoots, things slow down and settle.
- Lists rise in: 14px up, opacity following, over 360ms, staggered 22ms per item (`.rise` with `--i`, capped at 20).
- The segmented-control thumb glides edge by edge over 300ms and keeps its colour while it moves.
- Page changes use view transitions: between tabs the old page slides out 36px the way the bar reads and the new one follows 90ms later; elsewhere the old page lifts 14px away and the new one rises 22px into place. The site bar and the phone tab bar stay put above the moving page, live: each is captured under its own transition name (`nav`, `tabbar`), drawn above the page's picture and never animated, so the bar never blinks on a tab change and its tab highlight still glides. Any new element fixed above the page follows that pattern.
- The Animations setting has three levels: Full is the reference; Brisk plays the same motion sooner done (a page change in about 220ms, the entrance cascade in 8 steps of 12ms); Reduced, like the system's own setting, moves nothing but keeps fades and colour changes (`--calm-props`: opacity, colours, borders, shadows), so a change of state still reads.

## Layout

- **Full grids.** A preview shelf shows exactly one full row, never a started one. Short groups share one grid instead of taking a row each.
- **Cards of different heights** pack into columns (statistics) or share the height of their row: never a hole under a short card.
- **Long lists.** The title of the section being read stays stuck under the bar, on a piece of glass no wider than itself (name, count, fold), and an `accent` mark follows the section on screen in the sidebar.
- **Sections in your order.** The sections of both Homes and both Search pages can be reordered and hidden in Settings › Sections (a handle to drag or ↑ ↓, a switch to hide, Default order), with a quiet "Customize this page" link at the foot of each page. A page keeps its markup: each section takes `style:order` inside a flex column (`.arranged`); a new section is added to the list of sections of its page, or it lands after the ones you placed.
- **The calendar** is a grid by day with a live "now" line.
- **The title popup** is up to 1480px wide on a large screen. Its previous and next arrows always stay outside it, with 80px kept on each side on a narrower window.

## Phone

One breakpoint: `(max-width: 760px), (max-height: 500px) and (pointer: coarse)`. The second half gives a phone held sideways the phone layout, and leaves a short desktop window alone. The desktop does not change.

- The main sections move to a tab bar at the bottom; the top keeps the logo, the pages of the section, alerts and the account. In landscape both bars go down to 48px.
- `gut` becomes 16px, or the safe-area inset of that side when it is larger; `text-page` 26, `text-display-sm` 30, `text-display` 36, `text-display-lg` 40. Cover grids run about three across.
- Popups and the edit dialog take the whole screen, with no corner. Menus anchored at the finger become sheets at the bottom of the screen.
- Filters fold behind a button beside the field; segmented controls that are too long scroll sideways.
- On touch screens, buttons that only appeared on hover stay visible.
- **Safe areas**: nothing that matters sits under the notch, the status bar or the home bar. A fixed element adds the inset of the edge it touches: `max(12px, env(safe-area-inset-right))`.
- **Screen height**: never `100vh`, which counts the hidden address bar. `100dvh` for what must fit the visible screen, `100svh` for the minimum height of a page.
- **A long press is a right-click**: a finger still for 480ms opens the same menu.
- **Fields keep 16px of text** on touch, or iOS zooms on focus. A panel that scrolls on its own has `overscroll-behavior: contain`.

## Iconography

- The app's own set of 75 icons (Assets › Icons, component Icon): a 24×24 grid, round caps and joins, coloured by `currentColor`. No icon font, no emoji.
- **One optical stroke**: 1.6px on screen whatever the size, so `stroke-width` is 1.6 × 24 ÷ size (2.4 at 16px, 1.92 at 20px, 1.6 at 24px). Sizes are 16, 20 or 24px. Solid shapes (play, pause, next, previous, more, star, heart, bookmark) are filled and have no stroke.
- Draw − + ← → × as icon paths, not text: a text glyph sits off-centre in the interface font.
- In states, an icon sits in a rounded-square tile (`radius-sq`): `accent-soft` / `accent-2` for empty, `bad` at 16% / `bad` for errors.
- Menu rows put an icon or a status dot on the left, the label, and a tick or a key on the right.
- **One right-click menu for the whole site** (QuickEdit): the same `.cm` menu, one row under the other, for an anime, a manga, a film, a series, a Jellyfin episode, a link or the page, in the same order (Watch first, then Preview, Title page, New tab, Copy link, then the list, then Edit…, AniList, Reset, Remove). Reset takes two clicks; Remove takes one and offers Undo.

## Imagery

- Cover art and banners come from AniList and lead every card; text over art sits on a veil in `on-media`.
- The logo mark is three gradient bars on a dark rounded tile (Assets › Logos). Use the files; do not redraw or recolour them.

## Not synced

- Components are static renditions in `components/bundle.css`, hand-written from the Svelte sources, now in `web/` of the Fairy-Jeux/cine repository (Anib0se lives there since 2026-12-07), resynced to `main@5e4fe97` (2026-12-30); there is no JavaScript bundle, so previews do not open menus, glide or animate. Larger screens (the title popup, list pages, statistics, the Jellyfin player, the command palette, Home, the calendar) are not carded.
- Derived values written out as plain colours here, because a token cannot hold a mix: `accent-line`, `good-soft`, `warn-soft`, `bad-soft`, `bad-line`, `veil-soft`, `veil`, `veil-strong`, `nav-bg`, `glass` (each a colour mixed with transparent in the source, exact here).
- Kept in the stylesheet, not as tokens: `--brand-bar` (= `accent`), `--display-weight` (400, or `w-strong` with Cabinet Grotesk), `--tone-l` and `--tone-c` (0.78 / 0.16 in dark, 0.5 in light: the target of `tone()`), `--hue-track` (the hue strip of the colour picker), `--font` (= `font-ui`), `--text-adjust` (0.55), `--calm-props` (what Reduced motion keeps) and `--cover-behind` (the fixed pink of the "N episodes to catch up" badge on a cover, « Encore N épisodes » in French).
- Fonts carry the Latin subset of Schibsted Grotesk and Instrument Serif only; Be Vietnam Pro is the app's full file.
