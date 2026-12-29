# Notion style reference — working summary (from the redesign brief)

This is the visual direction for **design1**. It replaces the old Brex-inspired design entirely.
Keep the P0 requirements untouched; change only how the record looks.

## Feel

Warm paper notebook under afternoon sun. Tactile warm off-white canvas, white hairline cards, generous
sans typography with tight negative tracking on display sizes, colour used as sparse punctuation:
peach/marigold pills behind a single verb in the hero, one blue for the primary action, rotating accent
hues (coral, marigold, sky, midnight) for feature panels. No shadows on content cards — 1px hairlines at
`rgba(0,0,0,.08)` and 12px corners. Motion 200ms ease; springy/bouncy only for character marks and hero.

## Colour tokens

| Token | Value | Use |
|-------|-------|-----|
| Notion Blue | `#0075de` | Primary CTA fill, active nav accent (fill only — white text passes AA at 4.57:1) |
| Blue text fix | `#006ad0` | Blue **text/links** on paper, white or sky tint (4.69–5.29:1; `#0075de` text fails on paper) |
| Paper Warmth | `#f6f5f4` | Page canvas, section backgrounds |
| Pure White | `#ffffff` | Card surfaces, strip background, text on dark cards |
| Ink Black | `#000000` | Text, headings — hierarchy via alpha: 100 / 95 / 90 / 60 / 40 / 20% |
| Stone / muted | `rgba(0,0,0,.6)` | Secondary text (composited ≈ 5.6:1 on paper; do **not** use `#757575` on paper: 4.23:1) |
| Graphite | `#615d59` | Body text with warm cast (5.99:1 on paper) |
| Slate | `#696969` | Card body text (5.49:1 on white) |
| Sky Tint | `#e6f3fe` | Ghost CTA bg, soft blue wash, info pills |
| Marigold | `#ffb110` | Hero highlight pill, accent panel (pharmacists), icon accents |
| Coral | `#f64932` | Accent panel (corrections), decorative panel behind cards |
| Peach | `#f6d5b8` | Hero highlight pill (default), definition card |
| Saffron | `#e89d01` | Secondary warm accent |
| Vermillion | `#e32d14` | Saturated warm accent (sparingly) |
| Mocha | `#b18164` | Earthy accent |
| Signal Blue | `#097fe8` | Decorative blue, "in stock" dot |
| Sky Wash | `#62aef0` | Accent panel (stock), decorative blue |
| Midnight Ink | `#02093a` | Dark feature card (poster section), dark text highlight |

Contrast notes (computed): black text on marigold 11.6, sky wash 8.8, coral 5.9, peach 15.1, sky tint 18.6;
white on midnight 19.0; sky wash on midnight 8.0; marigold on midnight 10.5; black/80% on coral 4.9.
Never white body text on coral, sky wash, signal blue or marigold.

## Typography

- Primary: **Inter** (stand-in for NotionInter), weights 400/500/600/700, variable. Tight tracking at display
  sizes: 96px → -4.6px (-0.048em), 72px → -2.0px (-0.028em), 54px → -1.89px (-0.035em), 42px → -1.5px (-0.036em),
  22px → -0.242px (-0.011em). Body stays at normal tracking.
- Editorial serif: **Source Serif 4** (stand-in for Lyon Text), weight 400, reserved for section intros /
  hero subhead (~4 instances per page), 18px/1.56, never for UI labels or nav.
- Scale: caption 12/1.33 (+0.01em, often uppercase eyebrow), body-sm 14/1.43, body 16/1.5,
  subheading 20, heading-sm 22/1.27, heading 40–54/1.04, display 72/1.21, display-lg 96/1.04.
- Hindi: **Noto Sans Devanagari** (UI/body/headings) + **Noto Serif Devanagari** (editorial serif),
  self-hosted OFL. Set letter-spacing to 0 for Devanagari, give line-height extra room (≥1.3 headings, ≥1.7 body).

## Shape, layout, elevation

- Base unit 4px. Spacing scale 4/8/12/16/20/24/28/32/36/64/80.
- Radii: cards 12px, buttons 8px, small/inline bordered buttons 4px, pills 9999px. No rectangular radius > 12px.
- Page max-width 1440px; content container ~1200px; section gap 80px desktop (~56px mobile); card padding 24px.
- Header: sticky, 64px, subtle shadow (the only shadow besides mockups):
  `0 .7px 1.462px rgba(0,0,0,.015), 0 3px 9px rgba(0,0,0,.03)`. Canvas-coloured translucent bg with blur.
- Product UI mockups (stock panel, poster preview) may use `0 4px 12px rgba(0,0,0,.1)`.
- No gradients. Flat fills only.

## Components

- **Primary CTA:** `#0075de` bg, white 14px/500 text, radius 8px, padding 6px 15px (min-height ~40px for touch).
- **Ghost CTA:** `#e6f3fe` bg, blue text (`#006ad0` for AA), radius 8px.
- **Ghost text button:** transparent, 95% ink text, radius 8px, padding 6px 15px; hover bg 5% ink.
- **Outlined text button:** transparent, 90% ink text, 1px border, radius 4px, padding 5px 10px (compact inline).
- **Muted nav link:** 60% ink, radius 8px, padding 8–12px 12–16px, hover to full ink, never underline.
- **Pill tag:** coloured fill, radius 9999px, padding 4px 12px (smaller variants ok for dense tables).
- **White feature card:** white, radius 12px, padding 24px, 1px `rgba(0,0,0,.08)` border, no shadow.
- **Accent feature card:** accent fill, radius 12px, padding 24px, no border; text black (or white on midnight).
- **Dark feature card:** midnight `#02093a`, white text, radius 12px, padding 24–40px; sparse dark island.
- **Hero highlight pill:** inline pill behind one word of the hero: peach `#f6d5b8`, marigold `#ffb110` or coral;
  black text; radius 9999px; padding ~8px 24px; slight tilt allowed.
- **Avatar character mark:** 40–48px white circle, 2px coloured border (rotate through signal blue, coral, marigold,
  sky wash), flat illustrated face inside. Purely decorative (`aria-hidden`), bounce/wiggle only.
- **Section header:** 48–54px, weight 600, tight tracking, ink; optional 18px serif intro (graphite).
- **Logo wall (adapted):** single row of greyscale typographic marks on white, centred, 60% ink, no borders;
  design1 uses honest record facts instead of fake partner logos.

## Do / Don't

- Canvas `#f6f5f4`; white is only for cards/surfaces on top of it. Never white page background.
- One filled blue primary action per screen; secondary actions are ghost / text / outlined.
- Negative tracking on display sizes; normal tracking on body. Serif only for editorial moments.
- Hairline borders instead of shadows on content cards.
- Accent card backgrounds instead of extra borders/shadows for variety.
- 200ms ease transitions; bouncy/spring (`cubic-bezier(.34,1.56,.64,1)`) only for character marks/hero.
- Don't use gradients, big radii on rectangles, multiple chromatic buttons, or serif for labels/nav.
- Don't rely on colour alone (stock status has text labels).
- Respect `prefers-reduced-motion`; reveal animations must never leave content hidden.
