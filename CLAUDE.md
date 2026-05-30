# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Mohammed Rady — Athletic Transformation v5** is a zero-dependency, single-file Progressive Web App (PWA) for personal fitness tracking. The entire application lives in `index.html` (4,802 lines, ~292 KB).

There is no build step, no package manager, no test suite, and no CI/CD pipeline. To run the app, open `index.html` directly in a browser or serve it with any static file server (e.g. `python3 -m http.server`).

## Architecture

### Single-File Structure

All HTML, CSS, and JavaScript are embedded in `index.html` with this layout:

| Lines | Content |
|-------|---------|
| 1–10 | DOCTYPE, meta tags, PWA manifest (base64-encoded inline JSON) |
| 11–400 | `<head>` — Google Fonts imports |
| 400–1,700 | Inline `<style>` — ~1,300 lines of CSS |
| 1,700–1,752 | HTML body — tabs, modals, forms (thin shell; UI is mostly JS-rendered) |
| 1,753–4,800 | Inline `<script>` — ~3,000 lines of vanilla JS |

Section headers inside the JS use the pattern `// ══════ SECTION NAME ══════` to delimit logical areas.

### Data Layer — localStorage (6 keys, all versioned `_v5`)

| Key | Contents |
|-----|----------|
| `mrady_user_v5` | User profile: name, age, height, currentWeight, goalWeight, startDate |
| `mrady_settings_v5` | App settings: wakeTime, sleepTime, gymTime, waterGoal |
| `mrady_days_v5` | Object keyed by `YYYY-MM-DD`; each value is a `freshDay()` object |
| `mrady_pantry_v5` | Array of pantry items |
| `mrady_prs_v5` | Personal records keyed by exercise name |
| `mrady_ach_v5` | Achievements array |

The canonical day schema is produced by `freshDay()`. Any new tracked property must be added there and handled in the migration guard at startup.

### State Management

A single top-level `state` object holds:
- `user`, `settings`, `days` — mirrors of localStorage
- `today` — reference to `state.days[todayKey]`
- `currentDate` — drives the date navigator
- `installPrompt` — deferred PWA install event

All mutations go through setter helpers that call `localStorage.setItem` immediately. There is no reactive framework; UI updates are triggered by calling the relevant `render*()` function after a mutation.

### Rendering Model

Each tab owns one or more `render*()` functions (e.g. `renderToday()`, `renderMeals()`, `renderWorkout()`). They reconstruct their DOM section from scratch on each call using `innerHTML`. Tab switching calls `showTab(name)`, which hides all tabs, shows the selected one, then calls its render function.

### AI Integration

`askClaude(prompt)` and `askClaudeForMeal(context)` make direct `fetch` calls to the Anthropic API (`https://api.anthropic.com/v1/messages`). The API key is entered by the user in the Settings tab and stored in `mrady_settings_v5`. No key is hardcoded.

### PWA / Service Worker

The Service Worker is registered from a `Blob` URL created at runtime (no separate `.js` file). It uses a network-first, cache-fallback strategy. The PWA manifest is embedded as a base64 data URI in a `<link rel="manifest">` tag.

### CSS Conventions

The theme uses CSS custom properties defined on `:root`:
```
--text, --bg, --border, --orange, --cyan, --green, --red, --yellow, --purple
```
All colour references should use these variables, not hardcoded hex values.

### Naming Conventions

- Functions: `camelCase` (e.g. `renderMeals`, `saveEvent`, `logWeight`)
- Constants / DB keys: `UPPER_SNAKE_CASE` (e.g. `FOOD_DB`, `MEAL_PRESETS`)
- localStorage keys: `mrady_*_v5`

## Key Data Flows

**Adding a meal** → update `state.today.meals[type]` → call `saveDays()` → call `renderMeals()` / `renderToday()`.

**Logging weight** → `logWeight(value)` appends to `state.user.weightLog` → `saveUser()` → `renderProgress()`.

**Daily score** → recalculated in `calcDailyScore()` whenever habits are toggled; stored in `state.today.dailyScore`.

**Onboarding** → 3-step modal sets `state.user` and `state.settings` → `saveUser()` + `saveSettings()` → hides modal → `init()`.
