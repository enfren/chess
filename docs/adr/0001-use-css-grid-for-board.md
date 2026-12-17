# ADR-0001: Use CSS Grid for board layout

**Status:** Accepted
**Date:** 2026-12-17

## Context

The board needs an 8×8 grid with coordinate labels (files a–h, ranks 1–8).
Alternatives considered:

- `<table>` — semantic for grid data, but requires extra wrapper `<div>`s
  to position labels outside the table, and `border-collapse` fights with
  selection outlines.
- CSS Grid — no wrappers needed, `outline` on a cell gives a clean selection
  highlight, and `grid-template-columns: repeat(8, 1fr)` makes the layout
  trivially responsive.

## Decision

Use CSS Grid with `grid-template-columns: repeat(8, 1fr)` for the board and
separate grid containers for file/rank labels.

## Consequences

- **Positive:** No table semantics to fight; labels are trivially positioned;
  `outline` on a cell gives a clean selection highlight without border hacks.
- **Negative:** Less "semantic" than a table, but we compensate with
  `role="grid"` and `role="gridcell"` ARIA attributes. 
