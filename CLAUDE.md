# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A collection of self-contained browser games and web experiments. Each project is a single HTML file with embedded CSS and JavaScript — no build step, no dependencies, no package manager.

## Running the Project

Open any `.html` file directly in a browser. There is no server required.

## Git Workflow

After every meaningful change, commit with a descriptive message and push to origin:

```
git add <file>
git commit -m "short imperative summary"
git push
```

Remote: `https://github.com/6ritesha/learncursor` (branch: `master`)

## Architecture

Each game/experiment lives in a single `.html` file containing:
- CSS in a `<style>` block in `<head>`
- HTML structure in `<body>`
- Vanilla JS in a `<script>` block at the end of `<body>`

No frameworks, no external dependencies. State is held in plain JS variables — no localStorage, no backend.

### tictactoe.html

- `cells[]` — flat 9-element array representing the board (indices 0–8, left-to-right, top-to-bottom)
- `WINS` — hardcoded list of all 8 winning index combinations
- `render()` — fully rebuilds the board DOM from `cells[]` on every move
- `scores` — object `{ X, O, D }` persisted in memory across rounds (resets on page reload)
