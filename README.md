# assets

Shared asset files (images, documents) for ArrayIterator projects.

## Layout

```
users/<user>/
  images/
    icons/         - logo / icon sets (SVG + PNG)
    placeholders/  - featured-image fallback placeholders
    banners/       - horizontal logo lockups (SVG + PNG)
    alternate/     - alternate leaf-K logo + placeholder (SVG + PNG)
  documents/       - notes and docs for the assets
```

## Koperasi Kita icon

`users/koperasikita/images/icons/` holds the K icon set (flat,
gradient gold, gradient grayscale, gradient green-gold), each in
SVG + PNG 512.
See `users/koperasikita/documents/kk-icon-wp-note.md` for the
WordPress usage notes.

## Koperasi Kita banner

`users/koperasikita/images/banners/` holds the horizontal logo
lockup (gradient green-gold K + "Koperasi Kita" / "Suara Ekonomi
Kerakyatan"), 512x125, transparent, each in SVG + PNG:

- `kk-banner` — standard, black text, for light backgrounds
- `kk-banner-dark` — dark artwork, black text, for light backgrounds
- `kk-banner-light` — light artwork, white text, for dark backgrounds
- `kk-banner-white` — all-white mono, for colored/dark-green surfaces

Naming rule: dark = black text, light = white text. Note the theme's
"Dark Logo" slot is the logo shown *in* dark mode, so it takes the
light (white text) file; the Custom Logo slot takes the dark file.

## Koperasi Kita alternate logo

`users/koperasikita/images/alternate/` holds the theme's original
leaf-K logo (`assets/img/logo-k.svg`): `alternate-icon` (SVG + PNG
512x598, tight-cropped) and `alternate-placeholder` (SVG + PNG
1200x675, gray background, logo centred). This is the wavy traced
original, not the cleaned kk icon set.
