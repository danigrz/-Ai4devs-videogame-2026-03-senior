---
name: Tower Defense Architecture
overview: Design a concrete, implementation-ready architecture for a single-file browser Tower Defense game using canvas, with robust game state management, deterministic update/render flow, and modularized code organization inside one HTML document.
todos:
  - id: skeleton
    content: Create single-file HTML scaffold with HUD, controls, canvas, and restart UI.
    status: completed
  - id: engine-loop
    content: Implement deterministic game loop and centralized game state.
    status: completed
  - id: path-enemies
    content: Implement path-following movement, enemy types, and wave spawning queue.
    status: completed
  - id: placement-towers
    content: Implement build spots, tower placement validation, and three tower behaviors.
    status: completed
  - id: combat
    content: Implement targeting, projectiles, hit resolution, rewards, and slow effect handling.
    status: completed
  - id: flow-polish
    content: Implement game-over/restart flow, HUD sync, and stability hardening edge cases.
    status: completed
isProject: false
---

# Single-File Tower Defense Architecture Plan

## Scope And Constraints
- Build one standalone `index.html` with inline `<style>` and `<script>` only.
- Use HTML5 `<canvas>` for all game rendering (map, towers, enemies, projectiles, effects).
- Keep UI lightweight in DOM for HUD and controls (money, health, wave, selected tower, restart).
- No external assets/libraries; all constants, sprites (simple shapes), and logic are in JS.
- Must run by double-click/opening the file in modern Chrome/Firefox/Safari.

## High-Level Systems
- **Core Engine**: game loop with fixed-timestep updates and interpolated rendering-safe timing.
- **Map/Path System**: predefined waypoint path enemy units follow; build spots declared explicitly.
- **Entity Systems**:
  - Towers: targeting, cooldowns, shooting behavior per tower type.
  - Enemies: spawn, movement along path, health, slow effects, base damage on escape.
  - Projectiles: movement/homing (or direct line), impact handling.
  - Effects: status modifiers like `slow` with duration.
- **Wave System**: scripted wave definitions + procedural scaling per wave index.
- **Economy/Progression**: money rewards, tower costs, wave pacing, increasing pressure.
- **Input/UI System**: tower selection buttons, canvas click-to-place, restart button.
- **State/Flow System**: boot, running, paused-between-waves (optional), game-over, restart.

## Recommended Data Model (Concrete)

### 1) Static Config Objects
- `GAME_CONFIG`
  - `canvasWidth`, `canvasHeight`, `startingMoney`, `startingHealth`
  - `tickRate` (e.g., 60), `maxFrameDelta` (clamp large frame spikes)
  - `baseRewardMultiplier`, `waveGapSeconds`
- `TOWER_TYPES`
  - `basic: { id, name, cost, range, damage, fireRate, projectileSpeed, color, effect: null }`
  - `sniper: { ...highDamage, longRange, lowFireRate... }`
  - `slow: { ...lowDamage, mediumRange, slowFactor, slowDuration... }`
- `ENEMY_TYPES`
  - `basic: { id, maxHp, speed, reward, baseDamage, radius, color }`
  - `fast: { lowerHp, higherSpeed, reward }`
  - `tank: { highHp, lowSpeed, higherBaseDamage, reward }`
- `WAVE_TEMPLATES`
  - Array/object describing composition per wave (or generator rules)
  - Example shape: `{ delayBeforeStart, entries: [{ enemyType, count, intervalMs }] }`

### 2) Runtime State (`gameState`)
- `phase`: `'running' | 'gameOver'`
- `money`, `health`, `waveIndex`, `score`
- `selectedTowerTypeId`
- `towers: TowerInstance[]`
- `enemies: EnemyInstance[]`
- `projectiles: ProjectileInstance[]`
- `spawnQueue: SpawnEvent[]` (time-sorted events for current wave)
- `time`: `{ nowMs, accumulatorMs, lastFrameMs }`
- `path`: `{ waypoints: [{x,y}, ...], segments: precomputedLengths? }`
- `buildSpots: [{x,y,radius,occupied}]`
- `ui`: cached refs (`moneyEl`, `healthEl`, `waveEl`, etc.)

### 3) Entity Shapes
- `TowerInstance`
  - `id, typeId, x, y, range, cooldownMsRemaining, targetMode`
- `EnemyInstance`
  - `id, typeId, x, y, hp, maxHp, baseSpeed, currentSpeed`
  - `pathIndex` (current segment start waypoint index)
  - `distanceOnSegment`
  - `activeEffects: [{ kind:'slow', factor, remainingMs }]`
  - `alive`
- `ProjectileInstance`
  - `id, fromTowerId, x, y, vx, vy, speed, damage, targetEnemyId`
  - `onHitEffect` (null or slow payload)
  - `alive`
- `SpawnEvent`
  - `spawnAtMs`, `enemyTypeId`

## Function Inventory (Implementation Targets)

### Boot/Init
- `init()` - create canvas context, bind UI events, seed `gameState`, start loop.
- `createInitialGameState()` - returns fully initialized runtime state.
- `cacheDomRefs()` - query HUD/buttons once.
- `bindUIEvents()` - select tower buttons, restart, canvas click handler.

### Map + Placement
- `createPath()` - return waypoints for enemy route.
- `createBuildSpots()` - return valid tower placement nodes.
- `getBuildSpotAt(x, y)` - locate clicked spot within radius.
- `canPlaceTower(spot, towerTypeId)` - checks occupancy + funds + phase.
- `placeTower(spot, towerTypeId)` - deduct money, add tower, mark occupied.

### Waves + Spawning
- `buildWaveDefinition(waveIndex)` - returns wave composition/scaled stats.
- `queueWaveSpawns(waveDef, nowMs)` - fills `spawnQueue`.
- `updateSpawner(dtMs)` - emits enemies when `spawnAtMs <= now`.
- `spawnEnemy(enemyTypeId)` - instantiate enemy from type config.
- `isWaveCleared()` - true when queue empty and no living enemies.
- `startNextWave()` - increment wave and queue spawns.

### Enemy Logic
- `updateEnemies(dtMs)` - apply effects, move along path, resolve base reach.
- `advanceEnemyAlongPath(enemy, distance)` - waypoint/segment progression.
- `applyEnemyEffects(enemy, dtMs)` - process slow durations and speed recalculation.
- `damageEnemy(enemy, amount)` - reduce hp, handle death/reward.
- `onEnemyReachedBase(enemy)` - decrement health and handle game over.

### Tower + Combat
- `updateTowers(dtMs)` - cooldown tick + target + fire.
- `acquireTarget(tower)` - nearest or first-in-path enemy within range.
- `fireTower(tower, enemy)` - create projectile and set cooldown.
- `createProjectile(tower, enemy)` - initialize projectile payload.
- `updateProjectiles(dtMs)` - move, hit test, apply damage/effects.
- `checkProjectileHit(projectile, enemy)` - radius-based collision.

### Game Flow
- `update(dtMs)` - orchestrates systems in deterministic order.
- `render()` - draw frame in strict layers.
- `updateHud()` - sync money/health/wave/selection text.
- `setSelectedTowerType(typeId)` - update state + button active class.
- `triggerGameOver()` - set phase, show overlay/restart.
- `restartGame()` - hard reset state and UI.

### Rendering Helpers
- `clearCanvas()`
- `drawMap()` (path + build spots)
- `drawTowers()` (base + range when selected)
- `drawEnemies()` (body + hp bar)
- `drawProjectiles()`
- `drawEffects()` (optional slow tint/glow)
- `drawOverlay()` (game over)

## Update/Render Loop Design
- Use `requestAnimationFrame(loop)`.
- In `loop(timestampMs)`:
  - Compute `frameDelta = clamp(timestampMs - lastFrameMs, 0, maxFrameDelta)`.
  - Add to `accumulatorMs`.
  - While `accumulatorMs >= fixedStepMs` (e.g., 16.666):
    - `update(fixedStepMs)` (only when `phase === 'running'`)
    - subtract `fixedStepMs`.
  - `render()` every frame.
- Update order inside `update()` (important for stable behavior):
  1. `updateSpawner`
  2. `updateEnemies` (effects + movement + base arrival)
  3. `updateTowers` (choose targets based on latest positions)
  4. `updateProjectiles` (damage/effects)
  5. cleanup dead entities
  6. wave progression checks + HUD sync

## Step-By-Step Implementation Order
1. **HTML skeleton + HUD + canvas + restart button**.
2. **Base CSS layout** for centered game area and readable control panel.
3. **Core JS boot** (`init`, state object, RAF loop with fixed update step).
4. **Path and build spots rendering** (static map visualization first).
5. **Enemy entity + path-follow movement** (spawn one test enemy manually).
6. **Wave spawner + three enemy types + scaling**.
7. **Tower placement input + money spending + occupancy checks**.
8. **Tower targeting + projectile firing + hit detection**.
9. **Three tower type behaviors** (basic/sniper/slow effect).
10. **Economy updates** (kill rewards, insufficient funds feedback).
11. **Health/base damage + game over + restart flow**.
12. **HUD polish** (selected tower, wave state, clear button states).
13. **Balance pass** (ranges, costs, wave pacing) and edge-case hardening.
14. **Cross-browser sanity checks** (Chrome/Firefox/Safari local file open).

## Common Failure Points To Avoid
- **Frame-rate dependent logic**: always scale movement/cooldowns by `dtMs`.
- **Large delta spikes when tab refocuses**: clamp frame delta.
- **Mutating arrays while iterating**: mark `alive=false`, then filter cleanup pass.
- **Projectile targeting stale/dead enemies**: validate `targetEnemyId` each update.
- **Path overshoot bugs**: carry remaining distance across multiple segments in loop.
- **Slow effect stacking chaos**: define explicit policy (e.g., strongest slow wins, refresh duration).
- **Placement precision issues**: snap to predefined build spots, avoid freeform placement.
- **Wave soft-lock**: ensure next wave starts only after queue empty + enemies cleared.
- **State reset leaks on restart**: recreate arrays/ids/timers from scratch.
- **UI desync**: update HUD from state each update tick or after state-changing events.

## Keeping One HTML File Organized
- Split script with clear section headers in this order:
  1. Constants/config
  2. Mutable game state + factory
  3. Initialization + event binding
  4. Update systems (spawner/enemies/towers/projectiles/flow)
  5. Render systems
  6. Utilities (math, collision, id generator)
  7. Boot call (`init()`)
- Use small pure helper functions where possible; keep side effects centralized in system update functions.
- Keep type-like JSDoc comments for complex object shapes (`TowerInstance`, `EnemyInstance`) to preserve readability in plain JS.
- Avoid global sprawl by wrapping everything in an IIFE or module-like object inside `<script>`.

## Architecture Flow Diagram
```mermaid
flowchart TD
init[init] --> gameLoop[requestAnimationFrameLoop]
gameLoop --> fixedUpdate[fixedStepUpdate]
fixedUpdate --> spawnerSys[updateSpawner]
fixedUpdate --> enemySys[updateEnemies]
fixedUpdate --> towerSys[updateTowers]
fixedUpdate --> projectileSys[updateProjectiles]
fixedUpdate --> cleanupSys[cleanupAndWaveChecks]
gameLoop --> renderSys[renderFrame]
renderSys --> mapLayer[drawMap]
renderSys --> towerLayer[drawTowers]
renderSys --> enemyLayer[drawEnemies]
renderSys --> projectileLayer[drawProjectiles]
renderSys --> overlayLayer[drawOverlayAndHud]
input[domAndCanvasInput] --> placement[placeTower]
placement --> towerSys
cleanupSys --> economy[moneyHealthWaveState]
```
