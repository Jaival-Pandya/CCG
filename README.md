# 🌆 COOL CODING GAME

[![Architecture](https://img.shields.io/badge/architecture-zero--build%20HTML5%20%2B%20JS-blue)](#what-makes-it-different)
[![Topic](https://img.shields.io/badge/topic-Deep%20Learning%20%26%20Neural%20Architectures-green)](#modules--world-map-breakdown)
[![Runtime](https://img.shields.io/badge/runtime-100%25%20offline%20%7C%20no%20API%20key-orange)](#run-it-locally)

**COOL CODING GAME (CCG) is an open-world, offline-first educational RPG that turns Deep Learning & Neural Architectures into a playable 2D living city.**

Passive lecture slides make dense neural-network concepts (backpropagation, CNN filters, LSTMs, attention, and model deployment) hard to retain. CCG places 26 interactive topic sites, rare Python/PyTorch code snippets, 130 randomized multiple-choice questions, and 5 boss duels inside a `160 × 110` tile world with AI traffic, wandering citizens, destructible trees and street lamps, a 24-hour day/night cycle, weather, and synthesized car radio. **Zero build step, zero external assets, zero backend, and no API key required.**

**Built with:** HTML5 Canvas, CSS3, classic ES5-compatible JavaScript (`data/` + `engine/`), Web Audio API, and `localStorage`.

**Contents:** [Problem statement & solution alignment](#problem-statement--solution-alignment) · [Try it in 2 minutes](#try-it-in-2-minutes) · [What makes it different](#what-makes-it-different) · [Verification & codebase metrics](#verification--codebase-metrics) · [Run it locally](#run-it-locally) · [Controls](#controls) · [Limitations](#limitations-please-read) · [More detail](#more-detail)

---

## Problem Statement & Solution Alignment

The goal of CCG is **interactive, zero-friction mastery of Deep Learning & Neural Architectures** with complete separation between world and learning data and game-engine machinery:

1. **Zero-Friction Access:** Students should be able to launch the full game by double-clicking `index.html` from a file explorer—no Node.js, bundler, or local server required.
2. **End-to-End Topic Coverage:** Every module of Deep Learning & Neural Architectures needs structured lessons, code examples, randomized knowledge checks, and a boss duel.
3. **Engaging Living World:** Exploration between study sites should feel alive—stabilized driving at slow or fast speeds, AI traffic, destructible props, dynamic day/night lighting, rain/thunder, and synthesized radio.
4. **Clean Data/Engine Separation:** Contributors should be able to edit map coordinates, traffic routes, or topic questions in `data/` without touching rendering or physics code in `engine/`.

### Requirement-to-Codebase Traceability

| Requirement | Implemented Solution / Feature | Verified Codebase Implementation |
|---|---|---|
| Zero-build `file://` & HTTP execution | Ordered classic `<script>` tags (non-ES-module) loading `data/` before `engine/` | [`index.html`](index.html), [`css/style.css`](css/style.css) |
| 5-module Deep Learning & Neural Architectures track (26 sites, 130 MCQs, Python snippets) | Per-module lesson scripts, randomized MCQ banks, dialogue sheet, and quiz modal | [`data/unit1.js`](data/unit1.js)–[`data/unit5.js`](data/unit5.js), [`engine/dialogue.js`](engine/dialogue.js), [`engine/quiz.js`](engine/quiz.js) |
| Open-world layout, river/bridge & deterministic decor | `160 × 110` tile map (`seed: 20241023`), north/south road grid, 4 traffic loops, 4 parked cars | [`data/world-map.js`](data/world-map.js), [`engine/world.js`](engine/world.js), [`engine/sprites.js`](engine/sprites.js) |
| Stabilized driving & destructible city objects | Slow/Road/Fast tiers, lane assist, sub-stepped OBB collisions; trees become stumps, lamps lose night glow | [`engine/vehicles.js`](engine/vehicles.js), [`engine/player.js`](engine/player.js) |
| Unit boss duels (5 hearts each) | Gate unlocked after clearing all sites in a unit; 5-heart quiz duel with zero defeat penalty | [`engine/boss.js`](engine/boss.js) |
| Living-city atmosphere (clock, weather, NPCs, radio) | 24h day/night tinting + headlights, rain/lightning/thunder, wandering citizens, 3 synthesized radio stations | [`engine/daynight.js`](engine/daynight.js), [`engine/weather.js`](engine/weather.js), [`engine/npc.js`](engine/npc.js), [`engine/radio.js`](engine/radio.js), [`engine/audio.js`](engine/audio.js) |
| Radar, pause map & versioned autosave | Live corner radar, click-to-waypoint pause map (`M`), and `localStorage` persistence (`cool-coding-game-dlna-v8`) | [`engine/minimap.js`](engine/minimap.js), [`engine/hud.js`](engine/hud.js), [`engine/save.js`](engine/save.js) |

---

## Try It in 2 Minutes

Open [`index.html`](index.html) directly in any modern browser (or serve locally with `python3 -m http.server`).

1. **Launch & Spawn.** Click **▶ NEW GAME** on the title screen to spawn in **Perceptron Meadows** (south bank) at tile `(76, 100)` with your first parked car nearby at `(79, 104)`.
2. **Walk & Drive.** Roam on foot with `WASD` / Arrow keys (`SHIFT` to sprint), or press `F` next to the parked car to enter and drive (`W/S` gas/reverse, `A/D` steer, `SHIFT` boost, `G` or `C` slow gear, `SPACE` handbrake).
3. **Clear Your First DLNA Site.** Head to **ML to DL Evolution** (`u1l1` at `(74, 90)`) and press `E` to interact. Read PY's dialogue and Python snippet (or toggle **💤 LAZY** to auto-advance), then answer the randomized MCQs (`1–4` or click).
4. **Test Living-City Systems.** While driving, press `R` to cycle the 3 synthesized radio stations, `H` to honk citizens out of the way, `M` to open the full city map and click anywhere to set a waypoint, and ram a tree or street lamp to see debris particles and persistent world damage.
5. **Defeat the Unit I Boss & Cross the Bridge.** Clear all 5 sites in Unit I to unlock **PERCEPTRON GOLEM** (`🗿` at `(96, 64)`), defeat it in a 5-heart quiz duel, and drive north across the wooden bridge (`cols 76–81`) into **Tensor Metropolis**.

---

## What Makes It Different

| Mechanism | What it guarantees | What it does **not** guarantee |
|---|---|---|
| **Classic `<script>` Zero-Build Architecture** | Runs directly via `file://` or any static HTTP server with zero dependencies or build tools | Static TypeScript type-checking or ES-module tree-shaking |
| **Deterministic Seeded World (`seed: 20241023`)** | Identical forest, flower, lamp, and house placement on every fresh load across browsers | Procedural infinite maps or user-editable map persistence beyond broken trees/lamps |
| **Sub-Stepped OBB Vehicle Physics (`vehicles.js`)** | Speed-attenuated steering, angular damping, road-lane assist, and safe car-exit checks (`World.canMove`) so the hero never exits into water or walls | Realistic multi-axle vehicle simulation or multiplayer physics sync |
| **Procedural Web Audio & Canvas Sprites** | 100% self-contained SFX, engine hum, thunder, and 3 radio stations with zero external `.mp3`/`.png` assets | Studio-recorded voiceovers or hardware-accelerated WebGL shaders |

### Architectural Invariants

- **Strict Data/Engine Separation:** `data/world-map.js` and `data/unit1.js`–`unit5.js` hold all coordinates, routes, lessons, and questions; `engine/*.js` holds only reusable machinery.
- **Load-Time Map Integrity Check:** `data/world-map.js` runs an immediate `validate()` IIFE on load, logging `[world-map]` errors to the console if any location has a duplicate ID, sits out of bounds, overlaps the river (`rows 52–58`), or violates expected per-unit counts (`5, 5, 5, 5, 6`).
- **Versioned Autosave (`save.js`):** Progress is stored under `localStorage` key `cool-coding-game-dlna-v8` with `FORMAT = 4` (XP, cleared sites, defeated bosses, player position, clock, weather, car positions, broken trees/lamps, and active waypoint). Unknown or mismatched save formats are safely ignored.

---

## Verification & Codebase Metrics

All counts below are verified directly against the repository files:

- **Source Footprint:** **25** source files totaling **5,100** lines (`index.html`: 173, `css/style.css`: 389, `data/*.js`: 971 across 6 files, `engine/*.js`: 3,567 across 17 files).
- **World & Traffic:** `160 × 110` tile grid (`5120 × 3520 px` at `32 px/tile`), **4** AI traffic patrol routes, **4** parked cars (`1` start car + `3` parked cars), and **2** major regions (**Perceptron Meadows** & **Tensor Metropolis**) connected by a single bridge (`cols 76–81`).
- **Deep Learning & Neural Architectures Content:** **5** modules, **26** topic locations (`5 + 5 + 5 + 5 + 6`), **130** MCQs (`25 + 25 + 25 + 25 + 30`), and **5** boss arenas (**5** hearts each).
- **Synthesized Radio:** **3** procedural stations in `engine/radio.js` (`GRADIENT FM 101.5`, `TENSOR WAVE 88.3`, `LATENT LO-FI 91.0`).
- **Runtime Validation:** `validate()` in `data/world-map.js` checks location IDs, bounds, river exclusion, and unit counts on every page load.

---

## Run It Locally

No build, no package manager, and no backend needed:

- **Direct launch:** Open `index.html` directly in your browser.
- **Local HTTP server (optional):**
  ```bash
  python3 -m http.server
  ```
  Then open `http://localhost:8000` in your browser.

---

## Controls

| Action | Keys / UI |
| --- | --- |
| Walk | `WASD` / Arrow keys · **`SHIFT`** to sprint (touch D-pad appears automatically on touch devices) |
| Interact / advance dialogue | `E` / `ENTER` / `SPACE` · `1–4` to answer MCQs · `ESC` to skip |
| **Drive a car** | **`F`** enter/exit · `W/S` gas & reverse · `A/D` steer |
| **Speed & Brake** | **`SHIFT`** fast boost (`385`) · **`G`** toggle slow gear (`135`, or hold **`C`**) · **`SPACE`** handbrake |
| Horn | **`H`** (citizens hop aside!) |
| Radio | **`R`** cycles 3 synthesized stations while driving |
| City map | **`M`** — click anywhere to set a waypoint (`M` / `ESC` to close) |
| HUD Panel | `🗺` map · `🚗` car · `📻` radio · `📢` horn · `💤 LAZY` auto-advance · `🔊` sound · `❓` help · `🗑️` reset save |

---

## Limitations (please read)

- **No automated test suite:** There is no unit/integration test runner (`npm test` / `pytest`); verification relies on the `data/world-map.js` load-time `validate()` console check and manual browser playtesting.
- **Client-side only (`localStorage`):** Saves live locally in your browser under `cool-coding-game-dlna-v8`. Clearing browser storage erases progress, and there is no server sync, user accounts, or leaderboard.
- **Classic global-script architecture:** Scripts share global scope via IIFE modules in a fixed `<script>` load order inside `index.html` to preserve `file://` compatibility, which means there is no static type-checking or module bundler.
- **Fixed learning content:** Lessons and quizzes are hardcoded to the 5 Deep Learning & Neural Architectures modules in `data/unit1.js`–`unit5.js` and cannot be authored in-app.
- **Web Audio gesture policy:** Modern browsers require a user click/keypress (such as clicking **▶ NEW GAME**) before Web Audio SFX, engine hum, and radio synthesis can start.

---

## More Detail

<details>
<summary><b>Architecture & File Layout</b> (Mermaid diagram + directory tree)</summary>

```mermaid
flowchart LR
  subgraph Data["data/ (World & Deep Learning Content)"]
    WM["world-map.js<br/>(160x110 map, 26 sites, 5 bosses, validate())"]
    U["unit1.js .. unit5.js<br/>(lessons, Python snippets, 130 MCQs)"]
  end
  subgraph Engine["engine/ (Game Machinery)"]
    LOOP["main.js<br/>(game loop, rendering, mission flow)"]
    WORLD["world.js + sprites.js + daynight.js + weather.js"]
    PHYS["player.js + vehicles.js + npc.js + input.js"]
    UI["hud.js + minimap.js + dialogue.js + quiz.js + boss.js"]
    SYS["audio.js + radio.js + save.js"]
  end
  Data --> Engine
  Engine --> DOM["index.html + css/style.css<br/>(Canvas + HUD + Modals)"]
  SYS <--> LS[("localStorage<br/>cool-coding-game-dlna-v8")]
```

```
index.html            ← shell + classic script load order
css/style.css         ← HUD, radar, map, letterbox, rain, mission splash

data/                 ══════ THE WORLD & LEARNING CONTENT ══════
  world-map.js        ← 26 DLNA sites, 5 bosses, roads, traffic routes, parked cars
  unit1.js … unit5.js ← Units I–V lessons, rare Python snippets, 130 MCQs

engine/               ══════ THE MACHINERY ══════
  main.js             game loop, rendering, cinematics, mission flow
  world.js            tile map builder, destructible trees/lamps, road detection
  sprites.js          pre-rendered tiles, stumps, broken lamps, cars, citizens
  player.js           walking, sprint, car-hull collision, smooth driving camera
  input.js            keyboard + touch + driving speed/brake controls
  vehicles.js         stabilized car physics, OBB collisions, debris, AI traffic
  npc.js              wandering citizens with DLNA tips & safe car bump scatter
  daynight.js         24h clock, dusk/dawn tints, night darkness
  weather.js          rain events, lightning, thunder
  radio.js            3 synthesized DLNA radio stations
  minimap.js          radar + full pause map + waypoints
  audio.js            Web Audio SFX, engine hum, thunder, stings
  hud.js  dialogue.js  quiz.js  boss.js  save.js
```

</details>

<details>
<summary><b>Modules & World Map Breakdown</b> (5 modules, 26 sites, 130 MCQs, 5 bosses)</summary>

| Module | Topic | Region | Sites | MCQs | Boss |
| --- | --- | --- | ---: | ---: | --- |
| **Module I** | Deep Learning Fundamentals | Perceptron Meadows (South) | 5 | 25 | 🗿 `PERCEPTRON GOLEM` |
| **Module II** | Convolutional Neural Networks | Tensor Metropolis (North-West) | 5 | 25 | 🐙 `KERNEL KRAKEN` |
| **Module III** | Recurrent Neural Networks | Tensor Metropolis (North Centre-West) | 5 | 25 | 👻 `GRADIENT WRAITH` |
| **Module IV** | Advanced Neural Architectures | Tensor Metropolis (North Centre-East) | 5 | 25 | 👹 `LATENT OGRE` |
| **Module V** | Model Optimization & Deployment | Tensor Metropolis (East) | 6 | 30 | 🐉 `OVERFIT DRAGON` |

</details>
