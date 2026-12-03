# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A single-file Tic Tac Toe GUI game written in [Red](https://www.red-lang.org/) (`tictactoe.red`), with a computer player using minimax and alpha/beta pruning. `_config.yml` only sets the GitHub Pages theme for the README.

## Running

```
red tictactoe.red               # interpret (opens the GUI window) — preferred
GLIBC_TUNABLES=glibc.rtld.execstack=2 red-toolchain -c tictactoe.red  # compile to ./tictactoe (dev mode, produces libRedRT* artifacts — all gitignored)
GLIBC_TUNABLES=glibc.rtld.execstack=2 red-toolchain -r tictactoe.red  # release compile: standalone ./tictactoe
```

- The `GLIBC_TUNABLES` prefix is required for compiling: glibc 2.41+ refuses to load the toolchain's compression helper (`~/.red/crush-*.so`) because it requests an executable stack. The toolchain only works from a real terminal; run from Claude Code's shell it fails with "Invalid compressed data", so ask the user to run compiles.
- Targets Red 0.6.6 only; 0.6.3 compatibility is no longer a concern.
- On this machine `red` is the GTK View console and is the preferred way to run the game. It prints nothing to stdout, so for scripted or diagnostic runs use `red-cli` (the terminal console, which also includes View).
- Two 0.6.6 behaviours the code depends on working around: integer `/` returns a float (hence `to-integer` in `update-board`), and `view` on an already-open window blocks in a new event loop (hence `show` + `do-events/no-wait` in `computer-turn`).
- When scripting a run, stdout is lost if the process is killed while a window is open — log to a file with `write/append` instead. Button clicks can be simulated with `do-actor square5 none 'click`.
- There are no tests, linter, or build system. The program is GUI-only (`Needs: View`), so verification means launching it and playing.

## External dependency

`tictactoe.red` does `#include %/usr/local/lib/red/window.red` — an absolute path to a file **outside this repo** (a separate personal library repo at `/usr/local/lib/red/`). It provides:

- `window.offset` — global remembering where the window was last positioned
- `window.update face` — records the current window offset (called before `unview` on "Again?")

The script will not load without that file. Changes to window-positioning behavior belong in that library, not here.

## Architecture

The file has three layers, top to bottom:

1. **Board model** — `board` is a 3x3 block of strings (`""`, `"X"`, `"O"`). Squares are also addressed by number 1–9 (row-major); `get-square-num` and `update-board` convert between the two. `winner?` returns a block of winning square numbers (possibly two lines concatenated) or `none`.

2. **AI** — `minimax` → `_minimax` ↔ `evaluate` are mutually recursive. `_minimax` returns `[best-move best-score]`; `evaluate` scores a board after a move and recurses for the opponent. Scores are ±1, doubled when `depth < 3` so the AI prefers quick wins and avoids quick losses. `INF`/`NINF` (±10) only need to exceed that range. Each trial move works on a `copy/deep` of the board.

3. **GUI** — `init-ttt` builds a VID layout block programmatically: nine buttons are bound to generated words `square1`…`square9`, with the square number stored in each face's `extra`. Other code looks squares up by constructing the word (`get to-word rejoin ["square" form n]`), so the naming scheme is load-bearing.

### State and control flow

- Game state lives in the globals `board`, `player`, and `count` (moves played). Functions are defined with `function` (locals by default), so those that mutate game state declare `/extern board player count`.
- GUI faces double as state flags:
  - `again/enabled?` — true means the game is over; `play-square` ignores clicks while it is set.
  - `computer-move/extra` — true means the computer is auto-playing both sides; clicking any square sets it back to false.
- The outer `forever` loop at the bottom of the file is the game loop: each iteration resets state, rebuilds the layout, and blocks in `view`. "Again?" calls `unview` to fall through to the next iteration; "Quit" calls `quit`.
- `computer-turn` runs its own `forever` loop with nested `view ttt` calls and `wait DELAY` to animate computer-vs-computer play until a human click or game end breaks it.
