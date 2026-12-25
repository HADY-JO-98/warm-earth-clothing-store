# Project Structure

This document describes the folder organization of the repository and explains why each directory exists.

## Overview

```text
Full Project/
├── README.md                         # Project overview, palettes, page matrix, status
├── .gitignore                        # Git ignore rules for OS, editor, temp, and secret files
├── PROJECT_STRUCTURE.md              # This document
│
├── index.html                        # Pre-existing blank boilerplate (preserved untouched)
├── style/
│   └── style.css                     # Pre-existing empty file (preserved untouched)
├── script/
│   └── script.js                     # Pre-existing empty file (preserved untouched)
│
├── designs/                          # Unmodified Google Stitch screen exports (28 screens / 56 files)
│   ├── desktop/                      # 1280px desktop screens (7 pages × Light + Dark = 14 folders)
│   │   ├── home/
│   │   │   ├── light/                # code.html, screen.png (from home_mono)
│   │   │   └── dark/                 # code.html, screen.png (from home_dark_mode_mono)
│   │   ├── products/
│   │   │   ├── light/                # code.html, screen.png (from shop_all_mono)
│   │   │   └── dark/                 # code.html, screen.png (from shop_all_dark_mode_mono)
│   │   ├── product-details/
│   │   │   ├── light/                # code.html, screen.png (from product_details_mono)
│   │   │   └── dark/                 # code.html, screen.png (from product_details_dark_mode_mono)
│   │   ├── cart/
│   │   │   ├── light/                # code.html, screen.png (from shopping_bag_mono)
│   │   │   └── dark/                 # code.html, screen.png (from shopping_bag_dark_mode_mono)
│   │   ├── checkout/
│   │   │   ├── light/                # code.html, screen.png (from checkout_mono)
│   │   │   └── dark/                 # code.html, screen.png (from checkout_dark_mode_mono)
│   │   ├── order-confirmed/
│   │   │   ├── light/                # code.html, screen.png (from order_confirmed_mono)
│   │   │   └── dark/                 # code.html, screen.png (from order_confirmed_dark_mode_mono)
│   │   └── wishlist/
│   │       ├── light/                # code.html, screen.png (from wishlist_mono)
│   │       └── dark/                 # code.html, screen.png (from wishlist_dark_mode_mono)
│   │
│   ├── tablet/                       # 768px tablet screens (7 pages × Light = 7 folders)
│   │   ├── home/light/               # code.html, screen.png (from home_tablet_mono)
│   │   ├── products/light/           # code.html, screen.png (from shop_all_tablet_mono)
│   │   ├── product-details/light/    # code.html, screen.png (from product_details_tablet_mono)
│   │   ├── cart/light/               # code.html, screen.png (from shopping_bag_tablet_mono)
│   │   ├── checkout/light/           # code.html, screen.png (from checkout_tablet_mono)
│   │   ├── order-confirmed/light/    # code.html, screen.png (from order_confirmed_tablet_mono)
│   │   └── wishlist/light/           # code.html, screen.png (from wishlist_tablet_mono)
│   │
│   └── mobile/                       # 390px mobile screens (7 pages × Light = 7 folders)
│       ├── home/light/               # code.html, screen.png (from home_mobile_mono)
│       ├── products/light/           # code.html, screen.png (from shop_all_mobile_mono)
│       ├── product-details/light/    # code.html, screen.png (from product_details_mobile_mono)
│       ├── cart/light/               # code.html, screen.png (from shopping_bag_mobile_mono)
│       ├── checkout/light/           # code.html, screen.png (from checkout_mobile_mono)
│       ├── order-confirmed/light/    # code.html, screen.png (from order_confirmed_mobile_mono)
│       └── wishlist/light/           # code.html, screen.png (from wishlist_mobile_mono)
│
└── documentation/
    ├── color-palette.md              # MONO Light/Dark tokens + original brief comparison
    ├── pages-inventory.md            # Complete availability matrix & pixel dimensions
    ├── responsive-design.md          # Viewport measurements & layout/grid tokens
    └── stitch-export/                # Unmodified Stitch design system Markdown exports
        ├── mono_design_system.md
        └── mono_dark_design_system.md
```

## File Naming & Organization Decisions

1. **Preserved original Stitch filenames:** Each exported screen directory keeps its original `code.html` and `screen.png` filenames untouched and byte-for-byte identical (verified by SHA-256 hash).
2. **Consistent `light/` and `dark/` subfolders:** All three viewports use `<viewport>/<page>/<theme>/` so future dark-mode exports for tablet and mobile can drop directly into `dark/` alongside `light/` without reorganizing existing files.
3. **No empty folders committed:** Target directories without any exported files were intentionally omitted to avoid empty clutter:
   - `designs/*/authentication/` (Login / Register — NOT AVAILABLE)
   - `designs/*/invoice/` (Invoice — NOT AVAILABLE)
   - `designs/*/admin-dashboard/` (Admin Dashboard — NOT AVAILABLE)
   - `designs/tablet/*/dark/` (Tablet Dark Mode — NOT AVAILABLE)
   - `designs/mobile/*/dark/` (Mobile Dark Mode — NOT AVAILABLE)
   - `assets/images/`, `assets/icons/`, `assets/logos/`, `assets/fonts/` (no standalone files exported by Stitch)
4. **Pre-existing workspace files:** `index.html`, `style/style.css`, and `script/script.js` were already present in the workspace before setup and were left completely untouched. The pre-existing empty `assets/` directory remains locally untouched and is ignored by Git because Git only tracks files.
5. **Size profile:** Total size of `designs/` is ~44.08 MB (44,081,978 bytes) across 56 files. The largest single file is `designs/desktop/home/light/screen.png` (~3.61 MB), well below GitHub's 50 MB file-size warning threshold and 100 MB limit.
