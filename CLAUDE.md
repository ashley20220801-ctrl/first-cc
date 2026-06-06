# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Single-file Pomodoro timer app. Everything lives in `pomodoro.html` — no build tools, no dependencies, no package manager. Open the file in a browser to run.

## Architecture

### State Model

The timer is driven by a `state` object with these fields:

- `mode` — `'work'` | `'shortBreak'` | `'longBreak'`
- `timeRemaining` — seconds, counts down each tick
- `isRunning` — boolean
- `endTimestamp` — `Date.now() + timeRemaining*1000`, set on start; used for drift correction
- `completedToday` — number of work sessions finished today (persisted via sessionLog)

**Cycle logic**: `work → shortBreak → work → ... → longBreak` (every Nth work session, where N = `settings.longBreakInterval`). The transition is driven by `getNextMode()`, which checks `completedToday % longBreakInterval === 0` for long break eligibility. `commitWorkCompletion()` increments `completedToday` and is called exactly once per work-session completion (in `onComplete()`), before `getNextMode()`.

### Timer Drift Correction

Two mechanisms guard against `setInterval` drift and browser background throttling:

1. **Periodic check** (every 30s in `tick()`): recomputes `timeRemaining` from `endTimestamp - Date.now()`, corrects if drift > 1s.
2. **Visibility change**: when the tab becomes visible again, immediately syncs remaining time from `endTimestamp`.

### Circular Progress Ring

SVG circle with `stroke-dasharray`/`stroke-dashoffset`. Circumference = `2π × 135` ≈ 848.23. The offset is `circumference × (1 - remaining/total)`, so a full ring = 0 offset, empty ring = full circumference offset. The SVG container is rotated `-90deg` so progress starts at 12 o'clock.

### Web Audio Chime

Three-note ascending arpeggio (C5→E5→G5) using `OscillatorNode` + `GainNode`. `AudioContext` is lazily created on first user gesture to comply with browser autoplay policies. Each note starts 0.18s apart with an exponential decay envelope.

### Persistence

- `localStorage` key `pomodoro-settings` — all 7 settings as JSON
- `localStorage` key `pomodoro-log` — array of `{date, type, duration}` entries (capped at 200)
- On init, `completedToday` is computed by filtering today's entries from the log

## How to Run

```bash
open pomodoro.html
```

Or for a chromeless window experience:

```bash
open -a "Google Chrome" --args --app="file://$(pwd)/pomodoro.html"
```
