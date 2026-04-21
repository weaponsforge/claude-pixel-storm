# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the Game

Open `index.html` directly in a browser — no server, build step, or dependencies required. Works from `file://`.

```bash
# Windows — open in default browser
start index.html
```

To test changes, save the file and refresh the browser tab. There is no hot-reload.

## Repository Structure

This is a **no-dependency, single-file browser game** project. All game logic, rendering, audio, and styles live inside `index.html` as inline `<script>` and `<style>` blocks. There is no bundler, no npm, no modules (`import`/`export` are intentionally avoided since they require a server for `file://`).

## Architecture of `index.html`

The file is organized into named sections with `// ====` banner comments. Read order matches dependency order:

| Section | Key globals |
|---|---|
| Constants & Config | `W`, `H`, `PS`, `PALETTE`, `CONFIG`, `ENEMY_DEF`, `LEVELS` |
| Sprite Data | `SPR_PLAYER`, `SPR_GRUNT`, `SPR_TANK`, `SPR_SPEEDER`, `SPR_GUN`, `SPR_FLASH` |
| Bitmap Font | `FONT`, `drawText()`, `tw()`, `cx()` |
| Input | `Input` singleton |
| Audio | `Sound` singleton (Web Audio API) |
| Particles | `particles[]`, `spawnParticles()`, `updateParticles()`, `drawParticles()` |
| Entities | `Bullet`, `Player`, `Enemy` classes; `edgePos()` |
| Collision | `overlap()`, `collide()` |
| Wave Manager | `WM` singleton, `shakeTimer/shakeX/shakeY` globals |
| Background | `bgDots[]`, `cityBuildings[]`, `bgStars[]`; `initBg()`, `drawBg()`, `drawCity()`, `applyCRT()` |
| HUD | `drawHUD()` |
| Screens | `drawMenu()`, `drawPlaying()`, `drawLevelComplete()`, `drawGameOver()`, `drawWin()` |
| Scores | `getScores()`, `saveScore()` — persisted to `localStorage` key `pixelstorm_hs` |
| Game State | `GS` string (`MENU`\|`PLAYING`\|`LEVEL_COMPLETE`\|`GAME_OVER`\|`WIN`), `player` singleton |
| Main Loop | `loop(ts)` via `requestAnimationFrame` |

### Game Loop Flow

```
requestAnimationFrame(loop)
  └─ dt = capped delta (max 50ms to handle tab-switch spikes)
  └─ ctx.save() + optional camera shake translate
  └─ dispatch on GS:
       MENU          → drawMenu()
       PLAYING       → WM.update(dt) → drawPlaying() → check transitions
       LEVEL_COMPLETE→ updateParticles() → drawLevelComplete()
       GAME_OVER     → drawGameOver()
       WIN           → drawWin()
  └─ ctx.restore()
```

### Wave Manager (`WM`) State Machine

```
WAITING → SPAWNING → FIGHTING → LEVEL_DONE
   ↑_______________↗ (next wave resets to WAITING)
```

- `WAITING`: countdown pause, shows "WAVE N" overlay
- `SPAWNING`: spawns enemies one at a time on `wv().si` ms intervals until `wv().count` reached
- `FIGHTING`: waits for `enemies.length === 0`
- `LEVEL_DONE`: detected by main loop, transitions `GS` to `LEVEL_COMPLETE` or `WIN`

### Sprite System

Sprites are 2D arrays of `PALETTE` indices (0 = transparent). Drawn with `drawSprite(ctx, map, x, y, scale, alpha)` which calls `ctx.fillRect` per non-zero cell at `PS=3` (pixel scale). All positions use `Math.round()` to prevent sub-pixel blurring. `ctx.imageSmoothingEnabled = false` is set at init.

Player body is always drawn upright; the gun barrel is drawn in a `ctx.save()/rotate(aimAngle)/restore()` block centered on the player.

### Bitmap Font

`FONT` maps uppercase characters to 5-column arrays. Each column is a 7-bit integer where bit 0 = top pixel. `drawText(ctx, str, x, y, scale, color)` renders pixel-art text; `tw(str, scale)` returns pixel width; `cx(str, scale)` returns x for horizontal centering.

### Difficulty Scaling

Enemy stats scale per level in `Enemy` constructor:
- `hp = ceil(base_hp * (1 + (level-1) * 0.1))`
- `speed = base_speed * (1 + (level-1) * 0.05)`

Wave composition and spawn rate (`si` field in ms) are defined statically in the `LEVELS` array.

### Adding a New Enemy Type

1. Add entry to `ENEMY_DEF` with `hp`, `speed`, `radius`, `score`, `colors` (palette indices), `size` (sprite grid width)
2. Add sprite frames array (e.g. `SPR_NEWTYPE`)
3. Add sprite selection in `Enemy.draw()` (`frames` ternary chain)
4. Reference the new type string in `LEVELS` wave `types` arrays

### Adding a New Level

Append an object to `LEVELS`:
```js
{ waves: [
  { count: N, types: ['grunt','speeder','tank'], si: 600 },
  ...
]}
```
`si` is spawn interval in ms. Enemy HP/speed auto-scale based on array index.

## Git & GitHub

Remote: `https://github.com/weaponsforge/claude-pixel-storm`

**Commit and push after every meaningful unit of work** — a working feature, a bug fix, a visual improvement. Never accumulate multiple logical changes into one commit, and never leave completed work uncommitted. This ensures the project can always be rolled back to a known-good state.

Commit convention: `type: short description` (conventional commits style).
- `feat:` — new gameplay feature
- `fix:` — bug fix
- `refactor:` — restructuring without behavior change
- `polish:` — visual/audio improvements
- `docs:` — documentation only

```bash
git add index.html
git commit -m "feat: describe what changed and why"
git push
```

Always push immediately after committing — a local-only commit is not a safe save point.

## GitHub Pages

Live URLs (auto-deployed on every push to `master`):
- **https://weaponsforge.github.io/claude-pixel-storm** — Pixel Storm shooter (`index.html`)
- **https://weaponsforge.github.io/claude-pixel-storm/tictactoe.html** — Tic-Tac-Toe

Deployment is handled by `.github/workflows/deploy.yml` using the official GitHub Pages Actions (`actions/deploy-pages`). The workflow runs on every push to `master` and can also be triggered manually from the GitHub Actions tab. No build step — the repo root is uploaded as-is.
