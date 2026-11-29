# Koperasi Kita — Icon K (WP Note, FINAL)

Clean paths (2026-11-28): all SVGs were redrawn by hand from the
traced shape — only straight lines (L) and single smooth curves (C),
5 paths, no wavy tracer edges. `kk-icon-white.svg` is now 589 bytes.
Shape fidelity vs the original: 96.3% mask overlap (IoU).
Tangent-smooth joints (2026-11-28): every line-to-curve joint is
tangent-continuous (0 degrees kink, verified by measurement) — the
curve flows out of the straight edge with no node corner. The flat
cut ends (top / bottom) and the pointed leaf tips stay sharp, as in
the original design.

CANONICAL VERSION (2026-11-28): all SVG + PNG files now use the
tangent-smooth clean paths above. All previous versions (the wavy
vtracer trace and the kinked first cleanup) are IGNORED — do not use
them. Verified 2026-11-28: every shipped SVG contains exactly the
5 clean paths (no old control points), and every shipped PNG is
byte-identical to a fresh render of its SVG.

Icon K only, taken from the official koperasikita.com logo image.
No text, no "koperasikita.com", no tagline.

Final set — 3 versions, each in SVG + PNG 512:

## 1. Flat (White)

- `kk-icon-white.svg` — viewBox 0 0 913 913, transparent bg
- `kk-icon-512-transparent.png` — 512 x 512, white K, transparent bg
- `kk-icon-512.png` — 512 x 512, dark-green background

SVG: `fill="currentColor"`, `color="#ffffff"` on the `<svg>` tag.
Default colour is white. Change it with CSS `color`, not `fill`:

```css
/* White on a dark header (default) */
.site-logo { color: #fff; }

/* Green on a light background */
.site-logo--green { color: #0b6b3a; }
```

## 2. Gradient Gold (yellow)

- `kk-icon-gradient-gold.svg` — 512 x 512, transparent bg
- `kk-icon-gradient-gold-512.png` — 512 x 512, transparent bg

Diagonal gradient, same as the previous logo pick:

`#F6D365` -> `#E3B850` -> `#C9962E`

## 3. Gradient Grayscale

- `kk-icon-gradient-grayscale.svg` — 512 x 512, transparent bg
- `kk-icon-gradient-grayscale-512.png` — 512 x 512, transparent bg

Diagonal gradient, dark to light:

`#111111` -> `#3F3F3F` -> `#757575` -> `#A8A8A8` -> `#D9D9D9`

## Gradient versions — read this first

Gradient SVGs use `fill="url(#grad)"`, NOT `currentColor`.
They cannot be recoloured with CSS `color` — use them as-is
(`<img>` is fine here). Use the Flat SVG when the colour needs
to change.

## WP usage

### Header logo — inline the SVG (so currentColor works for Flat)

Do NOT use `<img src="kk-icon-white.svg">` for the Flat header logo:
an `<img>` SVG cannot be recoloured with `currentColor`.
Inline it instead.

```php
<?php
// Theme header logo: inline SVG so CSS color controls the icon.
echo file_get_contents( get_theme_file_path( 'assets/img/kk-icon-white.svg' ) );
?>
```

Put the SVG files in `assets/img/` of the theme.
For the gradient versions, `<img>` is fine.

### Site Icon / favicon — use the PNG with dark-green background

WP Customizer > Site Identity > Site Icon needs 512 x 512.
Use `kk-icon-512.png` (dark-green background), NOT the transparent one:
a white K on a transparent background is invisible in a browser tab.

### PNG fallback (transparent)

```html
<img src="<?php echo esc_url( get_theme_file_uri( 'assets/img/kk-icon-512-transparent.png' ) ); ?>"
     width="512" height="512" alt="Koperasi Kita">
```

Only on dark / green backgrounds — the K itself is white.

## SVG upload in WP

WordPress Media Library blocks SVG uploads by default.
Do not upload SVGs through the Media Library — put them in the
theme folder (`assets/img/`), or use the Safe SVG plugin if they
must go through the Media Library.

## Colours

- Koperasi green: `#0B6B3A`
- Icon background (dark green, sampled from the original): `#17322B`
- Icon: `#FFFFFF` (Flat default, via `currentColor`)
- Gold: `#F6D365` / `#E3B850` / `#C9962E`

## Warning

On a light background the Flat SVG / transparent PNG is invisible
unless `color` is set first (e.g. `#0B6B3A`). Always set the colour
before using it on white.

## Banner logo (horizontal lockup)
- Files: `kk-banner.svg` + `kk-banner-512.png`, 512x125, transparent, full mepet (content touches all canvas edges).
- Icon: green-gold gradient K. Title "Koperasi Kita": Georgia Bold 20px #1B1B1B. Tagline "Suara Ekonomi Kerakyatan": system sans 13px #5B6470. Text is converted to paths in the SVG, so it renders identically anywhere.
- Note: title/tagline are dark, so the banner needs a light background to stay readable.
- NOT used in the site header — the header uses the original HTML (56x56 icon + text spans). The banner is a standalone asset.

## Banner variants (2026-11-28, naming fixed 17:04)
- `kk-banner-dark.svg` + `kk-banner-dark-512.png` — DARK artwork: gradient green-gold K, title black #1B1B1B, tagline gray #5B6470. For light backgrounds. 512x125, transparent, full mepet. (Same artwork as the standard `kk-banner.svg`.)
- `kk-banner-light.svg` + `kk-banner-light-512.png` — LIGHT artwork: gradient green-gold K, title white #FFFFFF, tagline light gray #C9CFD6. For dark backgrounds. 512x125, transparent, full mepet.
- `kk-banner-white.svg` + `kk-banner-white-512.png` — all-white mono version (white K + white title/tagline), for colored/dark-green surfaces. 512x125, transparent, full mepet.
- Naming rule (user): dark = black text, light = white text.

## Banner dark & light in the theme (native, no code needed)
- The theme already has light + dark logo slots (Logo.php): it renders both and swaps them with `html[data-color-scheme="dark"]` — so the header toggle is followed, not just the OS setting.
- WARNING — the theme's slot names use the opposite convention from the file names: the theme's "Dark Logo" slot is the logo shown IN dark mode, so it needs WHITE text = upload `kk-banner-light.svg` there. The Custom Logo (light mode) slot needs BLACK text = upload `kk-banner-dark.svg` (or the standard `kk-banner.svg`).
- Turn OFF "Show Title Text" (and slogan) — the banner already contains the title + tagline as paths, otherwise the text renders twice.
- Mobile needs no separate upload: mobile logo falls back to the desktop logo automatically.
- Do NOT use a single prefers-color-scheme SVG for the header: it only follows the OS setting and ignores the theme's manual dark-mode toggle. The two-file route is the correct one here.
- `kk-banner-white.svg` (all-white mono) is for colored/dark-green surfaces, not for the theme's light/dark slots.

## Alternate logo (leaf K, from the theme)
- Source: the theme's `assets/img/logo-k.svg` (header/drawer/setup fallback mark) — the original leaf-K artwork: green leaf stem + two gold leaves. This is the wavy traced original, NOT the cleaned tangent-smooth kk icon set.
- `images/alternate/alternate-icon.svg` + `alternate-icon-512.png` — tight-cropped to the artwork (viewBox 282 204 1037 1211); PNG is 512x598 (the artwork is portrait, not square).
- `images/alternate/alternate-placeholder.svg` + `alternate-placeholder-1200x675.png` — gray #E8EDF3 background, leaf logo 270px tall centred, 16:9, same pattern as the kk placeholders.

## Placeholders (2026-11-28, bg now currentColor)
- All placeholder SVGs (kk green / green-gold / gold + alternate leaf): background rect is `fill="currentColor"` with default `color="#E8EDF3"` on the root `<svg>` — recolor the background via CSS `color` (e.g. dark mode), the logo itself is untouched. Default render is identical to before (PNGs byte-identical).
- Display at the SVG's own size: intrinsic 1200x675 (16:9), `width: 100%; height: auto`. Never force a height that breaks the 16:9 aspect — the gray background only covers the 16:9 canvas, anything outside it shows transparent.
