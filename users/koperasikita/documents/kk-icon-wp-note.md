# Koperasi Kita — Icon K (WP Note, FINAL)

Clean paths (2026-11-28): all SVGs were redrawn by hand from the
traced shape — only straight lines (L) and single smooth curves (C),
5 paths, no wavy tracer edges. `kk-icon.svg` is now 614 bytes.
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

## 1. Flat

- `kk-icon.svg` — 512 x 512 (viewBox 0 0 913 913), transparent bg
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

Do NOT use `<img src="kk-icon.svg">` for the Flat header logo:
an `<img>` SVG cannot be recoloured with `currentColor`.
Inline it instead.

```php
<?php
// Theme header logo: inline SVG so CSS color controls the icon.
echo file_get_contents( get_theme_file_path( 'assets/img/kk-icon.svg' ) );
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

## Placeholder (featured image fallback)

3 versions, all 1200 x 675 (16:9), gray background `#E8EDF3`,
K icon 270px tall, centred. Same pattern as the padangkita
placeholder, but with the new K icon in the middle instead of the
generic image icon. Per the 2026-11-26 rule: no rounded corners,
no border, just a gray background + the KK logo in the centre.
Use as the fallback when a post has no featured image
(`FeaturedImage::defaultThumbnailUrl()` in the KK theme).

- Green — `kk-placeholder.svg` / `kk-placeholder-1200x675.png`:
  Flat K in Koperasi green `#0B6B3A`
- Gold-Green — `kk-placeholder-gradient-green-gold.svg` /
  `kk-placeholder-gradient-green-gold-1200x675.png`:
  `#0B6B3A` -> `#2FA36B` -> `#8FAE4B` -> `#E3B850` -> `#F6D365`
- Gold — `kk-placeholder-gradient-gold.svg` /
  `kk-placeholder-gradient-gold-1200x675.png`:
  `#F6D365` -> `#E3B850` -> `#C9962E`

## 4. Gradient Green -> Gold (added 2026-11-28)

- `kk-icon-gradient-green-gold.svg` — 512 x 512, transparent bg
- `kk-icon-gradient-green-gold-512.png` — 512 x 512, transparent bg

Diagonal gradient, Relay-style multi-stop:

`#0B6B3A` -> `#2FA36B` -> `#8FAE4B` -> `#E3B850` -> `#F6D365`

Same gradient rules as the other gradient versions
(`fill="url(#grad)"`, cannot be recoloured with CSS `color`).
