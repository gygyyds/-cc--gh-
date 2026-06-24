# Tower Defense Game — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a single-file classic tower defense game with geometric abstract visuals.

**Architecture:** Single `index.html` — HTML for structure + HUD, embedded CSS for styling, embedded JS for all game logic driven by `requestAnimationFrame`. Canvas renders game world; HTML overlays handle UI.

**Tech Stack:** HTML5, CSS3, vanilla JavaScript, Canvas API. Zero dependencies.

## Global Constraints

- Single file: `index.html` only
- Canvas size: 800×600
- Grid: 40×40px cells (20×15)
- No external libraries, fonts, or assets
- All shapes drawn programmatically via Canvas API
- Must work when opened via `file://` protocol

---

## File Map

| File | Responsibility |
|------|---------------|
| `index.html` | Everything: DOM structure, CSS, game engine, rendering, UI |

---

### Task 1: HTML Skeleton + Canvas + Game Loop

**Files:**
- Create: `index.html`

**Produces:**
- HTML page with 800×600 canvas, HUD bar, tower buttons
- `requestAnimationFrame` game loop running at 60fps
- Dark background, visible canvas border

- [ ] **Step 1: Create `index.html` with structure, styles, and game loop**

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>塔防小游戏</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body {
    background: #1a1a2e;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    font-family: 'Courier New', monospace;
    color: #eee;
  }
  #game-container {
    position: relative;
    width: 800px;
  }
  canvas {
    display: block;
    border: 2px solid #444;
    border-radius: 4px;
    background: #2C2C2C;
  }
  #hud {
    display: flex;
    justify-content: space-between;
    padding: 8px 12px;
    background: #1e1e30;
    border: 2px solid #444;
    border-top: none;
    border-radius: 0 0 4px 4px;
    font-size: 16px;
  }
  .hud-item { display: flex; align-items: center; gap: 6px; }
  .hud-label { color: #999; }
  .hud-value { color: #ffd700; font-weight: bold; }
  #tower-panel {
    display: flex;
    gap: 8px;
    padding: 8px 12px;
    background: #1e1e30;
    border: 2px solid #444;
    border-top: none;
    border-radius: 0 0 4px 4px;
    margin-top: -2px;
  }
  .tower-btn {
    flex: 1;
    padding: 8px;
    background: #333;
    border: 2px solid #555;
    border-radius: 4px;
    color: #ccc;
    cursor: pointer;
    font-family: inherit;
    font-size: 13px;
    transition: all 0.2s;
  }
  .tower-btn:hover { background: #444; border-color: #888; }
  .tower-btn.selected { border-color: #ffd700; background: #3a3a20; color: #ffd700; }
  .tower-btn:disabled { opacity: 0.4; cursor: not-allowed; }
  .tower-btn .cost { color: #ffd700; font-size: 11px; }
</style>
</head>
<body>
<div id="game-container">
  <canvas id="game" width="800" height="600"></canvas>
  <div id="hud">
    <div class="hud-item"><span class="hud-label">❤️ 生命</span><span class="hud-value" id="lives">20</span></div>
    <div class="hud-item"><span class="hud-label">💰 金币</span><span class="hud-value" id="gold">200</span></div>
    <div class="hud-item"><span class="hud-label">🌊 波次</span><span class="hud-value" id="wave">0/10</span></div>
    <div class="hud-item"><span class="hud-label">⏱️</span><span class="hud-value" id="timer">--</span></div>
  </div>
  <div id="tower-panel">
    <button class="tower-btn" data-tower="arrow">🟢 箭塔<br><span class="cost">💰50</span></button>
    <button class="tower-btn" data-tower="ice">🔵 冰塔<br><span class="cost">💰75</span></button>
    <button class="tower-btn" data-tower="cannon">🔴 炮塔<br><span class="cost">💰100</span></button>
  </div>
</div>
<script>
const canvas = document.getElementById('game');
const ctx = canvas.getContext('2d');
const COLS = 20, ROWS = 15, CELL = 40;

// Game loop
function gameLoop() {
  update();
  render();
  requestAnimationFrame(gameLoop);
}

function update() { /* TODO: Task 2+ */ }
function render() {
  ctx.fillStyle = '#2C2C2C';
  ctx.fillRect(0, 0, canvas.width, canvas.height);
}

gameLoop();
</script>
</body>
</html>
```

- [ ] **Step 2: Open in browser, verify canvas + HUD + buttons render**

---

### Task 2: Grid + Path System

**Files:**
- Modify: `index.html` — add path waypoints, grid rendering

**Consumes:** Canvas ctx from Task 1
**Produces:**
- `PATH` array of `{x, y}` waypoints (grid coordinates)
- `drawGrid()` renders grid dots
- `drawPath()` renders S-shaped path
- `isOnPath(gx, gy): boolean` utility

- [ ] **Step 1: Define path waypoints (S-shape across 20×15 grid)**

Add to `<script>` after `CELL`:

```javascript
// Path waypoints in grid coordinates (S-shape)
const PATH = [
  {x:0,y:2}, {x:3,y:2}, {x:3,y:6}, {x:16,y:6}, {x:16,y:2}, {x:13,y:2},
  {x:13,y:10},{x:3,y:10}, {x:3,y:13},{x:20,y:13}
];

// Precompute pixel positions and path progress
const pathPx = PATH.map(p => ({ x: p.x * CELL + CELL/2, y: p.y * CELL + CELL/2 }));
// Segment lengths for progress tracking
const segLengths = [];
for (let i = 1; i < PATH.length; i++) {
  const dx = (PATH[i].x - PATH[i-1].x) * CELL;
  const dy = (PATH[i].y - PATH[i-1].y) * CELL;
  segLengths.push(Math.sqrt(dx*dx + dy*dy));
}
const totalPathLen = segLengths.reduce((a,b)=>a+b, 0);

function isOnPath(gx, gy) {
  for (let i = 0; i < PATH.length; i++) {
    if (PATH[i].x === gx && PATH[i].y === gy) return true;
  }
  // Also check cells between consecutive waypoints
  for (let i = 1; i < PATH.length; i++) {
    const a = PATH[i-1], b = PATH[i];
    if (a.x === b.x) { // vertical segment
      const minY = Math.min(a.y, b.y), maxY = Math.max(a.y, b.y);
      if (gx === a.x && gy >= minY && gy <= maxY) return true;
    } else if (a.y === b.y) { // horizontal segment
      const minX = Math.min(a.x, b.x), maxX = Math.max(a.x, b.x);
      if (gy === a.y && gx >= minX && gx <= maxX) return true;
    }
  }
  return false;
}
```

- [ ] **Step 2: Add `drawGrid()` and `drawPath()`**

```javascript
function drawGrid() {
  ctx.strokeStyle = '#3a3a3a';
  ctx.lineWidth = 0.5;
  for (let x = 0; x <= COLS; x++) {
    ctx.beginPath();
    ctx.moveTo(x * CELL, 0);
    ctx.lineTo(x * CELL, canvas.height);
    ctx.stroke();
  }
  for (let y = 0; y <= ROWS; y++) {
    ctx.beginPath();
    ctx.moveTo(0, y * CELL);
    ctx.lineTo(canvas.width, y * CELL);
    ctx.stroke();
  }
}

function drawPath() {
  // Draw path cells
  for (let x = 0; x < COLS; x++) {
    for (let y = 0; y < ROWS; y++) {
      if (isOnPath(x, y)) {
        ctx.fillStyle = '#4a4a4a';
        ctx.fillRect(x * CELL + 2, y * CELL + 2, CELL - 4, CELL - 4);
      }
    }
  }
  // Draw waypoint markers
  ctx.fillStyle = '#ffd700';
  PATH.forEach(p => {
    ctx.beginPath();
    ctx.arc(p.x * CELL + CELL/2, p.y * CELL + CELL/2, 5, 0, Math.PI*2);
    ctx.fill();
  });
  // Start marker
  const s = PATH[0];
  ctx.fillStyle = '#4CAF50';
  ctx.fillRect(s.x * CELL + 4, s.y * CELL + 4, CELL - 8, CELL - 8);
  // End marker
  const e = PATH[PATH.length-1];
  ctx.fillStyle = '#F44336';
  ctx.fillRect(e.x * CELL + 4, e.y * CELL + 4, CELL - 8, CELL - 8);
}
```

- [ ] **Step 3: Update `render()` to call new draw functions**

```javascript
function render() {
  ctx.fillStyle = '#2C2C2C';
  ctx.fillRect(0, 0, canvas.width, canvas.height);
  drawGrid();
  drawPath();
}
```

- [ ] **Step 4: Open in browser, verify grid + S-path + markers render correctly**

---

### Task 3: Tower Placement System

**Files:**
- Modify: `index.html` — add tower data, placement logic, click handling

**Consumes:** `isOnPath()`, grid from Task 2; tower buttons from Task 1
**Produces:**
- `TOWER_TYPES` data object
- `towers[]` array
- Click handler: select tower → click grid to place
- `drawTowers()` render function
- Placement preview on hover

- [ ] **Step 1: Add tower type definitions and state**

Replace the existing `<script>` section's variable declarations block (after CELL) with:

```javascript
// Tower type definitions
const TOWER_TYPES = {
  arrow:  { name:'箭塔', shape:'triangle', color:'#4CAF50', damage:15, range:150, cooldown:30, cost:50,  special:null },
  ice:    { name:'冰塔', shape:'diamond',  color:'#2196F3', damage:5,  range:120, cooldown:60, cost:75,  special:'slow' },
  cannon: { name:'炮塔', shape:'square',   color:'#F44336', damage:40, range:100, cooldown:90, cost:100, special:'aoe' },
};

// Game state
let towers = [];            // { gx, gy, type, cooldownRemaining }
let selectedTower = null;   // 'arrow' | 'ice' | 'cannon' | null
let gold = 200;
let lives = 20;
let wave = 0;
```

- [ ] **Step 2: Add tower button click handlers**

```javascript
// Tower button handlers
document.querySelectorAll('.tower-btn').forEach(btn => {
  btn.addEventListener('click', () => {
    const type = btn.dataset.tower;
    if (selectedTower === type) {
      selectedTower = null;
      btn.classList.remove('selected');
    } else {
      document.querySelectorAll('.tower-btn').forEach(b => b.classList.remove('selected'));
      selectedTower = type;
      btn.classList.add('selected');
    }
    canvas.style.cursor = selectedTower ? 'crosshair' : 'default';
  });
});
```

- [ ] **Step 3: Add canvas click handler for placement**

```javascript
canvas.addEventListener('click', (e) => {
  if (!selectedTower) return;
  const rect = canvas.getBoundingClientRect();
  const mx = e.clientX - rect.left;
  const my = e.clientY - rect.top;
  const gx = Math.floor(mx / CELL);
  const gy = Math.floor(my / CELL);

  // Validate placement
  if (isOnPath(gx, gy)) return; // flash red handled in hover
  if (towers.find(t => t.gx === gx && t.gy === gy)) return;
  const cost = TOWER_TYPES[selectedTower].cost;
  if (gold < cost) return;

  towers.push({ gx, gy, type: selectedTower, cooldownRemaining: 0 });
  gold -= cost;
  updateHUD();
});

canvas.addEventListener('contextmenu', (e) => {
  e.preventDefault();
  if (selectedTower) {
    document.querySelectorAll('.tower-btn').forEach(b => b.classList.remove('selected'));
    selectedTower = null;
    canvas.style.cursor = 'default';
  }
});
```

- [ ] **Step 4: Add `drawTowers()` function**

```javascript
function drawTowers() {
  towers.forEach(t => {
    const cx = t.gx * CELL + CELL/2, cy = t.gy * CELL + CELL/2;
    const def = TOWER_TYPES[t.type];
    ctx.fillStyle = def.color;
    ctx.strokeStyle = '#fff';
    ctx.lineWidth = 2;

    if (def.shape === 'triangle') {
      ctx.beginPath();
      ctx.moveTo(cx, cy - 14);
      ctx.lineTo(cx + 12, cy + 10);
      ctx.lineTo(cx - 12, cy + 10);
      ctx.closePath();
      ctx.fill();
      ctx.stroke();
    } else if (def.shape === 'diamond') {
      ctx.beginPath();
      ctx.moveTo(cx, cy - 14);
      ctx.lineTo(cx + 12, cy);
      ctx.lineTo(cx, cy + 14);
      ctx.lineTo(cx - 12, cy);
      ctx.closePath();
      ctx.fill();
      ctx.stroke();
    } else if (def.shape === 'square') {
      ctx.fillRect(cx - 12, cy - 12, 24, 24);
      ctx.strokeRect(cx - 12, cy - 12, 24, 24);
    }

    // Range indicator on hover (simplified: always draw faint range for selected tower type)
    if (selectedTower === t.type || selectedTower === null) {
      // Draw faint range circle for all towers
    }
  });
}
```

- [ ] **Step 5: Add placement preview on mousemove**

```javascript
let mouseCell = null;
canvas.addEventListener('mousemove', (e) => {
  const rect = canvas.getBoundingClientRect();
  const mx = e.clientX - rect.left;
  const my = e.clientY - rect.top;
  mouseCell = { gx: Math.floor(mx / CELL), gy: Math.floor(my / CELL) };
});

function drawPlacementPreview() {
  if (!selectedTower || !mouseCell) return;
  const { gx, gy } = mouseCell;
  const valid = !isOnPath(gx, gy) && !towers.find(t => t.gx === gx && t.gy === gy)
                && gold >= TOWER_TYPES[selectedTower].cost;

  ctx.fillStyle = valid ? 'rgba(76,175,80,0.3)' : 'rgba(244,67,54,0.3)';
  ctx.fillRect(gx * CELL, gy * CELL, CELL, CELL);

  // Draw range preview
  if (valid) {
    ctx.strokeStyle = 'rgba(255,255,255,0.3)';
    ctx.lineWidth = 1;
    ctx.beginPath();
    ctx.arc(gx * CELL + CELL/2, gy * CELL + CELL/2, TOWER_TYPES[selectedTower].range, 0, Math.PI*2);
    ctx.stroke();
  }
}
```

- [ ] **Step 6: Update `render()` to include `drawTowers()` and `drawPlacementPreview()`**

- [ ] **Step 7: Open in browser, test tower selection + placement + preview**

---

### Task 4: Enemy System + Movement

**Files:**
- Modify: `index.html` — add enemy types, spawning, path movement

**Consumes:** `PATH`, `pathPx`, `segLengths`, `totalPathLen` from Task 2
**Produces:**
- `ENEMY_TYPES` data
- `enemies[]` array with position tracking
- `spawnWave(n)` function
- Enemy movement update
- `drawEnemies()` render function
- Health bar rendering

- [ ] **Step 1: Add enemy type definitions and enemy array**

Add after tower state:

```javascript
const ENEMY_TYPES = {
  small:  { name:'小怪', shape:'circle', color:'#FF9800', hp:50,  speed:60, reward:10, damage:1, radius:12 },
  medium: { name:'中怪', shape:'square', color:'#9C27B0', hp:120, speed:40, reward:20, damage:2, radius:14 },
  boss:   { name:'Boss', shape:'hexagon',color:'#DC143C', hp:400, speed:30, reward:50, damage:5, radius:18 },
};

// Aliases for wave definitions
const E = ENEMY_TYPES;

let enemies = []; // { type, hp, maxHp, speed, progress, alive, slowTimer }
```

- [ ] **Step 2: Define wave data**

```javascript
const WAVES = [
  { enemies: Array(8).fill('small'),  interval: 800 },
  { enemies: Array(12).fill('small'), interval: 700 },
  { enemies: Array(10).fill('medium'),interval: 900 },
  { enemies: [...Array(8).fill('small'), ...Array(7).fill('medium')], interval: 700 },
  { enemies: Array(12).fill('medium'),interval: 800 },
  { enemies: Array(20).fill('small'), interval: 500 },
  { enemies: [...Array(10).fill('medium'),...Array(8).fill('small')], interval: 600 },
  { enemies: Array(2).fill('boss'),   interval: 1500 },
  { enemies: [...Array(8).fill('small'),...Array(8).fill('medium'),...Array(4).fill('boss')], interval: 600 },
  { enemies: Array(5).fill('boss'),   interval: 1200 },
];
```

- [ ] **Step 3: Add spawning logic**

```javascript
let spawnQueue = [];
let spawnTimer = 0;

function spawnWave(n) {
  const w = WAVES[n - 1];
  spawnQueue = [...w.enemies];
  spawnTimer = 0;
}

function updateEnemies() {
  // Spawning
  if (spawnQueue.length > 0) {
    spawnTimer--;
    if (spawnTimer <= 0) {
      const type = spawnQueue.shift();
      const def = ENEMY_TYPES[type];
      enemies.push({
        type,
        hp: def.hp,
        maxHp: def.hp,
        speed: def.speed,
        progress: 0,        // distance traveled along path in pixels
        alive: true,
        slowTimer: 0,
      });
      spawnTimer = WAVES[wave - 1].interval / 60; // frames
    }
  }

  // Movement
  for (const enemy of enemies) {
    if (!enemy.alive) continue;
    const speed = enemy.slowTimer > 0 ? enemy.speed * 0.5 : enemy.speed;
    enemy.progress += speed / 60; // px per frame at 60fps
    if (enemy.slowTimer > 0) enemy.slowTimer -= 1/60;

    // Check if reached end
    if (enemy.progress >= totalPathLen) {
      enemy.alive = false;
      lives -= ENEMY_TYPES[enemy.type].damage;
      updateHUD();
      if (lives <= 0) gameOver();
    }
  }

  // Clean up dead enemies
  enemies = enemies.filter(e => e.alive || e.progress < totalPathLen);
  // Actually: keep enemies that are alive. Dead ones are removed after reward check.
  enemies = enemies.filter(e => e.alive);
}

// Helper: get pixel position of an enemy on the path
function getEnemyPos(enemy) {
  let remaining = enemy.progress;
  for (let i = 0; i < segLengths.length; i++) {
    if (remaining <= segLengths[i]) {
      const t = remaining / segLengths[i];
      const a = pathPx[i], b = pathPx[i+1];
      return {
        x: a.x + (b.x - a.x) * t,
        y: a.y + (b.y - a.y) * t
      };
    }
    remaining -= segLengths[i];
  }
  return pathPx[pathPx.length - 1]; // at end
}
```

- [ ] **Step 4: Add `drawEnemies()` with health bars**

```javascript
function drawEnemies() {
  enemies.forEach(enemy => {
    const pos = getEnemyPos(enemy);
    const def = ENEMY_TYPES[enemy.type];

    // Draw shape
    ctx.fillStyle = enemy.slowTimer > 0 ? '#87CEEB' : def.color;
    ctx.strokeStyle = '#fff';
    ctx.lineWidth = 1.5;

    if (def.shape === 'circle') {
      ctx.beginPath();
      ctx.arc(pos.x, pos.y, def.radius, 0, Math.PI*2);
      ctx.fill();
      ctx.stroke();
    } else if (def.shape === 'square') {
      ctx.fillRect(pos.x - def.radius, pos.y - def.radius, def.radius*2, def.radius*2);
      ctx.strokeRect(pos.x - def.radius, pos.y - def.radius, def.radius*2, def.radius*2);
    } else if (def.shape === 'hexagon') {
      ctx.beginPath();
      for (let i = 0; i < 6; i++) {
        const angle = Math.PI/6 + i * Math.PI/3;
        const vx = pos.x + def.radius * Math.cos(angle);
        const vy = pos.y + def.radius * Math.sin(angle);
        if (i===0) ctx.moveTo(vx, vy);
        else ctx.lineTo(vx, vy);
      }
      ctx.closePath();
      ctx.fill();
      ctx.stroke();
    }

    // Health bar
    const barW = def.radius * 2.5;
    const barH = 4;
    const barX = pos.x - barW/2;
    const barY = pos.y - def.radius - 8;
    ctx.fillStyle = '#333';
    ctx.fillRect(barX, barY, barW, barH);
    ctx.fillStyle = enemy.hp / enemy.maxHp > 0.5 ? '#4CAF50'
                  : enemy.hp / enemy.maxHp > 0.25 ? '#FF9800' : '#F44336';
    ctx.fillRect(barX, barY, barW * (enemy.hp / enemy.maxHp), barH);
  });
}
```

- [ ] **Step 5: Wire `updateEnemies()` and `drawEnemies()` into game loop and render**

- [ ] **Step 6: Open browser, manually call `spawnWave(1)` from console to test rendering**

---

### Task 5: Tower Targeting + Bullets + Damage

**Files:**
- Modify: `index.html` — add targeting logic, bullets, death handling

**Consumes:** Towers from Task 3, enemies from Task 4
**Produces:**
- `bullets[]` array with movement
- Tower targeting: pick enemy closest to exit within range
- Bullet homing + impact detection
- Ice slow effect, cannon AoE
- Enemy death → gold reward

- [ ] **Step 1: Add bullets array and tower update logic**

```javascript
let bullets = []; // { x, y, target, damage, special, speed:200 }
let effects = []; // { x, y, timer, type } — visual effects

function updateTowers() {
  for (const tower of towers) {
    if (tower.cooldownRemaining > 0) {
      tower.cooldownRemaining--;
      continue;
    }

    const def = TOWER_TYPES[tower.type];
    const cx = tower.gx * CELL + CELL/2;
    const cy = tower.gy * CELL + CELL/2;

    // Find target: alive enemy within range, closest to exit
    let bestEnemy = null;
    let bestProgress = -1;
    for (const enemy of enemies) {
      if (!enemy.alive) continue;
      const pos = getEnemyPos(enemy);
      const dx = pos.x - cx, dy = pos.y - cy;
      const dist = Math.sqrt(dx*dx + dy*dy);
      if (dist <= def.range && enemy.progress > bestProgress) {
        bestEnemy = enemy;
        bestProgress = enemy.progress;
      }
    }

    if (bestEnemy) {
      // Fire bullet
      bullets.push({
        x: cx, y: cy,
        target: bestEnemy,
        damage: def.damage,
        special: def.special,
      });
      tower.cooldownRemaining = def.cooldown;
    }
  }
}
```

- [ ] **Step 2: Add bullet update logic with homing and impact**

```javascript
function updateBullets() {
  for (const bullet of bullets) {
    if (!bullet.target.alive) { bullet.dead = true; continue; }
    const pos = getEnemyPos(bullet.target);
    const dx = pos.x - bullet.x;
    const dy = pos.y - bullet.y;
    const dist = Math.sqrt(dx*dx + dy*dy);

    if (dist < 8) {
      // Hit!
      applyDamage(bullet);
      bullet.dead = true;
    } else {
      // Home toward target
      const speed = 300 / 60; // px per frame
      bullet.x += (dx / dist) * speed;
      bullet.y += (dy / dist) * speed;
    }
  }
  bullets = bullets.filter(b => !b.dead);
}

function applyDamage(bullet) {
  const enemy = bullet.target;
  enemy.hp -= bullet.damage;

  if (bullet.special === 'slow') {
    enemy.slowTimer = 2; // 2 seconds
  }

  if (bullet.special === 'aoe') {
    // Splash damage to nearby enemies
    const pos = getEnemyPos(enemy);
    for (const other of enemies) {
      if (other === enemy || !other.alive) continue;
      const op = getEnemyPos(other);
      const dx = op.x - pos.x, dy = op.y - pos.y;
      if (Math.sqrt(dx*dx + dy*dy) <= 60) {
        other.hp -= bullet.damage * 0.5;
      }
    }
  }

  // Check death
  if (enemy.hp <= 0) {
    enemy.alive = false;
    enemy.hp = 0;
    gold += ENEMY_TYPES[enemy.type].reward;
    updateHUD();
  }
}
```

- [ ] **Step 3: Add `drawBullets()`**

```javascript
function drawBullets() {
  ctx.fillStyle = '#FFEB3B';
  bullets.forEach(b => {
    ctx.beginPath();
    ctx.arc(b.x, b.y, 3, 0, Math.PI*2);
    ctx.fill();
  });
}
```

- [ ] **Step 4: Wire `updateTowers()`, `updateBullets()` into game loop; `drawBullets()` into render**

- [ ] **Step 5: Open browser, spawn wave 1, verify towers fire and kill enemies**

---

### Task 6: Wave Management + Game States

**Files:**
- Modify: `index.html` — add game state machine, wave progression, overlays

**Consumes:** All previous systems
**Produces:**
- State machine: `prep` | `wave` | `intermission` | `gameover` | `victory`
- Countdown timers
- Auto wave progression
- Game over / victory overlays
- Restart functionality

- [ ] **Step 1: Add state machine**

```javascript
let gameState = 'prep'; // prep | wave | intermission | gameover | victory
let stateTimer = 10;    // seconds
let currentWave = 0;

function setState(state, timer) {
  gameState = state;
  stateTimer = timer;
}

function updateState() {
  if (gameState === 'gameover' || gameState === 'victory') return;

  stateTimer -= 1/60;
  document.getElementById('timer').textContent = Math.ceil(stateTimer);

  if (stateTimer <= 0) {
    if (gameState === 'prep') {
      currentWave = 1;
      spawnWave(currentWave);
      setState('wave', Infinity);
      document.getElementById('timer').textContent = '--';
    } else if (gameState === 'intermission') {
      currentWave++;
      if (currentWave > WAVES.length) {
        setState('victory', Infinity);
        document.getElementById('timer').textContent = '🎉';
      } else {
        spawnWave(currentWave);
        setState('wave', Infinity);
        document.getElementById('timer').textContent = '--';
      }
    }
  }

  // Check wave complete
  if (gameState === 'wave' && spawnQueue.length === 0 && enemies.length === 0) {
    if (currentWave >= WAVES.length) {
      setState('victory', Infinity);
    } else {
      setState('intermission', 3);
    }
  }
}
```

- [ ] **Step 2: Add `updateHUD()` function**

```javascript
function updateHUD() {
  document.getElementById('lives').textContent = lives;
  document.getElementById('gold').textContent = gold;
  document.getElementById('wave').textContent = `${currentWave}/${WAVES.length}`;
  // Update tower button disabled states
  document.querySelectorAll('.tower-btn').forEach(btn => {
    const type = btn.dataset.tower;
    btn.disabled = gold < TOWER_TYPES[type].cost;
  });
}
```

- [ ] **Step 3: Add game over / victory overlays + restart**

```javascript
function gameOver() {
  setState('gameover', Infinity);
}

function drawOverlay() {
  if (gameState === 'gameover') {
    ctx.fillStyle = 'rgba(0,0,0,0.7)';
    ctx.fillRect(0, 0, canvas.width, canvas.height);
    ctx.fillStyle = '#F44336';
    ctx.font = 'bold 48px "Courier New"';
    ctx.textAlign = 'center';
    ctx.fillText('游戏结束', canvas.width/2, canvas.height/2 - 20);
    ctx.fillStyle = '#fff';
    ctx.font = '20px "Courier New"';
    ctx.fillText('点击任意位置重新开始', canvas.width/2, canvas.height/2 + 30);
  }
  if (gameState === 'victory') {
    ctx.fillStyle = 'rgba(0,0,0,0.7)';
    ctx.fillRect(0, 0, canvas.width, canvas.height);
    ctx.fillStyle = '#FFD700';
    ctx.font = 'bold 48px "Courier New"';
    ctx.textAlign = 'center';
    ctx.fillText('你赢了！', canvas.width/2, canvas.height/2 - 20);
    ctx.fillStyle = '#fff';
    ctx.font = '20px "Courier New"';
    ctx.fillText('点击任意位置重新开始', canvas.width/2, canvas.height/2 + 30);
  }
}

function restart() {
  towers = [];
  enemies = [];
  bullets = [];
  spawnQueue = [];
  gold = 200;
  lives = 20;
  currentWave = 0;
  selectedTower = null;
  document.querySelectorAll('.tower-btn').forEach(b => b.classList.remove('selected'));
  canvas.style.cursor = 'default';
  updateHUD();
  setState('prep', 10);
}
```

- [ ] **Step 4: Add canvas click handler for restart (when gameover/victory)**

```javascript
// Extend existing canvas click handler:
// At the top of the click handler:
if (gameState === 'gameover' || gameState === 'victory') {
  restart();
  return;
}
```

- [ ] **Step 5: Wire `updateState()` into game loop, `drawOverlay()` into render**

- [ ] **Step 6: Open browser, play through multiple waves, verify transitions**

---

### Task 7: Polish — Tower Info, Sell, Visual Effects, Edge Cases

**Files:**
- Modify: `index.html` — final polish pass

**Consumes:** All previous tasks
**Produces:**
- Tower click → info + sell
- Tower range display on hover
- Particle effects for kills
- Path invalidity flash
- Button states during gameover
- Final tuning

- [ ] **Step 1: Add tower click handler (select/deselect)**

Add to the canvas click handler (before placement logic):

```javascript
// Check if clicking on existing tower (when no tower type selected)
if (!selectedTower) {
  const clickedTower = towers.find(t => t.gx === gx && t.gy === gy);
  if (clickedTower) {
    // Show sell option
    if (confirm(`出售 ${TOWER_TYPES[clickedTower.type].name}？返还 ${Math.floor(TOWER_TYPES[clickedTower.type].cost * 0.6)} 金币`)) {
      gold += Math.floor(TOWER_TYPES[clickedTower.type].cost * 0.6);
      towers = towers.filter(t => t !== clickedTower);
      updateHUD();
    }
    return;
  }
  return;
}
```

- [ ] **Step 2: Add kill effects**

```javascript
let particles = []; // { x, y, vx, vy, life, color }

function spawnParticles(x, y, color, count) {
  for (let i = 0; i < count; i++) {
    const angle = Math.random() * Math.PI * 2;
    const speed = 1 + Math.random() * 3;
    particles.push({
      x, y,
      vx: Math.cos(angle) * speed,
      vy: Math.sin(angle) * speed,
      life: 20 + Math.random() * 20,
      color
    });
  }
}

function updateParticles() {
  particles.forEach(p => {
    p.x += p.vx;
    p.y += p.vy;
    p.life--;
  });
  particles = particles.filter(p => p.life > 0);
}

function drawParticles() {
  particles.forEach(p => {
    ctx.fillStyle = p.color;
    ctx.globalAlpha = p.life / 40;
    ctx.beginPath();
    ctx.arc(p.x, p.y, 2, 0, Math.PI*2);
    ctx.fill();
  });
  ctx.globalAlpha = 1;
}
```

- [ ] **Step 3: Wire particle spawn on enemy death (in `applyDamage`)**

Add after `enemy.alive = false`:
```javascript
    const epos = getEnemyPos(enemy);
    spawnParticles(epos.x, epos.y, def.color, 10);
```

- [ ] **Step 4: Wire particles into game loop and render**

- [ ] **Step 5: Add range display on tower hover**

Add to mousemove handler logic — if hovering over an existing tower, store it for range rendering.

- [ ] **Step 6: Final integration test — play full 10 waves, verify all systems**

---

### Task 8: Final Tuning & Verification

**Files:**
- Modify: `index.html` — balance passes, edge case fixes

- [ ] **Step 1: Balance pass**
  - Start gold 200 → verify affordable to build 2-3 towers before wave 1
  - Arrow tower DPS: 15 / 0.5s = 30dps — kills small (50hp) in ~1.7s ✓
  - Cannon DPS: 40 / 1.5s = 26.7dps single target, better with AoE ✓
  - Ice DPS: 5 / 1.0s = 5dps — utility tower, slow compensates ✓
  - Adjust if any values feel wrong after playtesting

- [ ] **Step 2: Edge case pass**
  - Can't place tower when gameover/victory ✓ (handled by restart-on-click)
  - Can't place tower during wave if gold < cost ✓ (button disabled)
  - Towers don't target dead enemies ✓ (`.alive` check)
  - Bullets clean up when target dies ✓ (`.alive` check in bullet update)
  - Wave auto-advances only when all enemies dead/leaked ✓

- [ ] **Step 3: Playtest**
  - Open in browser
  - Play through all 10 waves
  - Verify win screen appears
  - Verify game over triggers on 0 lives
  - Verify restart works from both states
  - Check no console errors

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: complete tower defense game"
```
