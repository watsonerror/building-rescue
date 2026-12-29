# Spec: Building Rescue

**Version:** 2.0. Adds the side-view building, phone controls, criminal types, power-ups and points. The reasons are in the [decision log](building-rescue.decision-log.md), D-9 onwards.

## Source use case

Building Rescue (building-rescue.use-case.md)

## User stories

### US-1: Start the game
As a player, I want a title screen with a Start button, so that I can begin playing.

- **Journey step:** 1
- **Data:** Level (number=1)
- **Acceptance criteria:**
  - Title screen shows game name and "Press Start" prompt
  - Clicking or tapping Start loads level 1
  - Title screen explains the controls for the device in use
  - The level shows a four-storey building from the side, cut open so the rooms are visible, with a roof and a street

### US-2: Move the police officer
As a player, I want to move my character with WASD or arrow keys, so that I can navigate the building.

- **Journey step:** 3
- **Data:** Player (x, y)
- **Acceptance criteria:**
  - WASD and arrow keys both move the player along floors and up and down ladders
  - Pressing up or down near a ladder walks the player to it
  - Movement is smooth (requestAnimationFrame)
  - Player cannot move outside the building

### US-3: Shoot taser at criminals
As a player, I want to aim and shoot a taser at criminals, so that I can arrest them.

- **Journey step:** 4
- **Data:** Player (taser cooldown), Criminal (health)
- **Acceptance criteria:**
  - Click fires taser projectile toward mouse position
  - Holding Space fires at the nearest criminal the player has a clear shot at
  - Walls and floors stop shots
  - Taser has a cooldown to prevent spam
  - Hit criminal loses health, arrested when health reaches 0
  - Arrested criminal is removed from play

### US-4: Criminals damage building and chase player
As the game, I need criminals to damage the building and chase the player when close, so that there is time pressure and a threat.

- **Journey step:** 5, 7
- **Data:** Criminal (chasing, damage rate), Building (health)
- **Acceptance criteria:**
  - Criminals reduce building health while active
  - Criminals chase player when within detection range on the same floor, then follow up and down ladders
  - Being caught briefly stuns the player
  - Criminals resume building damage when player is far
  - Building health bar is visible and updates in real time
  - Cracks, broken windows, holes and fires appear in the building as its health drops

### US-5: Rescue civilians
As a player, I want to pick up civilians and carry them to the exit, so that I can save them.

- **Journey step:** 6
- **Data:** Player (carrying), Civilian (pickedUp, rescued)
- **Acceptance criteria:**
  - Click on nearby civilian, or press E, to pick up
  - Player visually carries civilian
  - Walking to exit door drops off civilian (marked rescued), who runs to the ambulance
  - Cannot pick up a second civilian while carrying one

### US-6: Level progression
As a player, I want to advance to harder levels after rescuing all civilians, so that the game gets more challenging.

- **Journey step:** 8
- **Data:** Level (number, criminalCount, civilianCount, buildingHealth)
- **Acceptance criteria:**
  - All civilians rescued triggers level complete screen
  - Next level has more criminals and/or lower building health
  - Score screen shows people saved, criminals arrested, building bonus and score

### US-7: Game over
As a player, I want to see a game over screen when the building is destroyed, so that I know I lost.

- **Journey step:** 8
- **Data:** Building (health)
- **Acceptance criteria:**
  - Building health at 0 collapses the building, then triggers game over
  - Game over screen shows final score
  - Option to restart from level 1

### US-8: Play on a phone
As a player, I want touch controls and a layout that fits my phone, so that I can play without a keyboard or mouse.

- **Journey step:** 1, 3, 4, 6
- **Data:** Player (x, y, carrying)
- **Acceptance criteria:**
  - An on-screen stick moves the player and climbs ladders
  - Holding TASER fires at the nearest criminal in clear view; tapping the building aims by hand
  - GRAB is enabled when a civilian is in reach and picks them up; tapping the civilian also works
  - Moving and firing at the same time works
  - The game fits the screen without scrolling in portrait and landscape
  - The controls do not appear on a computer unless its screen is touched

### US-9: Different criminals
As a player, I want criminals who behave differently, so that later levels need different tactics.

- **Journey step:** 5, 8
- **Data:** Criminal (type, health, speed, damage rate)
- **Acceptance criteria:**
  - Thugs appear from level 1, fast runners from level 2 and tough brutes from level 3
  - Each type looks different and has its own health, speed, damage rate and points
  - A message announces a new type

### US-10: Power-ups and points
As a player, I want rewards for doing well, so that arrests help me and each game has a score to beat.

- **Journey step:** 4, 6, 9
- **Data:** Item (x, y, type, life), Player (rapid), score
- **Acceptance criteria:**
  - Arrested criminals sometimes drop a repair kit (+15 building health) or a rapid taser (8 seconds)
  - Walking over a power-up collects it; it disappears after 12 seconds
  - Rescues and arrests earn points, and building health left at the end of a level earns a bonus

## Out of scope

- **Multiplayer.** Single-player only. Adding multiplayer requires a server, which contradicts the single-file design.
- **Persistent high scores.** No localStorage or backend. Scores reset each session. Add when players ask for leaderboards.
- **Sound/music.** No audio in v1. Add when the game feels complete without it.
- **Save/load progress.** Levels restart each session. Add when levels get long enough to need checkpoints.

## Validation result

| Check | Status |
|---|---|
| Coverage | PASS - every journey step has at least one story |
| Traceability | PASS - all stories trace to journey steps |
| Data | PASS - all referenced fields exist in schema |
| Testability | PASS - all stories have verifiable acceptance criteria |

## Open questions

None.
