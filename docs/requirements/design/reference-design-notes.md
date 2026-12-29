# Reference design notes (optional)

These notes describe the first visual direction, **not requirements**. A redesign is free to replace all of it. They are kept so a future designer knows what the original looked like and which deliberate choices/constraints existed.

## First site

- Record page: `https://subham460.github.io/up-pharmacy-design0/pharmacy/`
- Poster: `/poster/` + PDF at `/assets/downloads/awadh-counter-poster-a4.pdf`
- Order transcript: `/order/`
- Root `/` redirects to `/pharmacy/`.

## Style reference used

A Brex-inspired light system:

| Token | Value | Use |
|-------|-------|-----|
| Ember | `#ff5900` | Single accent; primary CTA buttons; announcement link only |
| Abyss | `#000710` | Footer background |
| Carbon | `#15191e` | Top announcement bar only |
| Ink | `#000000` | Headings/primary text |
| Paper | `#ffffff` | Page background/card surfaces |
| Fog | `#f3f3f7` | Alternating section background, subtle cards, inputs |
| Mist | `#b9bbc6` | Hairlines/borders |
| Graphite | `#60646c` | Body/secondary text |
| Pewter | `#6a6e76` | Tertiary text (darkened from `#6f737b` for AA on Fog) |
| Steel | `#8b8d98` | Muted icon strokes / light text on Abyss |

- Type: **Inter** for everything (negative tracking, `calt`/`liga` disabled); **Bricolage Grotesque** as an open display stand-in for Flecha at display sizes only. Both self-hosted with rupee subsets under SIL OFL.
- Layout: max content width 1200px, 48–80px section spacing, 12px card radius, 6px tag radius, flat surfaces, shadows only on floating UI, hairline borders.
- Motion: subtle reveal-on-scroll; disabled under `prefers-reduced-motion`.
- Deliberate exception: white text on Ember buttons is 3.14:1 (below AA) because the style spec asked for it. Documented in README. All other text met AA after darkening Pewter.

## Page anatomy of the record

1. Carbon announcement bar: public record, no login, UP FDA order date, "Read the order" link.
2. Header: Awadh Hospital Pharmacy stacked brand, section nav (Licence, Pharmacists, Weekly stock, Price list, Poster), Corrections link, Ember "Hospital price list" CTA; mobile menu.
3. Hero: title, lede, identity block (name, licence holder, licence rows incl. mobile, address, checked date) + licence card.
4. Stats strip.
5. Pharmacists (2 cards with photos, registration numbers, consent tags).
6. Weekly stock: date card, notes, search, status filters, table/cards on mobile.
7. Hospital price list: date card, definitions, search, 5-column table restacking to cards ≤760px.
8. Counter poster: preview + print/PDF links.
9. Corrections: phone card + demo notice.
10. Abyss footer.

## Things a future visual direction can safely discard

- The exact palette/typography/Brex inspiration.
- Announcement bar, stats strip, eyebrow labels, section header pattern.
- The poster art direction.
- The order page's hero/layout (but preserve transcript wording if the page is kept).
- Any decorative patterns; there were no decorative illustrations beyond logo/QR icons.

## Things to preserve from this visual direction only if they fit the new one

- First-viewport licence identity on desktop and mobile.
- Clear separation of stock vs price list sections and their dates.
- Corrections phone reachable from header/footer and visible near stock.
- Print-first A4 poster with large URL and QR.
- Demo disclaimers near demo data.
