# PRD: Dark Mode / Light Mode Toggle — Memory Game

Last updated: 2026-05-09
Author: (auto-generated)

## Objective
Add a user-controlled Dark Mode / Light Mode toggle to the Memory Game web page to improve visual comfort, accessibility, and modern theming options. Users should be able to switch themes at runtime; the choice should persist across visits using localStorage and respect the user's system preference on first visit.

## Background
The Memory Game currently uses CSS custom properties for theming (`--primary-color`, `--background-color`, etc.). Adding a dark mode toggle will leverage these variables to invert or adjust colors for darker backgrounds and lighter foregrounds, improving usability in low-light settings and aligning with modern web patterns.

## Goals and success metrics
- Functional goals
  - Add a toggle control visible in the UI to switch between Dark and Light modes.
  - Persist the user's choice in `localStorage` and apply it on page load.
  - Default to the user's OS-level color scheme preference (using `prefers-color-scheme`) when no explicit choice exists.
  - Ensure all UI elements (cards, controls, modal, text) are readable and accessible in both themes.

- Non-functional goals
  - Lightweight implementation with minimal code changes (single-file update to `memory-game.html`).
  - Maintain existing keyboard accessibility and ARIA attributes.
  - No external dependencies.

- Success criteria
  - Toggle control present and functional on desktop and mobile widths.
  - Selected theme persists between page reloads and browser restarts.
  - Contrast ratios meet minimum WCAG AA guidance for normal text where possible (4.5:1 recommended for body text; for UI small labels target 3:1 as a minimum).
  - No regressions in existing features (gameplay, timer, scoring, keyboard interaction, modal behavior).

## Requirements
- User stories
  - As a player, I want to switch to dark mode so the game is easier to view at night.
  - As a player, I want the site to remember my chosen theme so I don't have to set it every time.
  - As an accessibility-conscious user, I want the theme switch to be keyboard-focusable and announced to assistive tech.

- Functional requirements
  1. Add a theme toggle control in the `.controls` area (e.g., a simple button or accessible switch) that toggles between dark and light themes when activated via mouse or keyboard (Enter/Space).
  2. Implement two theme palettes (light and dark) by extending or overriding the existing CSS custom properties in `:root` and `.dark-theme` (or similar class on `html`/`body`).
  3. Persist the selected theme in `localStorage` under a key like `memoryGameTheme` with values `light` or `dark`.
  4. On page load, apply the theme in the following order of precedence:
     - If `memoryGameTheme` exists, use that.
     - Otherwise, use `window.matchMedia('(prefers-color-scheme: dark)')` to decide.
     - If neither, default to `light`.
  5. The toggle should reflect the current theme state (e.g., toggle text/icon or `aria-pressed` state) and use `aria-` attributes for accessibility.
  6. The modal and dynamic content (moves/timer/rating) must be readable in both themes.

- Accessibility requirements
  - The toggle must be reachable via Tab and activated via Enter/Space.
  - Provide `aria-pressed` or `role=