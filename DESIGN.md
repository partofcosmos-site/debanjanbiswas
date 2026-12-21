# DESIGN.md — Debanjan Biswas Research & Engineering Portfolio

## 1. Visual Direction & Philosophy
- **Reference Lineage:** Dieter Rams (Braun technical sheets), Edward Tufte (high data-ink editorial ledgers), and Linear (quiet neutral graphite dark mode).
- **Audience:** Research Science Initiative (RSI-India, IISc Bengaluru / MIT CEE) faculty reviewers, robotics/physics mentors, and open-source collaborators.
- **Core Rule:** Zero decorative neon, zero glowing blobs, zero glassmorphism blur soup, zero bento-box card clutter, zero emojis as structural icons, zero em-dashes in copy. Every pixel either carries verified scientific/engineering evidence or structural hierarchy.

## 2. Canonical Color Tokens
### Paper Mode (Default — `data-theme="paper"`)
- `--bg`: `#f4f3ef` (warm architectural paper canvas)
- `--surface`: `#fbfaf7` (raised technical sheet surface)
- `--surface-control`: `#ffffff` (interactive control resting surface)
- `--surface-hover`: `#eae8e2` (subtle hover fill)
- `--ink`: `#141413` (primary jet-black ink, contrast > 16:1)
- `--ink-2`: `#4a4945` (secondary warm graphite body ink, contrast > 8.1:1)
- `--ink-3`: `#696760` (muted metadata/unit ink, contrast >= 5.0:1 WCAG AA)
- `--hairline`: `#d6d3cb` (1px horizontal/vertical section hairlines)
- `--rule`: `#b8b5ac` (1px structural dividers & control borders)
- `--accent`: `#ea580c` (International Signal Orange for physical indicators & active borders)
- `--accent-ink`: `#c2410c` (deepened Signal Orange for small text links, contrast >= 5.2:1)
- `--ok`: `#15803d` (Forest Signal Green for nominal/illuminated status dots)
- `--warn`: `#b45309` (Ochre Amber for penumbra/caution state)

### Graphite Mode (Dark — `data-theme="graphite"`)
- `--bg`: `#0d0d0f` (pure neutral graphite canvas)
- `--surface`: `#141417` (raised instrument panel)
- `--surface-control`: `#1b1b20` (interactive control surface)
- `--surface-hover`: `#232329` (hover state)
- `--ink`: `#f4f4f5` (primary off-white ink)
- `--ink-2`: `#a8a8b2` (secondary body ink)
- `--ink-3`: `#82828e` (muted metadata ink)
- `--hairline`: `rgba(255, 255, 255, 0.09)`
- `--rule`: `rgba(255, 255, 255, 0.16)`
- `--accent`: `#fb923c`
- `--accent-ink`: `#fb923c`
- `--ok`: `#4ade80`
- `--warn`: `#fbbf24`

## 3. Typography & Spatial Rhythm
- **Display Serif:** `'Instrument Serif', Georgia, serif` (weight `400`, letter-spacing `-0.02em`, line-height `1.06`)
- **UI & Body Sans:** `'Inter', system-ui, sans-serif` (weights `400`, `500`, `600` only; body `15px`, line-height `1.62`)
- **Technical Monospace:** `'IBM Plex Mono', ui-monospace, monospace` (`11px`–`12.5px`, `font-variant-numeric: tabular-nums` on every figure, angle, date, and metric)
- **Spacing Grid:** Strict `4px` / `8px` multiples (`max-width: 1120px`, `24px` gutter, `64px` section cadence, `4px` inner control radius, `6px` outer instrument radius).

## 4. Accessibility & QA Gates
- WCAG 2.2 AA contrast verified in both `paper` and `graphite` themes.
- Zero horizontal overflow at `1440x900` desktop and `390x844` mobile.
- Full keyboard accessibility (`Esc` closes dossier drawer, visible focus rings, `aria-pressed` / `aria-selected` states).
- Zero UTF-8 mojibake, zero JS console errors, zero dead local assets.
