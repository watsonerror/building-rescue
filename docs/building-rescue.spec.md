# Spec: Building Rescue

## Source use case

Building Rescue (building-rescue.use-case.md)

## User stories

### US-1: Start the game
As a player, I want a title screen with a Start button, so that I can begin playing.

- **Journey step:** 1
- **Data:** Level (number=1)
- **Acceptance criteria:**
  - Title screen shows game name and "Press Start" prompt
  - Clicking Start loads level 1

### US-2: Move the police officer
As a player, I want to move my character with WASD or arrow keys, so that I can navigate the building.

- **Journey step:** 3
- **Data:** Player (x, y)
- **Acceptance criteria:**
  - WASD and arrow keys both move the player
  - Movement is smooth (requestAnimationFrame)
  - Player cannot move outside the game area

### US-3: Shoot taser at criminals
As a player, I want to aim and shoot a taser at criminals, so that I can arrest them.

- **Journey step:** 4
- **Data:** Player (taser cooldown), Criminal (health)
- **Acceptance criteria:**
  - Click fires taser projectile toward mouse position
  - Taser has a cooldown to prevent spam
  - Hit criminal loses health, arrested when health reaches 0
  - Arrested criminal is removed from play

### US-4: Criminals damage building and chase player
As the game, I need criminals to damage the building and chase the player when close, so that there is time pressure and a threat.

- **Journey step:** 5, 7
- **Data:** Criminal (chasing, damage rate), Building (health)
- **Acceptance criteria:**
  - Criminals reduce building health while active
  - Criminals chase player when within detection range
  - Criminals resume building damage when player is far
  - Building health bar is visible and updates in real time

### US-5: Rescue civilians
As a player, I want to pick up civilians and carry them to the exit, so that I can save them.

- **Journey step:** 6
- **Data:** Player (carrying), Civilian (pickedUp, rescued)
- **Acceptance criteria:**
  - Click on nearby civilian to pick up
  - Player visually carries civilian
  - Walking to exit door drops off civilian (marked rescued)
  - Cannot pick up a second civilian while carrying one

### US-6: Level progression
As a player, I want to advance to harder levels after rescuing all civilians, so that the game gets more challenging.

- **Journey step:** 8
- **Data:** Level (number, criminalCount, civilianCount, buildingHealth)
- **Acceptance criteria:**
  - All civilians rescued triggers level complete screen
  - Next level has more criminals and/or lower building health
  - Score screen shows people saved and criminals arrested

### US-7: Game over
As a player, I want to see a game over screen when the building is destroyed, so that I know I lost.

- **Journey step:** 8
- **Data:** Building (health)
- **Acceptance criteria:**
  - Building health at 0 triggers game over
  - Game over screen shows final score
  - Option to restart from level 1

## Out of scope

- **Multiplayer.** Single-player only. Adding multiplayer requires a server, which contradicts the single-file design.
- **Mobile touch controls.** Keyboard + mouse only. Touch would require a virtual joystick and tap-to-aim rework.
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
