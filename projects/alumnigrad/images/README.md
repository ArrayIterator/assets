# PHILOSOPHY

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="alumnigrad-full-light.svg">
  <img alt="AlumniGrad" src="alumnigrad-full-dark.svg">
</picture>

## The Meaning Behind the Logo

AlumniGrad is built on one simple idea: **graduation is not the end, but the beginning of a network that keeps growing.** Every element of the logo is designed to express that idea.

### The Owl: Wisdom

The owl is a classic symbol of knowledge and wisdom. It represents alumni: people who have completed their education and now carry their knowledge and experience into the real world.

### The Graduation Cap: A Starting Point

The graduation cap marks the moment someone officially becomes an alumnus. It is placed deliberately at the **top** of the icon. Graduation is an achievement, but it is also where the next journey begins.

### The Crossed Brows: Endless Connection

The left and right brow strokes cross at the center and form a curve resembling the **infinity symbol (∞)** that wraps around both eyes. The bond between alumni does not end on graduation day. It continues, stays connected, and has no expiry date.

### The Open Eyes: Vision for the Future

Round, wide-open eyes with a glint of light in each pupil represent curiosity and a gaze that is always fixed on the future. Both highlights face the same direction, a sign of a **shared vision**.

### The Shield-Shaped Face: A Home That Protects

The face narrows toward the bottom, resembling both a shield and a heart. AlumniGrad aims to be a **home** for its alumni: a safe place to return to, to share, and to look out for one another.

### The Beak: Something of Value

The beak is shaped like a diamond, like a gemstone, with one half filled in. The light half and the dark half reflect balance: what has already been achieved, and what is still to be pursued.

### The "A" and Its Swoosh: Moving Forward

The **A** in the wordmark carries a swoosh that sweeps up toward the upper right, passing **in front of** the right leg of the letter. Thin gaps above and below the swoosh make it appear to cut through the letter. Alumni are not confined by where they came from. They move forward and upward, while still standing on the same foundation.

### "Connecting Alumni"

The tagline states AlumniGrad's mission: **to connect**. Not just to record who has graduated, but to connect people, opportunities, and stories.

---

## The Golden Ratio (φ)

The golden ratio is a special proportion:

```
φ = (1 + √5) / 2 ≈ 1.618
```

It appears throughout nature, from the arrangement of sunflower seeds to the spiral of a nautilus shell and the proportions of leaves. Because of this, proportions that follow φ tend to feel **balanced and natural** to the human eye.

### In the Icon

The inner details of the icon (the eyes and the beak) are measured directly with φ:

| Element | Formula | Value (SVG units) |
|---|---|---|
| Eye white radius | reference | 21.95 |
| Pupil radius | eye radius ÷ φ | 13.57 |
| Highlight radius | pupil radius ÷ φ² | 5.18 |
| Distance from pupil center to highlight center | pupil radius ÷ φ | 8.38 |
| Beak triangle height | beak cavity height ÷ φ | 19.68 |

The design uses one unique property of φ:

```
1/φ + 1/φ² = 1
```

This means the highlight's distance from the pupil center (R/φ) plus the highlight's radius (R/φ²) is **exactly** equal to the pupil radius (R). As a result, the highlight touches the edge of the pupil precisely. Its position is not arbitrary. It is determined by the mathematics of φ.

### In the Banner

In the banner version (icon + wordmark), the height of the *ALUMNIGRAD + CONNECTING ALUMNI* text block is set as:

```
text height = icon height ÷ φ  (≈ 0.618 × icon height)
```

This makes the icon the primary element while keeping the wordmark easy to read. Icon and text relate as primary to supporting, in balance.

### An Honest Note

The outer silhouette of the icon (the cap, the brows, and the shape of the face) is **not** derived from φ. It is designed around **symmetry** and visual balance. The golden ratio is applied to the details the eye notices most, the eyes and the beak, and to the proportion between the icon and the wordmark.

---

## Color

The icon uses a **smooth, flat gradient**: three color stops running diagonally from the top-left to the bottom-right, with no shadows, glows, or 3D effects. One gradient works on both light and dark backgrounds, so the logo no longer needs to switch colors per theme.

### Palettes

| Name | Stops | File |
|---|---|---|
| Aurora | `#22D3EE` → `#6366F1` → `#A855F7` | [`alumnigrad-icon-aurora.svg`](color/alumnigrad-icon-aurora.svg) |
| Sunset | `#FB923C` → `#F43F5E` → `#C026D3` | [`alumnigrad-icon-sunset.svg`](color/alumnigrad-icon-sunset.svg) |
| Lagoon | `#34D399` → `#06B6D4` → `#3B82F6` | [`alumnigrad-icon-lagoon.svg`](color/alumnigrad-icon-lagoon.svg) |
| Ember | `#F59E0B` → `#EF4444` → `#DB2777` | [`alumnigrad-icon-ember.svg`](color/alumnigrad-icon-ember.svg) |

<p>
  <img src="color/alumnigrad-icon-aurora.svg" alt="Aurora" width="96">
  <img src="color/alumnigrad-icon-sunset.svg" alt="Sunset" width="96">
  <img src="color/alumnigrad-icon-lagoon.svg" alt="Lagoon" width="96">
  <img src="color/alumnigrad-icon-ember.svg" alt="Ember" width="96">
</p>

### Why It Works in Light and Dark Mode

- **No extreme ends.** Very light colors disappear on white, and very dark colors disappear on near-black. Every stop is kept at a mid-level brightness with high saturation, so contrast holds on both sides.
- **Neighboring hues.** Stops sit close together on the color wheel, so the transition stays clean and never turns muddy.
- **The eyes and beak are cut-outs.** They are true holes in the shape (`evenodd`), so the page background shows through and stays readable in any theme.

### Naming Convention

```
alumnigrad-icon-[gradient-name-lowercase].svg
```

Examples: `alumnigrad-icon-aurora.svg`, `alumnigrad-icon-sunset.svg`.
