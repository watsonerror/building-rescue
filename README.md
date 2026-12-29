# Building Rescue

A browser-based action game where you play as a police officer arresting criminals destroying a building while rescuing civilians inside.

**Status:** v1 playable.

## Play

Open [`src/index.html`](src/index.html) in a desktop browser. There is nothing to build or install.

- **Move:** WASD or arrow keys
- **Shoot taser:** click where you want to aim; two hits arrest a criminal
- **Rescue:** click a nearby civilian (outlined in green) to pick them up, then walk to the exit door

Criminals wreck the building until you get close, then they chase you. Getting caught stuns you briefly. Rescue everyone to reach the next level, which has more criminals and a weaker building. If the building's health runs out, the game is over.

## Docs

- [Layers](docs/building-rescue.layers.md) — problem statement, user journey, schema, stack
- [Use case](docs/building-rescue.use-case.md) — value prop and ROI
- [Spec](docs/building-rescue.spec.md) — user stories and acceptance criteria
- [Decision log](docs/building-rescue.decision-log.md) — every decision and who made it
