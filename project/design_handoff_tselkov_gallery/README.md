# Handoff: Oleg Tselkov — Curatorial Gallery Landing

## Overview
A single-page curatorial presentation of three paintings by Oleg Tselkov (Олег Целков) — a Russian non-conformist artist. The page is designed as a "curated room" with an editorial, gallery-catalog aesthetic: monochrome typography on white, with each painting given its own coloured "hall" (full-bleed background) that matches the dominant pigment of the canvas.

The page supports two languages (English / Russian) with a switcher in the header, and is fully responsive — desktop and mobile (iPhone-optimised).

## About the Design Files
The files in this bundle are **design references created in HTML** — a working prototype showing the intended look, content, and behavior. They are **not** production code to ship as-is.

The task is to **recreate this HTML design in the target codebase's existing environment** (React / Next.js / Vue / Astro / SwiftUI / etc.) using its established patterns, component library, i18n system, and routing. If no environment exists yet, choose the most appropriate framework for a small static-content site (Next.js or Astro recommended) and implement there.

The HTML/CSS in `index.html` is a faithful, semantic reference — feel free to lift exact CSS values, copy content verbatim, and reuse the i18n key structure.

## Fidelity
**High-fidelity (hifi).** All colours, typography, spacing, layout grids, and copy are final. Recreate pixel-perfectly.

## Screens / Views

The page is a single long-scroll document with seven distinct sections, in order:

### 1. Page Header (sticky-feeling, top of page)
- **Layout**: full-width band, `display: grid; grid-template-columns: 1fr auto;`. White background, 1px hairline bottom border.
- **Left**: small caps mark — "SELECTED WORKS · CURATED PRESENTATION" (i18n key: `header.mark`)
- **Right**: meta row — "Paris · Atelier" (i18n: `header.place`), "2000 — 2014" (static), and the **EN/RU switcher**.
- **Padding**: `var(--space-5) var(--space-7)` desktop; reduces and stacks vertically below 720px.

### 2. Hero
- **Layout**: 2-column grid `grid-template-columns: 1fr auto;`, white background.
- **Left**: small overline "Oleg Tselkov · Олег Целков", giant serif headline ("One face, painted *endlessly*." / "Одно лицо, написанное *бесконечно*.") with italic accent in purple, and a sub paragraph in serif body.
- **Right**: aligned-bottom meta box — large numeral "03" + caption "Works in this collection" / "работы в коллекции".
- **Headline size**: `clamp(72px, 9vw, 156px)` desktop; `clamp(40px, 11vw, 64px)` mobile.

### 3. Intro / About
- **Layout**: 2-column grid `1fr 1.6fr` with a tiny "№ 00 · About" label in the left column (sticky-positioned), and three paragraphs of body copy on the right. The first paragraph has a serif drop-cap.
- **Drop-cap**: 80px serif display, sits on first line, 8px right margin, baseline-shifted.

### 4. Work Card × 3 (Walk, Head with Legs, Billiard)
Each painting gets one `<article class="work">` containing four sub-sections stacked vertically:

#### 4a. Work Header
- 3-column grid `auto 1fr auto`. Left: huge purple "№ 0X" numeral. Centre: tiny "OLEG TSELKOV" overline + huge serif title (the painting name with terminal full stop). Right: meta column — bold year, "Oil on canvas" / "Масло, холст", dimensions.
- Bottom-aligned. Hairline top border.

#### 4b. Work Canvas (the painting itself + catalogue strip)
- **This section uses a coloured background per painting** (the "hall"):
  - Walk → `--coart-pink-200` (warm pink)
  - Head with Legs → `#2A0820` (deep purple) with white text
  - Billiard → `#0B2A24` (deep teal/green) with white text
- The painting image is centered, max-width 1280px, with a subtle `box-shadow` drop frame.
- Below the image: a 4-column `<dl class="work-rule">` strip — Title / Artist / Year / Medium & Size.
  - **Important**: the desktop grid template was changed to `1fr 1fr 0.7fr 1.6fr` so the "Medium & Size" cell is wide enough to keep "Oil on canvas · 130 × 195 cm" on one line. Each `<dd>` has `white-space: nowrap`.
  - On mobile (`max-width: 720px`), it collapses to a single column.

#### 4c. Work Essay (the curatorial notes)
- 2-column grid `1fr 1.2fr`. White background, default ink colour.
- **Left column (.essay-side)**:
  - Small caps stamp — "Notes № 0X" / "Заметки № 0X"
  - Italic serif H3 — short headline with one word italicised in purple
  - A figure: portrait/installation photo + figcaption (italic serif, small)
  - **Acquisition contacts block** (see below)
- **Right column (.essay-text)**:
  - 2–4 body paragraphs (serif, 19px desktop / 16px mobile, line-height 1.6, max-width 60ch)
  - One `<p class="pull">` quote with 3px coloured left-border (purple by default, pink/green variants for Walk/Billiard)

#### 4d. Acquisition Contacts Block (NEW — appears in every essay-side, below the figure)
- **Container**: `border: 1px solid rgba(0,0,0,.10); border-left: 3px solid var(--coart-purple-600); background: rgba(255,255,255,.5); border-radius: 4px; padding: var(--space-5)`
- **Lede**: small caps "TO DISCUSS ACQUISITION OF THE PAINTING:" / "УТОЧНИТЬ УСЛОВИЯ ПРИОБРЕТЕНИЯ КАРТИНЫ:"
- **List of two contacts** (vertical, gap `var(--space-2)`):
  - **RF / РФ** — Alexey Rakov / Алексей Раков — `tel:+79630511547` — Telegram + WhatsApp icon links
  - **LT / ЛТ** — Dimitri Sloboda / Дмитрий Слобода — `tel:+37061727824` — Telegram + WhatsApp icon links
- Each row: country code (small caps), name (italic serif), phone number (tabular-nums), then a pair of 22×22px round icon buttons.
- Telegram icon link: `https://t.me/+<phone>`. WhatsApp icon link: `https://wa.me/<phone>` (no leading +).
- Icon hover: Telegram → `#229ED9` (Telegram blue); WhatsApp → `#25D366` (WhatsApp green).
- Mobile: padding reduces, icon size grows to 28×28 for tap targets.

### 5. Closing Quote Bar
Full-width band, coloured background (deep purple `#2A0820`), white text. Giant serif quote ("I have painted one face all my life. I am not yet finished with it."), small "OLEG TSELKOV" attribution. Decorative quote marks "„" at top in purple.

### 6. Footer
Two-column flex row, small ui-font, hairline top border. Left: copyright. Right: "Catalogue · 03 Works" + "Paris · 2000 — 2014".

## Interactions & Behavior

### Language Switcher
- Two buttons (EN / RU) in the header, with a separator "/" between them on desktop.
- `aria-pressed="true"` on the active language.
- On click: re-render all elements with `[data-i18n="<key>"]` (textContent) and `[data-i18n-html="<key>"]` (innerHTML for keys that contain inline `<em>` or `<span class="drop">`).
- Persist choice in `localStorage` under key `tselkov.lang`. On load, read that key (default `'en'`) and apply.
- **Mobile**: switcher becomes a sticky pill — full segmented control with 48×36px tap targets, active state has dark fill + white text, separator hidden.

In a real framework, replace the vanilla `data-i18n` attribute pattern with the framework's i18n library (`next-intl`, `vue-i18n`, `react-i18next`, `@nuxtjs/i18n`, etc.). The full English and Russian dictionaries are in the inline `<script>` at the bottom of `index.html` — copy the keys verbatim.

### Phone / Messenger Links
- Phone: `tel:` link — taps open dialer on mobile.
- Telegram: `https://t.me/+<full international number>`
- WhatsApp: `https://wa.me/<digits without +>`

### Animations
None — page is intentionally still and reads like a printed catalogue. The only transitions are:
- Lang button colour transition: `var(--dur-med) var(--ease-out-soft)` (~250ms ease)
- Icon hover colour transition: same

### Responsive Behavior
Two breakpoints:
- **`max-width: 1000px`**: tablet — collapse 2/3-col grids to single column, reduce padding.
- **`max-width: 720px`**: phone — full mobile optimisation. Header stacks, hero compacts, work cards become fully vertical, switcher becomes pill, contact block shrinks but icons grow for tap targets, footer stacks. Includes `env(safe-area-inset-*)` for iPhone notch/home-bar.
- **`max-width: 380px`**: tightens further for iPhone SE / mini.

## State Management
Minimal:
- `lang: 'en' | 'ru'` — the active language. Single source of truth, persisted to localStorage.
- No other client state. The page is content-only.

## Design Tokens

All tokens are defined in `assets/colors_and_type.css` (the CoArt design-system stylesheet). Key values used:

### Colours
| Token | Hex | Use |
|---|---|---|
| `--coart-ink-900` | #1a1a1a | Body text, active lang button bg |
| `--coart-purple-600` | (purple from CoArt palette) | Italic accents, № numerals, contact block accent border, drop-cap, pull-quote default border |
| `--coart-pink-200` | (warm pink) | "Walk" canvas background |
| `--coart-pink-600` | (pink) | "Walk" pull-quote border |
| `--coart-teal-500` | (teal) | "Billiard" pull-quote border |
| `#2A0820` | (deep purple) | "Head with Legs" canvas + closing quote bg |
| `#0B2A24` | (deep teal-green) | "Billiard" canvas bg |
| `--fg-2` | (mid grey) | Secondary text, country codes |
| `--fg-3` | (light grey) | Tertiary, separators |
| `--hairline` | rgba(0,0,0,.10) | Section dividers |

### Typography
- `--font-serif-display`: large headlines (work titles, hero h1, drop-cap). A high-contrast modern serif.
- `--font-serif-body`: body paragraphs, italic figcaptions, contact names. A readable serif.
- `--ui-font`: Inter (loaded from `fonts/`) — used for all small caps labels, overlines, switcher, phone numbers, country codes.

### Spacing scale
`--space-1` through `--space-9` (defined in CSS). Used roughly: 1≈4px, 2≈8px, 3≈12px, 4≈16px, 5≈24px, 6≈32px, 7≈48px, 8≈64px, 9≈96px.

### Other
- Border radius: 0 on most, 4px on contact block, 999px on lang pill.
- Hairlines: 1px solid rgba(0,0,0,.10–.18).
- No shadows except a subtle drop on the painting frames.

## Assets

All located in `assets/painting/`:
- `walk.jpg` — the painting "Walk" (2000), 235 × 190 cm
- `head-with-legs.jpg` — the painting "Head with Legs" (2014), 130 × 195 cm
- `billiard.jpg` — the painting "Billiard" (2013), 97 × 195 cm
- `jonusauskas-portrait.jpg` — Dr. Laurynas Jonušauskas in front of "Walk" at Arty Cube, Vilnius
- `tselkov-portrait.png` — Oleg Tselkov beside "Head with Legs" at Arty Cube, Vilnius
- `billiard-superhow.jpg` — installation of "Billiard" at SuperHow gallery, Vilnius

Plus design-system tokens at `assets/colors_and_type.css` and Inter font files in `assets/fonts/`.

## Files in this Handoff
- `index.html` — the full design (single self-contained HTML page with inline CSS + i18n script)
- `tselkov-gallery.html` — same design, **bundled into a single self-contained file** with all images and fonts inlined (open in any browser, no internet required). Useful as a visual reference.
- `assets/` — colors_and_type.css, fonts, painting images
- `README.md` — this document

## Notes for the implementer
- The contact phone numbers and links are **real** — keep them exactly as they are. Same for the artist, painting titles, dimensions, and dates (these are catalogue data and must not be paraphrased).
- The body copy is final and editorial — do not rewrite. If you need to truncate for a different layout, ask first.
- The page is intentionally heavy on whitespace — do not tighten it.
- Russian translations are final. The Russian translator is the project owner; do not "improve" them.
- The CoArt design tokens are in `assets/colors_and_type.css` — treat that file as the source of truth for colours and type. The few hardcoded hex values (`#2A0820`, `#0B2A24`, `#229ED9`, `#25D366`) are intentional one-offs.
