# Building Rescue

A browser-based action game where you play as a police officer arresting criminals destroying a building while rescuing civilians inside.

**Status:** v2.0 playable on computers and phones.

| v1.0 | v2.0 |
|---|---|
| ![v1.0: one top-down room](docs/images/v1.0.png) | ![v2.0: a four-storey building seen from the side](docs/images/v2.0.png) |

## Play

Open [`src/index.html`](src/index.html) in a browser. There is nothing to build or install. On a phone, open the hosted game and turn the phone sideways for the biggest view.

The first version is kept in [`src/v1.html`](src/v1.html) for comparison. It is an exact copy of the game at tag `v1.0` and needs a keyboard and mouse.

| | Computer | Phone |
|---|---|---|
| **Move and climb ladders** | WASD or arrow keys | Left stick |
| **Fire taser** | Click to aim, or hold Space to aim at the nearest criminal | Hold TASER, or tap to aim |
| **Rescue** | Click a nearby civilian or press E | GRAB, or tap the civilian |

Carry each civilian to the exit door on the ground floor.

The building is shown from the side, cut open so you can see all four floors. Criminals wreck it until you get close on their floor, then they chase you, including up and down ladders. Getting caught stuns you briefly. Rescue everyone to reach the next level, which has more criminals and a weaker building. Cracks, holes and fires spread as the building loses health. If it runs out, the building collapses and the game is over.

Thugs take two hits. Runners (purple, from level 2) are fast but take one. Brutes (dark red, from level 3) are slow, do the most damage and take four. Arrested criminals sometimes drop a repair kit (green) or a rapid taser (orange).

## Docs

- [Layers](docs/building-rescue.layers.md) — problem statement, user journey, schema, stack
- [Use case](docs/building-rescue.use-case.md) — value prop and ROI
- [Spec](docs/building-rescue.spec.md) — user stories and acceptance criteria
- [Decision log](docs/building-rescue.decision-log.md) — every decision and who made it
