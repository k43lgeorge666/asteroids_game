# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Asteroids arcade clone in plain HTML5 Canvas and ES6+ JavaScript. No frameworks, dependencies, bundler or `package.json`; keep it that way unless asked. There is no build, lint or test setup.

## Running

Open `index.html` directly in a browser, or serve it at `http://localhost:3000`:

```bash
npx serve .
```

## Architecture

All game logic is in `game.js`, loaded as a classic script (not an ES module, so opening it via `file://` works).

- **Loop:** `loop()` computes `dt` in seconds (capped at 0.05), then calls `update(dt)` and `draw()`. Speeds are in px/s and timers in seconds, so scale by `dt`. Exception: the ship's `DRAG` is applied per frame, which makes its handling depend on the refresh rate.
- **State:** module-level `let` variables (`ship`, `bullets`, `asteroids`, `particles`, `powerUps`, `tripleShotTimer`, `killsUntilPowerUp`, `score`, `lives`, `level`, `state`), set up by `initGame()`. `state` is `'playing' | 'dead' | 'gameover'`; `update()` returns early for the last two, so anything that must keep moving in those states has to be updated in each branch.
- **Entities:** `Ship`, `Bullet`, `Asteroid`, `Particle` and `PowerUp` share an informal interface: `update(dt)`, `draw()` and a `dead` flag. Entities are removed by marking `dead` and filtering the array in `update()`. A new entity type needs its array initialised in `initGame()`, handled in `nextLevel()`, and wired into both `update()` and `draw()`.
- **Asteroid sizes:** `size` (3 large, 2 medium, 1 small) indexes the `RADII`, `SPEEDS` and `POINTS` tables; index 0 is unused.
- **Toroidal space:** positions go through `wrap()` (particles don't), but `dist()` is plain Euclidean, so collisions are not detected across screen edges.
- **Input:** `keys[code]` is for held keys; `pressed(code)` is for single presses and consumes the press when read, so call it only once per press.
- **Canvas size:** 800×600 is defined both in `index.html` and as `W`/`H` in `game.js`; change them together.

## Conventions

- Code comments and on-screen text are mostly in Spanish; identifiers are in English.
- The only power-up is the triple shot (once per game). The README also mentions a "estrella fugaz" (shooting star) asteroid, which is not implemented.
