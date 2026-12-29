# Checkpoint — design1 build

> **Continuation file. Read this first after any disconnect.** Update the snapshot,
> milestone list and "next actions" at the end of every work block, then commit and push.

## Snapshot

| Field | Value |
|-------|-------|
| Date | 2026-12-29 |
| Milestone | **M0 — scaffold** (in progress) |
| Branch | `main` (source of truth) → mirror to `gh-pages` (deployed) |
| Repo | <https://github.com/Subham460/design1> |
| Live URL | <https://subham460.github.io/design1/> → redirects to `/pharmacy/` |
| Canonical record URL | `https://subham460.github.io/design1/pharmacy/` |
| Build | `npm run build` → regeneration of static HTML at repo root |
| QA | `npm run qa` (Playwright), `npm run qa:assets` (Python QR/PDF checks) |

## Ground truth (do not weaken)

- Spec snapshot (upstream revision `360381b`): [`docs/requirements/`](docs/requirements/).
  - Core P0 requirements R1–R10: `docs/requirements/requirements/core-requirements.md`
  - Content/data contract: `docs/requirements/requirements/content-data-model.md`
  - Release gate: `docs/requirements/requirements/acceptance-checklist.md`
  - Engineering/QA/deploy rules + lessons learned: `docs/requirements/rules/`
- Redesign visual brief (Notion style reference): [`docs/design-notion.md`](docs/design-notion.md).
- If two documents disagree: order → transcript → core requirements → rules → design notes.

## Decisions locked so far

- **Stack:** zero-dependency Node generator (`tools/build.mjs`) → plain static HTML at the repo root.
  Vanilla JS only, no runtime third-party calls, fonts self-hosted. Source of truth for content:
  `tools/data.mjs` (pharmacy, stock, price list, dates) and `tools/i18n.mjs` (all EN + HI copy).
- **URLs:** EN record `/pharmacy/`, HI record `/hi/pharmacy/`; EN poster `/poster/`, HI poster `/hi/poster/`;
  EN order `/order/`, HI order `/hi/order/`; root `/` redirects to `pharmacy/`.
  All internal asset links are **relative** so the site works locally at `/` and on Pages at `/design1/`.
- **QR target:** `https://subham460.github.io/design1/pharmacy/` (recorded in `tools/data.mjs`).
- **Deploy:** `main` stays source of truth; `git push origin main:gh-pages` publishes (`.nojekyll` at root).
- **Design:** Notion style reference — `#f6f5f4` paper canvas, white hairline cards (no shadows),
  single blue CTA `#0075de`, accent panels (marigold / coral / sky wash / midnight), hero highlight pills,
  self-hosted Inter + Source Serif 4 stand-ins (as NotionInter / Lyon Text) + Noto Sans/Serif Devanagari.
- **AA contrast fixes (documented in README):** blue text on paper/tint uses `#006ad0` (4.69–5.29:1);
  `#0075de` fills keep white text (4.57:1). Muted text uses 60% ink alpha, not `#757575` (4.23:1 on paper).

## Milestones

- [x] **M0** — repo created, requirements + design brief snapshotted, checkpoint file, tooling probed.
- [ ] **M1** — data, i18n (EN + HI), generator, record pages with full CSS (hero, licence card,
      pharmacists, stock, price list, poster section, corrections, footer).
- [ ] **M2** — poster pages (EN/HI) + order transcript pages (EN/HI) with print CSS.
- [ ] **M3** — assets: fonts, favicon, brand mark, character marks, pharmacist photos, QR PNG/SVG,
      poster PDFs, poster previews.
- [ ] **M4** — JS: header/mobile menu, language hash-preserving switch, stock/price search + filters,
      scroll reveals, print buttons, poster screen scaling.
- [ ] **M5** — QA: Playwright at all widths + axe, links/assets, QR/PDF decode, Hindi checks,
      first-viewport licence assertions, screenshots reviewed; fix findings.
- [ ] **M6** — README, acceptance checklist with evidence, final checkpoint, `gh-pages` deploy,
      production verification (live decodes, Pages `built`).

## Next actions

1. Write `tools/data.mjs` and `tools/i18n.mjs` (complete EN + HI copy).
2. Write `tools/lib.mjs`, `tools/components.mjs`, `tools/pages/*.mjs`, `tools/build.mjs`.
3. Write `assets/css/site.css`, `assets/js/site.js`, `assets/js/record.js`, `assets/js/poster.js`.
4. Run build, local QA, iterate.

## Environment notes (this session)

- `gh` CLI authenticated as `Subham460` via `GH_TOKEN`; repo created.
- Node 22, npm 11; Playwright + Chromium installed (`/root/.cache/ms-playwright`), Chromium system deps installed.
- Python 3.13 with Pillow, fontTools, brotli, zxing-cpp, PyMuPDF, segno (installed via pip this session).
- Fonts downloaded from `google/fonts` (OFL) and subset to woff2 (see `tools/README` notes in README).
- Reference implementation cloned at `/content/ref-design0` (not in repo) — used only for demo data values,
  pharmacist stock photos and reading the v1 poster layout.
