# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A single-file web Tic Tac Toe game (`tictactoe.html`). Open it directly in any browser — no build step, server, or dependencies required.

## Architecture

All game logic, styles, and markup live in `tictactoe.html`:

- **CSS** — dark theme (`#1a1a2e` background), grid gaps styled white via `background: white` on `#board`, X's in red (`#e94560`), O's in yellow (`#f5c518`)
- **Board state** — flat 9-element array (`board[]`), indexed 0–8 left-to-right, top-to-bottom
- **Win detection** — `WINS` constant holds all 8 winning index triplets; checked after every move
- **Score** — persists across games in a `scores` object (`{X, O, T}`); resets only on page reload
