# Decision log: building-rescue

| ID | Date | Decision | Why | Decided by | Status | Source |
|---|---|---|---|---|---|---|
| D-1 | 2026-12-28 | Building damage shown as health bar | George selected this over timer or floor-by-floor collapse | Person: George | In effect | Idea quality gate |
| D-2 | 2026-12-28 | Click civilian to pick up and carry to exit | George selected this over escort or path-clearing | Person: George | In effect | Idea quality gate |
| D-3 | 2026-12-28 | Shoot taser/net at criminals from distance | George selected this over click-close or chase | Person: George | In effect | Idea quality gate |
| D-4 | 2026-12-28 | Levels get progressively harder | George selected this over score screen or simple win/lose | Person: George | In effect | Layer 2 gate |
| D-5 | 2026-12-28 | Random civilian count each game | George selected this over fixed or wave-based | Person: George | In effect | Layer 2 gate |
| D-6 | 2026-12-28 | Criminals chase and attack the player | George selected this over stationary demolition or flee | Person: George | In effect | Layer 2 gate |
| D-7 | 2026-12-28 | Single HTML file, Canvas API, vanilla JS | Simplest possible browser game, no build step, no dependencies | AI: Hermes (George confirmed) | In effect | Stack recommendation |
| D-8 | 2026-12-28 | Personal GitHub repo (watsonerror/building-rescue) | Personal hobby project, not ParityGen business | Person: George (via prior context) | In effect | GitHub setup |
| D-9 | 2026-12-29 | Side view of a four-storey building with ladders, replacing the top-down room | George said the first version didn't show a building, and selected this over a top-down floor plan | Person: George | In effect | Review of v1 |
| D-10 | 2026-12-29 | Make the game easy to play on a phone, and improve gameplay and graphics | George asked for it. Reverses "Mobile touch controls" being out of scope | Person: George | In effect | Review of v1 |
| D-11 | 2026-12-29 | Tag the previous version as v1.0 | George wants to compare it with the new version | Person: George | In effect | Review of v1 |
| D-12 | 2026-12-29 | Phone controls: stick, auto-aiming TASER button, GRAB button | Aiming precisely by thumb on a small screen is hard; tapping still allows manual aim | AI: Claude (not yet reviewed by George) | In effect | v2 build |
| D-13 | 2026-12-29 | Being caught stuns the player for 0.6 seconds | D-6 says criminals attack, but the spec did not define the attack. Added in v1 and kept | AI: Claude (not yet reviewed by George) | In effect | v1 build |
| D-14 | 2026-12-29 | Three criminal types, two power-ups and points | George asked for better gameplay without naming features; these add variety and rewards without new controls | AI: Claude (not yet reviewed by George) | In effect | v2 build |
| D-15 | 2026-12-29 | All graphics are drawn in code as pixel art | Keeps the single file with no dependencies (D-7) | AI: Claude (not yet reviewed by George) | In effect | v2 build |
| D-16 | 2026-12-30 | Publish v1.0 on `main` as its own file, next to the current game | George asked for it | Person: George | In effect | Request after v2 |
| D-17 | 2026-12-30 | Name the file `src/v1.html` and keep it an exact copy of tag v1.0 | Keeps game code in `src/`, leaves the current game's address alone, and keeps the comparison faithful | AI: Claude (not yet reviewed by George) | In effect | Request after v2 |
