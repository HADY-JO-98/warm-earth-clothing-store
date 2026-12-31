# MONO Modern Fashion E-Commerce — Design Repository

> **Status:** Design materials & project documentation only — **NOT a completed website implementation.**  
> No application code was written or modified during repository setup.

---

## Project Overview

This repository organizes and archives the exported UI designs and design-system documentation from the Google Stitch project:

- **Stitch Project Title:** `MONO Modern Fashion E-Commerce` (`MONO — Streetwear Storefront`)
- **Stitch Project URL:** https://stitch.google.com/projects/13750561104529810450
- **Repository Name:** `warm-earth-clothing-store` *(retained from initial setup request — see discrepancy note below)*
- **Exported Contents:** 28 UI screens (56 files: `code.html` + `screen.png` per screen) and 2 design-system specifications (`mono_design_system.md`, `mono_dark_design_system.md`).

> **Note on Project Brief Discrepancy:**  
> The initial project brief described a **Warm Earth Clothing Store** (`#FAF7F2` / `#A4492A` / `#56654A`, `1440px` desktop, 8 pages including Login/Register, Invoice, and Admin Dashboard). The actual Stitch project at the provided URL is **`MONO Modern Fashion E-Commerce`** (high-contrast monochrome palette, `1280px` desktop, 7 page types including Order Confirmed and Wishlist). Upon confirmation, this repository was prepared using the **actual Stitch project export** without altering, inventing, or recreating any designs. See [`documentation/color-palette.md`](documentation/color-palette.md) and [`documentation/pages-inventory.md`](documentation/pages-inventory.md) for the exact comparison.

---

## Purpose

- Preserve the original Google Stitch UI design exports (`screen.png` and `code.html`) and design-system docs untouched and byte-for-byte intact.
- Organize screens consistently by viewport (`desktop`, `tablet`, `mobile`), page type, and theme (`light`, `dark`).
- Provide accurate inventory documentation of what is available and what is missing before frontend development begins.

---

## Planned Technology Stack

Development has **not started yet**. When implementation begins, the storefront will be built with:

- **Markup:** HTML5 (semantic structure; starter file preserved at `index.html`)
- **Styling:** CSS3 (custom properties for Light/Dark themes and responsive layouts; starter file preserved at `style/style.css`)
- **Interactivity:** Vanilla JavaScript (no frontend frameworks or build tooling; starter file preserved at `script/script.js`)

---

## Brand Identity (Actual Stitch Export: MONO)

- **Brand Personality:** Bold, editorial, direct, fast-moving modern streetwear storefront (inspired by Bershka and Pull&Bear).
- **Design Style:** High-contrast monochrome minimalism with sharp rectangular geometry (`0px` default border radius; `9999px` only for circular color swatches and notification dots). Strictly flat — no drop shadows, gradients, or glassmorphism.
- **Typography:**
  - **Display / Headlines:** `Sofia Sans Extra Condensed` (weights `700` / `800`)
  - **Body / UI / Labels:** `Alatsi` (weight `400`)
  - **Monospace (SKUs, order numbers, promo codes, tabular prices):** `Spline Sans Mono` (weight `500`)

---

## Color Palette — Light Mode (`MONO — Design System`)

| Token | HEX |
|---|---|
| Primary | `#000000` |
| On Primary | `#FFFFFF` |
| Secondary / On Surface Variant | `#474747` |
| Surface | `#FFFFFF` |
| Surface Container | `#F4F4F4` |
| Surface Container High / Outline | `#E2E2E2` |
| Outline Strong | `#000000` |
| Error | `#BA1A1A` |
| Success | `#14532D` |

## Color Palette — Dark Mode (`MONO Dark — Design System`)

| Token | HEX |
|---|---|
| Primary | `#FFFFFF` |
| On Primary | `#000000` |
| Secondary / On Surface Variant | `#A3A3A3` |
| Surface | `#0A0A0A` |
| Surface Container | `#141414` |
| Surface Container High | `#1E1E1E` |
| Outline | `#262626` |
| Outline Strong | `#FFFFFF` |
| Error | `#F87171` |
| Success | `#4ADE80` |

> Full token details (and the original Warm Earth brief palette for reference) are documented in [`documentation/color-palette.md`](documentation/color-palette.md).

---

## Website Pages

### Expected vs. Available Pages

| # | Expected Page | Corresponding Stitch Screen | Desktop Light | Desktop Dark | Tablet Light | Tablet Dark | Mobile Light | Mobile Dark |
|---|---|---|---|---|---|---|---|---|
| 1 | Home Page | `Home — MONO` | Available | Available | Available | NOT AVAILABLE | Available | NOT AVAILABLE |
| 2 | Products / Shop Page | `Shop All — MONO` | Available | Available | Available | NOT AVAILABLE | Available | NOT AVAILABLE |
| 3 | Product Details Page | `Product Details — MONO` | Available | Available | Available | NOT AVAILABLE | Available | NOT AVAILABLE |
| 4 | Shopping Cart Page | `Shopping Bag — MONO` | Available | Available | Available | NOT AVAILABLE | Available | NOT AVAILABLE |
| 5 | Login / Register Page | — | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE |
| 6 | Checkout Page | `Checkout — MONO` | Available | Available | Available | NOT AVAILABLE | Available | NOT AVAILABLE |
| 7 | Invoice Page | — | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE |
| 8 | Admin Dashboard | — | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE |

### Additional Pages Found in Stitch Export

| Stitch Screen | Folder Name | Desktop Light | Desktop Dark | Tablet Light | Tablet Dark | Mobile Light | Mobile Dark |
|---|---|---|---|---|---|---|---|
| `Order Confirmed — MONO` | `order-confirmed/` | Available | Available | Available | NOT AVAILABLE | Available | NOT AVAILABLE |
| `Wishlist — MONO` | `wishlist/` | Available | Available | Available | NOT AVAILABLE | Available | NOT AVAILABLE |

See [`documentation/pages-inventory.md`](documentation/pages-inventory.md) for exact file paths and pixel dimensions.

---

## Responsive Viewport Specifications

| Viewport | Target Width (Brief) | Actual Width (Exported PNGs) | Light Mode |   Dark Mode   |
|----------|----------------------|------------------------------|------------|---------------|
|  Desktop |       `1440px`       |             `1280px`         |  7 screens |   7 screens   |
|  Tablet  |       `768px`        |             `768px`          |  7 screens | NOT AVAILABLE |
|  Mobile  |        `390px`       |             `390px`          |  7 screens | NOT AVAILABLE |

See [`documentation/responsive-design.md`](documentation/responsive-design.md) for full height and width measurements of all 28 exported screens.

---

## Folder Structure

```text
Full Project/
├── README.md
├── .gitignore
├── PROJECT_STRUCTURE.md
├── index.html                        # Pre-existing blank boilerplate (untouched)
├── style/
│   └── style.css                     # Pre-existing empty file (untouched)
├── script/
│   └── script.js                     # Pre-existing empty file (untouched)
├── designs/
│   ├── desktop/                      # 1280px — 7 pages × (light, dark) = 14 screens
│   │   ├── home/{light,dark}/
│   │   ├── products/{light,dark}/
│   │   ├── product-details/{light,dark}/
│   │   ├── cart/{light,dark}/
│   │   ├── checkout/{light,dark}/
│   │   ├── order-confirmed/{light,dark}/
│   │   └── wishlist/{light,dark}/
│   ├── tablet/                       # 768px — 7 pages × light = 7 screens
│   │   └── <page>/light/
│   └── mobile/                       # 390px — 7 pages × light = 7 screens
│       └── <page>/light/
└── documentation/
    ├── color-palette.md
    ├── pages-inventory.md
    ├── responsive-design.md
    └── stitch-export/
        ├── mono_design_system.md
        └── mono_dark_design_system.md
```

See [`PROJECT_STRUCTURE.md`](PROJECT_STRUCTURE.md) for detailed organization rules.

---

## Available Assets & Design Exports

- **Screen previews:** 28 PNG files (`screen.png`) across 3 viewports and 2 themes (desktop only for Dark Mode).
- **Stitch HTML exports:** 28 original unmodified `code.html` files exported directly from Google Stitch.
- **Design system docs:** 2 original unmodified Markdown files exported from Google Stitch (`documentation/stitch-export/`).
- **Standalone assets (`assets/images/`, `assets/icons/`, `assets/logos/`, `assets/fonts/`):** **NOT AVAILABLE** in the Stitch export archive. Product photography and imagery inside the exported `code.html` files are either embedded as inline `data:image/` base64 strings or referenced via external `https://lh3.googleusercontent.com/...` URLs (Stitch also displayed a notice during download that images were not bundled separately for 8 screens). Fonts (`Sofia Sans Extra Condensed`, `Alatsi`, `Spline Sans Mono`) are loaded via Google Fonts in the exported HTML previews.
- **Pre-existing local files:** `index.html` (blank HTML5 boilerplate, 215 bytes), `style/style.css` (empty, 0 bytes), `script/script.js` (empty, 0 bytes), and an empty local `assets/` directory (not tracked by Git).

---

## Current Project Status

- [x] Workspace inspected and pre-existing files preserved untouched.
- [x] Google Stitch project (`13750561104529810450`) inspected and exported.
- [x] All 58 exported files organized and SHA-256 verified against the original archive.
- [x] Repository documentation created (`README.md`, `PROJECT_STRUCTURE.md`, `documentation/*.md`).
- [x] Security scan completed — 0 secrets or API keys detected in exported files.
- [x] Planned technology stack confirmed: HTML5, CSS3, and Vanilla JavaScript.
- [ ] Website implementation — **Not started** (to be built in a later stage).
- [ ] Missing designs (`Login/Register`, `Invoice`, `Admin Dashboard`, plus Tablet/Mobile Dark Mode) — **Pending design creation in Stitch**.
- [ ] Standalone local asset extraction/collection (images, icons, logos, local font files) — **Not yet available**.
