# QA and testing rules

The checks below caught real bugs in v1. Run them before calling a redesign done, and again against the **live production URL** after deploy.

## 1. Local serving

- Serve the site over HTTP during development and QA; do not rely on `file://` (relative fetch/asset behaviour differs).
- v1: `python3 -m http.server 4173`.

## 2. Automated browser checks (Playwright or equivalent)

Run on every page (record, poster, order, root redirect):

- **Widths:** 1440, 1280, 1024, 961 (header collapse boundary), 820, 768, 600, 390, 360, 320px.
- **Assertions per width:**
  - document `scrollWidth <= clientWidth + 1`;
  - no console errors or page errors;
  - no failed requests;
  - exactly one `<h1>`;
  - no header child overlap (`getBoundingClientRect` pairwise check) — v1 order header overflowed at 961px;
  - expected content nodes exist and stock/price counts match data.
- **Lazy images:** before asserting broken images, either set all `img[loading="lazy"]` to `eager` and wait, or scroll them into view. Otherwise below-the-fold images produce false "broken" reports at small widths.
- **Redirects:** assert `/` ends on the record URL with a 200.
- **Interactions:**
  - mobile menu at ≤960px opens, sets `aria-expanded="true"`, Escape closes and hides; link click closes;
  - stock search returns correct counts, status filter counts, empty state, clear/reset;
  - price search counts and empty state;
  - tab/arrow-key interactions if any tabs remain;
  - `[data-print]` calls `window.print` (stub it in headless);
  - form validations if any form exists (v1 removed the enquiry form when the site became the shop's own record).
- **Filtered rows:** if filtering hides rows instead of removing them, do not count `tbody tr`; count visible rows or read the result-count label.

## 3. Link and asset integrity

- Extract every `href`/`src` and verify:
  - internal file paths exist;
  - fragment anchors exist in the target page (and self-page anchors exist);
  - every asset returns 200 both locally and on production;
  - deleted assets (old CSS, previews, config scripts) are no longer referenced and return 404.
- Verify fonts load (`document.fonts.check('16px Inter')` style check) and no font requests fail.

## 4. Accessibility checks

- Use axe-core (or Lighthouse) with WCAG 2 A/AA + best-practice rules at 1440 and 390 widths.
- **Wait for reveal transitions to finish (~950ms) before running contrast checks**, or disable reveal animations in the test. An opacity fade during `.reveal` made axe report 4.49–4.62 where the final colour was compliant.
- Expected/known exception in v1: white text on Ember `#ff5900` buttons at ~3.14:1, kept because the design spec required it. Any such exception must be listed in README and must not extend to body text.
- Manually check keyboard tab order, skip link, focus visibility, mobile menu with keyboard, reduced-motion mode.
- Check that stock status is not colour-only; price-card labels are present to assistive tech (v1 used CSS `::before` labels — flagged as a future fix).

## 5. Visual QA

- Capture real viewport screenshots at desktop (1440×900) and mobile (390×844) for hero, stock, price list, poster and footer.
- Take full-page or viewport screenshots for layout sign-off. **Element screenshots of tall elements can show the sticky header/skip link mid-capture** because Playwright scrolls the element; that is a capture artifact, not a layout bug. Verify in a normal viewport before "fixing" it.
- Inspect first viewport at 390×844: licence name, holder, all licence numbers and full address must end above 844px.
- Inspect footers on desktop and mobile: long brand name must not wrap awkwardly or overflow.

## 6. QR, poster and PDF checks

Use a real decoder and PDF renderer (v1 used Python `zxing-cpp`, Pillow and PyMuPDF):

1. Decode the live `qr-pharmacy.png` → must equal the canonical record URL.
2. Decode the QR from a screenshot/render of `/poster/` → same URL.
3. Open the prebuilt poster PDF in PyMuPDF:
   - exactly **1 page**;
   - media box ≈ 595 × 842 pt (A4);
   - render at 150 dpi and decode the QR → same URL.
4. Render the PDF page to PNG and inspect it visually: newlines, footer legal line on dark background, no clipping.
5. Open `/poster/` with print media emulation: toolbar hidden, one A4 page, colours preserved.
6. Confirm `assets/img/poster-preview.webp` matches the current poster and the record page references it without a broken image.

## 7. Print CSS checks (order transcript)

- Emulate print media and generate PDF at A4 with `preferCSSPageSize: true`.
- Check page count, text extraction, and drawings near the bottom of each page.
- Known v1 bugs to regression-test:
  - mobile table stacking must not leak into print (`@media screen and (max-width: ...)`);
  - numbered-list badge pseudo-elements can render as stray/clipped drawings at page breaks in print — override to plain text numbering in print;
  - `break-inside: avoid` on callouts/tables;
  - hide site chrome, hero, disclaimers and mapping sections; show the print header.
- Check anchor links like `/order/#dpco-25` after load: target exists, scrolls into view below sticky header (via `scroll-margin-top`).

## 8. Production verification

After pushing/deploying and waiting for the Pages build to report `built`:

- Re-run page loads at 1440 and 390 on the production URL: status 200, no console errors, no overflow, no broken images (after scrolling/eager).
- Verify `/`, record URL, poster URL, order URL, PDF, QR PNG/SVG and poster preview all return 200 live.
- Verify the root redirect lands on the record URL.
- Decode the live QR PNG and live poster PDF QR again.
- Check the live page text for the old brand/agency wording and fail if any remains.
- For the v1 deploy, the Pages API token lacked Pages/workflow scope; pushing a `gh-pages` branch auto-enabled Pages. If Pages isn't enabled on a new repo, enable it manually or with a token that has Pages write. Confirm `gh api repos/<owner>/<repo>/pages --jq '{status,source}'` shows `built` and the expected branch.
