# ADR-0002: Inline SVG sprite for pieces

**Status:** Accepted
**Date:** 2026-12-17

## Context

Pieces need to be:
- Visually consistent across all browsers/OSes (Unicode chess glyphs are
  font-dependent and inconsistent).
- Styleable (recolor, animate, drop-shadow) without extra image files.
- Accessible (each piece needs an `aria-label`).
- Zero extra network requests (single-file project).

Alternatives considered:

- Unicode symbols (♜♞♝♛♚♟) — font-dependent, no per-stroke styling,
  inconsistent cross-platform.
- PNG images — raster, extra requests, can't recolor or animate.
- External SVG files — extra requests, or need a sprite loader.
- Inline `<svg><symbol>` sprite — one file, no requests, fully styleable,
  accessible via `aria-label` on the parent square.

## Decision

Inline all 12 piece definitions (6 types × 2 colors) as `<symbol>` elements
inside a hidden `<svg>` at the top of `index.html`. Reference them via
`<use href="#wP">` etc.

## Consequences

- **Positive:** Zero network requests; works offline; CSS `filter` and
  `transform` work on pieces; trivially animatable in V4.
- **Negative:** The HTML file is larger (~8 KB of SVG). Acceptable for a
  single-file project; if the project grows, extract to `pieces.svg` and
  reference via `<use href="pieces.svg#wP">`. 
