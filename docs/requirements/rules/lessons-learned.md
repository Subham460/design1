# Lessons learned from the first build

Concrete findings from the first design (`up-pharmacy-design0`). Read before starting a redesign so the same bugs are not reintroduced.

## 1. Keep the scope to one shop's record

The first iteration included an agency showcase landing page (Aushadh) with selling sections, demo tabs, an enquiry form and a "build this for your pharmacy" pitch. The owner clarified the goal was only a website for their **own medical shop** for demo purposes. The showcase was removed, the brand became **Awadh Hospital Pharmacy**, and the root became a redirect to `/pharmacy/`.

**Rule:** build one pharmacy's public record site. Do not add an agency landing page, sales copy, enquiry forms or service pricing unless explicitly asked. If one already exists, remove it rather than adding more.

## 2. First-viewport licence block on mobile

The record hero needed name, licence holder, all three licence numbers and full address above the fold. A separate licence card sat below the fold on mobile, so licence rows were repeated inside the identity block.

- At 390×844 the identity block ended at ~770px, cleanly above the 844px fold.
- **Rule:** measure the bottom of the identity block at 390×844; it must be `< 844`. Do not rely on a card that falls below the fold.

## 3. Header overflow at the desktop/mobile breakpoint (961px)

With a stacked brand ("Awadh Hospital Pharmacy / Public record · Lucknow"), four nav links and a long CTA ("Open the public record"), the order page overflowed at 961px: actions ended at 989px while the viewport was 961px. This was just above the 960px mobile-menu breakpoint.

- **Fix:** shortened top-nav labels to `DPCO 25` and `Price format` (full labels kept in the mobile menu).
- **Rule:** test exactly at the breakpoint + 1 (e.g. 961px), check `scrollWidth` and pairwise header-child overlap, and keep top-nav labels short when the brand is stacked.

## 4. Long pharmacy name in the footer

The original footer brand was a short wordmark. "Awadh Hospital Pharmacy" at the 22px brand size would be tight in the 4-column footer. A footer modifier (`brand__name--footer`, 19px desktop / 17px mobile) was added.

- **Rule:** long real pharmacy names need a wrapping/size test in header and footer at 1440, 1024, 961, 600 and 390px.

## 5. Mobile price-table cards and CSS-only labels

At ≤760px the price table restacked into cards with `display:grid` and hid `<thead>`. PTR/PTC labels were added using `.price-ptr::before { content: 'PTR · Price to Retail (Hospital)'; }` and `.price-ptc::before { content: 'PTC · Price to Consumer'; }`.

- Visually this worked, but the labels do not exist in DOM text (innerText checks and some assistive tech may miss them).
- **Rule for the redesign:** render the mobile labels as real DOM elements (or keep an accessible table/card structure with visible labels) rather than CSS-generated content only. Do not remove the definitions block above the table.
- The definitions arrow is hidden on mobile; definitions remain stacked.
- The price table mobile stacking is wrapped in `@media screen and (max-width: ...)` so it does not apply to print.

## 6. Order transcript print bugs

Three issues appeared in the print PDF of `/order/`:

1. **Mobile table stacking leaked into print.** A bare `@media (max-width: 700px)` made print styles stack the price-list header table. Fix: scope mobile stacking to `@media screen and (...)`.
2. **Stray/clipped drawings at page 1 bottom.** The numbered-list badge (`ol > li::before` with a bordered 26px box) printed as a tiny drawing artifact at the bottom of page 1. A print override with a smaller box still left a clipped mark. Fix: in print, render the number as plain text (`display:block; width:auto; height:auto; border:0; border-radius:0; background:transparent; line-height:1.5`).
3. **Page 3 should start on a new page.** Use `break-before: page` on the page-3 lead paragraph, not on an arbitrary wrapper.

- **Rule:** generate the transcript print PDF, render pages to images, inspect page bottoms, and check for drawing operations near the footer (PyMuPDF `get_drawings()` is useful). `break-inside: avoid` on callouts/tables and hidden page markers.

## 7. Mobile overflow from nested ordered lists

The order page's transcript overflowed badly at 390px (`scrollWidth 773` vs `clientWidth 390`) because nested flex/grid children in numbered lists retained intrinsic min-width.

- **Fix:** `min-width: 0` on `.order-list > li` (and generally on grid/flex children that contain long text).
- **Rule:** measure `document.documentElement.scrollWidth` vs `clientWidth` on every page/width; do not rely on `overflow-x: hidden` to mask layout bugs. A final `overflow-x: clip` is only a guard.

## 8. Poster PDF and footer legal line

The poster PDF was generated before wrapping the footer legal line in the dark `.poster__end` container, so the legal line fell outside the Abyss background and became low-contrast/illegible on print. Wrapping footer + legal line in `.poster__end` fixed it.

- Legal text on Abyss (`#000710`) must use a light colour (v1: Steel `#8b8d98`); do not use Pewter/dark greys there.
- Verify the print-colour-adjust rules for dark blocks.
- After any fix, regenerate **both** `poster-preview.webp` and the PDF; the preview is what users see on the record page.
- Confirm PDF is 1 page A4, and decode the QR from (a) the live PNG, (b) the rendered poster page, (c) the PDF render.

## 9. Axe contrast false positives during reveal animation

With `.reveal { opacity: 0; transition: opacity .65s }`, running axe 250ms after adding `.is-visible` measured partially transparent text and reported contrived ratios like 4.28–4.49. Waiting ~950ms showed compliant ratios.

- Also, Pewter `#6f737b` measured 4.29:1 on Fog `#f3f3f7` (below 4.5), so the secondary token was darkened to `#6a6e76` (≈4.6 on Fog, ≈5.1 on Paper).
- Placeholder text and `.order-pagebreak` labels were moved to the darker secondary colour.
- The **only** accepted contrast exception is white on Ember `#ff5900` (3.14:1), kept deliberately from the style spec.

**Rule:** wait for transitions (or disable them in test) before measuring contrast. Fix all non-Ember contrast failures.

## 10. Lazy image false positives

At 390px, `poster-preview.webp` was reported "broken" in a live check because it had `loading="lazy"` and was below the fold; the request had not happened yet.

- **Rule:** in QA, either force lazy images eager and wait, or scroll them into view; don't treat not-yet-requested lazy images as broken.

## 11. Element-screenshot artifacts

Element screenshots of tall sections showed the sticky header and skip link floating in the middle of the capture. This is a Playwright element-capture artifact caused by scrolling long elements, not a real layout bug. Use viewport/full-page screenshots for layout sign-off.

## 12. Dates in two places

Demo dates appeared in both `assets/js/data.js` and static markup (stock/price labels, hero, poster, README). They must be kept in sync manually.

- **Rule for the redesign:** derive all visible dates from one data source, or render the static markup from the same data.

## 13. GitHub Pages permissions and the gh-pages mirror

- The fine-grained token used for the first build could create/push repos but returned `403` on the Pages API (`Resource not accessible by personal access token`).
- Pushing a `.github/workflows/...` file was rejected: "refusing to allow a Personal Access Token to create or update workflow ... without `workflow` scope".
- Pushing a `gh-pages` branch **auto-enabled GitHub Pages** with source `gh-pages`, legacy build, HTTPS enforced. Switching the source to `main` via API was still 403.
- Solution: `main` remains source of truth; mirror with `git push origin main:gh-pages`. Add `.nojekyll`. Build took roughly 30–40 seconds.

**Rule:** document the deploy branch mirror in README. If a new repo doesn't auto-enable Pages, enable it in repo Settings or with a token that has Pages write.

## 14. What we removed and should not bring back by accident

Deleted from the repo after the scope correction: Aushadh landing page, landing CSS, five preview screenshots, `config.js`, enquiry-form code and landing-tab code. The shared `main.js` keeps only header state, mobile menu, reveal and print buttons. Remaining pages are the record (`/pharmacy/`), poster (`/poster/`), order transcript (`/order/`), plus root redirect.

- Do not reintroduce `config.js`/showcase copy unless a real multi-page shop site needs it.
- Demo email changed to `records@awadhpharmacy.in`; phone stayed `+91 90000 00000`; legal/footer copy became Awadh Hospital Pharmacy · Demo site.

## 15. QR encoding availability

The QR PNG/SVG were generated before the build session; the environment had `zxing-cpp` (decoder), Pillow and PyMuPDF for verification but no Python `qrcode`/`segno` package. A future redesign must pick and document a reproducible QR generator and keep its output in the repo or in a small script.

## 16. Hindi was missing in v1 (new requirement)

The first build was English-only. For a Uttar Pradesh audience, Hindi is not optional; the spec now requires a complete Hindi version alongside English (R10).

- Watch for longer/taller Devanagari strings in the header, nav, buttons, status chips and cards; test at 320–1440px.
- Do not rely on system fonts: bundle a Devanagari OFL font and check matras/conjuncts/₹ render offline.
- Keep licence numbers, names, brands and the order wording verbatim; only translate labels/explanations. Have a fluent Hindi reviewer check medical/pricing terminology.
- Poster and PDFs need a Hindi or bilingual variant; test QR on every variant.
