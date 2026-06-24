## Task 6: Wave Management + Game States

**Status:** Complete

### Changes Made

**File modified:** `index.html` -- 9 edits

### What was added/changed:

1. **State machine variables** (lines 136-138):
   - `gameState` -- `'prep'` | `'wave'` | `'intermission'` | `'gameover'` | `'victory'`
   - `stateTimer` -- countdown in seconds
   - `currentWave` -- replaces old `wave` variable

2. **`setState(state, timer)`** -- helper to transition between states with a countdown timer

3. **`updateState()`** -- countdown decrement, state transitions:
   - `prep` (10s) -> auto-start wave 1 -> `wave`
   - `wave` -> when spawnQueue empty AND enemies empty -> `intermission` (3s) or `victory`
   - `intermission` (3s) -> auto-advance to next wave -> `wave` or `victory`
   - Wave-complete detection: spawnQueue.length === 0 && enemies.length === 0
   - After wave 10 cleared -> `victory`

4. **`spawnWave(n)`** -- updated to use `currentWave` instead of `wave`

5. **`gameOver()`** -- replaced stub with real implementation: `setState('gameover', Infinity)`

6. **`updateHUD()`** -- extended to:
   - Wave display: `${currentWave}/${WAVES.length}`
   - Tower button disabled when `gold < TOWER_TYPES[type].cost`

7. **`drawOverlay()`** -- dark overlay rendering:
   - `gameover`: dark overlay + red "游戏结束" + "点击任意位置重新开始"
   - `victory`: dark overlay + gold "你赢了！" + "点击任意位置重新开始"

8. **`restart()`** -- resets all state: towers, enemies, bullets, spawnQueue cleared; gold=200, lives=20, currentWave=0, selectedTower=null; transitions to `prep` with 10s timer

9. **Canvas click handler** -- extended with restart check at top: if gameover or victory, calls restart() and returns

10. **Game loop wiring:**
    - `update()` now calls `updateState()` first
    - `render()` now calls `drawOverlay()` last (after all game elements)

11. **WAVES array reference** -- fixed `WAVES[wave - 1]` to `WAVES[currentWave - 1]` in `updateEnemies()`

### State flow:
```
prep (10s) --> wave 1 --> intermission (3s) --> wave 2 --> ... --> wave 10 --> victory
                                          [lives=0] --> gameover
[click] --> restart() --> prep (10s)
```
