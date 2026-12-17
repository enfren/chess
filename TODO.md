# Session Plan

## V2 — Monday
- [ ] Replace STARTING with mutable `board` array
- [ ] Write `getLegalMoves(row, col)` for: pawn, knight, bishop, rook, queen, king
- [ ] Highlight valid targets (dot) on selection
- [ ] Enforce turn: only select pieces matching `currentTurn`
- [ ] Execute move: update `board`, re-render, switch turn
- [ ] New ADR: move representation (from/to vs. algebraic)

## V3 — Tuesday
- [ ] `isInCheck(color)` — sliding ray + knight offsets
- [ ] Filter moves: exclude any that leave own king in check
- [ ] Checkmate / stalemate detection
- [ ] Castling (king + rook haven't moved, squares empty, not through check)
- [ ] En passant (track lastMove)
- [ ] Promotion (UI: choose Q/R/B/N)
- [ ] New ADRs as needed

## V4 — Wednesday
- [ ] CSS transition on piece transform (slide animation)
- [ ] Move history panel (algebraic notation)
- [ ] Undo (stack of previous `board` states)
- [ ] PGN export (download .pgn)
- [ ] Responsive: board scales to viewport, labels reposition
- [ ] Screenshot → README 

