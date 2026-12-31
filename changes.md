# Changes

## Full repo rework (2026-12-31)

Audit (leader + delegated QA pass) and rework of `index.html`, staying single-file / zero-dependency:

- **Game loop:** frame delta clamped to 250 ms, accumulator dropped while paused and after 5 catch-up steps per frame — a hidden tab or long pause no longer replays thousands of steps. Auto-pause on `visibilitychange`.
- **Background motion** (waves/clouds/islands) moved out of `draw()` into fixed-step `tickBackground()`; it advanced per rendered frame before, so scroll speed doubled at 120 Hz. Ocean gradient cached instead of rebuilt per frame.
- **Dead code removed:** `addFlightPath`, `drawMiniPlane`, unused `phase` locals.
- **Storage:** `localStorage` wrapped in try/catch (private mode / corrupt values no longer blank the page or kill the high score).
- **Audio:** `AudioContext.resume()` when suspended (iOS Safari), instead of creating once and staying silent.
- **Overlays** built with DOM nodes/`textContent`, not `innerHTML`.
- **Input:** one merged keydown handler, arrow-key `preventDefault`, keys cleared on window blur, Space key-repeat no longer auto-restarts from game-over, `playerHit` resets roll timers.
- **Responsiveness:** canvas scales to viewport (`min(100vw, 100dvh × 2/3)`, aspect-ratio 2/3) with devicePixelRatio backing store (capped 2×).
- **Touch controls:** drag to move, FIRE/ROLL/PAUSE buttons on coarse pointers.
- **Accessibility:** canvas `role`/`aria-label`/`aria-describedby`, overlay `role="dialog"` + `aria-live`, real focusable buttons, `prefers-reduced-motion` for the blink animation.
- **Save/load:** run snapshot saved on pause and each wave spawn, cleared on game-over; Continue via button or `C` on the title screen (values validated/clamped on load).
- Docs corrected in README.md (mobile claim, Ace HP, line count) and TASKS.md (all items done).

## Documentation Update (2026-07-13)

### Update
- Corrected GitHub Pages URL from dork.github.io/1942 to enricjake.github.io/1942 in README.md and AGENTS.md

## Pause Bug Fix (2026-07-13)

### Problem
The game had a critical pause bug where the game loop continued accumulating time in the `accumulator` while paused. When unpausing, all the accumulated time would be processed instantly, causing a "time jump" that made the game fast-forward through all the missed frames.

### Root Cause
- The `gameLoop()` function always added `timestamp - lastTime` to `accumulator`, even when `state === 'paused'`
- The `update()` function only ran when `state === 'playing'`, so the accumulator kept growing
- On resume, the `while (accumulator >= TIMESTEP)` loop would process all accumulated frames at once
- Additionally, background animations (waves, clouds, islands, propellers) used `Date.now()` directly, so they continued animating while paused

### Solution
1. **Added pause tracking**: Introduced `pauseTime` variable to track when pause was initiated
2. **Fixed game loop timing**: On pause resume, reset `lastTime` to current time and `accumulator` to 0 to prevent time jumps
3. **Fixed animation timing**: Modified `draw()` function to use paused time when state is paused, stopping all visual animations
4. **Added state checks**: Modified background drawing functions (`drawOcean`, `drawClouds`, `drawIslands`) to skip position updates when paused
5. **Updated drawing functions**: Modified drawing functions to accept time parameter instead of calling `Date.now()` directly:
   - `drawPlayerPlane()` - now takes `t` parameter for invincibility flashing and propeller animation
   - `drawZero()` - now takes `t` parameter for propeller animation
   - `drawPowerUpItem()` - now takes `t` parameter for bobbing and glow animation

### Files Modified
- `index.html`: 
  - Added `pauseTime` variable (line 838)
  - Modified pause/resume key handler to reset timing (lines 1096-1108)
  - Modified `draw()` to use paused time (line 1026)
  - Modified `drawOcean()`, `drawClouds()`, `drawIslands()` to skip updates when paused
  - Updated drawing functions to use time parameter

### Testing
- Game now properly pauses all gameplay and visual animations when P is pressed
- No time jump occurs when resuming from pause
- Background elements (waves, clouds, islands) freeze in place during pause
- Player and enemy propellers stop spinning during pause
- Power-up bobbing and glow effects freeze during pause

### Impact
- Critical bug fix that makes the pause function work as intended
- Improves gameplay experience by allowing proper pauses without time jumps
- No performance impact - minimal overhead from state checks