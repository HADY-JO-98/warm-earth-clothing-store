---
name: "MONO — Streetwear Storefront"
description: "High-contrast monochrome editorial e-commerce design system for MONO, inspired by Bershka and Pull&Bear, pairing stark black-and-white UI chrome with vibrant, realistic streetwear photography."
---

## Overview

MONO is a youthful, energetic modern streetwear fashion store built on a strict monochrome interface so the colorful clothing photography takes center stage. Inspired by Bershka and Pull&Bear, the visual language pairs massive condensed uppercase display typography, full-bleed campaign imagery, sharp rectangular buttons, and flat `#F4F4F4` product surfaces.

- **Brand Personality:** Bold, editorial, direct, fast-moving.
- **Design Style:** High-contrast monochrome minimalism with brutalist-leaning rectangular geometry—zero gradients, zero glassmorphism, zero decorative rounded cards.
- **Core Rule:** All UI chrome, navigation, typography, buttons, and containers remain strictly black, white, and neutral gray. Color enters the experience exclusively through realistic garment photography and product color swatches.

## Colors

The interface uses pure `#000000` black, `#FFFFFF` white, `#F4F4F4` light gray product surfaces, and `#474747` dark gray for secondary text. Semantic hues (`error`, `success`) are reserved strictly for form validation and order confirmation states.

```yaml
colors:
  primary: "#000000"
  on-primary: "#FFFFFF"
  secondary: "#474747"
  on-secondary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#000000"
  surface-container: "#F4F4F4"
  on-surface-container: "#000000"
  surface-container-high: "#E2E2E2"
  on-surface-variant: "#474747"
  outline: "#E2E2E2"
  outline-strong: "#000000"
  inverse-surface: "#000000"
  on-inverse-surface: "#FFFFFF"
  error: "#BA1A1A"
  on-error: "#FFFFFF"
  success: "#14532D"
  on-success: "#FFFFFF"
```

## Typography

**Sofia Sans Extra Condensed** drives campaign headlines, section headers, and product titles with tight, high-impact editorial authority. **Alatsi** handles clean, legible UI copy, product descriptions, and navigation. **Spline Sans Mono** is used for SKUs, order numbers, promo codes, and tabular prices.

```yaml
typography:
  display-xl:
    fontFamily: "Sofia Sans Extra Condensed"
    fontSize: 72px
    fontWeight: 800
    lineHeight: 72px
    letterSpacing: -1px
  display-xl-mobile:
    fontFamily: "Sofia Sans Extra Condensed"
    fontSize: 32px
    fontWeight: 800
    lineHeight: 34px
    letterSpacing: -0.5px
  display-lg:
    fontFamily: "Sofia Sans Extra Condensed"
    fontSize: 52px
    fontWeight: 800
    lineHeight: 54px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Sofia Sans Extra Condensed"
    fontSize: 30px
    fontWeight: 800
    lineHeight: 32px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Sofia Sans Extra Condensed"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 40px
    letterSpacing: 0px
  headline-lg-mobile:
    fontFamily: "Sofia Sans Extra Condensed"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: 0px
  headline-md:
    fontFamily: "Sofia Sans Extra Condensed"
    fontSize: 26px
    fontWeight: 700
    lineHeight: 30px
    letterSpacing: 0.25px
  title-md:
    fontFamily: "Alatsi"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Alatsi"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Alatsi"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Alatsi"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0.75px
  label-sm:
    fontFamily: "Alatsi"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 14px
    letterSpacing: 0.75px
  mono-md:
    fontFamily: "Spline Sans Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

Desktop-first fluid editorial layout (`max-width: 1440px` for content grids, edge-to-edge full-bleed for campaign banners and hero sections) collapsing cleanly to 1-2 columns on mobile (`390px`). Built on an 8px base grid with 4px micro-steps.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  page-margin: 32px
```

## Elevation & Depth

Strictly flat. Hierarchy is created through scale contrast, full-bleed photography, `#F4F4F4` surface blocks, and crisp `1px` `#E2E2E2` or `#000000` structural hairlines. No drop shadows, no ambient blurs, and no glassmorphism.

## Shapes

Sharp, architectural rectangular geometry across all buttons, product cards, inputs, and badges. `0px` default corner radius; `9999px` is reserved strictly for circular product color swatches and notification dots.

```yaml
rounded:
  none: 0px
  DEFAULT: 0px
  sm: 0px
  md: 0px
  lg: 0px
  full: 9999px
```

## Motion & Micro-interaction

Snappy, mechanical state transitions (`120ms` ease-out) for button inversions, image zoom-on-hover (`300ms` ease-out), and drawer/panel reveals. No decorative loops.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  image-zoom:
    duration: 300ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tone:** Direct, confident, street-smart, concise. No corporate fluff or exclamation-heavy hype.
- **Capitalisation:** ALL CAPS for campaign headlines, section headers, navigation links, and primary rectangular CTAs (`SHOP NOW`, `ADD TO BAG`, `PLACE ORDER`). Sentence case for product descriptions, reviews, and form labels.
- **Terminology:** Use "Shopping Bag" / "Bag", "Wishlist", "New Arrivals", "Best Sellers", "Shop All".
- **Numbers:** Tabular numerals (`tabular-nums`) for all prices (`$49.90`), discounts (`-30%`), and order totals.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`

## Do's and Don'ts

- **DO** keep the entire UI strictly `#000000`, `#FFFFFF`, `#F4F4F4`, and `#474747`.
- **DO** use vibrant, realistic multi-colored clothing photography (olive, rust red, navy, beige, brown, gray, black, white).
- **DO** use sharp `0px` rectangular buttons, cards, and inputs.
- **DON'T** use gradients, glassmorphism (`backdrop-blur`), drop shadows, or rounded cards.
- **DON'T** use colorful UI buttons, badges, or backgrounds—only product photos and color swatches carry color.
