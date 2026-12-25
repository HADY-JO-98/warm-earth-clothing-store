# Responsive Design Specifications

## Target vs. Exported Viewports

| Viewport | Target Width (Brief) | Actual Exported PNG Width | Light Mode Screens | Dark Mode Screens |
|---|---|---|---|---|
| Desktop | `1440px` | `1280px` *(design system `max-width: 1440px`)* | 7 | 7 |
| Tablet | `768px` | `768px` | 7 | 0 (`NOT AVAILABLE`) |
| Mobile | `390px` | `390px` | 7 | 0 (`NOT AVAILABLE`) |

---

## Layout & Spacing Tokens (From `mono_design_system.md`)

- **Base grid:** `8px` (`4px` micro-steps)
- **Max content width:** `1440px` (full-bleed for campaign banners and hero sections)
- **Mobile layout:** Collapses to 1–2 columns at `390px`

| Token | Value |
|---|---|
| `gutter-xs` | `4px` |
| `gutter-sm` | `8px` |
| `gutter-md` | `16px` |
| `gutter-lg` | `24px` |
| `gutter-xl` | `32px` |
| `section` | `64px` |
| `page-margin` | `32px` |

---

## Typography Scale (Desktop vs. Mobile)

| Token | Font Family | Desktop Size / Line Height | Mobile Size / Line Height | Weight |
|---|---|---|---|---|
| `display-xl` | `Sofia Sans Extra Condensed` | `72px` / `72px` | `32px` / `34px` | `800` |
| `display-lg` | `Sofia Sans Extra Condensed` | `52px` / `54px` | `30px` / `32px` | `800` |
| `headline-lg` | `Sofia Sans Extra Condensed` | `36px` / `40px` | `28px` / `32px` | `700` |
| `headline-md` | `Sofia Sans Extra Condensed` | `26px` / `30px` | `26px` / `30px` | `700` |
| `title-md` | `Alatsi` | `18px` / `24px` | `18px` / `24px` | `400` |
| `body-lg` | `Alatsi` | `16px` / `24px` | `16px` / `24px` | `400` |
| `body-md` | `Alatsi` | `14px` / `20px` | `14px` / `20px` | `400` |
| `label-lg` | `Alatsi` | `13px` / `16px` | `13px` / `16px` | `400` |
| `label-sm` | `Alatsi` | `12px` / `14px` | `12px` / `14px` | `400` |
| `mono-md` | `Spline Sans Mono` | `13px` / `18px` | `13px` / `18px` | `500` |

---

## Exact Exported Screen Dimensions (Verified from PNG Headers)

| Page | Desktop Light | Desktop Dark | Tablet Light | Mobile Light |
|---|---|---|---|---|
| Home | `1280×4863` | `1280×4863` | `768×5995` | `390×5240` |
| Products (`Shop All`) | `1280×1673` | `1280×1673` | `768×2776` | `390×3214` |
| Product Details | `1280×1973` | `1280×1973` | `768×3462` | `390×3123` |
| Cart (`Shopping Bag`) | `1280×1024` | `1280×1024` | `768×1438` | `390×1413` |
| Checkout | `1280×1198` | `1280×1198` | `768×1825` | `390×2175` |
| Order Confirmed | `1280×1265` | `1280×1265` | `768×1363` | `390×1605` |
| Wishlist | `1280×1035` | `1280×1035` | `768×1858` | `390×2596` |
