# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

"My Little Garden": a browser game for kids aged 3–7. Kids plant fruits and vegetables, water them and give them sun, pick them into a basket, and fend off farm animals that sneak snacks. It has 6 levels plus a free-play garden.

The whole game is a single self-contained `index.html` (HTML, CSS and vanilla JS). It has no build step, no dependencies, and no asset files: sounds use the Web Audio API, the voice uses `speechSynthesis`, and the graphics are emoji plus inline SVG.

## Running

- Open `index.html` directly, or use the `garden` config in `.claude/launch.json`, which runs `python -m http.server 8765`.
- Use the server for testing in the browser pane. A `file://` preview there renders as a static snapshot and scripts don't run.
- There are no tests or linter. To verify, drive the page with JS in the browser pane: call `startLevel(i)` or `startFree()`, dispatch `pointerdown` events on `.plant` and `#soil`, and read `state`, `animals` and `prog`.
- Set `muted = true` before scripted tests.

## Testing caution

The free-play garden is saved to `localStorage` under the key `garden`. Back it up before overwriting `state` in a test, and restore it afterwards, so you don't wipe the user's garden.

Other keys:
- `levelStars`: stars earned per level, which also controls unlocking.
- `tutDone`: whether the first-run tutorial has been shown.

## Architecture (sections of the `<script>`, marked `// ---------- name ----------`)

**Content tables**
- `NAMES` is the seed list. Every seed is food (`FRUIT === SEEDS`).
- `WALKERS`, `ANIMAL_NAMES` and `ANIMAL_SOUND` define the animals.
- The user asked for food plants only, and only farm animals that eat fruits and vegetables.

**State**
- `state = { plants: [{type, x%, stage 0-3, thirst, sunless, dead}], basket }`.
- `render()` rebuilds `#soil` from `state` and calls `save()` and `updateHud()`.
- `save()` only persists in free mode (`mode === 'free'`). In a level, `mode` is the level index.

**Clocks** (1-second `setInterval`s, paused by `paused()` while the menu or win screen is open, or by `tutOn`)
- Thirst: plants go thirsty, then wilted, then dead (🍂).
- Sun: after `NEED_SUN` seconds the plant starts going grey (the `--pale` CSS variable).
- Snack: an animal goes to a ripe food and eats it.
- Thresholds are mutable `let`s. `Infinity` disables a mechanic.

**Levels**
- `LEVELS[]` and `FREE` are configs: `{seeds, goal, thirst, sun, snack, rush, walk, visit, herd, max}`.
- `applyConfig()` copies a config into the globals (`THIRSTY`, `NEED_SUN`, `SNACK_EVERY`, `RUSH`, `WALK`, `MAX_ANIMALS`, `seedList`, …).
- `goal` is either `{any: n}` or `{emoji: count}`.
- `onPicked()` updates the goal progress, and `winLevel()` awards stars as 3 − `losses` (dead or eaten plants), with a minimum of 1.

**Animals**
- Each animal is drawn as SVG in `ART[emoji]()`, facing left in a 120×90 viewBox. Legs are `.leg.a` / `.leg.b` groups, swung by CSS while the animal has the `.walking` class.
- Relative size comes from `ART_SCALE`. Walking speed and step length come from `BODY`. Set `facesRight` on `BODY` if a drawing faces the other way.
- A single `requestAnimationFrame` loop (`animalLoop`) moves every animal toward its target `tx`/`ty`, with depth scaling and z-index.

**Kid UX**
- Everything is spoken via `say()` and shown with icons, because players can't read.
- `tutorial()` is a sequence of steps with a pointing hand.
- `showHint()` points at the next useful action after the player has been idle for 8 seconds, in priority order: thirsty plant, sun, dead plant, ripe food, growing plant.

## Conventions

- Keep tap targets large, avoid timers or screens that tell a child they failed, and keep losses gentle.
- Keep the game in one file. Don't add network or CDN dependencies.
