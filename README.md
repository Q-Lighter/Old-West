# Dust & Iron: Old West Survival

A 2D pixel-art open-world survival and town-building game. One file, no build step, plain JavaScript on a canvas.

## Run it
Open `index.html`, or push to GitHub and enable **Settings → Pages → Deploy from branch (main, root)**.

## Controls
WASD move · click shoot · hold **E** gather, drink, recruit, pick locks, assign jobs · **Q** eat · **R** drink · **C** make ammo · **1–9** build · **P** posse up/down · **Enter** call out the Marshal.

## How it plays
1. **Survive.** Hunger, thirst and temperature drain over a day/night cycle. Deserts burn at noon and freeze at night, and fires and buildings keep you warm.
2. **Gather.** Trees (wood), rocks (stone), iron and gold, berries (food), cactus and rivers (water). Nodes regrow.
3. **Build.** Tents and cabins give housing. Lumber camps, quarries, mines, farms and wells are workplaces. A saloon attracts drifters.
4. **Recruit.** Pay outlaw camps 3 food, or break outlaws out of jails. A jailbreak raises your wanted level and the law starts hunting you.
5. **Work.** Press E on an idle recruit to make them a worker. They produce resources automatically.
6. **Fight the law.** Wanted stars 1–5 spawn more lawmen. Stars decay once you escape.
7. **Trade.** Tribal camps trade food, water and herbs for 1 gold. They are friendly and never raided.
8. **Showdown.** With a posse of 4 or more, press Enter to call out the Marshal and his gang. Win by killing them all.

## Code map (`index.html`)
`map/nodes/props` world generation · `BD` building table · `upd()` survival, AI, production, bullets · `draw()` procedural pixel sprites and HUD.

## Roadmap
- Save/load with `localStorage`
- Real sprite sheets, with animals to hunt
- Horses, trains, bank robberies
- Tool tiers, per-worker skills and morale, a trade economy
- Sound and music
- Mobile touch controls
