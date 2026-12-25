# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Classic Tetris in vanilla JavaScript, HTML5 Canvas and CSS. It has no dependencies, `package.json`, build step, linter or tests; keep it dependency-free unless asked otherwise.

The README and most player-facing text (overlay, control descriptions) are in Spanish; panel labels (SCORE, LINES, NEXT...) and code identifiers/comments are in English.

## Running

```bash
open index.html                # directly in the browser (macOS)
python3 -m http.server 8000    # or serve at http://localhost:8000
```

Changes are verified by playing in the browser.

## Architecture

All game logic is in `game.js`, a classic (non-module) script loaded at the end of `<body>`. It looks up DOM elements by ID at load time, so renaming an ID in `index.html` breaks it.

- **State** is a set of module-level `let` variables (`board`, `current`, `next`, `score`, `paused`, `gameOver`, ...), all reset in `init()`, which is also the restart handler. New state must be reset there too.
- **Cell values are color indices.** `0` is empty; 1-7 is the piece type, which indexes both `PIECES` and `COLORS`. The numbers inside each `PIECES` matrix must match its index. `randomPiece()` hardcodes 7 types, so adding a piece means updating all three.
- **Piece lifecycle:** gravity (`loop`), `softDrop` and `hardDrop` all end in `lockPiece()`, which runs `merge` → `clearLines` → `spawn`. `spawn` calls `endGame()` if the new piece already collides.
- **Movement** always goes through `collide(shape, x, y)` before mutating `current`. Rotation is a matrix turn plus horizontal kicks only (±1, ±2), not SRS.
- **Loop control:** `loop` redraws every frame and reschedules itself through `animId`; pause and game over stop it with `cancelAnimationFrame`. They share a single `#overlay` element. Input handlers only mutate state; the next frame renders it.
- **HUD** is DOM text, not canvas: call `updateHUD()` after changing score, lines or level. The next-piece preview is redrawn only by `spawn`.

## Keep in sync

- `COLS`, `ROWS` or `BLOCK` with the `width`/`height` of `<canvas id="board">` in `index.html`.
- The initial `dropInterval` in `init()` with the level speed formula in `clearLines()`.
- Key bindings with the controls list in `index.html` and the README table.
