# Core requirements (P0)

These are the non-negotiable requirements for the pharmacy public-record website. They come from the [UP FDA order dated 01 October 2026](../order/up-fda-order-01-10-2026.md), plus the practical P0 decisions we made so the record is usable and honest.

**Rule:** a redesign may change how something looks or where it sits, but it must still satisfy every MUST below. Each requirement has an ID used in the [acceptance checklist](acceptance-checklist.md).

---

## R1 — Public, login-free website

**Order basis:** Direction 1 — "It shall be mandatory for every pharmacy (Retail) to set up a public website and display the following information on it."

**MUST**
- The record is reachable on the public internet without any login, OTP, registration, paywall, app install or permission prompt.
- No patient data, personal data or prescription upload is required to view anything.
- Core record content is readable on a normal mobile and desktop browser.
- The site does not hide licence, pharmacist, stock or price-list content behind tabs, accordions, modals or "read more" interactions that require a click to reveal the required fields. (Decorative tabs are fine only if all required content is already reachable in the page.)

**Acceptance:** open the production URL in a private window with no session; all of R2–R6 are readable.

---

## R2 — Licence details, immediately visible

**Order basis:** Direction 1, first bullet — "Licence details (name of the pharmacy, licence number, name of the licence holder and address of the licensed premises)."

**MUST**
- Display the **name of the pharmacy as on the licence**.
- Display **every applicable licence number** (for the demo: Form 20, Form 21 and Form 20F). Each number is shown in full, not truncated, and labelled with its form.
- Display the **name of the licence holder**.
- Display the **full licensed premises address**, including shop/unit, building, area, city, state and PIN code.
- All four items are visible in the **first viewport without scrolling** on desktop and on a 390 × 844 mobile viewport. (This is a P0 decision; do not bury them under hero art.)
- The first viewport also makes it obvious that this is a public pharmacy record.

**Demo values:** Awadh Hospital Pharmacy · Forms 20/21/20F (`LKO/20/2026/01847`, `LKO/21/2026/01848`, `LKO/20F/2026/01849`) · Smt. Meera Srivastava · Shop No. G-04, Ground Floor, Awadh Multispeciality Hospital, Sector 14, Gomti Nagar, Lucknow, Uttar Pradesh 226010.

**Acceptance:** at 390 × 844 the bottom of the identity/licence block sits above 844px and all four fields are readable; same at 1440 × 900.

---

## R3 — Pharmacists: all of them, with photo and registration number

**Order basis:** Direction 1, second bullet — "Details of the pharmacist appointed by the pharmacy (firm/hospital): name, registration number and photograph."

**MUST**
- List **every pharmacist appointed by the pharmacy**, not just the pharmacist-in-charge. Each entry has:
  - full name;
  - role (e.g. Pharmacist-in-charge, Hospital Pharmacist);
  - State Pharmacy Council registration number, in full;
  - a photograph.
- Entries are individually readable and not hidden in a carousel or a collapsed panel.
- Photographs have meaningful alt text (name + role) and are not distorted.
- Publish a photo only with **recorded consent** from that pharmacist; state the consent recording date in the record or internal register.
- If a pharmacist leaves or a new one is appointed, the public list is updated as part of the update routine.

**Demo values:** Dr. Ananya Tripathi (`UP/SPC/2014/04821`, consent 14 Aug 2026) and Rohan Srivastava (`UP/SPC/2018/11276`, consent 02 Sep 2026).

---

## R4 — Weekly stock details

**Order basis:** Direction 1, third bullet — "Stock details (weekly)"; Direction 2 — "The above information shall be updated regularly."

**MUST**
- Publish a stock list refreshed **weekly** (the first build refreshed every Monday).
- Display a visible **last-updated date** and **next-refresh date** (or a clear statement of the weekly cadence).
- Every item shows:
  - item name (with strength/form/pack where useful);
  - a status of **In stock**, **Low stock** or **Out of stock** — text label, not colour alone.
- Include the explicit notice **"indicative — please call to confirm"** (or wording with the same meaning and a visible phone number) so patients do not travel on the strength of the list alone.
- Include a search/filter if the list is long enough that scanning is hard. If search is present, show a result count and a clear empty state.
- The list must be truthful sample data in demo mode and clearly labelled as such.

**Demo values:** 28 stock items (20 in stock, 6 low, 2 out), last updated Monday 28 December 2026, next refresh Monday 4 January 2027.

---

## R5 — Regular updates and dated information

**Order basis:** Direction 2 — "The above information shall be updated regularly."

**MUST**
- Every time-sensitive block (stock, price list) carries a visible **date**:
  - stock: last updated + next refresh;
  - price list: effective date (and last reviewed date if different).
- The site has an owner routine for weekly stock refresh and price-list review; dates are changed only when data is actually updated.
- No stale "last updated" date may be left in the future or silently rolled forward. In demo mode the dates are fixed illustrative dates and labelled as demo.

---

## R6 — Hospital price list in the prescribed format

**Order basis:** Direction 3 — "Pharmacies operating within hospital premises, or operated for hospital in-patients, where patients have no practical alternative ... must display their price list on the website in the following format ..."

**MUST** (applies to hospital premises / hospital in-patient pharmacies; the demo pharmacy is one)
- Publish the price list on the website with exactly these five columns, clearly labelled:
  1. **Manufacturer name**
  2. **Brand name**
  3. **Generic drug name**
  4. **PTR: Price to Retail (Hospital)**
  5. **PTC: Price to Consumer**
- Include the two definitions from the order, in substance:
  - **Price to Retail (PTR)** = the rate at which the hospital pharmacy purchases medicines from the manufacturer/marketer.
  - **Price to Consumer (PTC)** = the price fixed by the hospital pharmacy for sale to the patient.
- Display an **effective date** for the price list.
- Prices are per pack (or the unit stated), in Indian Rupees, with a clear number format. Zero/blank prices are not acceptable placeholders in a real list.
- On narrow screens the table may restack into cards, but the **column labels must remain visible with each value in the DOM** (not only as CSS-generated labels).
- On wide screens the table must not require horizontal scrolling at 1440px. If it scrolls on middle widths, provide a focusable, labelled scroll region and a visual hint.

**Demo values:** 20 fictional rows, effective 28 December 2026. The demo list is sample data, not an offer.

---

## R7 — Counter URL + app/QR access

**Order basis:** Direction 4 — "It shall be mandatory for all pharmacies to prominently display the website URL at their counter and to make it available to customers through an app, QR code, etc."

**MUST**
- Produce a **counter asset** that a pharmacy can actually print and place at the counter:
  - large, legible, typeable website URL (scheme may be omitted; full URL must be unambiguous);
  - a **QR code that resolves to the live public record**;
  - the pharmacy name and licence numbers;
  - the corrections/confirmation phone number.
- The poster is A4 portrait (210 × 297 mm), prints on one page at 100% and is also available as a prebuilt PDF.
- The QR code must decode to the canonical record URL in all of: the live PNG/SVG, the rendered poster page and the poster PDF render (test with a real decoder; do not trust the generator alone).
- The URL is also shown prominently at the physical counter (poster). If the URL ever changes, regenerate the QR code, poster preview, poster PDF and any printed copies.
- An app is not required by the order ("app, QR code, etc."); the QR + URL route must work without one.

**Demo asset:** `https://subham460.github.io/up-pharmacy-design0/pharmacy/` is the canonical record URL encoded in the QR.

---

## R8 — Corrections and accuracy contact

**Basis:** P0 decision from development (not spelled out in the order, but required for a usable public record).

**MUST**
- Show a **corrections phone number** on the record page, on the poster, and next to the stock confirmation notice/footer.
- Tell visitors they can call to report a wrong licence number, pharmacist detail, stock status or price, and to confirm stock before travelling.
- The contact appears as a tappable `tel:` link on mobile.
- The number must be the pharmacy's real corrections line before launch. Demo placeholder: `+91 90000 00000` (`tel:+919000000000`).

---

## R9 — Demo integrity, privacy and disclosure

**Basis:** Project policy learned during development.

**MUST**
- While the site uses sample data, label it plainly in the page and footer: fictional pharmacy / demonstration record / sample data.
- Do not use a real person's name, photo, registration number or phone number in demo data without consent. Demo photos are labelled licensed stock images.
- Placeholder contacts (`+91 90000 00000`, `records@awadhpharmacy.in`, `wa.me/919000000000`) are documented as placeholders in the README and replaced before launch.
- The order transcript page, if included, is labelled a convenience transcript and says the signed original prevails.
- Do not claim government affiliation or use government emblems.

## R10 — Hindi language support (English + Hindi)

**Basis:** Project requirement — the site serves Uttar Pradesh, so Hindi must be supported. This is a P0 requirement alongside the order clauses.

**MUST**
- Offer the public record in **Hindi (Devanagari) as well as English**. Both versions are complete; Hindi must not be a partial summary, a stub, or an unreviewed machine translation.
- Every P0 content block is available in Hindi:
  - licence and identity labels/headings, role labels;
  - pharmacist section headings, roles and labels;
  - weekly stock headings, dates/refresh wording, status labels (In stock / Low stock / Out of stock) and the **indicative — please call to confirm** notice;
  - hospital price-list headings, all five column labels and the PTR/PTC definitions;
  - counter poster instructions, corrections block and demo/sample-data disclaimers.
- Provide a **visible, keyboard-accessible language switcher** on every page. It shows the active language, keeps the visitor on the equivalent page/section when switching, and offers both languages from every page. Do not rely only on browser-language auto-redirect; both versions must be linkable/shareable.
- Set `lang="hi"` on Hindi content and `lang="en-IN"` on English content (including localized `<title>`/meta description). Do not mix languages inside a labelled block except for values that must remain as printed.
- Keep official identifiers **as printed on records/packaging**: pharmacy name/address, licence holder and licence numbers, pharmacist names/registration numbers, manufacturer/brand/generic names, URLs and phone numbers stay in their official form (Latin script/numerals are fine). Column headings, definitions and explanatory copy are translated; optional transliterations must never replace the official names.
- Use a self-hosted Devanagari-capable font (SIL OFL or equivalent) so Hindi never depends on a third-party CDN or falls back to tofu boxes. Verify conjuncts, matras, the rupee sign and numerals render correctly.
- Localize dates, prices and units into natural Hindi (Hindi month names or unambiguous numeric dates; INR with 2 decimals and consistent digits within a table). Do not leave English date strings or English status words in the Hindi version.
- Hindi text must fit the layout: no clipping, overlap or horizontal overflow at 320–1440px, in header/nav/footer, tables/cards and print. Devanagari needs enough line-height for matras.
- Counter poster: essential instructions (headline, scan/URL prompt, what you can check, corrections/confirmation instruction) must be available in Hindi — either a bilingual poster or a Hindi printable poster variant. The QR code, URL, licence numbers and phone stay identical; test the QR on every poster variant/PDF.
- Order transcript (if kept): the official order wording stays **verbatim in English**; the surrounding navigation, labels and notes should be available in Hindi. A Hindi summary may be added, but it must be clearly labelled as a summary/translation and must not be presented as an official Hindi version of the order.
- Language preference may be carried in the URL/path or local storage; no tracking cookie or analytics.
- **Acceptance:** switch to Hindi on every page, verify all P0 content and labels are present, `lang` attributes are correct, no layout overflow or tofu, poster/PDF works, and English is reachable in one click.

---

## Traceability

| Order clause | Requirements |
|--------------|--------------|
| DPCO para 25 + Direction 1 (public website; licence, pharmacist, stock) | R1, R2, R3, R4 |
| Direction 2 (updated regularly) | R4, R5 |
| Direction 3 (hospital price list format + definitions) | R6 |
| Direction 4 (URL at counter; app, QR code, etc.) | R7 |
| Project P0 / usability decisions | R4 (indicative + call), R8 (corrections), R9 (demo integrity) |
| Project requirement — Uttar Pradesh language | R10 (English + Hindi) |
