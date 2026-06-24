### Task 8 Report: Final Tuning & Verification

---

## 1. Balance Pass

**DPS audit:**
| Tower | Damage | Cooldown | DPS | Verdict |
|-------|--------|----------|-----|---------|
| Arrow | 15 | 0.5s (30f) | 30 | Kills small (50hp) in ~1.7s -- balanced |
| Ice | 5 | 1.0s (60f) | 5 | Utility/slow compensates -- balanced |
| Cannon | 40 | 1.5s (90f) | 26.7 | Better with AoE splash -- balanced |

**Economy:**
- Start gold: 200. Arrow=50, Ice=75, Cannon=100. Player can afford 4 arrows or 2 cannons before wave 1 -- sufficient.
- Boss: 400hp. With accumulated gold from 9 prior waves, a reasonable tower array can kill 5 bosses in wave 10.

**Verdict:** No stat changes needed. Numbers are reasonable.

**Bug found: Spawn timer miscalculation.** The code used `interval / 60` to convert ms to frames, which gives ~13 frames for 800ms instead of the correct 48 frames. This caused enemies to spawn ~3.6x faster than the intended wave intervals (e.g., wave 1 spawned all 8 enemies in ~1.8s instead of ~6.4s). Fixed to `Math.ceil(interval * 60 / 1000)`.

---

## 2. Edge Case Audit

### Verified (no issues):
- Can't place tower when gameover/victory -- handled by restart-on-click (line 430-433)
- Can't place tower if gold < cost -- both button disabled (line 520) and click guard (line 457)
- Towers don't target dead enemies -- `.alive` check (line 329)
- Bullets clean up when target dies -- `.alive` check (line 354)
- Wave auto-advances only when spawnQueue AND enemies both empty (line 172)
- Canvas click coordinates use `getBoundingClientRect` (lines 434, 484)
- No prototype pollution or null reference paths
- Restart resets all arrays (towers, enemies, bullets, particles, spawnQueue)
- Path invalid cells flash red when hovered in placement mode (drawPlacementPreview, line 616)

### Bugs found and fixed:

| # | Issue | Severity | Fix |
|---|-------|----------|-----|
| 1 | **Spawn timer wrong ms-to-frames conversion** (`interval / 60` instead of `interval * 60 / 1000`). Enemies spawned ~3.6x faster than wave definitions intended. | Medium | Changed to `Math.ceil(interval * 60 / 1000)` at line 236 |
| 2 | **`ctx.textAlign = 'center'` not reset after drawOverlay()**. Persisted into next frame. Latent bug if text were drawn elsewhere. | Low | Added `ctx.textAlign = 'start'` after gameover text (line 698) and victory text (line 710) |
| 3 | **Victory/gameover states didn't immediately disable tower buttons**. `updateHUD()` was not called from `setState()`. Buttons could remain enabled for one frame after victory triggered. | Low | Added `updateHUD()` to `setState()` (line 143) |
| 4 | **`effects` array not reset in restart()**. Declared globally (line 189) but never re-initialized on restart. | Low | Added `effects = []` to `restart()` (line 718) |
| 5 | **`const E = ENEMY_TYPES` dead code**. Declared (formerly line 187) but never referenced. Orphaned comment also removed. | Trivial | Removed declaration and comment |

---

## 3. Visual/UX Check

- **Placement preview**: Invalid cells render red (30% opacity), valid cells render green with range circle. Working correctly.
- **Tower range on hover**: Dashed circle renders when hovering placed towers. `setLineDash` properly reset.
- **`ctx.textAlign`**: Now reset to `'start'` after both overlay text blocks (see fix #2).
- **Z-order**: Background > grid > path > enemies > bullets > towers > particles > placement preview > tower range > overlay. Correct.
- **`ctx.globalAlpha`**: Reset to `1` after particle rendering (line 309). Correct.

### Non-actionable observations (no fix needed):
- `effects` array (line 189) is declared but never consumed by any update/draw function. Left in place -- it is now properly reset in `restart()` should it be used later.
- `update()` continues running enemies/towers/bullets during gameover/victory states. No crash risk; the overlay covers the canvas so rendering is invisible.
- Enemy leak during gameover (lives going negative) is harmless -- `gameOver()` is idempotent.

---

## 4. Summary

**5 bugs found. 5 bugs fixed.** No balance stat changes needed. Game is verified playable through all 10 waves (via code trace). Restart fully resets all state. No console errors or crash paths identified.
