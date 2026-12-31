# AGENTS.md

## What this repo is
A single-file browser game: `index.html` (~1100 lines) is the **entire project** — HTML, CSS, and the game in one `<script>` block. Pure HTML5 Canvas + vanilla JavaScript, **zero dependencies, no build, no tests, no package manager**. README's "~700 lines" is stale.

## How to run / verify
- Open `index.html` directly in a browser. There is no dev server, bundler, or `npm` step.
- Deployed automatically via **GitHub Pages from the `main` branch** — pushing to `main` redeploys (see git history: "redeploy after enabling pages"). No separate deploy command.
- Live URL: **https://enricjake.github.io/1942/**
- No automated tests exist. Manual play in a browser is the only verification.

## Game architecture (non-obvious)
- **Single global game loop** `gameLoop()` using a fixed-timestep accumulator at 60 FPS (TIMESTEP = 1000/60). `update()` only runs when `state === 'playing'`; `draw()` always runs. Outside `playing`/`paused`, steps call `tickBackground()` so the title/game-over ocean still scrolls.
- **State machine** (`state`): `'title'` → `'playing'` → `'paused'` / `'gameover'`. Transitions go through `startGame()` / `continueGame()` / `pauseGame()` / `resumeGame()` (also wired to the touch/overlay buttons).
- **Web Audio** is created lazily in `initAudio()` on the first Space press / button tap to satisfy browser autoplay-gesture rules, and resumed if suspended. Do not assume audio works before a gesture.
- **High score** persists in `localStorage` under key `1942hi`; run saves under `1942save`. Always go through the `storageGet/storageSet/storageRemove` wrappers — raw `localStorage` throws in private mode.
- Enemies/waves/bullets are plain object arrays (`enemies`, `bullets`, `powerUps`, `explosions`); 10 wave formations cycle in `spawnWave()`.

## Known gotchas
- **Loop timing:** `gameLoop` clamps each frame delta to 250 ms, drops the accumulator while `paused`, and caps catch-up at 5 steps/frame (dropping any backlog). Do not remove these — an unbounded accumulator fast-forwards thousands of steps after a hidden tab. Background motion (waves/clouds/islands) ticks in `tickBackground()` on the fixed step, never inside `draw()` (draw runs at display rate).
- Animation timing in draw uses `performance.now()`, frozen at `pauseTime` while paused.
- Run saves (`1942save`) are written on pause and each wave spawn, cleared on game-over; `loadSave()` validates/clamps every field — keep that, localStorage is user-tamperable.

## Open work
`TASKS.md` items (pause fix, touch controls, ARIA/a11y, save/load) were all completed 2026-12-31. Confirm an item is still open before assuming it's done.
