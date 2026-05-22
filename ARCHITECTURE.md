# ARCHITECTURE.md — Word Game

A reference document describing how the application is structured, how its pieces communicate,
and the decisions behind the design. Read this alongside `AGENTS.md`.

---

## Big Picture

The app is a **single-page application (SPA) without a framework**. One HTML file acts as the
shell; JavaScript swaps visible sections in and out. There is no server, no build pipeline, and
no runtime dependencies — the entire app is static files served by GitHub Pages.

```
Browser
  └── index.html          ← shell, loads all modules
        ├── style.css      ← visual layer
        └── js/
              ├── ui.js        ← drives the DOM; the only file that touches HTML elements
              ├── game.js      ← owns all game state; pure logic, no DOM access
              ├── levels.js    ← static level data; no side effects
              └── storage.js   ← owns all localStorage access; no game logic
```

Data flows in one direction:

```
levels.js ──► game.js ──► ui.js ──► DOM
                 │
                 ▼
            storage.js ──► localStorage
```

`ui.js` is the only module allowed to read from or write to the DOM. `game.js` is the only
module allowed to hold mutable game state. `storage.js` is the only module allowed to touch
`localStorage`. `levels.js` is read-only data — it exports and never imports.

---

## Module Responsibilities

### `js/levels.js`
**What it owns:** The static definition of every level in the game.

- Exports a single constant array: `LEVELS`.
- Each entry is a plain object (see `AGENTS.md` for the full shape).
- Has no imports and no side effects — it is pure data.
- Contains a small hardcoded fallback list used when `assets/words.json` cannot be fetched.
- Nothing in this file changes at runtime.

### `js/storage.js`
**What it owns:** Reading from and writing to `localStorage`.

- Exports exactly seven functions (`loadProgress`, `saveProgress`, `loadHighScore`,
  `saveHighScore`, `loadSettings`, `saveSettings`, `resetAll`).
- All keys are namespaced under the prefix `wordgame_`.
- Every localStorage call is wrapped in `try/catch`; on failure the function logs a warning
  and returns a safe default so the rest of the app keeps running (important for private
  browsing mode).
- Contains zero game logic. It does not decide *when* to save — callers do.

### `js/game.js`
**What it owns:** All mutable game state and the rules that govern it.

- Holds a single `state` object (never exposed directly — accessed via exported functions).
- Exports the game API: `initGame()`, `loadLevel(id)`, `submitAnswer(input)`,
  `completeLevel()`, `getState()`.
- Calls `storage.js` functions to persist state changes; never touches `localStorage` directly.
- Has no knowledge of the DOM. It returns results and updated state; `ui.js` decides
  how to display them.
- Implements the answer-checking logic for each puzzle type (`anagram`, `missing_letter`,
  `definition`).

### `js/ui.js`
**What it owns:** Everything the user sees and interacts with.

- Imports from `game.js` and `storage.js`; calls their exported functions.
- Manages screen transitions: exactly one `<section id="screen-*">` is visible at a time,
  controlled by toggling the `.hidden` CSS class.
- Owns all `addEventListener` calls — keyboard, mouse, and touch.
- Reads `game.getState()` after every game action and re-renders the affected DOM nodes.
- Handles the loading screen while `assets/words.json` is being fetched.
- Does not contain game logic. If `ui.js` is making a gameplay decision, that logic belongs
  in `game.js`.

### `index.html`
**What it owns:** The document skeleton.

- Declares all `<section id="screen-*">` containers (home, game, level-complete, game-over).
- Loads all JS modules via `<script type="module" src="./js/ui.js">` — `ui.js` is the
  single entry point; it imports the rest.
- Contains no inline scripts and no inline styles.

### `style.css`
**What it owns:** Every visual rule in the application.

- Defines the CSS custom property palette on `:root`.
- Contains a `[data-theme="light"]` override block for the light theme.
- Sections mirror the HTML structure: reset → variables → layout → screens → components →
  animations → responsive breakpoints.

### `assets/words.json`
**What it owns:** The canonical word and puzzle dataset.

- Loaded once at startup via `fetch` inside `ui.js`.
- Its shape mirrors the `LEVELS` array in `levels.js`.
- On fetch failure, `game.js` falls back to the hardcoded list in `levels.js` automatically.

---

## State Model

Game state lives exclusively inside `game.js` as a private object. Its shape:

```js
{
  currentLevelId: 1,          // ID of the level currently being played
  completedLevels: [],        // Array of level IDs the player has finished
  totalScore: 0,              // Cumulative score this session / across sessions
  attemptsThisLevel: 0,       // Resets to 0 each time a new level loads
  hintUsed: false,            // Whether the hint has been revealed this level
  status: "idle"              // "idle" | "playing" | "level_complete" | "game_over"
}
```

`ui.js` never mutates this object directly. It calls a game function, then calls `getState()`
to read the new snapshot and re-render.

---

## Screen Flow

```
              ┌─────────────┐
   start ────►│  Home       │◄─── resetAll()
              └──────┬──────┘
                     │ Play / Continue
              ┌──────▼──────┐
              │  Game       │◄─────────────────────┐
              └──────┬──────┘                      │
           correct   │   wrong (maxAttempts hit)   │
              ┌──────▼──────┐   ┌───────────────┐  │
              │  Level      │   │  Show answer  │──┘  (retry or advance)
              │  Complete   │   └───────────────┘
              └──────┬──────┘
          last level │   more levels
                     │──────────────────────────────► Game (next level)
              ┌──────▼──────┐
              │  Game Over  │
              └─────────────┘
```

The `.hidden` class on each `<section>` controls visibility. Only one section is ever visible.
`ui.js` calls `showScreen(id)` which removes `.hidden` from the target and adds it to all others.

---

## Persistence Strategy

Progress is saved **immediately after every level completion**, not on a timer or on page unload.
This ensures data is never lost if the browser closes unexpectedly.

The three storage keys are independent so a corrupted settings value never breaks progress:

| Key | Written when | Read when |
|---|---|---|
| `wordgame_progress` | Level completes | App starts, Continue button clicked |
| `wordgame_highscore` | Level completes (if new high) | Home screen renders |
| `wordgame_settings` | Settings change | App starts |

On `resetAll()`, all three keys are deleted and the in-memory state in `game.js` is also reset,
so no stale data remains in memory.

---

## Answer Checking

Each puzzle `type` has its own checking function inside `game.js`:

| Type | How a correct answer is determined |
|---|---|
| `anagram` | Player's letters, sorted, match the target word's letters, sorted (case-insensitive) |
| `missing_letter` | Player's input fills the blank and the full word matches the target |
| `definition` | Player's input matches the target word (case-insensitive, trimmed) |

All comparison is case-insensitive. Leading/trailing whitespace is stripped before comparison.

---

## Adding a New Puzzle Type

1. Add a new `type` string to the level objects in `levels.js` (e.g. `"scrambled_sentence"`).
2. Add a corresponding `case` in the `checkAnswer(level, input)` function in `game.js`.
3. Add a rendering branch in `ui.js` inside `renderGameScreen(level)` to display the right input
   UI for that type.
4. No other files need to change.

---

## Adding More Levels

Edit `js/levels.js` and append new objects to the `LEVELS` array following the existing schema.
If you also maintain `assets/words.json`, add the corresponding entries there. No other files
need to change — `game.js` derives the total level count from `LEVELS.length` at runtime.

---

## Theme Switching

The theme is toggled by setting `document.documentElement.dataset.theme` to `"light"` or `""`.
`style.css` contains a `[data-theme="light"]` block that overrides the CSS custom properties.
The current theme preference is persisted in `wordgame_settings` via `storage.js`.

```js
// ui.js — toggling theme
document.documentElement.dataset.theme = newTheme;
saveSettings({ ...loadSettings(), theme: newTheme });
```

---

## Key Design Decisions

**Why no framework?** GitHub Pages serves static files with no build step. Keeping the stack
to plain HTML/CSS/JS means zero configuration, instant deployment on push, and no dependency
rot. The app is small enough that a framework adds more complexity than it removes.

**Why `type="module"`?** ES modules give us `import`/`export` without a bundler, enforce strict
mode automatically, and prevent globals from leaking between files. The tradeoff (no `file://`
loading) is acceptable because GitHub Pages always serves over HTTP.

**Why is `ui.js` the sole entry point?** A single `<script type="module">` tag in `index.html`
keeps the load order unambiguous. `ui.js` imports what it needs; the browser resolves the
dependency graph. No manual ordering of `<script>` tags required.

**Why save on level complete instead of `beforeunload`?** The `beforeunload` event is unreliable
on mobile browsers and is increasingly restricted. Saving eagerly on completion is simpler,
safer, and requires no special browser APIs.

**Why namespace localStorage keys?** The `wordgame_` prefix prevents accidental collisions with
other apps or libraries that might share the same origin (e.g. if you later add other tools to
the same GitHub Pages site).
