# Building Rescue - Layers

## Idea as submitted

A browser-based JavaScript game where you play as a police officer arresting criminals destroying a building. You need to save the people inside before the building collapses.

## Idea token

`building-rescue`

## Layer 1: Problem statement

> We believe that George wants a browser-based game where he plays as a police officer who shoots tasers to arrest criminals that chase him and damage a building (visible health bar), while he rescues a random number of civilians by clicking to carry them to the exit. Levels get progressively harder. Success is a fully playable multi-level single-file JS game.

### Slot verification

| Slot | Status | Source |
|---|---|---|
| User | George, personal game project | Supplied |
| Problem | Wants an action game combining arrest + rescue + time pressure mechanics | Supplied |
| Solution | Single-file browser JS, taser mechanic, damage bar, click-to-carry, escalating levels | Generated, selected |
| Results | Fully playable game in browser, multiple levels with increasing difficulty | Supplied |

## Idea quality gate: PASSED

All four slots verifiable.

## Layer 2: Technical requirements

### User journey

1. Title screen displays game name and "Press Start" button
2. Level loads: building appears, random number of civilians spawn inside, criminals begin demolition
3. Player moves with WASD or arrow keys
4. Player aims and shoots taser at criminals (click toward target)
5. Criminals chase player when close; otherwise they damage building
6. Player clicks a civilian to pick them up, walks to exit door to drop off
7. Building health bar decreases while active criminals remain
8. All civilians rescued = level complete, advance to next level (harder). Building health reaches 0 = game over.
9. Score screen between levels shows people saved, criminals arrested

### Data schema

| Record | Key fields | Held by |
|---|---|---|
| Player | x, y, carrying (boolean), taser cooldown | Game state (JS) |
| Criminal | x, y, health, chasing (boolean), damage rate | Game state (JS) |
| Civilian | x, y, rescued (boolean), pickedUp (boolean) | Game state (JS) |
| Building | health, maxHealth, damageRate | Game state (JS) |
| Level | number, criminalCount, civilianCount, buildingHealth | Game state (JS) |

All data is ephemeral (in-memory only, no persistence needed for v1).

### Data source marks

- Journey: Generated, selected by George
- Schema: Generated, selected by George

## Technical review

- Single HTML file, Canvas API, vanilla JS, zero dependencies
- No backend, no storage, no auth needed
- Game loop via requestAnimationFrame
- Difficulty scaling: more criminals + lower building health per level
- Collision detection: simple AABB (axis-aligned bounding box)
- Mouse and keyboard in v1; touch controls added in v2 (decision D-10)

### Findings

- Integrations: none
- Data that doesn't exist yet: none (all in-memory)
- Expected volume: single-player, negligible
- Risk: low (self-contained game, no external dependencies)

## Stack recommendation

Single HTML file with embedded CSS and JS using the Canvas API. No build step, no framework, no dependencies. Hosted via GitHub Pages.

**Reason:** Simplest possible browser game. One file = one thing to maintain. Canvas handles all rendering. Vanilla JS is sufficient for game loop logic.
