# ADR-0003: State in JS, not DOM

**Status:** Accepted
**Date:** 2026-12-17

## Context

The board's state (which piece is on which square, whose turn it is,
selected square) must live somewhere. Two options:

1. **Read state from the DOM** — query `document.querySelectorAll` to
   figure out what's where. The DOM *is* the model.
2. **Keep state in JS variables** — a 2D array (or object) is the source
   of truth; the DOM is a *view* that gets re-rendered when state changes.

## Decision

Maintain a `board` 2D array (8×8) in JS as the single source of truth.
The DOM is rebuilt or patched to reflect state. The `STARTING` constant
initializes it; V2 will mutate it on each legal move.

## Consequences

- **Positive:** Logic is testable without a browser; undo/redo (V4) is
  trivially "restore the array"; move validation (V2/V3) operates on data,
  not DOM queries; rendering is a pure function of state.
- **Negative:** Slight duplication — the DOM and the array must stay in
  sync. Mitigated by a single `render()` function called after every
  state mutation. 
