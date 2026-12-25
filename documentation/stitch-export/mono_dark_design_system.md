---
name: "MONO Dark — Streetwear Storefront"
description: "High-contrast obsidian dark-mode editorial e-commerce design system for MONO, pairing stark #0A0A0A and #FFFFFF monochrome UI chrome with vibrant, realistic streetwear photography."
---

## Overview

MONO Dark is the obsidian dark-mode counterpart to the MONO streetwear storefront. Built on `#0A0A0A` surfaces, `#141414` product containers, `#262626` structural hairlines, and `#FFFFFF` primary typography and CTAs, it lets colorful garment photography pop with gallery-like intensity.

- **Brand Personality:** Bold, editorial, direct, fast-moving.
- **Design Style:** High-contrast obsidian monochrome minimalism with sharp rectangular geometry—zero gradients, zero glassmorphism, zero decorative rounded cards.
- **Core Rule:** All UI chrome, navigation, typography, buttons, and containers remain strictly `#0A0A0A`, `#141414`, `#262626`, `#A3A3A3`, and `#FFFFFF`. Color enters exclusively through realistic garment photography and product color swatches.

## Colors

```yaml
colors:
  primary: "#FFFFFF"
  on-primary: "#000000"
  secondary: "#A3A3A3"
  on-secondary: "#000000"
  surface: "#0A0A0A"
  on-surface: "#FFFFFF"
  surface-container: "#141414"
  on-surface-container: "#FFFFFF"
  surface-container-high: "#1E1E1E"
  on-surface-variant: "#A3A3A3"
  outline: "#262626"
  outline-strong: "#FFFFFF"
  inverse-surface: "#FFFFFF"
  on-inverse-surface: "#000000"
  error: "#F87171"
  on-error: "#000000"
  success: "#4ADE80"
  on-success: "#000000"
```

## Typography

**Sofia Sans Extra Condensed** drives campaign headlines, section headers, and product titles. **Alatsi** handles UI copy, product descriptions, and navigation. **Spline Sans Mono** is used for SKUs, order numbers, promo codes, and tabular prices.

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

## Shapes & Elevation

Strictly flat. Hierarchy is created through scale contrast, full-bleed photography, `#141414` surface blocks, and crisp `1px` `#262626` or `#FFFFFF` structural hairlines. Zero drop shadows, zero gradients, zero glassmorphism. `0px` default corner radius; `9999px` strictly for circular product color swatches and notification dots.
