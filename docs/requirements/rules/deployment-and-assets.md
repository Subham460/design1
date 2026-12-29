# Deployment and assets rules

## 1. Hosting

- Target: GitHub Pages (or any plain static host). No build step, workflow or Actions job is required for the v1-style site.
- v1 setup:
  - `main` is the source of truth (source + docs);
  - `gh-pages` is a mirror of `main`; GitHub Pages serves the repo root of `gh-pages`;
  - `git push origin main && git push origin main:gh-pages` publishes;
  - `.nojekyll` is present so files are served as plain static files.
- To enable Pages on a new repo, push a `gh-pages` branch (this auto-enabled Pages in v1 when the token lacked Pages API scope) or use the repo UI / a token with Pages write. Then confirm Pages build status is `built`.
- Live root `/` should lead to the public record; v1 used a tiny redirect page at `/` to `/pharmacy/` so the QR target stayed stable.

## 2. URL stability and QR

- Canonical record URL lives in **one place in the README** and is encoded in the QR code. v1 canonical URL: `https://subham460.github.io/up-pharmacy-design0/pharmacy/`.
- If the redesign is deployed to the **same URL**, the existing QR can be reused (still verify it).
- If the URL changes:
  1. Generate a new QR PNG + SVG (high error correction, quiet zone, dark modules on light background).
  2. Update the large URL printed on the poster in `poster/index.html` (all line spans).
  3. Update the poster link text and `href`.
  4. Regenerate `assets/img/poster-preview.webp`.
  5. Regenerate `assets/downloads/...-counter-poster-a4.pdf`.
  6. Verify all three decode to the new URL with zxing-cpp and inspect the PDF.
  7. Keep an HTML redirect from the old URL if anything printed already exists.
- Do not point a QR at a GitHub branch preview, local server or `file://` URL.

## 3. Asset inventory (reference layout)

```text
assets/css/base.css (+ page CSS)     tokens, components, print rules
assets/js/data.js                    demo stock and price-list data
assets/js/...                        page behaviour
assets/fonts/*.woff2                 self-hosted fonts (OFL)
assets/img/qr-pharmacy.svg/.png      QR to canonical record URL
assets/img/poster-preview.webp       poster preview used on record page
assets/img/pharmacist-*.webp         demo pharmacist photos (licensed stock)
assets/img/favicon.svg
assets/downloads/*-counter-poster-a4.pdf   prebuilt A4 poster
```

## 4. Poster PDF / preview regeneration recipe (v1)

Using Playwright (Node):

```js
// poster page is at /poster/ and exposes #counter-poster / #poster-scale
await page.emulateMedia({ media: 'print' });
await page.pdf({
  path: 'assets/downloads/awadh-counter-poster-a4.pdf',
  format: 'A4',
  printBackground: true,
  preferCSSPageSize: true
});
```

- Verify: 1 page, media box ≈ 595 × 842 pt, QR decodes from the 150 dpi render, footer legal line visible.
- If a separate Hindi (or bilingual) poster exists, generate and verify its PDF and preview too; the QR/URL must decode to the same canonical record URL.
- Re-capture the preview image from `/poster/` at a fixed viewport and convert to WebP; update the `width`/`height` attributes in the record page if the aspect changes.
- In v1, the script `build-poster.js` and preview capture lived only in local QA scripts, not in the repo. A future repo should either commit a small regeneration script or document the manual steps.

## 5. Demo data vs real data checklist

Replace before a real launch:

- [ ] Pharmacy name as on licence (all pages, poster, footer, PDF, page titles).
- [ ] Licence holder, licence numbers and forms, full address.
- [ ] Pharmacist names, roles, registration numbers, consent dates, photos.
- [ ] Stock items, dates (last updated, next refresh).
- [ ] Price list rows, effective date.
- [ ] Corrections phone, hours, email, WhatsApp.
- [ ] Remove or update "Demonstration record / fictional / sample data" disclosures only when real data is in place.
- [ ] Regenerate QR/poster/pdf/preview if URL or details printed on the poster change.
- [ ] Hindi/bilingual pages and poster variant updated with the same real details.
- [ ] QR remains pointed at the canonical live record.

## 6. Placeholder contacts (demo)

| Channel | Placeholder | Where it appears |
|---------|-------------|------------------|
| Phone / corrections / WhatsApp | `+91 90000 00000`, `tel:+919000000000`, `https://wa.me/919000000000` | record page, poster, order footer, stock/price notices |
| Email | `records@awadhpharmacy.in` | record footer, order footer |
| Pharmacy identity | Awadh Hospital Pharmacy, Lucknow (fictional) | all pages and poster |

The domain `awadhpharmacy.in` is used only as an illustrative placeholder and is not guaranteed to exist. Replace it before launch.

## 7. Repo hygiene

- Keep `.nojekyll` when serving via GitHub Pages.
- Ignore local tooling/environment directories (`.config/`, `sample_data/`, `node_modules/`, logs, QA output).
- Keep a README section on deploy, live URLs, QR target and known exceptions (e.g. contrast exception).
- Check contrast exception and demo disclosure are still present before each release.
