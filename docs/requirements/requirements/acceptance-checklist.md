# Acceptance checklist

Release gate for any redesign. Tick every box against the **production URL** before calling the site done. Copy this file into the new repo's issue or PR description and link evidence (screenshots, test logs, decoded QR string).

> **Status (29 December 2026): all boxes verified against the production URL** <https://subham460.github.io/design1/> at commit `cc564d5`, with local + production QA. Evidence summary: [Verification evidence](#verification-evidence) below and [`docs/qa/`](../../qa/) (screenshots, decoded QR string, run results). Local artifacts (not committed): `qa-output/`; production artifacts: `qa-output/prod/`.

Test viewports used in v1: `1440×900`, `1280×900`, `1024×768`, `820×900`, `768×900`, `600×900`, `390×844`, `360×800`, `320×700`.

---

## A. Public access and scope (R1)

- [x] Production URL loads the public record in a private window with no login, OTP, prompt or app install.
- [x] No marketing/agency landing page, sales copy or enquiry form sits in front of the record. Root URL leads to the record (redirect is acceptable).
- [x] No patient data, cookies, analytics or third-party tracking scripts are present.
- [x] Viewing the record does not require network calls to third-party domains (fonts/assets self-hosted or same-origin).

## B. Licence details above the fold (R2)

- [x] Pharmacy name exactly matches the name on the licence in use.
- [x] Licence holder's name is visible.
- [x] Every applicable licence number is visible in full and labelled (demo: Forms 20, 21, 20F).
- [x] Full licensed premises address (unit, building, area, city, state, PIN) is visible.
- [x] On a 390 × 844 viewport, all four items are inside the first viewport without scrolling.
- [x] On a 1440 × 900 viewport, all four items are inside the first viewport without scrolling.
- [x] Licence details are not behind a tab, modal, accordion or "show more".

## C. Pharmacists (R3)

- [x] Every appointed pharmacist is listed (demo: 2).
- [x] Each entry shows name, role, full State Pharmacy Council registration number and photograph.
- [x] Photos have appropriate alt text and are not distorted.
- [x] Photos use only consented images; consent dates are recorded.
- [x] Pharmacist block is readable on mobile without horizontal scrolling.

## D. Weekly stock (R4, R5)

- [x] Last-updated date is visible, with day + date.
- [x] Next-refresh date (or explicit weekly cadence) is visible.
- [x] Every item shows a text status: In stock / Low stock / Out of stock (not colour alone).
- [x] Status counts match the data (demo: 28 items = 20 in, 6 low, 2 out).
- [x] The phrase **"indicative — please call to confirm"** (or equivalent) appears next to the list with a phone number.
- [x] Search and status filters work when present; result counts update; empty state is clear; clearing restores the full list.
- [x] Demo stock data is labelled demonstration/sample data.
- [x] All 28 demo rows have a visible status when JS is enabled; full list is shown before any search.

## E. Hospital price list (R6)

- [x] The five columns use the required labels: **Manufacturer name**, **Brand name**, **Generic drug name**, **PTR: Price to Retail (Hospital)**, **PTC: Price to Consumer**.
- [x] The PTR and PTC definitions from the order appear on the page.
- [x] Effective date is visible.
- [x] Demo price list has 20 rows and matches `assets/js/data.js`.
- [x] Prices show in INR with 2 decimals and Indian grouping.
- [x] At 390px the table restacks legibly; each value's label is present **in the DOM** (not only a CSS `::before`).
- [x] Table has a caption (can be visually hidden), column headers use `<th scope="col">`, and any horizontal scroll region is keyboard-focusable and labelled.
- [x] Demo price data is labelled fictional sample data and not an offer.

## F. Counter URL, QR and poster (R7)

- [x] Poster prints on **one A4 portrait page** at 100% with no clipped content.
- [x] Screen toolbar and site chrome are excluded from print (`@media print`).
- [x] Poster shows the full URL, QR code, pharmacy name, all licence numbers, full address, corrections phone and "what you can check" list.
- [x] QR code in the live SVG/PNG decodes to the canonical production record URL (zxing-cpp or phone camera).
- [x] QR code in the rendered poster page decodes to the same URL.
- [x] QR code in the prebuilt PDF (render at 150 dpi) decodes to the same URL.
- [x] Poster PDF is 1 page with A4 media box (~595 × 842 pt).
- [x] Printed poster footer/legal line is legible (not light grey on dark).
- [x] Poster preview image exists and matches the current poster.

## G. Corrections and updates (R5, R8)

- [x] Corrections phone number is visible on the record page, poster and footer, as a `tel:` link.
- [x] Corrections hours are shown.
- [x] Copy explains the number can be used to report wrong details or confirm stock before travelling.
- [x] Placeholder demo number is labelled as placeholder and documented in README.
- [x] Dates on page match the data source; no future or stale date is hard-coded outside the data file.

## H. Demo integrity (R9)

- [x] Demo record carries a visible "Demonstration record / sample data" label near the top and in the footer.
- [x] Fictional pharmacy disclosure is present (not a real pharmacy record).
- [x] Stock photos are labelled illustrative in the page or README.
- [x] Placeholder contacts listed in README.
- [x] Order page (if present) labels itself a reference transcript, says the signed original prevails, and disclaims government affiliation.

## I. Hindi language support (R10)

- [x] A visible, keyboard-accessible language switcher exists on every page and shows the active language.
- [x] Switching to Hindi keeps the visitor on the equivalent page/section; both languages are shareable/bookmarkable; no browser-language trap prevents reaching English.
- [x] All P0 content is present in Hindi: licence/identity labels, pharmacist headings/roles/labels, stock headings/dates/statuses/indicative notice, price-list headings + all five column labels + PTR/PTC definitions, corrections block, demo disclaimers.
- [x] Hindi page `<title>`/meta description are localized; `lang="hi"` is set on Hindi content and `lang="en-IN"` on English content.
- [x] Official identifiers (pharmacy name/address, licence numbers, pharmacist names/registration numbers, manufacturer/brand/generic names, URLs, phone) remain as printed and are not mistranslated or replaced by transliterations.
- [x] Hindi uses a self-hosted Devanagari-capable font; no tofu/missing glyphs; conjuncts, matras, ₹ and digits render in current Chrome/Firefox and Android/iOS mobile.
- [x] No third-party font/CDN request is introduced for Hindi.
- [x] Hindi dates, prices and units are localized consistently (Hindi month names or unambiguous numeric dates; INR 2 decimals; consistent digits).
- [x] Hindi layout has no overflow, clipping or overlap at 320–1440px; Devanagari line-height is sufficient in header, nav, cards, tables/cards, buttons, footer.
- [x] A Hindi (or bilingual) counter poster is available; QR, URL, licence numbers and phone are identical; every poster variant/PDF is 1 page A4 and its QR decodes to the live record.
- [x] Order page (if retained): order wording is still verbatim English; surrounding labels/notes are available in Hindi; any Hindi summary is clearly labelled and not presented as an official translation.
- [x] Automated check/proof exists that Hindi pages contain the required P0 strings and stock/price counts (e.g. Playwright assertions in both languages).

## J. Engineering and quality gates

- [x] No horizontal overflow at any test viewport (`scrollWidth ≤ clientWidth + 1`).
- [x] No console errors or unhandled page errors on any page.
- [x] No failed network requests; no broken images after scrolling lazy images into view.
- [x] Every internal link, anchor, asset, QR, PDF and font URL returns 200 on production; old deleted asset URLs return 404 (no stale references).
- [x] One `<h1>` per page; heading order is sensible; landmarks (`header`, `nav`, `main`, `footer`) present; skip link works.
- [x] Mobile menu opens, closes on Escape and link click, restores `aria-expanded`; no overlap with header at 961px and above.
- [x] Keyboard focus is visible; interactive controls have accessible names.
- [x] Google Lighthouse/axe: no serious/critical issues. No contrast exception is used in design1 (unlike v1's white-on-Ember 3.14:1); all text pairs meet 4.5:1 / 3:1 — documented in README.
- [x] `prefers-reduced-motion` disables reveal/animation.
- [x] Print stylesheet for order transcript produces clean A4 pages with hidden site chrome and no clipped badge artifacts.
- [x] QR destination matches the canonical live URL; `README.md` states how to regenerate QR, preview and PDF if the URL changes or the site moves.
- [x] Deployment source (`main` and mirror branch if used) are in sync; production build status is `built` and all pages verified live.

## Verification evidence

**Release under test:** `cc564d5` (`main` = `gh-pages`), Pages source `gh-pages` / root, HTTPS enforced, status `built`.
**Production URL:** <https://subham460.github.io/design1/> (root redirects to `/pharmacy/`).

| Check | Command | Result |
|-------|---------|--------|
| Local browser QA (Playwright + axe) | `npm run qa` | 1953 passed, 0 failed |
| Local asset / QR / PDF / print QA | `npm run qa:assets` | 106 passed, 0 failed |
| Production browser QA | `node tools/verify/qa.mjs --url https://subham460.github.io/design1/` | 1950 passed, 0 failed |
| Production asset QA (incl. live QR/PDF decode) | `python3 tools/verify/check_assets.py --url https://subham460.github.io/design1/` | 152 passed, 0 failed |

- **Viewports covered by QA:** 1440, 1280, 1024, 961, 820, 768, 600, 390, 360, 320 px — all 8 pages
  (record EN/HI, poster EN/HI, order EN/HI, 404 EN/HI) plus root redirect. No overflow, console
  errors, failed requests, broken images or header overlap; single `<h1>` and landmarks on all pages.
- **First viewport:** licence identity block (name, holder, Forms 20/21/20F, full address) ends
  above 844 px at 390×844 and above 900 px at 1440×900 in both languages.
- **Accessibility:** axe-core with `wcag2a`, `wcag2aa`, `wcag21a`, `wcag21aa`, `wcag22aa`,
  `best-practice` at 1440 and 390 — 0 violations; no contrast exception (see README §7).
- **Link/asset/font integrity:** all internal links, anchors, assets and fonts resolve; fonts load
  from same-origin `.woff2` files; deleted v1 paths return 404; no third-party runtime requests.
- **Print:** poster print emulation = one A4 sheet with toolbar hidden; poster PDFs = 1 page,
  594.96 × 841.92 pt; order print PDFs = 3 A4 pages (EN and HI) with running header/footer in the
  page margins on every page and no stray drawings outside the print area.
- **QR (zxing-cpp):** `https://subham460.github.io/design1/pharmacy/` decoded from checked-in PNG,
  checked-in SVG render, live PNG, live SVG render, browser poster renders (EN + HI), checked-in +
  generated poster PDFs at 150 dpi (EN + HI) and live poster PDFs at 150 dpi (EN + HI).
- **Screenshots:** 9 selected captures committed under [`docs/qa/`](../../qa/); full set of
  32 regenerated by `npm run qa` under `qa-output/screens/`.
- **Old wording:** no `Aushadh`, agency/showcase, enquiry-form or “build this for your pharmacy”
  wording on any live page (production QA guard).

## Sign-off

| Field | Value |
|-------|-------|
| Release / commit | `cc564d5` (site, QA suites, README, regenerated assets); evidence docs in follow-up commit |
| Tested URL | <https://subham460.github.io/design1/> (record: <https://subham460.github.io/design1/pharmacy/>) |
| Tester / date | OpenCode agent for Subham460 / 29 December 2026 |
| QR decoded string | `https://subham460.github.io/design1/pharmacy/` |
| Known deviations (with reason) | No P0 deviations. Notion-style visual redesign per `docs/design-notion.md`; none of v1's contrast exceptions are carried over. Static HTML is generated by `node tools/build.mjs` and committed at the repo root. |
