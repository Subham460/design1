# Scope boundaries

The order asks for a narrow, public, read-only disclosure. The website should stay similarly narrow so it is cheap to build, easy to keep updated and does not create legal or privacy risk.

## 1. What this site is

A public-record website for **one** pharmacy:

- the pharmacy's own licence, pharmacists, weekly stock, hospital price list and counter resources;
- readable by anyone, without an account;
- usable as the destination of a QR code printed at the counter;
- optionally accompanied by a reference transcript of the order.

## 2. In scope

- Public record page with licence details, pharmacist details, weekly stock, price list, counter poster section, corrections contact.
- Search/filter on stock and price list (enhancement — the full list must be visible by default and readable without JS if feasible).
- Stock confirmation and corrections phone number.
- Print-ready A4 counter poster + downloadable PDF + QR code.
- Reference transcript of the order (optional, if it helps staff/customers understand why the record exists).
- Clear demo/sample labelling until real data is provided.
- Complete English and Hindi (Devanagari) versions of the public record, with a language switcher.

## 3. Out of scope (do not add unless separately commissioned)

- Agency/marketing landing page, service pricing, "build this for your pharmacy" pitch, enquiry forms or sales CTAs. The site is the shop's own record, not an agency showcase.
- Online ordering, cart, payments, delivery, prescription upload, lab reports, appointment booking, teleconsultation, patient login or accounts.
- Patient data collection, cookies, analytics, advertising pixels, chat widgets or social embeds.
- Multi-tenant SaaS, admin dashboards or a backend database. Updates can be made by editing the static data/content.
- Mobile app. The order says "app, QR code, etc." — URL + QR is sufficient and must work without an app.
- Real-world claims with fake data. Demo mode must stay labelled.

If a future design wants any out-of-scope feature, it must be additive and must not obstruct, gate or delay the P0 record.

## 4. What a redesign may change

- Visual system: colours, typography, spacing, radii, borders, shadows, icons, imagery, illustration.
- Layout and section order within the constraint that licence details appear in the first viewport on desktop and 390 × 844 mobile.
- How stock and price list are displayed (table, cards, hybrid) as long as every required field and label remains visible and accessible.
- Navigation pattern, header/footer treatment, motion, reveal effects (respecting reduced motion).
- Poster art direction and copy tone (required elements and QR tests still apply).
- Technology choice within the static-site rule: any static generator/framework is allowed **only if** the built output is plain static files, no backend is needed, and deployment/QA rules are met. The reference build is plain HTML/CSS/JS with no build step.
- URLs may change only if redirects are kept or the QR code, poster, PDF, preview and all links are regenerated and re-verified.

## 5. What a redesign may not change

- Any P0 requirement in [core-requirements.md](core-requirements.md), including English + Hindi support (R10).
- Required labels and column names for the price list, or the definitions of PTR/PTC.
- Listing all appointed pharmacists with name, registration number and photo.
- Requiring login/registration for any record content.
- Dropping the weekly stock dates or the "indicative — please call to confirm" warning.
- Dropping the corrections phone or making it hard to find.
- Removing demo/sample disclosures while sample data is in use.
- Changing historical order wording on the transcript page.
