# DESIGN_PLAN.md — Token-Mapped Architecture for debanjanbiswas.pages.dev

## 1. Unified Shell Across All 6 Pages
Every page (`index.html`, `lab.html`, `resources.html`, `resume.html`, `contact.html`, `lounge.html`) shares:
- Sticky `56px` hairline header (`--bg` translucent backdrop, `1px solid --hairline`)
- Brand mark: `24x24` jet-black monogram square (`--ink` fill, `--bg` ink) + `Debanjan Biswas`
- 5-item academic primary navigation (`Index`, `Orbit Lab`, `Reading`, `CV`, `Contact`) with `2px solid --accent` active underline
- Quiet `Paper / Graphite` theme switcher persisted via `localStorage.db_theme`
- Flush hairline footer with copyright, discipline tag, and quiet secondary link to `Lounge`

## 2. Page-by-Page Component Mapping
1. **`index.html` (Research & Engineering Portfolio):**
   - **Hero Spread (12-col grid):** Left 7 cols (`meta-kicker`, `Instrument Serif` H1, grounded 2-sentence bio, primary `--ink` CTA + `--rule` hairline links, 4-column unboxed Swiss telemetry strip). Right 5 cols: **Interactive Dual-Mode Technical Instrument** (`SHADOWLINE 4.0 Lunar South-Pole Solar Horizon` + `Keplerian Orbit Trace`) with live pointer/slider solar elevation & eccentricity controls and `tabular-nums` Kleene K3 / orbital readouts.
   - **Section 01 (`Selected Research & Engineering`):** Filterable Rams underline tabs (`All`, `Space & Physics`, `Robotics & Bio`, `Systems & Web`, `Publishing`) + 6 hairline-separated rows + **Slide-Over Technical Dossier Drawer** displaying problem statement, verified methodology, honest scope, and direct artifact links (GitHub, live apps, YouTube demos).
   - **Section 02 (`Programs & Verified Records`):** Chronological hairline spec ledger (IIT KGP KRITI RISE/i-KITES, GAAC 2026 #48, NASA Space Apps 2026, Pan-STARRS Citizen Astronomy, EF SET C1, WBBSE 91.86%, NMMS 2023, NSRI / Synthica / Hack Club).
   - **Section 03 (`Technical Baseline`):** Honest 3-column unboxed capability matrix (Hands-On Hardware & CAD, Scientific & Web Tooling, Active Exploration).
   - **Section 04 (`Elsewhere`):** Clean 6-cell hairline directory strip.
2. **`resume.html` (Printable Academic CV):**
   - Centered `820px` technical paper sheet with `@media print` A4 rules, zero em-dashes, verified RSI-India 2027 dossier facts, and honest skill baseline.
3. **`lab.html` (Newtonian Orbital Mechanics Sandbox):**
   - Full-width instrument frame preserving 100% of `app.js` Velocity Verlet physics hooks (`.sandbox-canvas-el`, presets, N-Body/Collision/Kepler toggles, live HUD) + clean 2-column KaTeX derivation ledger.
4. **`resources.html` (Physics & Math Reading Notes):**
   - Hairline TOC strip + clean expandable accordions (`.blog-card` / `.blog-trigger`) preserving all authentic Irodov and Olympiad study notes with zero mojibake.
5. **`contact.html` (Direct Contact):**
   - Clean 2-column header + direct email card + embedded Google Form in a quiet hairline frame.
6. **`lounge.html` (Personal Cinema & Reading Recess):**
   - Harmonized into the exact Paper/Graphite design tokens so no page on the domain reverts to legacy neon slop.
