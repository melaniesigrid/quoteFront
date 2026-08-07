# Quotefront

**Send quotes faster. Win jobs before your competitors reply.**

Marketing landing page for Quotefront — an estimate-intake system for local service
businesses. Prospects upload job details and photos, and the request comes back as a
structured scope, a ballpark estimate range, and a follow-up-ready lead summary.

🔗 **Live site:** https://melaniesigrid.github.io/quoteFront/

---

## What this repository is

This repo contains the **marketing site only** — a single, self-contained landing page
that explains the product and drives demo bookings. The Quotefront application itself
(intake form, estimate engine, lead database, admin view) is not part of this repo.

The page is static: no build step, no dependencies, no framework. Open `index.html` in a
browser and it works.

---

## The product it describes

Quotefront replaces the empty "contact us" form that most trade businesses use. Instead
of an enquiry with no photos and no measurements, the prospect completes a guided,
trade-specific intake, and the business owner receives:

| Output | Description |
| --- | --- |
| Structured scope | Trade-specific questions capture dimensions, materials, and access details |
| Job photos | Prospects attach photos straight from their phone camera |
| Ballpark estimate range | Generated from the business's own pricing rules — never a locked-in final price |
| Lead summary email | One tidy email with scope, photos, range, and a recommended next step |
| Lead database | Every request stored with details, photos, and status |

Target trades: **roofing, painting, landscaping, fencing, cleaning, and paving** — the
intake questions and estimate logic are customised per business.

---

## Page structure

The page runs in a single narrative arc from problem to booking:

| # | Section | Anchor | Purpose |
| --- | --- | --- | --- |
| 1 | Hero | `#top` | Positioning, primary CTA, and an animated mock quote request |
| 2 | The problem | `#problem` | Four ways manual estimating leaks revenue |
| 3 | The fix | `#outcomes` | Four capabilities that address each leak |
| 4 | How it works | `#how` | Three-step flow: submit → structure → qualified lead |
| 5 | Who it's for | `#niches` | Six trade verticals with per-trade intake examples |
| 6 | The difference | `#beforeafter` | Before/after comparison of the same enquiry |
| 7 | What you get | `#included` | Eight-item deliverables checklist |
| 8 | Next step | `#book` | Full-width CTA band |
| 9 | FAQ | `#faq` | Five objection-handling answers |

### Calls to action

The nav and hero "Book a demo" buttons are in-page anchors to `#book`. The CTA band at
`#book` holds the two real conversion paths:

| Path | Destination |
| --- | --- |
| Primary — "Book a demo" | https://cal.com/northboundsoftwarestudio/scope-call (opens in a new tab) |
| Secondary — email fallback | `hello@northboundsoftwarestudio.com`, subject pre-filled with "Quotefront demo request" |

Quotefront is built and run by [Northbound Software Studio](https://northboundsoftwarestudio.com),
so both routes point at Northbound's scope-call booking and shared inbox.

---

## Design system

All design tokens are defined as CSS custom properties in the `:root` block at the top of
`index.html`.

### Type

| Role | Typeface | Usage |
| --- | --- | --- |
| Display | Bricolage Grotesque | Headlines, section titles |
| Body | Public Sans | Paragraphs, UI text |
| Mono | Spline Sans Mono | Step labels, estimate figures, metadata |

Fonts load from Google Fonts with `preconnect` hints and `display=swap`.

### Colour

| Token | Value | Role |
| --- | --- | --- |
| `--paper` | `#F7F9FB` | Page background |
| `--white` | `#FFFFFF` | Card surfaces |
| `--navy-900` | `#0C1A2C` | Dark section background |
| `--navy-800` | `#122540` | Dark section elevated surface |
| `--navy-700` | `#1A3357` | Dark section borders |
| `--blue-600` | `#1E5D9E` | Primary action |
| `--blue-500` | `#2E75BE` | Hover / accent |
| `--blue-100` | `#DCEAF7` | Tinted fills |
| `--blue-050` | `#EDF4FB` | Subtle tinted backgrounds |
| `--steel` | `#5B7290` | Secondary text |
| `--line` | `#D6DEE8` | Light-section borders |
| `--amber` | `#F5A623` | Attention / estimate highlight |
| `--jade` | `#1E9E6E` | Positive confirmation |
| `--ink` | `#16202E` | Body text |

Dark sections (`.dark`) invert the palette against `--navy-900` and swap to
`--line-navy` for borders.

### Other tokens

- Radii: `--radius` (10px), `--radius-lg` (16px)
- Elevation: `--shadow-card` (resting), `--shadow-pop` (hover / featured)
- Content width: `--maxw` (1120px)

---

## Technical notes

**Single file.** Everything — markup, CSS, and JavaScript — lives inline in
`index.html` (~900 lines). This keeps the page to one request beyond fonts and makes it
trivially portable.

**Motion.** Scroll reveals use a single `IntersectionObserver` with a `0.12` threshold and
a `-40px` bottom root margin. Observed elements carry the `.reveal` class and are
unobserved after firing, so each animation runs once. Hero reveals fire on `load` rather
than on intersection, so above-the-fold content never waits for a scroll.

**Reduced motion.** A `@media (prefers-reduced-motion:reduce)` block disables transitions
and transforms for users who have asked for less animation.

**Responsive.** Mobile-first, with progressive enhancement at `640px`, `680px`, `720px`,
`820px`, `860px`, `900px`, `920px`, and `1000px`. Each breakpoint is scoped to the
component that needs it rather than to a global grid.

**FAQ.** Built on five native `<details>` / `<summary>` elements — keyboard accessible and
functional with JavaScript disabled.

**Navigation.** In-page anchors with `scroll-behavior: smooth` on `html`.

**No JavaScript required for content.** All copy is in the markup. With JS disabled the
page renders fully; only the reveal animations are lost.

---

## Local development

No toolchain, no `npm install`. Serve the directory over HTTP:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000

You can also open `index.html` directly with `file://`, though a local server is closer to
production behaviour.

To edit, open `index.html` — content, styles, and behaviour are all in that one file.

---

## Deployment

The site is deployed via **GitHub Pages**, serving the `main` branch from the repository
root.

| Setting | Value |
| --- | --- |
| Source | `main` branch, `/` (root) |
| Build type | Legacy (static, no Jekyll) |
| HTTPS | Enforced |
| URL | https://melaniesigrid.github.io/quoteFront/ |

Deploying is just pushing:

```bash
git add .
git commit -m "Your change"
git push origin main
```

GitHub Pages rebuilds automatically. Changes are usually live within a minute.

A `.nojekyll` file at the repo root disables Jekyll processing, so files and directories
beginning with an underscore are served as-is.

### Custom domain

To move the site to a custom domain, add a `CNAME` file at the repo root containing the
domain, point a DNS `CNAME` record at `melaniesigrid.github.io`, then re-enable
**Enforce HTTPS** in the repository's Pages settings once the certificate is issued.

---

## Files

```
quoteFront/
├── index.html    # The entire site — markup, CSS, and JS inline
├── README.md     # This file
├── .nojekyll     # Tells GitHub Pages to skip Jekyll processing
└── .gitignore    # .DS_Store, node_modules/, *.log
```

---

## Browser support

Modern evergreen browsers — Chrome, Edge, Firefox, and Safari, on desktop and mobile. The
page relies on CSS custom properties, CSS Grid, `IntersectionObserver`, and native
`<details>`, all of which have been broadly supported since 2020.

---

## Licence

© 2026 Quotefront. All rights reserved. No open-source licence is granted; the copy,
design, and branding in this repository are not for reuse.
