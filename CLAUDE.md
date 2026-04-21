# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

A single-page Pomodoro / focus timer built as a static site in vanilla HTML/CSS/JS. There is no build step, no bundler, no package manager, and no test suite. The entire app is three files: `index.html`, `script.js`, `styles.css`.

## Running the app

Open `index.html` directly in a browser, or serve the directory with any static file server (e.g. `python3 -m http.server`). There are no dependencies to install — `package.json` is present but empty (whitespace only), and there are no npm scripts.

## Architecture

- `index.html` — markup for the timer, mode toggles, theme toggle, and the task-entry modal. Loads Google Fonts (Inter), `styles.css`, and `script.js` (no module system; plain `<script src>`).
- `script.js` — all runtime logic. Global `let` state: `timeLeft`, `timerId`, `isWorkTime`, `tasks`. DOM elements are grabbed once at the top by `getElementById`. Event listeners are wired at the bottom of the file during initial load. The timer uses `setInterval` with a 1-second tick; on hitting zero it flips `isWorkTime` and resets `timeLeft` to 25 min (work) or 5 min (break).
- `styles.css` — theming via CSS custom properties on `:root[data-theme="light|dark"]`. `script.js` toggles the `data-theme` attribute on `document.documentElement` and persists the choice in `localStorage` under the key `theme`. Initial theme falls back to the `prefers-color-scheme` media query when no preference is stored.

Key behavioral detail: `startTimer()` is gated on `tasks.length > 0`. If no tasks are entered, it shows the task modal instead of starting; the modal's submit handler populates `tasks`, renders them into `#task-list`, and then calls `startTimer()` again. `resetTimer()` clears the task list along with the timer.

## Stub files to be aware of

These files exist but are empty (or effectively empty) and are **not** wired into the app:

- `src/App.jsx` — empty. There is no React build configured; do not assume a React toolchain exists.
- `package.json` — contains a single space, not valid JSON. Don't run `npm install` against it; initialize it properly first if npm tooling is actually needed.
- `README.md`, `TODO.md` — empty placeholders.

If a task genuinely requires introducing a framework or build step, confirm the direction with the user before scaffolding — the current codebase is intentionally dependency-free.

## Conventions

- Keep the app buildless. Prefer editing `script.js` / `styles.css` / `index.html` directly over adding tooling.
- DOM element references live at the top of `script.js`; event listener wiring lives at the bottom. New handlers should follow the same split.
- Theme-aware colors must be expressed through the CSS variables defined in `:root[data-theme="..."]` blocks, not hard-coded (the one exception already in the file is the purple `#8B5CF6` used for `#rest.active`).
