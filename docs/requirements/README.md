# UP Pharmacy Public Record — Requirements & Rules

**Design-agnostic source of truth for a pharmacy's public-record website under the Uttar Pradesh FDA order dated 01 October 2026.**

This repository holds the order, the core requirements derived from it, the content rules, the acceptance checklist and the engineering lessons from our first build. A future redesign may change the look, layout, typography, components and copy tone — **it must not drop or weaken anything in [Core requirements](requirements/core-requirements.md)**.

- **Spec version:** 1.1.0 (29 December 2026)
- **Source order:** [Order dated 01 October 2026](order/up-fda-order-01-10-2026.md)
- **Reference implementation (replaceable design):** <https://github.com/Subham460/up-pharmacy-design0> · live demo <https://subham460.github.io/up-pharmacy-design0/pharmacy/>

## Start a redesign here

1. Read the [order](order/up-fda-order-01-10-2026.md) and the [core requirements](requirements/core-requirements.md).
2. Read the [scope boundaries](requirements/scope-boundaries.md) — what the site is and is not.
3. Build the content and data against the [content and data rules](requirements/content-data-model.md).
4. Treat the [acceptance checklist](requirements/acceptance-checklist.md) as the release gate. Every box must be ticked for the redesign.
5. Follow the [development rules](rules/development-rules.md), [QA and testing rules](rules/qa-and-testing.md) and [deployment and assets rules](rules/deployment-and-assets.md).
6. Read the [lessons learned](rules/lessons-learned.md) before starting, so old bugs are not repeated.
7. The old visual language is optional and documented only for reference in [Reference design notes](design/reference-design-notes.md).

## Repository map

| Path | What it is |
|------|------------|
| [`order/up-fda-order-01-10-2026.md`](order/up-fda-order-01-10-2026.md) | Reference transcript of the order, as supplied. |
| [`requirements/core-requirements.md`](requirements/core-requirements.md) | The non-negotiable P0 requirements (R1–R10) traced to the order. |
| [`requirements/content-data-model.md`](requirements/content-data-model.md) | Required fields, labels, statuses, dates and price-list format. |
| [`requirements/scope-boundaries.md`](requirements/scope-boundaries.md) | In scope, out of scope, and what may change in a redesign. |
| [`requirements/acceptance-checklist.md`](requirements/acceptance-checklist.md) | Testable release gate for any design. |
| [`rules/development-rules.md`](rules/development-rules.md) | Engineering rules: static-first, no backend, no tracking, accessibility, privacy. |
| [`rules/qa-and-testing.md`](rules/qa-and-testing.md) | How to verify layout, interactions, QR, PDF, links and accessibility. |
| [`rules/deployment-and-assets.md`](rules/deployment-and-assets.md) | Hosting, URL stability, QR/poster regeneration, placeholder contacts, demo data. |
| [`rules/lessons-learned.md`](rules/lessons-learned.md) | Concrete bugs and fixes from the first build. |
| [`design/reference-design-notes.md`](design/reference-design-notes.md) | Optional notes on the first visual direction (replaceable). |
| [`CHANGELOG.md`](CHANGELOG.md) | Version history for this specification. |

## Precedence

If two documents disagree, use this order and fix the inconsistency:

1. The signed original order (not stored here — verify against it).
2. The [order transcript](order/up-fda-order-01-10-2026.md).
3. The [core requirements](requirements/core-requirements.md).
4. Content, QA, deployment and development rules.
5. Design notes and the old implementation.

The order is a **minimum public-disclosure requirement**, not a ceiling. We add practical requirements (corrections phone, dated stock, explicit "indicative" note, demo labelling) so the published record is actually usable and honest.

## Fixed vs changeable

| Fixed — must survive every redesign | Changeable — design owns this |
|-------------------------------------|-------------------------------|
| All P0 requirements R1–R10 | Colour palette, typography, spacing, shapes, imagery |
| Exact price-list column meanings and labels | Page layout, section order (within first-viewport rules), component styling |
| All appointed pharmacists listed with name, registration number and photo | Navigation pattern, header/footer treatment, icon style |
| Weekly stock with last-updated date and status | Whether lists render as tables, cards or both |
| Counter URL + QR + licence number on a physical poster | Poster art direction (as long as A4 print and QR tests pass) |
| Login-free, public access; no patient data collection | Animation, motion, decorative graphics |
| English + Hindi (Devanagari) support for Uttar Pradesh | How the language switcher looks; default language; typography for Hindi |
| Demo/sample data clearly labelled until real data replaces it | Brand name/logo for the real shop once available |
| Corrections phone visible and easy to find | Where the order transcript page lives, if kept |

## Definition of done for a redesign

- [ ] Every requirement in [core-requirements.md](requirements/core-requirements.md) has an owner section on the site.
- [ ] Every item in [acceptance-checklist.md](requirements/acceptance-checklist.md) passes on the production URL.
- [ ] QR code, poster preview, poster PDF and order transcript (if kept) are regenerated and verified against the production URL.
- [ ] README of the new site records placeholder contacts, demo data disclosure and any design deviations.
