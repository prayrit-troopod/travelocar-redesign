---
name: TravelOCar concept design system
description: Ride-first, corporate-trustworthy cab site. Structure after the Uber DESIGN.md (DESIGN-reference-uber.md in this folder), skinned in TravelOCar's own logo colours. Mobile first.
colors:
  canvas: "#F7F5F1"      # warm white page
  card: "#FFFFFF"
  soft: "#EEEBE5"        # chips, tags, inactive tabs
  line: "#E2DED6"        # hairlines
  ink: "#0F2436"         # midnight: text, primary buttons, dark bands
  body: "#4E5A66"
  mute: "#86919C"
  amber: "#F4AC3A"       # logo amber: signal only (find-a-cab CTA, ticks, bars, stars, focus)
  amber-ink: "#8A5A08"   # amber for icons/text on light surfaces
typography:
  display: Plus Jakarta Sans 700-800 (hero 40-80px, h2 26px phone / 28-44px desktop, line 1.02-1.08)
  text: Inter 400-600
  scale: 13 caption · 14 small · 16 body · 17 lead (15.5 phone) · 18 card title
rounded: {controls: 12px, cards: 16px, floating panels: 20px, chips and CTAs: pill}
elevation:
  e1: "0 1px 2px rgba(15,36,54,.06), 0 2px 8px rgba(15,36,54,.05)"
  e2: "0 6px 18px rgba(15,36,54,.10), 0 1px 3px rgba(15,36,54,.06)"   # hover lift
  e3: "0 24px 56px -18px rgba(15,36,54,.34), 0 0 0 1px rgba(15,36,54,.05)"  # booking bar, dropdowns, menus
spacing: 4px base; section padding 32-36px phone, 40-76px desktop; page gutter clamp(16px, 3.6vw, 64px); content max 1680px
---

## Rules
- Mobile first. Every section must fit one phone screen (812px tall minus the 69px header and the bottom tab bar, about 663px).
- Show, don't paragraph: chips, badges, steppers, stats and cards instead of sentences. One short lead line per section at most.
- Section heads: a 44x5px amber bar above the h2 (no eyebrow text), heading in sentence case.
- Amber is a signal, never a surface: one amber CTA per screen (Find a cab / Get a corporate proposal), plus ticks, stars, progress and focus rings.
- Cards rest flat with a 1px hairline; on hover they lift 4px to e2. Floating panels (booking bar, dropdowns, date picker, menus) use e3.
- Tap targets at least 44px on touch. Nothing below 13px except the 6-tab bottom bar labels (11.5px, a deliberate exception so all six tabs fit).
- Icons: Phosphor only (regular; fill for stars/ticks). No hand-drawn SVG icons, no emoji.
- Photography: real-looking cars and chauffeurs; blank or crop any visible brand or number plate.
- Nested corners stay concentric: an inner radius plus the padding around it equals the outer radius (phone booking card: 10 + 14 = 24).
- Light theme only.
