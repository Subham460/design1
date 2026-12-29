# QA evidence — design1

Recorded on **29 December 2026** against the production site
<https://subham460.github.io/design1/> (GitHub Pages, `gh-pages` branch, repo root, HTTPS enforced)
at site commit `cc564d5`.

Artifacts from the full local runs live in the gitignored `qa-output/` directory
(`qa-report.json`, `screens/`, `poster-render-{en,hi}.png`, `poster-print-{en,hi}.pdf`,
`order-{en,hi}.pdf`). A selection of screenshots is checked in next to this file.

## Results

| Run | Command | Result |
|-----|---------|--------|
| Local browser QA | `npm run qa` | **1953 passed, 0 failed** |
| Local asset / QR / PDF QA | `npm run qa:assets` | **106 passed, 0 failed** (includes `qa-output/` artifacts + 32 screenshots) |
| Production browser QA | `node tools/verify/qa.mjs --url https://subham460.github.io/design1/` | **1950 passed, 0 failed** (artifacts in `qa-output/prod/`) |
| Production asset QA | `python3 tools/verify/check_assets.py --url https://subham460.github.io/design1/` | **152 passed, 0 failed** (local 106 + 46 live checks) |

Production QA covers all 8 pages at 1440, 1280, 1024, 961, 820, 768, 600, 390, 360 and 320 px plus
the root redirect, axe-core at 1440 and 390, interactions, print emulation, link/asset/font
integrity, and the old-wording guard (no occurrences of the v1 brand/agency wording).

## Live checks

- Pages build: `status: built`, `source: {branch: "gh-pages", path: "/"}`, commit `cc564d5`.
- Every live URL returns 200: root, `/pharmacy/`, `/hi/pharmacy/`, `/poster/`, `/hi/poster/`,
  `/order/`, `/hi/order/`, QR PNG/SVG, both poster PDFs, both poster previews, `sitemap.xml`,
  `robots.txt`, `404.html`.
- Deleted v1 paths (`/assets/css/base.css`, `/assets/js/data.js`, etc.) return 404.
- Root `/design1/` redirects to `pharmacy/` (meta refresh + `location.replace`, preserving a hash).
- Live poster PDFs: 1 page each, 594.96 × 841.92 pt (A4), QR decodes at 150 dpi.

## Decoded QR string (zxing-cpp)

All sources decode to the canonical record URL:

```text
https://subham460.github.io/design1/pharmacy/
```

| Source | Decoded |
|--------|---------|
| `assets/img/qr-pharmacy.png` (checked-in + live) | `https://subham460.github.io/design1/pharmacy/` |
| `assets/img/qr-pharmacy.svg` rendered at 300 dpi (checked-in + live) | `https://subham460.github.io/design1/pharmacy/` |
| Poster browser renders `poster-render-{en,hi}.png` | `https://subham460.github.io/design1/pharmacy/` |
| Checked-in + generated poster PDFs `awadh-counter-poster-a4-{en,hi}.pdf` at 150 dpi | `https://subham460.github.io/design1/pharmacy/` |
| Live poster PDFs (EN + HI) at 150 dpi | `https://subham460.github.io/design1/pharmacy/` |

## Screenshots in this directory

| File | Shows |
|------|-------|
| `en-record-1440-top.png` | English record, desktop first viewport (licence details, nav, hero) |
| `en-record-390-top.png` | English record, mobile first viewport (licence block above the 844 px fold) |
| `hi-record-390-top.png` | Hindi record, mobile first viewport (Devanagari fonts, localized labels) |
| `en-record-1440-stock.png` | Weekly stock section, desktop (dates, statuses, filters, table) |
| `en-record-1440-price.png` | Hospital price list section, desktop (five required columns, definitions) |
| `en-poster-1440-top.png` | Counter poster page, desktop (A4 sheet preview + toolbar) |
| `hi-poster-390-top.png` | Hindi counter poster page, mobile |
| `en-order-1440-top.png` | Order transcript, desktop |
| `hi-order-390-top.png` | Hindi order transcript, mobile |

QA report JSON files are produced by every run and are intentionally not committed (see
`.gitignore`); re-run `npm run qa` / `npm run qa:all` to regenerate them, or use `--url` for
production.
