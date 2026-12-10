# Lemonade Tycoon — Implementation Plan

A browser-based lemonade stand management game built with **Phaser 3**, shipped as a
**single `index.html`** file. JavaScript dependencies are resolved through an
**import map** so the markup stays free of build tooling.

---

## 1. Goals & Constraints

| Requirement | Decision |
| --- | --- |
| Single file delivery | Everything (HTML, CSS, game code) lives in `index.html`. |
| No build step | Native ES modules + `<script type="importmap">`. |
| Game engine | Phaser 3 loaded from a CDN via the import map. |
| Playable loop | Buy supplies → set recipe/price → sell → review results → repeat. |
| Persistence | `localStorage` save/load so a run survives a refresh. |

Non-goals for v1: multiplayer, backend, sprite-sheet art pipelines, mobile
gesture polish beyond responsive scaling.

---

## 2. File Layout (inside `index.html`)

```
<!doctype html>
<html>
  <head>
    <meta charset / viewport>
    <title>Lemonade Tycoon</title>
    <style> … global CSS, canvas centering, font … </style>
    <script type="importmap">
      { "imports": { "phaser": "https://cdn.jsdelivr.net/npm/phaser@3.80.1/dist/phaser.esm.js" } }
    </script>
  </head>
  <body>
    <div id="game"></div>
    <script type="module">
      import Phaser from 'phaser';
      /* … all game code … */
    </script>
  </body>
</html>
```

Rationale: one file, zero bundling, and the import map is the standard way to use
bare specifiers (`phaser`) directly in the browser.

---

## 3. Game Design Summary

### Core loop (one day)
1. **Morning** — inventory is shown, player buys supplies.
2. **Setup** — choose recipe (lemons/sugar/ice per cup) and price per cup.
3. **Sell** — simulation advances through the day, customers arrive based on
   weather, recipe quality, price, and reputation.
4. **Evening** — day report (sales, revenue, costs, profit), then next day.

### Economy
- Wallet starts at **$20**.
- Supply prices fluctuate daily (±20%) and lean on weather.
- Revenue = `cupsSold × price`.
- Profit = revenue − today's supply spend.
- Bankruptcy (wallet < 0 and no stock) ends the run; a "Best Day" score persists.

### Demand model (deterministic per day + randomness)
```
baseDemand      = 20 + reputation * 2
weatherFactor   = { sunny: 1.3, cloudy: 1.0, rainy: 0.6, heatwave: 1.6 }
priceFactor     = clamp(1.5 - price / fairPrice, 0.1, 1.5)
qualityFactor   = 0.6 + 0.4 * recipeQuality   // 0..1 based on ingredient mix
cupsSold        = round(baseDemand * weatherFactor * priceFactor * qualityFactor * rand(0.85,1.15))
```
Ingredients consumed scale with `cupsSold`; leftover ice melts overnight.

### Reputation
- Increases slightly when customers are satisfied (quality high, price fair).
- Decreases on "too expensive / watery" outcomes.
- Drives the next day's `baseDemand`.

---

## 4. Technical Architecture

### Scenes (Phaser)
| Scene | Responsibility |
| --- | --- |
| `BootScene` | Load JSON/constants, generate placeholder textures, start `MenuScene`. |
| `MenuScene` | Title, New Game / Continue, best-day display. |
| `DayScene` | Main HUD-driven loop: buy, recipe, price, run simulation, report. |
| `GameOverScene` | Final stats, restart, save high score. |

Optionally split `DayScene` into sub-states implemented as a small finite-state
machine inside the scene instead of more Phaser scenes (simpler for v1).

### Suggested modules (still one file, organized by IIFE/namespace-free classes)
- **`GameState`** — plain serializable object: wallet, day, inventory,
  reputation, weather, settings, bestDay. Central place for save/load.
- **`Economy`** — pure functions for supply prices, demand, sales resolution.
- **`SaveManager`** — `localStorage` read/write with a version key.
- **`UIFactory`** — helpers to build panels, buttons, labels with consistent style.
- **Scene classes** — orchestrate state + UI; contain no economy math.

Keeping economy logic pure (no Phaser references) makes it testable and keeps
scenes thin.

### Data model
```js
const state = {
  version: 1,
  wallet: 20,
  day: 1,
  reputation: 1.0,          // 0..5
  weather: 'sunny',
  inventory: { lemons: 0, sugar: 0, ice: 0, cups: 0 },
  recipe:   { lemons: 2, sugar: 2, ice: 3 },   // per cup
  price: 1.0,
  bestDay: 0,
  history: [],              // per-day reports
};
```

### Rendering approach
- Use Phaser **Graphics** + generated textures (no external art required).
- Build UI from `Container`s (panel background + text + interactive zones).
- Use a virtual resolution (e.g. `960×640`) with `Scale.FIT` + `autoCenter` for
  responsiveness.
- Prefer DOM overlay only if text-heavy inputs are needed; otherwise Phaser text
  objects keep everything in one canvas.

### Input
- Buttons: `setInteractive` + pointer events.
- Buy/sell quantity: `+`/`−` buttons (no free-text entry in v1).
- Optional keyboard shortcuts (number keys for scenes, space to advance).

---

## 5. UI / Screen Breakdown

1. **Menu**
   - Title, tagline, `New Game`, `Continue` (disabled if no save), best-day badge.
2. **Day — Buy**
   - Wallet, day counter, weather icon + label.
   - Inventory table with market prices and +/− purchase controls.
   - "Advance to Setup".
3. **Day — Setup**
   - Recipe steppers (lemons, sugar, ice per cup) with live "quality" meter.
   - Price stepper with a "fair price" hint.
   - Estimated demand preview.
   - "Open for Business".
4. **Day — Selling**
   - Short animated tick (customers walking up, cups served) to sell the fantasy.
   - Can be skipped/accelerated.
5. **Day — Report**
   - Cups sold, revenue, supply cost, profit/loss, reputation change, new weather.
   - "Next Day" (or bankruptcy → `GameOverScene`).
6. **Game Over**
   - Days survived, total profit, best day, restart.

---

## 6. Implementation Phases (milestones)

### Phase 0 — Skeleton
- Create `index.html` with import map, Phaser boot config, empty `BootScene`.
- Confirm canvas renders and scales.

### Phase 1 — State & economy (engine-agnostic)
- Implement `GameState`, `Economy` functions (prices, demand, sales), and
  `SaveManager`.
- Validate with a few console assertions / a tiny self-test block behind a flag.

### Phase 2 — Main loop UI
- `DayScene` buy panel + recipe/price panels wired to state.
- Buttons mutate state and refresh labels.

### Phase 3 — Simulation & reports
- Resolve a day, show report, update wallet/reputation/weather, advance day.
- Handle ice melt, price fluctuation, bankruptcy check.

### Phase 4 — Menus & persistence
- `MenuScene`, `GameOverScene`, save/load, high score.

### Phase 5 — Polish
- Selling animation, tweened number counters, weather visuals, sound (optional).
- Responsive layout checks (desktop + mobile widths).
- Balance pass on starting cash, prices, demand factors.

---

## 7. Balancing Starting Numbers (tunable constants)

```js
const CONFIG = {
  startWallet: 20,
  baseDemand: 20,
  supplyBase: { lemons: 0.25, sugar: 0.15, ice: 0.10, cups: 0.05 },
  fairPrice: 1.25,
  weather: {
    sunny:   { factor: 1.3, icon: '☀️' },
    cloudy:  { factor: 1.0, icon: '☁️' },
    rainy:   { factor: 0.6, icon: '🌧️' },
    heatwave:{ factor: 1.6, icon: '🔥' },
  },
  iceMeltPerDay: 0.5,   // fraction of leftover ice lost overnight
  saveKey: 'lemonade-tycoon-save',
};
```
Expose these near the top so tuning never requires touching logic.

---

## 8. Persistence Details

- Save after each completed day and on scene transitions to menu.
- Shape: `{ version, state, savedAt }`.
- On load: validate `version`; if mismatched or corrupt, discard and start fresh
  (never crash the game on bad save data).
- High score stored alongside state; `bestDay` also shown on the menu.

---

## 9. Quality & Testing

- **Pure-logic self-checks**: a `runSelfTests()` function invoked only when
  `?test=1` is in the URL, asserting demand/sales invariants (non-negative cups,
  conserved ingredients, correct profit).
- **Manual checklist**: new game → buy → sell → report → save → refresh →
  continue → bankrupcy path.
- **Responsive check** at ~375px and ~1440px widths.
- No lint/typecheck tooling required (no build step), but keep code formatted and
  free of console noise in the shipped path.

---

## 10. Risks & Mitigations

| Risk | Mitigation |
| --- | --- |
| CDN unavailable / version drift | Pin exact Phaser version in import map; document alternative CDN. |
| File grows unwieldy in one file | Clear section banners + small classes; economy kept separate from scenes. |
| Balance feels unfair | All tunables in `CONFIG`; iterate via Phase 5 pass. |
| Bad save breaks boot | Defensive parse + version gate. |
| Mobile readability | Virtual resolution + `Scale.FIT`; large touch targets. |

---

## 11. Definition of Done

- `index.html` runs by opening directly (or via a static server) with no build.
- Full loop works: menu → buy → recipe/price → sell → report → next day.
- Save/continue and game-over/restart work.
- Best-day score persists and is shown.
- All game constants live in `CONFIG`; economy logic is pure and self-tested.
- Works on desktop and narrow mobile viewports.
