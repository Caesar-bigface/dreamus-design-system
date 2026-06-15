# Dreamus — Document / Slide Design System

A presentation (slide & document) design system for **Dreamus** (드림어스), a Korean
music-IP company. The system is built for decks that pitch *music IP 360* thinking —
artist growth, fandom activation, distribution and fan-conversion strategy. The visual
language is deliberately **editorial and restrained**: a black-and-white foundation, a
single signature light-grey canvas (Dove), and three candy accents (lilac, mint, yellow)
used sparingly for emphasis and data.

> Everything here is reconstructed from the source Figma file the author provided. Text
> samples ("아티스트 성장을 위한 Activation 전략", "for the NEXT", "Shift POV", "음악IP360")
> are the deck author's own content, recreated as reference.

---

## Sources

- **Figma:** *Dreamus Document Style.fig* (mounted, read-only) — page **Page-1**, with a
  `Style` foundation board, a `Sample-Page` of ~25 finished slides, three cover layouts
  (`CoverA2/B2/C2`), three end-of-deck layouts (`EODA/B/C`), an `AGENDA` layout, and many
  `Contents##` content layouts. A reusable `footer` symbol (`4:436`) appears on 40 slides.
- **Uploaded assets:** `Dreamus-logo.svg`; six full-bleed backgrounds
  (`bg_Cover-A/B/C`, `bg_EOD-A/B/C`); the **Pretendard** family (Thin→Black, OTF) and
  **Instrument Sans** (variable TTF, upright + italic).
- No codebase or live product URL was provided — this system covers the **slide template
  only**. The screens it ships are slide layouts, not an app UI.

---

## CONTENT FUNDAMENTALS

How copy is written in this system.

- **Language:** Korean-first, with English/Latin used as accent words and section labels
  (e.g. *Activation*, *TO-BE FLO*, *AGENDA*, *THANK YOU*, *for the NEXT*, *Shift POV*).
  Korean sets in Pretendard; the Latin accents set in Instrument Sans.
- **Voice — "we", confident, forward-leaning.** Statements speak as the company:
  *"우리는 음악의 잠재력을 세상의 가치로 만듭니다"* ("We turn music's potential into
  value for the world"). It is declarative and outcome-oriented, never tentative.
- **Sentence shape:** one long, complete Korean sentence per supporting block, ending in
  the polite-formal *-습니다 / -합니다* register. Body copy is full prose, not bullet
  fragments: *"단순 노출 중심의 일방향 홍보를 넘어, … 팬덤의 자발적 구매 전환을 이끌어냅니다."*
- **Titles:** short noun phrases, often a transformation ("A로 시작하는 B로,"). Big covers
  use a 2–3 line title where the final line can switch to a Latin product name.
- **Labels & tags:** terse English in Title/UPPER case inside an outlined chip
  ("Shift POV", "for the NEXT"). Eyebrows are ALL-CAPS Latin ("OUR BELIEF").
- **Numbers & dates:** Latin numerals in Instrument Sans. Date/handle line reads
  `2026.06.01_ @Dream/김드림_Creative`. Page numbers are 2-digit, italic ("01").
- **Casing:** Korean has no case; Latin display is frequently set ALL-CAPS for covers
  (THANK YOU, AGENDA) and Title Case for chips.
- **Emoji:** none. Ever. The system is corporate-editorial; emphasis comes from color
  blocks and type weight, not glyphs.
- **Vibe:** premium, analytical, music-industry. "Data-backed creativity" — warm enough
  (the accents) to feel like culture, disciplined enough to feel like a strategy deck.

---

## VISUAL FOUNDATIONS

- **Palette — two tiers.** **Accent** and **Neutral**. The **accent** tier is three peer
  colors, each a 5-step scale: **1 Lilac `#B5A7FF`**, **2 Mint `#68E1C4`**, **3 Yellow
  `#FEF486`** — used as flat fills for chart segments, 8px column bars, legend dots, cover
  themes and the occasional inline word. Never as gradients. The **neutral** tier folds the
  **base** in: **Paper `#FFF`** and **Ink `#000`** are the base bookends, **Dove `#E6E8E9`**
  is the fixed signature light-grey canvas (most non-cover slides), with a grey ramp between.
  Black + white still carry ~90% of the surface area.
- **Type.** Two families only. **Pretendard** (Korean + Latin body/display) at Bold for
  display/headings, SemiBold for subheads, Regular for body. **Instrument Sans** for Latin
  display words, numerals, and page numbers (page no. = Medium *italic*). Display
  line-height is tight (1.12); body is airy (1.5); letter-spacing pulls in slightly
  (−0.01em) on large type.
- **Backgrounds.** Three modes: (1) **Dove flat** — the default content canvas; (2) **solid
  black** covers; (3) **full-bleed cover photography** — concert/artist photos washed in a
  single accent. No repeating patterns, no illustration.
- **Cover set (겉표지 + 속표지).** Covers always come as a matched pair — a **front cover**
  (*Cover-front*, the outer cover) and an **inner cover** (*Cover-inner*, the section/title
  cover). The front uses a **sharp** photo with the fixed company slogan *“Music to Fandom,
  Fandom to Business”* baked into the art (it never changes per document) plus a document-type
  word top-right (*Introduce Our Company / Tour Proposal / Service Guide …*) and the wordmark
  bottom-left. The inner uses the **same scene blurred + slightly darkened** and carries live
  text: the slide title top-left (in the theme accent), a **Shift POV** outlined chip with a
  1–2 line POV summary on the right (the author's new point of view, the document's core), the
  author/date bottom-right, wordmark bottom-left. **Accent themes** pick the image + accent:
  **A = lilac** (#IP #기획사 #레이블 #음원유통 #팬덤 #MD), **B = mint** (#공연 #글로벌 #투자 #제휴),
  **C = yellow** (#플랫폼 #서비스). Sharp fronts are `bg_Cover-A/B/C`; blurred inners are
  `bg_EOD-A/B/C`.
- **Layout.** A 1920×1080 board on a **6-column grid** measured from the Figma
  *layout-contents* frames: **60px side margins**, **6 columns of 275px**, **30px gutters**
  (60 + 6×275 + 5×30 + 60 = 1920). Content has a **60px top margin** and stops **40px above
  the footer rule** (y=960); body/lead sets at
  **~30px** (line-height 1.45); the content title is **80px** Pretendard Bold (line-height
  1.25). A persistent **footer** sits with its **1px rule at y=1000** (80px from the bottom):
  wordmark left, optional chapter title centered, italic page number right. Covers/EOD drop
  the rule and instead pin a tag chip, a right-aligned meta block, and a date line on the
  right. Use `.c-grid` + `.col-span-N` helpers in `slides/slide.css` to lay content on the grid.
- **Corners & borders.** Near-square. Max radius is **2px** (swatches); chips and cards are
  hard-cornered. Dividers and column separators are **1px solid ink** hairlines. Column
  cards get an **8px accent bar** along the bottom.
- **Elevation.** **No drop shadows.** Depth is communicated by flat color blocks, hairlines
  and whitespace alone. (The only inset shadow used anywhere is a 1px hairline to define a
  white swatch on white.)
- **Transparency / blur.** Used only in two places: faint title watermarks on the mint cover
  (`rgba(0,0,0,.16)` ghost title) and the grain/wash baked into photographic covers. No
  glassmorphism, no backdrop blur in chrome.
- **Imagery vibe.** Live music — silhouetted artists, stage haze, phones held up at shows.
  Always **duotone-washed** in one brand accent with visible grain; warm or cool depending
  on the accent. Cropped huge and bled to the edges.
- **Motion.** Decks are largely static. The provided showcase deck adds a single restrained
  entrance: content **rises 22px and fades in** over ~0.55s with a soft ease
  (`cubic-bezier(.2,.7,.2,1)`), staggered by ~80ms between title → support → meta. No
  bounce, no loops, no parallax. Honors `prefers-reduced-motion`.
- **States.** This is a document system, so interactive states are minimal. Where the system
  is used for clickable surfaces, follow the brand instinct: emphasis = weight + accent fill,
  not glow; hover ≈ slight opacity drop; nothing decorative.

---

## ICONOGRAPHY

- **There is essentially no icon set.** The deck communicates with **type, flat color
  blocks, hairlines and percentage figures** — not pictograms. The recreated layouts use
  zero UI icons.
- **Logo.** The only persistent mark is the lowercase **"Dreamus" wordmark**
  (`assets/Dreamus-logo-black.svg` / `Dreamus-logo-white.svg`, derived from the uploaded
  SVG). Use ink on light surfaces, white on dark. Don't add taglines or containers around it.
- **Data marks.** "Icons" in practice are **legend dots** (accent-colored circles) and
  **donut/segment fills**. Keep them flat and in the accent palette.
- **Emoji / unicode glyphs:** not used. The only non-letter marks are the middot `·` used in
  meta lines (`@Dream/김드림_Creative`, `Mint #68E1C4 · primary`) and the underscore in the
  date stamp.
- **If a future deck genuinely needs icons,** reach for a thin, geometric, monoline set
  (e.g. Lucide at ~1.5px stroke) in ink — and FLAG it, because nothing in the source file
  establishes one. Don't hand-draw SVGs to fake an icon language.

---

## Index / manifest

Root files:

| Path | What it is |
|---|---|
| `README.md` | This document. |
| `SKILL.md` | Agent-Skill entry point (portable to Claude Code). |
| `colors_and_type.css` | Font-face declarations + all color & type tokens (`--mint`, `--lilac`, `--t-display-120`, semantic `.dm-*` classes). Import this first, everywhere. |
| `fonts/` | Pretendard (OTF, 7 weights) + Instrument Sans (variable TTF, upright + italic). |
| `assets/` | `Dreamus-logo-black.svg`, `Dreamus-logo-white.svg`, `Dreamus-logo.svg`; `bg_Cover-A/B/C.png`, `bg_EOD-A/B/C.png`. |
| `preview/` | Design-System cards (the swatches/specimens shown in the DS tab). `_card.css` is their shared style. |
Slide template (`slides/`) — the product:

| Path | What it is |
|---|---|
| `slides/index.html` | **The showcase deck.** 18 slides via `deck-stage.js` (←/→ to navigate). Start here. |
| `slides/slide.css` | Shared slide styles: the 1920×1080 board, footer, cover chrome, agenda (A/B/C), section divider, content layouts (A/B/C), timeline, donut chart. |
| `slides/Cover-front-A/B/C.html` | **Front cover (겉표지)** — sharp photo, baked slogan, doc-type word. A=lilac, B=mint, C=yellow. |
| `slides/Cover-inner-A/B/C.html` | **Inner cover (속표지)** — blurred dark photo, live title (120px) + Shift POV + author/date. |
| `slides/Agenda-A/B/C.html` | Agenda by item count — **A** (≤5, big numerals), **B** (6–8, single column), **C** (9–16, two columns). Footer rule hidden. |
| `slides/Section.html`, `Section-02.html`, `Section-03.html` | Section divider — title top-left + giant Instrument numeral bottom-right, accent background (01 lilac / 02 mint / 03 yellow). |
| `slides/Content-A/B/C.html` | Content by grid ratio — **A** (6-col full width, e.g. timeline), **B** (3:3 title/lead split), **C** (2:4 title+lead left, big chart right). |
| `slides/Content-Mosaic-A/B/C.html` | **Stat mosaic** in all three formats — binary area split (½ → ¼ → ⅛ → ⅛), `.mosaic--h` for A/B, `.mosaic--v` for C. |
| `slides/EOD-A/B/C.html` | EOD / closing — inner-cover layout with "THANK YOU" title. A/B/C themes. |
| `slides/deck-stage.js` | Deck shell web component (scaling, keyboard nav, thumbnails, print-to-PDF). |

Each `slides/*.html` is a **standalone, self-scaling single slide** — copy one, swap the
Korean copy, and you have a deck slide.

### Content slides = Layout (A/B/C) × Component — two independent axes

A content slide is the product of **two separate, freely-combined choices**. Never conflate
them — when building a slide, pick a layout AND a component:

1. **Layout (A / B / C)** — the *frame*: a **head** (title + lead) + a **content area**. This
   is the ONLY thing A/B/C decides. It says nothing about what goes inside.
2. **Component** — the *content* that fills the area: timeline, donut, pie, bar, column,
   gantt/roadmap, stat mosaic, solution cards, solution circles, an image, a table, …

**Every component works in every layout.** A pie can sit in A, B, *or* C; cards can sit in C
just as in B. There is no "card layout" or "pie layout" — there are 3 layouts and N components,
and any of the N drops into any of the 3. (The per-slide examples in `index.html` each show
*one* pairing, e.g. cards-in-B, pie-in-C — they are samples, not couplings.)

#### The Layout axis (A / B / C) — head + area only

| Format | Head | Content area | Use when |
|---|---|---|---|
| **A** | `.c-head` — title + lead, **full width**, top | `.c-area` (full width, `top:330`) | the component wants the whole width |
| **B** | `.c-head--split` — title left 3-col / lead right 3-col (add `.c-lead--top` to the lead so its first line aligns with the big title) | `.c-area` (full width, `top:330`) | head is short, component is full-width below |
| **C** | `.c-head--24` — title+lead stacked in **left 2 cols** | `.c-area--24` (right 4 cols) | component sits beside the text |

#### The Component axis — author each in two responsive forms

A component only needs a *wide* form (for the A/B full-width area) and a *narrow* form (for the
C right-4-col area). e.g. the mosaic ships `.mosaic--h` (wide) + `.mosaic--v` (narrow); bar/
column/pie/cards/circles simply reflow via flex. **Rule going forward: every new component must
be authored for all three layouts** — when only one example is provided, build the wide+narrow
forms so it works in A, B and C.

#### Placement matrix — how a component fills its area

| | A / B | C |
|---|---|---|
| **Content area** | height **variable** — grows as the head shrinks (set `.c-area top:` to clear the head: ~330 for a 1-line A head, ~420 for a taller/split B head) | **fixed** (right 4 cols, `top:60` → `bottom:120`) |
| **Component spans** | full **width** | full **height** |
| **If smaller than area** | shorter than the area → **centered vertically** | narrower than the area → aligned to the **right edge** |

This is baked into the wrappers: `.c-area` is a `flex-column / justify-center` box (full-width
children, vertically centered when short); `.c-area--24` is a `flex-row / justify-end` box
(full-height children, right-aligned when narrow). A component that should *fill* simply sets
`height:100%` (and `width:100%`); one that's naturally smaller is placed by these rules
automatically — don't hard-pin it.

#### Component inventory (drop any into any layout)

| Component | Class(es) | Notes |
|---|---|---|
| Timeline | `.tl` | horizontal milestone axis; min text 24px |
| Donut chart | `.chart-donut` | ring; hole carries headline figure. accent or single-hue |
| Pie chart | `.chart-pie` | **solid**; number size ∝ slice, placed at each slice's centroid. accent or mono |
| Horizontal bars | `.hbars` / `.hbar` | track tint + solid fill; labels share one bottom baseline |
| Column bars | `.col-bars` / `.col-bar` | vertical; fills height |
| Roadmap / gantt | `.gantt` | week grid + bars; dashed "today" line |
| Stat mosaic | `.mosaic` (`--h` wide / `--v` narrow) | binary area split ½→¼→⅛→⅛; not value-proportional |
| Solution cards | `.s-cards` / `.s-card` | 2–5 white boxes, accent chip top-right, title+desc bottom |
| Solution circles | `.s-circles` / `.s-circle` | 2–5 accent circles, centered label+title+desc |
| Text bands | `.t-bands` / `.t-band` | 2–5 stair-stepped text bars, accent fills, bold via `<strong>` |
| Trend curve (추이 그래프) | `.trend` | smooth **dashed** line + lilac area over a month axis; focus on the *trend*, not exact values. Highlight points = yellow chip + stalk + ringed dot |
| Line table | `.ltable` (`.lt-cat` bold cell, `--tight` for 90px rows; wrap N single-col `.ltable`s in `.lt-cols` for a multi-column table with **independent per-column dividers**) | row-divider-only table; all text 30px, category/header bold; row height 100px (→90 if tight); fills full width. **Keep each cell to one line** — shorten the copy rather than wrap; `.ltable--1line` clamps as a safety net |

Numerals default to **medium**; bump one step (`*--hi`) only for a single, deliberately-
emphasised figure. Component corners follow a **radius scale**: `--radius` 2px (chip/swatch),
`--r-bar` 10px (chart bars), `--r-block` 20px (cards/mosaic), `--r-pill` 999px (pill chips),
`--r-circle` 50% (dots/donut/hub). See the "Radius scale" card.

> **Type-scale exception — data figures are intentionally variable.** Chart text and chrome sit
> on the scale (24–120). The big **data numbers** in stat mosaic (`.mz__num` 80–220) and pie
> labels (`.chart-pie__lbl`) are deliberately sized *in proportion to their value*, so they are
> an accepted exception to the fixed scale — do not normalise them to a scale step.

> **Hairline / line system.** Widths `--line-w` 1px, `--line-w-mid` 2px, `--line-w-ring` 4px.
> Colors: `--line-ink` (rules on light), `--line-soft` grey-200 (card inner edge), `--line-mid`
> grey-500 (structural dashed), `--line-on-dark` (rule on black covers), `--line-grid` lilac /
> `--line-grid-strong` lilac-700 (chart gridlines). Shorthands `--rule` (1px solid ink) and
> `--rule-soft` (1px grey-200) for borders. See the "Hairlines & lines" card.

> **Two table styles.** *Line* (`.ltable`) = row-divider lines only, keep cells to one line.
> *Fill* (`.ftable`) = each cell is a filled white capsule card (`.ftable__cell`) in a grid
> row; header is a solid bar (`--lilac` or dark). Fill cells **grow with content** so a cell
> may be multi-line. Cat cell `--cat` (bold), centered `--center`, selected/highlight row
> `--sel` (lilac inner border + lilac text). The fill table is `height:100%` and its body rows
> `flex:1 1 auto`, so **rows distribute to fill the content area and auto-compress when there
> are many** — it never spills past the bottom margin.
>
> **Layout > component.** The page layout (margins, content area) always wins. If a component's
> content is large enough to exceed the content area, **shrink the component as a whole to fit**
> (compress row heights, reduce gaps, drop to `.ltable--tight`/smaller cells) rather than letting
> it bleed past the bottom margin.

#### Bespoke patterns — value-chain / relationship diagrams (NOT a fixed component)

Some slides tie business relationships together as a **value chain**. These vary too much in
node count, geometry and copy to standardize into one class — treat them as **bespoke
compositions built from existing tokens** (lilac/mint circles, dashed mint/lilac arrows, white
pill labels, the `IP`/hub motif). The system supports at least these expressions; build each
per-slide rather than reaching for a component:

- **Circular flow loop** — labelled nodes (lilac circles) placed around a large ellipse,
  connected clockwise by curved arrows, alternating circle-node / transition-label.
- **Hub-and-spoke (radial)** — a two-tone center disc (e.g. mint `IP`) ringed by a dashed
  arrowed circle, with white pill labels radiating around it. *(Sample: `slides/Value-Chain.html`.)*
- **Looping chain with cards** — dark rounded cards + an ellipse "umbrella" node, joined by a
  long dashed loop with arrowheads, center caption naming the whole chain.

Keep them flat (no shadows beyond a soft pill shadow), accents as flat fills, arrows dashed in
an accent, labels in Pretendard Bold. They live in the normal A/B/C content area.

---

## Fonts — note

Both brand fonts ship as the **real uploaded files** (Pretendard OTF; Instrument Sans
variable TTF). No substitutions were needed. Pretendard is wired as static weights
300/400/500/600/700/800/900; Instrument Sans as a single variable face (400–700) plus its
italic. If you later want Pretendard's *Variable* build for finer weights, drop it in
`fonts/` and update the `@font-face` blocks in `colors_and_type.css`.
