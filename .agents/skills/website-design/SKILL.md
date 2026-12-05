---
name: website-design
description: Design, build, restyle or review a website or landing page so it looks made for this client and not AI-generated or templated. Merges frontend-design, ui-ux-pro-max, ui-styling and taste-skill into one workflow with searchable design data and browser checks.
---

# Website design

One workflow for building websites that read as designed by a person for this specific client. It
combines four sources, kept whole in `sources/` (see `NOTICE.md`):

| Source | What it brings | Where |
|---|---|---|
| frontend-design (Anthropic) | The design mindset: ground the look in the subject, plan tokens, check the plan against the AI defaults, restraint, writing | `sources/frontend-design/SOURCE-SKILL.md` |
| ui-ux-pro-max | A searchable local database: styles, palettes, font pairings, 141 UX rules, landing structures, icons, GSAP motion presets, stack notes | `sources/ui-ux-pro-max/` |
| ui-styling | Implementation for Tailwind CSS and shadcn/ui: utilities, theming, dark mode, accessible components, config generator | `sources/ui-styling/` |
| taste-skill | Page plans by kind of business, copy rules and a copy linter, a CSS/JS kit, motion layer, and headless-browser checks (layout, consistency, perf, gate) | `sources/taste-skill/` |

`<ws>` below means this skill's folder. `<tp>` is `<ws>/sources/taste-skill`, `<ux>` is
`<ws>/sources/ui-ux-pro-max`, `<st>` is `<ws>/sources/ui-styling`. Run every command from the
project root and give the script its full path.

## 0. Order of authority

When the sources disagree, decide in this order:

1. **The user's words and the brand brief.** If the brief pins a colour, font, mood or layout, follow
   it exactly, even where a source bans it. Example: taste-skill bans violet and lavender, and
   ui-ux-pro-max tends to suggest purple for education; a brand that *is* lilac keeps lilac, but
   builds it as a considered palette (tinted neutrals, one deep ink, a restrained accent), never the
   stock `#7C3AED` to `#8B5CF6` gradient.
2. **The project's own memory and existing site.** Read the repo's CSS tokens, fonts and components
   first. A restyle evolves what exists unless asked to start over.
3. **frontend-design's judgement** on taste: what is a default and what is a choice.
4. **taste-skill's rules** on page structure, copy and checks.
5. **ui-ux-pro-max and ui-styling** as reference data and implementation detail. Their search output
   is raw material, never the final design: run every result through step 4 below.

## 1. Read the brief and name the subject

- Write down: what the site is for, who it is for, the one main action (a verb and an object:
  "Download the notes", "Book a class"), and the real material on hand (logo, photos, prices, links).
- If the brief does not say what the subject is, propose one concrete subject, audience and primary
  job, and confirm it. The subject's world (its materials, vocabulary, artefacts) is where the
  distinctive choices come from.
- Place the site in taste-skill's kinds (`<tp>/SOURCE-SKILL.md` section 1): software, gaming, tech,
  product, service or place. That decides how much effect and motion is allowed: only software,
  gaming and tech get shader grounds, scenes and loops. Everyone else gets photographs, flat colour,
  type, real icons, one hero entrance, one or two deliberate moments and a quiet hover layer.
- Detect the stack from the project (plain HTML/CSS, Tailwind, React/Next, Vue, Astro...). Never
  assume one. A static HTML site stays static.

## 2. Gather raw material (do not adopt it yet)

Pick what fits the task; you do not need all of it.

```bash
# A full suggested system: pattern, style, palette, type pairing, effects, anti-patterns
python3 <ux>/scripts/search.py "<product> <industry> <2-3 mood words>" --design-system -p "<Name>"
#   dials: --variance 1-10 (calm to bold), --motion 1-10, --density 1-10
#   tokens: --tokens css  or  --tokens dtcg
# One concern at a time
python3 <ux>/scripts/search.py "<query>" --domain style|color|typography|google-fonts|landing|ux|icons|gsap|chart
python3 <ux>/scripts/search.py "<query>" --stack html-tailwind|react|nextjs|astro|vue|svelte|shadcn
# Palettes and type pairings dealt for the trade, with a history so pages differ
node <tp>/scripts/start.mjs deal --page <kind> --trade "<trade>" --history .taste-skill/history.json
```

Read on demand, not all at once:

- UX rules by priority (accessibility, touch, performance, layout, type, motion, forms, navigation):
  `<ux>/references/quick-reference.md`; pre-delivery checklist: `<ux>/references/pro-rules.md`.
- Copy: `<tp>/references/copy.md`, `copy-voice.md`, `copy-tells.md`, `copy-registers.md`, `copy-moves.md`.
- Layout and section plans: `<tp>/references/layout-v4.md`, `sections.md`, `sections-library.md`.
- Motion: `<tp>/references/motion.md`, `moments.md`. Photos: `photos.md`. Icons: `icons.md`.
- Tailwind/shadcn: `<st>/references/*.md`. Canvas/poster-style visuals: `<st>/references/canvas-design-system.md`.

## 3. Write the copy first

Words make a page look templated as fast as visuals do. Before layout:

- Write from the visitor's side, in plain words. Name things by what people understand.
- The h1 says what this is and for whom; put one hard, true fact on the first screen.
- A noun in every heading; every button a verb and an object, and the same name through the flow
  ("Download" leads to "Downloaded").
- Invent nothing: no reviews, quotes, figures, customers or origin stories the brief does not give.
- Avoid the counted tells (`copy-tells.md`): slop words (elevate, seamless, unlock, robust...), stock
  lines ("Whether you're A or B"), "X. Y." headings used more than once, "not X but Y" frames,
  strips of three stats under one-word labels, virtue words about yourself, em dashes everywhere,
  an arrow after every link.
- Lint the draft or the page: `node <tp>/scripts/copy-lint.mjs index.html --kind <kind>`. Fix every
  FAIL; fix each WARN or say why it stays.

## 4. Plan, then hold the plan against the defaults

Write a compact plan:

- **Colour:** 4 to 6 named hex values with roles (ground, ink, surface, accent, muted, line).
- **Type:** one or two families with roles, chosen for this subject, and a clear scale (Elements of
  Typographic Style ratios), body lines under about 80 characters.
- **Layout:** one sentence and an ASCII wireframe per key screen; alignment stated. Plan as screens:
  the hero alone on the first screen, each section one or two screens tall, equal left and right edges.
- **The one memorable thing:** where the boldness goes. Everything else stays quiet.
- **Motion budget:** one hero entrance on load, one or two deliberate moments, a hover layer.

Then review it. If any part is what you would produce for any similar page, change it and say what
changed and why. The current AI defaults to check against:

1. Warm cream ground (near `#F4F1EA`) with a high-contrast serif and a terracotta accent (near `#D97757`).
2. Near-black ground with one acid-green or vermilion accent.
3. Broadsheet layout: hairline rules, zero radius, dense newspaper columns.
4. The SaaS card kit: everything in identical rounded cards, one radius, the same soft grey shadow,
   gradient washes as decoration.
5. Template chrome: an ALL-CAPS tracked eyebrow over every heading, "A · B · C" meta strings,
   "WORD — fragment" labels, `#0B0B0B` standing in for black, monospace for small labels, "→" on
   every link and button.
6. Purple-to-violet gradients, glassmorphism and claymorphism used because the database suggested them.
7. One word of the headline in italic or a second colour; numbered 01/02/03 markers on content that
   is not a sequence; a big number with a small label as the hero.
8. Fade-and-slide-up on every section and hover lift on every card.

Any of these is fine when the brief asks for it. None is fine as a default.

## 5. Build

- **Static HTML/CSS** (like a GitHub Pages site): write tokens as CSS custom properties in one
  `:root` block, one button pair, one card style, one radius scale, one link look. taste-skill's kit
  (`<tp>/assets/system.css`, `system.js`, `starter.html`, `assets/motion`) can be copied into the
  site's `assets/` when starting fresh; for an existing site, borrow patterns, keep its own files.
- **Tailwind / shadcn/ui**: follow `<st>/SOURCE-SKILL.md`. `python3 <st>/scripts/tailwind_config_gen.py`
  writes a themed config (it refuses to overwrite one without `--force`); `<st>/scripts/shadcn_add.py`
  wraps `npx shadcn add`. Put the plan's tokens into the theme rather than keeping shadcn's defaults.
- **Other stacks**: `search.py --stack <stack>` for its idioms.
- Watch CSS specificity: section-level and element-level selectors cancelling each other's spacing
  is the common bug.
- Visuals: real photographs where they fit (licensed stand-ins only when the client has none, listed
  as such; `node <tp>/scripts/photos.mjs` searches Wikimedia Commons), real full-colour icons for real
  tools (`<tp>/scripts/icons.mjs`), SVG icons never emoji. No caption under an image; credits in one
  footer line.
- Motion, by permission level:
  - Always: buttons step on hover and press on click, linked cards lift about 2px, photos zoom 1.02
    inside their frame, underlines draw; 150 to 300 ms; transform and opacity only.
  - One hero entrance on load. One or two moments in their own sections that move for a reason
    (`moments.md`; GSAP presets via `--domain gsap`).
  - Never: fade-in on every section, parallax on text, scroll-jacking, tilt, carousels, timed tabs.
  - Everything rests under `prefers-reduced-motion`, and nothing stays hidden.
- Quality floor, without announcing it: responsive at 1440, 1024, 768, 390 and 320; no sideways
  scroll; visible keyboard focus and a skip link; contrast 4.5:1 for text; 44px tap targets; alt
  text; labelled form fields; title, description and share tags; images sized to avoid layout shift.

## 6. Check with real screenshots

Use the scripts, one at a time, in the foreground (each runs a headless Chrome; Node 22+). If Chrome
is not found, set `CHROME_PATH`; in a container running as root, point it at a two-line wrapper that
adds `--no-sandbox`, or Chrome will not start.

```bash
node <tp>/scripts/copy-lint.mjs index.html --kind <kind>
node <tp>/scripts/shoot.mjs --url index.html --w 1440 --out shots/1440.png --profile .taste-skill/chrome
node <tp>/scripts/shoot.mjs --url index.html --w 390 --out shots/390.png --profile .taste-skill/chrome
node <tp>/scripts/consistency.mjs index.html --widths 1440,1024,768,390 --profile .taste-skill/chrome --page <kind>
node <tp>/assets/layout/check.mjs --url index.html --profile .taste-skill/chrome --sizes 1440x900,768x1024,390x844 --shots shots/layout
node <tp>/scripts/perf.mjs index.html --profile .taste-skill/chrome
```

Optional strict mode: taste-skill's finish gate (`node <tp>/scripts/gate.mjs --start index.html --kind
<kind> ...`, then `gate.mjs index.html`; see `<tp>/references/gate.md`). It encodes taste-skill's
house rules in full (one section per screen, photo counts, dealt moments), so on an existing site
with its own structure, read its FAILs as advice and waive with a reason where the brief wins.
Never edit the kit's files to clear a check. Add `.taste-skill/` and `shots/` to `.gitignore` if the
project should not keep them.

Look at every screenshot yourself. Then the mirror test: remove one accessory.

## 7. Report

Say what was built, the plan (palette and why it fits the subject, type, layout, the memorable
thing, motion), what you changed after the default check, the copy-lint and checker results, any
stand-in photos or assumed facts the client must replace, and what you could not check.
