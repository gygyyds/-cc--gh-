# Task 7 Report: Polish — Tower Sell, Kill Particles, Range Display

## Changes Made

### File Modified: `index.html`

### 1. Tower Click to Sell (Step 1)
- Restructured `canvas.addEventListener('click', ...)` to compute `gx`/`gy` before the `!selectedTower` early return
- Added tower click handler BEFORE the placement logic: when `!selectedTower`, finds a tower at the clicked cell and shows `confirm()` dialog
- On confirm: refunds 60% of tower cost via `Math.floor(TOWER_TYPES[clickedTower.type].cost * 0.6)`, removes tower from array, calls `updateHUD()`
- Returns early in all no-selection cases (tower click handled or no tower to click)

### 2. Kill Particle System (Step 2)
- Added `let particles = []` array storing `{ x, y, vx, vy, life, color }` objects
- `spawnParticles(x, y, color, count)` -- creates a burst of particles at the given position with random angles, speeds (1-4 px/frame), and lifetimes (20-40 frames)
- `updateParticles()` -- moves particles by velocity each frame, decrements life, filters out dead particles
- `drawParticles()` -- renders each particle as a small circle (radius 2) with alpha fading based on remaining life (`life/40`), restores `ctx.globalAlpha = 1` after drawing

### 3. Particle Spawn on Enemy Death + AoE Cross-Death Fix (Step 3)
- Replaced the single `if (enemy.hp <= 0)` check in `applyDamage()` with a unified loop iterating all enemies
- For every enemy with `hp <= 0 && alive`: marks dead, sets hp to 0, awards gold, calls `spawnParticles()` with enemy color
- This loop handles both the direct bullet target AND any enemies killed by cannon splash damage, fixing the prior bug where splash-killed enemies never granted gold or triggered death effects

### 4. Particles Wired into Game Loop and Render (Step 4)
- Added `updateParticles()` call in `update()` function
- Added `drawParticles()` call in `render()` function (after towers, before placement preview)

### 5. Tower Range Display on Hover (Step 5)
- Added `let hoveredTower = null` variable
- Extended `mousemove` handler: when `!selectedTower` and game is active, sets `hoveredTower` to the tower at the mouse cell (or null)
- New `drawTowerRange()` function: draws a dashed circle (`setLineDash([5,5])`) at the hovered tower's range radius with semi-transparent white stroke
- Called in `render()` after `drawPlacementPreview()`

### 6. Button States During Gameover (Bonus)
- `updateHUD()` now disables all tower buttons when `gameState === 'gameover'` or `gameState === 'victory'`, preventing interaction during end states

### 7. Restart Cleanup
- `restart()` now resets `particles = []` and `hoveredTower = null`

## Verification Checklist
- [x] Clicking a placed tower (no selection) shows sell confirm dialog
- [x] Selling returns 60% of cost and removes tower
- [x] Enemy death spawns colored particle burst
- [x] Cannon splash kills properly award gold and spawn particles
- [x] Particles animate, fade, and are cleaned up
- [x] `ctx.globalAlpha` restored to 1 after particle rendering
- [x] Hovering over a placed tower shows its range as a dashed circle
- [x] Range display hidden when a tower type is selected
- [x] Tower buttons disabled during gameover/victory
- [x] Full restart clears particles and hover state
