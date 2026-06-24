# Tower Defense Game — Design Spec

**Date:** 2026-06-24  
**Type:** Greenfield project  
**Tech:** Single-file HTML5 Canvas game (vanilla HTML + CSS + JS)

---

## Overview

A classic minimalist tower defense game in a single `index.html` file. Enemies follow a serpentine path; players place towers to stop them. Geometric abstract style (clean shapes, restrained palette).

---

## Architecture

### File Structure

```
index.html    — Everything: HTML structure, CSS styles, JS game logic
```

### Runtime Layers

- **Canvas layer** — Renders path, towers, enemies, bullets, effects
- **HTML overlay** — HUD (gold, lives, wave info, tower selection buttons)
- **Game loop** — `requestAnimationFrame` at 60fps: update → render

---

## Map & Path

- Canvas size: **800×600** pixels
- S-shaped serpentine path defined by waypoints `[{x, y}, ...]`
- Enemies move between consecutive waypoints at their speed
- Tower placement allowed on any tile **not** on the path
- Grid: **40×40px cells** (20 columns × 15 rows)

---

## Towers

| Tower | Shape | Color | Damage | Range (px) | Attack Speed | Cost | Special |
|-------|-------|-------|--------|------------|--------------|------|---------|
| Arrow | △ | Green (#4CAF50) | 15 | 150 | Fast (0.5s) | 50 | None |
| Ice | ◇ | Blue (#2196F3) | 5 | 120 | Medium (1.0s) | 75 | Slows 50% for 2s |
| Cannon | □ | Red (#F44336) | 40 | 100 | Slow (1.5s) | 100 | AoE splash (60px) |

- Towers attack the enemy closest to the exit within range
- Each tower has a cooldown timer; attacks fire a bullet on ready

---

## Enemies

| Enemy | Shape | Color | HP | Speed (px/s) | Reward | Damage |
|-------|-------|-------|-----|--------------|--------|--------|
| Small | ● Circle (r=12) | Orange | 50 | 60 | 10 | 1 |
| Medium | ■ Square (s=24) | Purple | 120 | 40 | 20 | 2 |
| Boss | ⬡ Hexagon (r=18) | Crimson | 400 | 30 | 50 | 5 |

---

## Waves (10 total)

| Wave | Composition | Count |
|------|-------------|-------|
| 1 | Small | 8 |
| 2 | Small (faster) | 12 |
| 3 | Medium | 10 |
| 4 | Small + Medium mixed | 15 |
| 5 | Medium (faster) | 12 |
| 6 | Small swarm | 20 |
| 7 | Medium + Small mixed | 18 |
| 8 | Boss ×2 | 2 |
| 9 | All mixed | 20 |
| 10 | Boss ×5 | 5 |

- 3s intermission between waves, 10s prep before wave 1
- Auto-advance when all enemies in wave are dead or leak through

---

## Economy

- Starting gold: **200**
- Starting lives: **20**
- Kill reward: Small 10g, Medium 20g, Boss 50g
- Leak penalty: Small -1♥, Medium -2♥, Boss -5♥
- Sell tower: **60%** of cost

---

## Player Interaction

| Action | Result |
|--------|--------|
| Click "Buy Tower" button (or hotkey 1/2/3) | Enter placement mode |
| Click valid cell (off-path) | Place tower, deduct gold |
| Click on path | Flash red — invalid |
| Click same button / press Esc / right-click | Cancel placement mode |
| Click existing tower | Show info tooltip + sell option |
| Sell tower | Remove tower, refund 60% |

---

## Game States

| State | Behavior |
|-------|----------|
| `prep` | 10s countdown before wave 1, towers placeable |
| `wave` | Enemies spawning, combat active |
| `intermission` | 3s countdown between waves |
| `gameover` | "Game Over" overlay, retry button |
| `victory` | "You Win!" overlay, retry button |

---

## Visual Style

- **Background:** Dark charcoal (#2C2C2C)
- **Path:** Lighter gray tiles (#666)
- **Grid:** Subtle dotted lines
- **Towers:** Bold geometric shapes with soft glow
- **Enemies:** Clean shapes with health bars
- **Bullets:** Small lines/dots traveling to target
- **HUD:** Top bar with ❤️ | 💰 | 🌊 counters, bottom bar with tower buttons
- **Font:** System monospace or sans-serif

---

## Edge Cases & Constraints

- Cannot place a tower on another tower
- Cannot afford → button disabled + shake animation
- Max 1 tower per cell
- Towers remember their target until it dies or leaves range
- Bullets follow target (homing) for simplicity
- Game over overlay blocks all interaction except retry
