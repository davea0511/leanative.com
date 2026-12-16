# Leanative Brand Kit

Production-ready brand assets, design tokens, favicons, and guidelines for **Leanative** (*Zero Waste. Starting from Ground Zero.*).

## Package Structure

```text
Leanative-Brand-Kit/
├── BRAND_GUIDELINES.md                  # Brand positioning, color meanings, typography & usage rules
├── README.md                            # Package overview and integration guide
├── logos/
│   ├── light/
│   │   ├── leanative-lockup-light.png               # Full horizontal lockup on crisp white
│   │   ├── leanative-lockup-light-transparent.png   # Full horizontal lockup (transparent PNG)
│   │   └── leanative-icon-light-transparent.png     # Standalone infinity icon (transparent PNG)
│   └── dark/
│       ├── leanative-lockup-dark.png                # Full horizontal lockup on #1B2A4A navy
│       ├── leanative-lockup-dark-transparent.png    # Full horizontal lockup for dark UI (transparent PNG)
│       └── leanative-icon-dark-transparent.png      # Standalone dark-mode infinity icon (transparent PNG)
├── tokens/
│   ├── brand-tokens.css                 # CSS variables for light & dark themes + Google Fonts
│   └── brand-tokens.json                # JSON design tokens for Tailwind / Next.js / React pipelines
└── web/
    └── favicons/
        ├── favicon.ico                  # Multi-size ICO (16x16, 32x32, 48x48)
        ├── favicon-16x16.png
        ├── favicon-32x32.png
        ├── apple-touch-icon-180x180.png
        ├── icon-512x512.png
        └── site.webmanifest
```

## Quick Start for Website Build

1. Import `tokens/brand-tokens.css` into your root stylesheet (or consume `tokens/brand-tokens.json` in your theme config).
2. Copy the contents of `web/favicons/` into your web app's `public/` directory.
3. Use `logos/light/leanative-lockup-light-transparent.png` for light navigation headers and `logos/dark/leanative-lockup-dark-transparent.png` for dark footers or dark-mode sections.
