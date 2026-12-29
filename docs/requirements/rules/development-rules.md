# Development rules

Engineering rules that outlived the first design. A redesign may change the visual system and code structure; these rules keep it shippable, accessible and safe.

## 1. Architecture

- **Static-first public record.** The published site is plain static files (HTML, CSS, JS, images, fonts, PDF). No backend is required to view any P0 content.
- **No build step is preferred.** The v1 site used hand-written HTML/CSS/vanilla JS and deployed the repo root. If a redesign uses a static site generator or bundler, the output must remain plain static files and the build must be reproducible; never require a server runtime.
- **No login, OTP, registration, paywall, cookie wall, app install or permission prompt** anywhere in front of the record.
- **No third-party scripts at runtime.** No analytics, ads, tag managers, chat widgets, social embeds, external fonts or CDN dependencies. Self-host fonts and assets under permissive licences (v1: Inter + Bricolage Grotesque, SIL OFL).
- **Works on GitHub Pages-style static hosting.** Case-sensitive relative paths; no server-side rewrites assumed. Root may redirect to the record path, but the record URL must be stable and shareable.

## 2. Required content visibility

- Licence name, holder, all licence numbers and full address must be in the **first viewport** at 1440×900 and 390×844.
- Never hide required fields behind tabs, accordions, modals, carousels or "read more".
- **Prefer static HTML for the stock and price lists** so content is readable without JS. If the redesign keeps client-side rendering (v1 did), add a `<noscript>` notice/fallback and treat this as a known improvement. Search/filter is progressive enhancement only — the unfiltered list must be visible on load.
- Every time-sensitive block shows its date; dates come from **one data source** so markup and data cannot drift.
- A mobile card restack must render labels in the DOM. Do not make required labels depend only on CSS `::before`/`::after` content (v1 did this for price cards — future builds should fix it).

## 3. Content and data

- Keep stock and price data in one editable place (v1: `assets/js/data.js`). Escape any user/data strings rendered into HTML (`escapeHTML`).
- Exact required column labels and definitions are in [content-data-model.md](../requirements/content-data-model.md). Do not paraphrase them in the table headers.
- Order transcript must preserve wording; formatting only.
- Demo mode: label sample data clearly, use fictional names/licence numbers/registration numbers, licence stock photos, document placeholders. Never combine a real phone number or real pharmacist with fake data.
- Do not use government emblems/logos or imply government affiliation.

## 4. Privacy and consent

- Publish a pharmacist photograph/details only with **recorded written consent**; record the consent date.
- No patient data is collected, stored or transmitted. No query parameter, form or local storage may carry patient information.
- No tracking. If analytics are ever required later, they need separate approval and a privacy notice; they are not part of this scope.
- Demo contacts are placeholders and must be documented as such.

## 5. Accessibility

- Semantic landmarks (`header`, `nav`, `main`, `footer`), one `<h1>` per page, logical heading order.
- Skip link as the first focusable element on every page with a header.
- Keyboard: mobile menu toggles with button, closes on `Escape` and on link click, restores `aria-expanded`; scroll regions are focusable and labelled; visible `:focus-visible` styles; no keyboard traps.
- Images: descriptive `alt` for meaningful images (pharmacist name + role; poster description), empty `alt` for decorative images.
- Tables: `<caption>` (may be visually hidden), `<th scope="col">` for headers, row labels where applicable. Mobile card layouts should keep table semantics or expose labels programmatically.
- Do not use colour alone for stock status; include the text status.
- Text contrast: meet WCAG AA 4.5:1 for normal text, 3:1 for large text. The v1 design deliberately kept white text on Ember `#ff5900` at 3.14:1 because the style spec required it; document any such exception in README and prefer a compliant variant if the design allows.
- Respect `prefers-reduced-motion`; reveal animations must not leave content invisible when disabled or when IntersectionObserver is unavailable.
- Live result counts/status messages use `role="status"` / `aria-live="polite"` where appropriate.

## 6. CSS and responsiveness

- Mobile-first or explicit mobile rules; no horizontal overflow at 320–1440px.
- Price table reorganises at small widths (v1 breakpoint: 760px), stock category column hides at 720px or below.
- Use `@media screen and (...)` for layout changes that would otherwise affect print (the v1 order page had a print bug from a bare `@media (max-width: ...)`).
- Use `overflow-x: clip` on the page body as a guard, not as a substitute for fixing overflowing children; cap grid/flex children with `min-width: 0`.
- Keep table wrappers scrollable with `tabindex="0"` and an `aria-label` only when scrolling is genuinely possible.
- Header collapses to mobile menu at a defined breakpoint; test the exact boundary (e.g. 961px) for overlap.

## 7. Print and asset generation

- A4 poster: `@page { size: A4; margin: ... }`, one page, print colours via `print-color-adjust: exact`, print-only chrome hidden. Screen toolbar/poster controls use `.no-print`.
- Prebuilt PDF is regenerated whenever poster content changes; verify page count, media box and QR decode from the rendered PDF.
- QR code and poster preview are derived assets: regenerate and verify when URL or poster changes. Keep a note in README on how to regenerate them.
- Preload only critical fonts; use `font-display: swap`; include `unicode-range`/rupee subset if using ₹.

## 8. Code quality

- No console errors or unhandled promise rejections in production.
- Avoid global leaks; v1 uses IIFEs around data/behaviour scripts.
- Keep copy and data out of multiple divergent sources; document any generated files.
- Do not commit environment/tooling directories (v1 ignored `.config/`, `sample_data/`, `node_modules/`, local QA output).

## 10. Language and localisation

Uttar Pradesh is Hindi-speaking; the public record must be complete in **Hindi (Devanagari) and English** (R10).

- Store all user-facing copy in a localisation source (dictionary/JSON or localized templates). Do not scatter duplicate English strings across markup and scripts.
- Every P0 block (licence, pharmacists, stock, price list, poster instructions, corrections, disclaimers) must have a complete Hindi translation, reviewed by a fluent Hindi speaker.
- Set `lang="hi"` / `lang="en-IN"` accurately, including on mixed-language blocks.
- Keep official identifiers verbatim (licence numbers, names, addresses, brands, generics, URLs, phone numbers). Translate column labels/definitions/explanations; keep PTR/PTC acronyms.
- Use a self-hosted Devanagari-capable OFL font (e.g. Noto Sans Devanagari) — never a third-party font CDN. Check matras, conjuncts, ₹, digits; allow slightly taller line-height.
- Test Hindi at 320–1440px and in print; Devanagari strings often run longer or taller than English. Check header/nav/footer/table cards/buttons.
- Language switcher must be a real link/button with an accessible name, active-state indication and keyboard support; switching preserves page and anchor. No auto-redirect that traps users; English reachable in one click.
- Localize dates and number/currency display; keep INR with 2 decimals and consistent digits in each table.
- Poster: produce a bilingual or Hindi variant; QR/URL/licence/phone stay identical and all variants must pass QR/PDF tests.
- Order transcript: keep the order text verbatim in English; translate the page chrome/notes; any Hindi summary is labelled as a summary and is not an official translation.
- Add QA tests for Hindi: required strings present, counts, no overflow at narrow widths, language switch works, `lang` attributes, QR decode on Hindi/bilingual poster.

## 9. Documentation in the new repo

Every redesign repo's README must state:

- live URL and page map;
- which requirements map to which sections;
- demo-data disclosure and placeholder contacts;
- QR target and how to regenerate QR/poster/preview/PDF;
- design deviations and accessibility exceptions;
- deploy command / branch setup.
