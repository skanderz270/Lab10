# AGENTS.md — Word Game (GitHub Pages)

This file instructs GitHub Copilot on how to build, structure, and extend this project.
Read it fully before writing any code.

---

## Project Overview

A **browser-based word game** built with plain HTML, CSS, and JavaScript.
No build step, no frameworks, no bundlers — just static files served directly by GitHub Pages.
Player progress and levels are persisted in `localStorage`.

---

## Hosting & Deployment

- **Platform:** GitHub Pages
- **Branch:** `main` (or `gh-pages` if configured separately)
- **Entry point:** `index.html` at the repository root
- **No build step:** All files are static. Do not introduce npm, Webpack, Vite, or any bundler.
- **Paths:** Use relative paths (`./style.css`, `./js/game.js`) everywhere — never absolute paths starting with `/`, as GitHub Pages serves from a subdirectory by default.

---

## File Structure

```
/
├── index.html          # Main game UI shell
├── style.css           # All styles (no CSS frameworks)
├── js/
│   ├── game.js         # Core game logic (state machine, win/loss, scoring)
│   ├── levels.js       # Level definitions and difficulty progression
│   ├── storage.js      # All localStorage read/write — single source of truth
│   └── ui.js           # DOM manipulation, rendering, event listeners
├── assets/
│   └── words.json      # Word list / puzzle data (loaded via fetch)
└── AGENTS.md           # This file
```

Do not create additional top-level HTML pages. All screens (menu, game, results) are rendered
dynamically inside `index.html` by `ui.js` showing/hiding sections or swapping content.

---

## Game Design

### Core Loop
1. Player is shown a word puzzle at their current level.
2. Player inputs an answer (typed or click-based).
3. On success → award points, unlock next level, auto-advance.
4. On failure → show hint or allow retry (configurable per level).
5. Progress is saved immediately after every level completion.

### Levels
- Levels are defined in `js/levels.js` as an exported array of objects.
- Each level object shape:
  ```js
  {
    id: 1,                  // Unique level number (1-based)
    type: "anagram",        // Puzzle type: "anagram" | "missing_letter" | "definition"
    word: "PLANET",         // The target word (uppercase)
    hint: "Orbits a star",  // Optional hint string
    pointValue: 10,         // Points awarded for completion
    maxAttempts: 3          // Attempts before showing answer (0 = unlimited)
  }
  ```
- Add at least 20 levels across 3 difficulty tiers: easy (1–7), medium (8–14), hard (15–20).

### Scoring
- Points are awarded per level based on `pointValue` and speed (optional time bonus).
- A running total score is shown in the HUD at all times.
- High score is also tracked and saved separately.

---

## localStorage Schema

All persistence is handled exclusively in `js/storage.js`. No other file should read or write
`localStorage` directly. Use the following key namespace: `wordgame_`.

```js
// Keys and their value types:
"wordgame_progress"   // JSON: { currentLevel: 3, completedLevels: [1, 2], totalScore: 45 }
"wordgame_highscore"  // JSON: { score: 120, date: "2025-05-19" }
"wordgame_settings"   // JSON: { soundEnabled: true, theme: "dark" }
```

`storage.js` must export these functions (and no others):
```js
export function loadProgress() {}        // Returns progress object or default
export function saveProgress(data) {}    // Writes progress object
export function loadHighScore() {}       // Returns highscore object or null
export function saveHighScore(score) {}  // Saves if score > existing high score
export function loadSettings() {}        // Returns settings or defaults
export function saveSettings(data) {}    // Writes settings object
export function resetAll() {}            // Clears all wordgame_ keys (used by Reset button)
```

Always wrap localStorage calls in try/catch to handle private browsing mode or quota errors
gracefully — log a console warning and continue with in-memory state.

---

## JavaScript Rules

- **No ES modules with `import/export` in the browser** unless all files use `type="module"` in
  `index.html` script tags. Pick one approach and be consistent.
- **Recommended:** Use `type="module"` on all `<script>` tags in `index.html` and use
  `import`/`export` syntax throughout.
- Do not use `var` — use `const` and `let` only.
- Do not use jQuery or any external JS library unless the user explicitly approves it.
- Keep each JS file focused on its single responsibility (see File Structure above).
- Game state lives in `game.js` as a plain object. Never store game state in the DOM.

---

## HTML Rules

- `index.html` contains the full page shell: `<header>`, `<main>`, `<footer>`.
- Use semantic HTML5 elements (`<section>`, `<article>`, `<button>`, `<input>`, `<label>`).
- All interactive screens (home menu, active game, level complete, game over) exist as
  `<section id="screen-*">` elements that are shown/hidden via a CSS class (e.g., `.hidden`).
- Do not hard-code level content in HTML — render it dynamically from `levels.js`.
- Include `<meta name="viewport" content="width=device-width, initial-scale=1">` for mobile.

---

## CSS Rules

- All styles in a single `style.css` — no `<style>` blocks in HTML, no inline styles in JS.
- Use CSS custom properties (variables) for the color palette and spacing scale:
  ```css
  :root {
    --color-bg: #0f0f0f;
    --color-surface: #1a1a1a;
    --color-primary: #f5c518;
    --color-text: #e8e8e8;
    --color-muted: #888;
    --radius: 8px;
    --gap: 1rem;
  }
  ```
- Default theme is **dark**. A light theme variant can be toggled by adding a `data-theme="light"`
  attribute to `<html>` and overriding variables.
- The layout must be responsive and usable on mobile (min width 320px) and desktop.
- Avoid CSS frameworks (Bootstrap, Tailwind, etc.).

---

## UI / UX Requirements

- **HUD (always visible during gameplay):** current level, score, high score.
- **Home screen:** game title, "Play" button, "Continue" button (disabled if no saved progress),
  "Reset Progress" button with a confirmation step.
- **Game screen:** puzzle display, input area, submit button, hint toggle, attempt counter.
- **Level complete screen:** points earned, animated feedback, "Next Level" button.
- **Game complete screen:** final score, high score comparison, "Play Again" button.
- All buttons must be keyboard accessible (focusable, Enter/Space activates).
- Show a loading state if `words.json` is being fetched (spinner or "Loading…" text).

---

## Words / Puzzle Data

- `assets/words.json` is fetched once on startup and cached in memory.
- Format: an array of word objects that mirrors the level schema in `levels.js` (levels.js can
  alternatively import the JSON directly if using ES modules).
- If fetch fails, fall back to a small hardcoded word list in `levels.js` so the game still works
  offline / without a server.

---

## GitHub Pages Gotchas

- `fetch('./assets/words.json')` works when served over HTTP but **fails when opened as a local
  `file://` URL**. The fallback word list in `levels.js` handles this case.
- Never use `document.domain` or features that require a server-side origin.
- All asset filenames are lowercase with hyphens — no spaces, no uppercase — to avoid
  case-sensitivity issues on Linux servers.

---

## What Copilot Should Build First (Ordered)

1. `index.html` — full shell with all screen sections and script tags
2. `style.css` — variables, reset, layout, all screen styles, responsive rules
3. `js/storage.js` — localStorage helpers with error handling
4. `js/levels.js` — 20 levels across 3 difficulty tiers
5. `assets/words.json` — matching word/puzzle data
6. `js/game.js` — state machine: `initGame()`, `loadLevel()`, `submitAnswer()`, `completeLevel()`
7. `js/ui.js` — screen switching, HUD updates, event listeners, input handling

Build and verify each file before moving to the next. Do not skip to `ui.js` before `game.js`
is complete.

---

## Out of Scope (Do Not Add)

- No user accounts or server-side APIs
- No third-party analytics or tracking scripts
- No CSS frameworks or UI component libraries
- No TypeScript (plain `.js` files only)
- No service workers or PWA manifest (can be added later)
- No multiplayer features
