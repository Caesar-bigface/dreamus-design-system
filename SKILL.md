---
name: dreamus-design
description: Use this skill to generate well-branded interfaces, slides and assets for Dreamus (드림어스) — a Korean music-IP company — for production or for throwaway prototypes/mocks/decks. Contains essential design guidelines, colors, type, fonts, logo, photographic covers, and ready-to-copy slide templates.
user-invocable: true
---

Read `README.md` in this skill first, then explore the other files. It covers the brand
context, **content fundamentals** (Korean-first, "we" voice, no emoji), **visual
foundations** (black/white + Dove canvas, lilac/mint/yellow accents, flat — no shadows,
2px max radius), the **type hierarchy, alignment and layout rules** (128px margins, title 60,
body 32, nothing under 26px), and **iconography** (there isn't an icon set — type, color blocks and
hairlines do the work).

Key files:
- `colors_and_type.css` — import first; gives you `@font-face` for Pretendard + Instrument
  Sans, all color tokens (`--mint` is the brand primary, `--lilac`, `--yellow`, `--dove`,
  the grey scale) and the type scale + `.dm-*` helper classes.
- `slides/` — the slide template. `slides/index.html` is the 9-slide showcase deck (built on
  `deck-stage.js`); each `slides/*.html` is a standalone, self-scaling 1920×1080 slide you
  can copy and re-copy. `slides/slide.css` holds the shared board / footer / content styles.
- `assets/` — `Dreamus-logo-black.svg` / `-white.svg`, and the `bg_Cover-*` / `bg_EOD-*`
  duotone photographic backgrounds.
- `preview/` — small specimen cards for the design-system gallery.

When creating visual artifacts (slides, mocks, throwaway prototypes), **copy the assets out**
and produce static HTML the user can open. Reuse `colors_and_type.css` + `slides/slide.css`
and start from the closest `slides/*.html` template rather than inventing layout. Keep it
flat: hairlines not shadows, sharp corners, accents as flat fills, one long Korean sentence
per support block, Latin numerals/labels in Instrument Sans, **no emoji**. For production
code, copy the tokens and fonts and treat the README as the brand bible.

If the user invokes this skill without other guidance, ask what they want to build or design,
ask a few focused questions (audience, language mix, how many slides / which surface, accent
emphasis), then act as an expert Dreamus designer who outputs HTML artifacts **or** production
code as needed.
