# Chess — Vanilla JS

A professional-grade chess game built with **zero dependencies** (HTML5 + CSS3 + vanilla JS).

## Live Demo

[▶ Play it here](https://enfren.github.io/chess/)

![Chess board screenshot](docs/screenshots/chess-v1.png)

## Roadmap

| Version | Scope | Status |
|---------|-------|--------|
| **V1** | Static board, SVG pieces, click-to-select | ✅ Done |
| **V2** | Legal move generation, valid-target highlighting, turn enforcement | 🔜 Next |
| **V3** | Full rules: check, checkmate, stalemate, castling, en passant, promotion | 📋 Planned |
| **V4** | Animations, move history, PGN export, undo, responsive polish | 📋 Planned |

## Running

Open `index.html` in any modern browser. No server needed.
 
```
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows 
```

## Architecture Decisions

See [docs/adr/](docs/adr/) for the full decision log.

## Piece SVG Attribution

Piece artwork: **Cburnett** (Colin M.L. Burnett), [Wikimedia Commons](https://commons.wikimedia.org/wiki/Category:SVG_chess_pieces), licensed **GPLv2+ / GFDL**.
