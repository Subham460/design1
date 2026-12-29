# Awadh Hospital Pharmacy — public record (design1)

A public, login-free record website for one pharmacy under the Uttar Pradesh FDA order dated
1 October 2026. Notion-inspired visual redesign (`design1`) of the `up-pharmacy-design0` reference,
built as plain static files and hosted on GitHub Pages.

**Canonical record URL (QR target):** <https://subham460.github.io/design1/pharmacy/>

> **Demonstration record.** Awadh Hospital Pharmacy is a fictional pharmacy. Every licence,
> pharmacist, stock level, price and contact detail on this site is sample data. It is not
> affiliated with the Government of Uttar Pradesh and must not be used as a real pharmacy record
> until every demo value is replaced.

---

## 1. Live URLs and page map

| URL | What it is |
|-----|------------|
| <https://subham460.github.io/design1/> | Root redirect page → `pharmacy/` (preserves a hash; meta refresh + JS + visible EN/HI fallback links) |
| <https://subham460.github.io/design1/pharmacy/> | Public record, English (`lang="en-IN"`) |
| <https://subham460.github.io/design1/hi/pharmacy/> | Public record, Hindi (`lang="hi"`) |
| <https://subham460.github.io/design1/poster/> | Counter poster page, English — print toolbar, A4 sheet, print button, PDF link |
| <https://subham460.github.io/design1/hi/poster/> | Counter poster page, Hindi |
| <https://subham460.github.io/design1/order/> | Reference transcript of the UP FDA order, English (page chrome + notes also in Hindi) |
| <https://subham460.github.io/design1/hi/order/> | Order transcript, Hindi page chrome; order text stays verbatim English |
| <https://subham460.github.io/design1/404.html> | Not-found page, English (served by GitHub Pages for missing paths) |
| <https://subham460.github.io/design1/hi/404.html> | Not-found page, Hindi (built for direct use) |

Assets served from the repo root:

| Path | What it is |
|------|------------|
| `assets/img/qr-pharmacy.png`, `.svg` | QR code for the canonical record URL (PNG 1200 px, error correction H, 4-module quiet zone; SVG vector fallback) |
| `assets/downloads/awadh-counter-poster-a4-en.pdf`, `-hi.pdf` | Prebuilt 1-page A4 poster PDFs (EN / HI) |
| `assets/img/poster-preview-en.webp`, `-hi.webp` | 1240 × 1754 poster previews rendered from the PDFs and shown on the record page |
| `assets/img/pharmacist-ananya.webp`, `pharmacist-rohan.webp` | Illustrative licensed stock photos (demo only, not real pharmacists) |
| `assets/fonts/*.woff2` + `OFL-*.txt` | Self-hosted OFL fonts: Inter, Source Serif 4, Noto Sans Devanagari, Noto Serif Devanagari |
| `assets/css/site.css`, `assets/js/{site,record,poster}.js` | Styles and vanilla-JS progressive enhancement |
| `sitemap.xml`, `robots.txt`, `.nojekyll` | Static-host metadata (`.nojekyll` keeps GitHub Pages from running Jekyll) |

### What visitors can do

- Read the record without login, cookies, analytics, third-party requests or patient data.
- Switch between English and Hindi on any page; the switch keeps the current page and `#hash`.
- Search/filter the weekly stock by text and status; search the price list. These are enhancements —
  the full lists are static HTML and readable with JavaScript disabled.
- Print the record poster (A4, one page) or download the prebuilt PDF.
- Read the order as a convenience transcript; the signed original prevails.
- On narrow screens, stock/price tables restack into cards with labels present in the DOM.

---

## 2. Requirements mapping (P0 R1–R10)

Requirements source: [`docs/requirements/requirements/core-requirements.md`](docs/requirements/requirements/core-requirements.md).

| ID | Owner on the site |
|----|-------------------|
| **R1** Public, login-free | Whole site is static, no auth, no forms, no cookies/analytics/tracking, no third-party runtime requests. Root `/` redirects to the record. No content gated behind tabs/modals. |
| **R2** Licence details, immediately visible | Record hero identity block + licence card (`#licence`): pharmacy name, licence holder, all 3 licence numbers with forms (20 / 21 / 20F), full licensed premises address. Both sit above the fold at 390×844 and 1440×900 (asserted in QA). |
| **R3** Pharmacists | `#pharmacists` — both appointed pharmacists, each with name, role, full State Pharmacy Council registration number, photo with descriptive alt text, and recorded consent date. |
| **R4** Weekly stock | `#stock` — 28 static rows (20 in / 6 low / 2 out), last-updated + next-refresh dates, text status labels (not colour alone), search + status filters + result count + empty state + clear, and the “indicative — please call to confirm” notice with the corrections phone. |
| **R5** Regular updates / dated info | Stock and price dates come from one source (`META` in `tools/data.mjs`) and render in both languages (English and Hindi month names). Order date also comes from data. Demo dates are fixed illustrative dates. |
| **R6** Hospital price list | `#price-list` — 20 rows with the five required columns (`Manufacturer name`, `Brand name`, `Generic drug name`, `PTR: Price to Retail (Hospital)`, `PTC: Price to Consumer`), both PTR/PTC definitions, effective date, INR with 2 decimals, caption + `<th scope="col">`, labelled focusable scroll region, and mobile card labels in the DOM. |
| **R7** Counter URL + QR/app-free access | Poster section `#poster` on the record; `/poster/` + `/hi/poster/`; prebuilt PDFs; QR PNG/SVG; A4 one-page print. Canonical URL is stored once in `tools/data.mjs` and printed on both posters. |
| **R8** Corrections contact | `#corrections` section, footer, stock notice, poster and order footer: corrections phone as a tappable `tel:` link, hours, and copy explaining how to report wrong details or confirm stock before travelling. Placeholder number is labelled as a demo placeholder. |
| **R9** Demo integrity | Demo labels near the top, on stock/price blocks, in the footer, on posters and on the order page; fictional names/licences/registrations; illustrative stock photos labelled; order labelled convenience transcript with “signed original prevails” and no-government-affiliation notes; no government emblems. |
| **R10** Hindi + English | Complete `/hi/...` routes for record, poster and order; visible keyboard-accessible language switcher that preserves page + hash; `lang="hi"` / `lang="en-IN"`; localized dates/prices/statuses; self-hosted Noto Devanagari fonts; Hindi poster + PDF with identical QR/URL/phone/licence numbers. Official identifiers and the order text stay verbatim. |

Order transcript details: `/order/` and `/hi/order/` preserve the supplied English order text verbatim,
translate the surrounding chrome and notes, include a Hindi-labelled summary (not an official
translation), and print cleanly on A4 (site chrome, nav, summary, mapping and form controls hidden;
running header/footer via `@page order` margin boxes).

---

## 3. Demo disclosure and placeholder contacts

**Disclosure shown on the site:** “Demonstration record. Awadh Hospital Pharmacy is a fictional
pharmacy; every licence, pharmacist, stock level and price on this site is sample data. Not
affiliated with the Government of Uttar Pradesh.” (English and Hindi.)

**Demo values (all fictional / illustrative):**

- Pharmacy: Awadh Hospital Pharmacy, Shop No. G-04, Ground Floor, Awadh Multispeciality Hospital,
  Sector 14, Gomti Nagar, Lucknow, Uttar Pradesh 226010.
- Licence holder: Smt. Meera Srivastava. Licences: Form 20 `LKO/20/2026/01847`,
  Form 21 `LKO/21/2026/01848`, Form 20F `LKO/20F/2026/01849`.
- Pharmacists: Dr. Ananya Tripathi (`UP/SPC/2014/04821`, consent 14 Aug 2026) and Rohan Srivastava
  (`UP/SPC/2018/11276`, consent 02 Sep 2026) — photos are illustrative stock images, not real people.
- Dates: stock updated Mon 28 Dec 2026, next refresh Mon 4 Jan 2027, price list effective
  28 Dec 2026, order dated 1 Oct 2026. Fixed illustrative demo dates in `tools/data.mjs`.
- Stock: 28 items (20 in / 6 low / 2 out). Price list: 20 fictional rows, not an offer.

**Placeholder contacts — replace before launch:**

| Channel | Placeholder | Where it appears |
|---------|-------------|------------------|
| Phone / corrections / WhatsApp | `+91 90000 00000` · `tel:+919000000000` · `https://wa.me/919000000000` | Record header/footer, corrections block, stock/price notices, poster, order footer, PDFs |
| Email | `records@awadhpharmacy.in` | Record footer, order footer, PDFs |
| Domain | `awadhpharmacy.in` | Illustrative only — not guaranteed to exist |

**Replace-before-real-launch checklist:**

- [ ] Pharmacy name, licence holder, all licence numbers/forms, full address, hours.
- [ ] Pharmacist names, roles, registration numbers, consent dates and consented photographs.
- [ ] Real stock list/statuses, price list rows, dates, corrections phone (and WhatsApp/email if used).
- [ ] Remove/update demo labels only when real data is in place.
- [ ] Regenerate QR/poster PDFs/previews if the URL or any printed detail changes, and rebuild pages.
- [ ] Re-run `npm run qa:all` and the production checks.

---

## 4. QR target and regenerating QR / poster / previews / PDFs

The QR encodes the canonical record URL shown at the top of this README. Its single source is
`SITE.canonicalRecordUrl` in `tools/data.mjs`; change it there only if the site moves, and keep an
HTML redirect at the old URL if anything was already printed.

| Command | What it does |
|---------|--------------|
| `npm run build` | Regenerates the 12 static files at the repo root from `tools/` (6 pages + 2 404 pages + root redirect + `sitemap.xml` + `robots.txt` + `.nojekyll`). Zero-dependency Node. |
| `npm run qr` | Writes `assets/img/qr-pharmacy.png` (1200 px, EC level H, 4-module quiet zone) and `assets/img/qr-pharmacy.svg` using `qrcode`. |
| `npm run previews` | Prints the poster pages to `assets/downloads/awadh-counter-poster-a4-{en,hi}.pdf` via Playwright Chromium (A4, print backgrounds, CSS page size) and renders `assets/img/poster-preview-{en,hi}.webp` (1240 × 1754) with `tools/render_previews.py`. |
| `npm run assets` | `npm run qr` + `npm run previews` (the full derived-asset recipe). |

**Regeneration order after editing content, copy, CSS, data or URL:**

1. `node tools/build.mjs` (`npm run build`) — after any change under `tools/`, `assets/` or data.
2. `npm run assets` — whenever the poster, URL, phone, licence numbers or address changed.
3. `npm run qa:all` — decodes the QR PNG/SVG, poster renders, poster PDFs and order print PDFs, and
   checks sizes, page count, A4 media box, text identifiers and preview similarity.

Requirements: Node 22+, `npm install`, `npx playwright install --with-deps chromium`, and Python
packages `pymupdf pillow zxing-cpp` (also used by asset QA and preview rendering).

**If the URL or base path moves:** update `SITE.origin`, `SITE.basePath` and
`SITE.canonicalRecordUrl` in `tools/data.mjs`; update the hard-coded `/design1/...` paths in the
404 template in `tools/build.mjs` (and the repo slug in `SITE.repo`); then run `npm run build`,
`npm run assets` and `npm run qa:all`. Poster URL lines, QR, previews, PDFs, canonical/alternate
links, sitemap and robots are all derived from `SITE`.

---

## 5. Deploy and production verification

Hosting is GitHub Pages with source branch **`gh-pages`** (repo root), HTTPS enforced, `.nojekyll`
present. `main` is the source of truth; `gh-pages` is a direct mirror of `main`.

```bash
# publish (from main, clean tree)
git push origin main
git push origin main:gh-pages

# confirm Pages build
gh api repos/Subham460/design1/pages --jq '{status,source}'
# expected: status "built", source branch "gh-pages", path "/"
```

If Pages is not enabled yet on a new repo, push `gh-pages` (this auto-enables Pages on this token)
or enable it in repo Settings → Pages → Deploy from a branch → `gh-pages` / root.

**Production verification against the live URL:**

```bash
node tools/verify/qa.mjs --url https://subham460.github.io/design1/
python3 tools/verify/check_assets.py --url https://subham460.github.io/design1/
```

- `qa.mjs --url` runs the full browser matrix, links/assets, interactions, axe, print emulation and
  old-wording checks against production, writing to `qa-output/prod/`.
- `check_assets.py --url` fetches the live QR PNG/SVG, poster PDFs and previews (HTTP 200), decodes
  the live QR codes and PDFs, and compares previews to the PDF renders.

---

## 6. QA commands

```bash
npm install
npx playwright install --with-deps chromium
pip install pymupdf pillow zxing-cpp

npm run build          # regenerate static pages
npm run qa             # Playwright + axe browser QA (starts its own local server)
npm run qa:assets      # Python QR / poster PDF / preview / print-PDF checks
npm run qa:all         # npm run qa && npm run qa:assets (full gate)
```

- `tools/verify/qa.mjs`: serves the repo on an ephemeral local port with the `/design1/` prefix
  (mirroring GitHub Pages), then checks all pages at 1440, 1280, 1024, 961, 820, 768, 600, 390, 360 and
  320 px plus the root redirect: overflow, console/page/network errors, broken images (lazy images
  forced eager), single `<h1>`, header overlap, landmarks, skip link, first-viewport licence block
  at 390×844 and 1440×900, EN/HI P0 strings and counts, localized dates, links/anchors/assets/fonts,
  mobile menu keyboard + pointer, stock/price search/filters/empty/clear/Escape, language-switch
  hash preservation, print buttons, order TOC anchors, reduced motion, no-JS fallback, axe-core
  (WCAG 2 A/AA + best-practice) at 1440 and 390, print emulation for poster (1 A4 page) and order
  (clean transcript, margin-box running labels), and screenshots.
- `tools/verify/check_assets.py`: decodes checked-in QR PNG/SVG, checks both checked-in poster PDFs
  (1 A4 page, QR decodes at 150 dpi, identifiers, bottom legal band, Devanagari for HI, no screen
  chrome, everything in bounds), checks previews match the PDF renders, and when `qa-output/`
  exists checks the browser QA report, poster renders, poster print PDFs, order print PDFs
  (A4, page count, wording, running header/footer on every page, no stray drawings, print margins)
  and the 32 required screenshots. Works standalone; generated checks are skipped with a note if
  `qa-output/` is absent.
- Artifacts are written to `qa-output/` (gitignored): `qa-report.json`, `poster-render-{en,hi}.png`,
  `poster-print-{en,hi}.pdf`, `order-{en,hi}.pdf`, `screens/*.png`; remote runs go to
  `qa-output/prod/`.

CI/Make is not required; `npm run qa:all` is the release gate.

---

## 7. Accessibility and contrast notes

- **Automated axe-core:** 0 violations across all 8 pages at 1440×900 and 390×844 using tags
  `wcag2a`, `wcag2aa`, `wcag21a`, `wcag21aa`, `wcag22aa` and `best-practice`
  (reveal transitions disabled before measuring). No serious/critical issues.
- **No contrast exceptions.** Unlike the v1 Ember button exception (3.14:1), every text/background
  pair here meets WCAG AA:
  - primary CTA fill `#0075de` is used only with white text (4.57:1);
  - blue text/links use `#006ad0` on paper, white and sky tint (4.69–5.29:1);
  - muted body copy uses `rgba(0,0,0,.6)` (≈5.6:1 on paper; `#757575` at 4.23:1 is not used);
  - graphite `#615d59` (5.99:1 on paper) and slate `#696969` (5.49:1 on white);
  - never white body text on coral, sky wash, marigold or blue decorative fills.
- **Semantics/keyboard:** landmarks (`header`, `nav`, `main`, `footer`), one `<h1>` per page,
  skip link as first focusable element, visible `:focus-visible` styles, mobile menu is a button
  with `aria-expanded`, closes on `Escape` and link click, no keyboard traps, scroll regions are
  labelled and focusable.
- **Tables and status:** captions + `<th scope="col">`, stock status is a text label (not colour
  alone), mobile card labels are real DOM elements (not CSS `::before`), result counts use a live
  region.
- **Motion/no-JS:** `prefers-reduced-motion` disables reveals/transitions and never leaves content
  hidden; stock and price lists are static HTML and fully readable without JavaScript (with a
  `<noscript>` notice for the interactive controls).
- **Language:** `lang="hi"` on Hindi pages/content and `lang="en-IN"` on English, self-hosted
  Devanagari fonts (no CDN), localized dates/₹ formatting, language switch is a real link with
  `aria-current` and preserves page + hash.
- **Print:** poster prints on one A4 page with chrome hidden and `print-color-adjust: exact`;
  order transcript prints clean A4 pages with running labels in `@page` margin boxes and no stray
  list-badge drawings.

---

## 8. Design deviations and implementation notes

- **Visual system:** Notion-style reference (`docs/design-notion.md`) — warm paper canvas, white
  hairline cards, single blue primary action, flat fills, accent panels, no gradients or content
  shadows. Fonts are open-source stand-ins: Inter, Source Serif 4, and Noto Sans/Serif Devanagari
  for Hindi, all self-hosted under OFL (licence files in `assets/fonts/`).
- **Generator:** plain static files are generated by a zero-dependency Node script
  (`node tools/build.mjs`) into the repo root and committed; no server runtime or bundler is
  needed. Source of truth: `tools/data.mjs` (pharmacy, licences, pharmacists, stock, prices, dates,
  URLs, asset names) and `tools/i18n.mjs` (all English + Hindi copy). Do not edit the generated
  HTML by hand.
- **No v1 contrast exception:** the Ember `#ff5900`/white button pair from v1 is not carried over.
- **Static lists, progressive enhancement:** stock and price data are rendered to static HTML at
  build time; search/filter scripts only hide/show rows. Mobile price-card labels are in the DOM.
- **Print running header/footer:** the order page uses CSS `@page order` margin boxes (supported in
  Chromium print) rather than fixed-position overlays, so labels repeat on every page without
  overlapping content; browsers without margin-box support print cleanly without the labels.
- **404 pages:** generated in English and Hindi using absolute `/design1/...` asset paths so they
  render correctly at any missing-path depth.
- **QR generation:** reproducible via `npm run qr` (`qrcode` npm package), not a pre-baked binary.
- **Dependencies:** only dev tooling (`axe-core`, `playwright`, `qrcode`); runtime is zero
  dependencies. `npm audit` reports 0 vulnerabilities.

---

## 9. Repository layout (source vs generated)

```text
index.html, pharmacy/, hi/, poster/, order/, 404.html, hi/404.html, sitemap.xml, robots.txt, .nojekyll
    ← GENERATED by `node tools/build.mjs` (committed; do not hand-edit)
assets/                          committed static assets (CSS, JS, fonts, images, QR, PDFs)
tools/build.mjs                  static page generator + build-time content assertions
tools/data.mjs                   single source of truth: pharmacy, pharmacists, stock, prices, dates, URLs
tools/i18n.mjs                   all English + Hindi copy (structure-checked at build)
tools/lib.mjs                    helpers (dates, INR formatting, context, paths, escaping)
tools/components.mjs             shared head/header/footer/sprite/components
tools/pages/{record,poster,order}.mjs   page renderers
tools/qr.mjs                     QR PNG + SVG generator
tools/build-assets.mjs           poster PDF generation (Playwright) + preview render
tools/render_previews.py         PDF → WebP preview renderer (PyMuPDF + Pillow)
tools/verify/qa.mjs              browser QA (Playwright + axe-core), local or `--url` production
tools/verify/check_assets.py     QR / PDF / preview / print-output checks (PyMuPDF, Pillow, zxing-cpp)
docs/                            requirements snapshot, design notes, acceptance checklist
CHECKPOINT.md                    build/QA/deploy checkpoint log
qa-output/                       gitignored QA artifacts (reports, screenshots, print PDFs)
```

**Owner update routine:** edit `tools/data.mjs` / `tools/i18n.mjs` (or renderers/CSS), run
`npm run build`, and if any poster content changed run `npm run assets`; then run `npm run qa:all`,
review `qa-output/screens/` and `qa-output/qa-report.json`, commit both sources and regenerated
outputs, and deploy as in §5.

---

## 10. Requirements and evidence

- Requirements snapshot: [`docs/requirements/`](docs/requirements/) (upstream revision in
  `docs/requirements/UPSTREAM_REVISION.txt`).
- Release gate + evidence: [`docs/requirements/requirements/acceptance-checklist.md`](docs/requirements/requirements/acceptance-checklist.md).
- QA evidence (run results, decoded QR string, selected screenshots): [`docs/qa/README.md`](docs/qa/README.md).
- Visual brief: [`docs/design-notion.md`](docs/design-notion.md).
- Work log / deploy status: [`CHECKPOINT.md`](CHECKPOINT.md).
