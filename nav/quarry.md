# Nav -- Quarry and Logging Facility (z-quarry)

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-24
**research_run:** P2 (2026-12-09)

**Type:** main-story zone (laser area; console achievement "Quarry")
**Linear?:** yes (with a boat branch)
**Chapter:** none (open world)

Names: Quarry (console, wiki), Kamieniolom (GRYOnline), a Russian guide's "quarry and sawmill". Two ways in: the dam and doors beside the Shady Trees side, or a back door from Shady Trees. Exit: the laser on the roof. Rows carry a `tier`; reference numbers resolve in the Sources table at the end.

## Entry and outgoing edges

| Edge | To | Type | Condition | tier | refs |
|---|---|---|---|---|---|
| E6 | from z-shady | conditional | Through the Shady Trees forest, or through the two locked doors at the dam | progression | [7] |
| E30 | z-tree | conditional | By boat from the boathouse | progression | [7][10] |
| E8 | boat docks | fast-travel | The boat panel (outlined as a boat) lives in the boathouse (gate 6); it works from the first visit, as do the ones at the Jungle beach and the Marsh | progression | [7][10][d1] |
| E31 | z-lake | optional | Walk or by boat | late-game | [7] |

_source: https://github.com/ArchipelagoMW/Archipelago/blob/main/worlds/witness/data/WitnessLogicVanilla.txt , https://www.trueachievements.com/game/The-Witness/walkthrough/9 , https://www.trueachievements.com/game/The-Witness/walkthrough/12 2026-12-24 · capture: browser_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Single source -- verify · class:editorial-en]

## Sequential gates

| # | Gate | tier | refs |
|---|---|---|---|
| 1 | Quarry entrance doors: two panels, the first a colour-square panel and the second a Tetris-block panel (so TrueAchievements advises Marsh first) | none | [7][10] |
| 2 | Wooden door at the back of the white and grey concrete building: two panels (a blue colour-division panel and a green dot panel) | progression | [7] |
| 3 | Inside, the first console (a "ramp"-shaped panel): the drawn shape raises a ramp | progression | [7] |
| 4 | Six panels up the ramp turn on a ground console; solving it lets you ride a platform up | progression | [7] |
| 5 | Upper walkway: a cyan "stair-shaped" panel returns the lift to the ground floor so you need not re-adjust; then eight colour panels, then the observation-room colour panel (the only one required) | progression | [7] |
| 6 | Boathouse at the back: two panels (yellow Tetris, brown) turn on a console that builds a ramp; the boat panel (outlined as a boat) lives here | progression | [7][10] |
| 7 | Rails: five panels, then a console that moves the ramp past an obstacle; moving it without boarding is reversible | progression | [7] |
| 8 | Second walkway: a switch right after you step on it spares later ramp moves; nine coloured-asterisk panels, then three more across the rail | progression | [7] |
| 9 | The back-corner switch of the concrete building opens a door to the roof stairs; one small panel at the laser | progression | [7] |

_source: https://www.trueachievements.com/game/The-Witness/walkthrough/9 , https://www.trueachievements.com/game/The-Witness/walkthrough/12 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:editorial-en] (references [7] and [10] are two pages of one site)

## Common confusions and warnings

| Fact | tier | refs |
|---|---|---|
| TrueAchievements places the Quarry last in its suggested order but also says an early short "Quarry dip" for the boat is the easy way to get around; one source suggests Marsh before the Quarry because of the entrance doors | progression | [3][10] |
| Soft-lock: none found | none | [7] |
| An audio log sits on the statue pedestal of the upper scaffolding inside the main building | progression | [30] |

_source: https://www.trueachievements.com/game/The-Witness/walkthrough/5 , https://www.trueachievements.com/game/The-Witness/walkthrough/12 , https://thewitness.fandom.com/wiki/Audio_Logs 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:editorial-en] (the last row is [Single source -- verify · class:community-wiki])

> **Cross-system dependency** -- see `dependencies.md` DEP-003: the dam doors need a Tetris-block panel, taught in the Marsh; the Shady Trees back door avoids them (a recommended order).
> **Cross-system dependency** -- see `dependencies.md` DEP-005: the Treehouse is reached by boat, started at the Quarry boathouse, the Jungle beach or the Marsh.

_source: dependencies.md DEP-003, DEP-005 (derived from the files each row cites) 2026-12-09 · capture: derived · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_

## Sources (capture date 2026-12-09; reference numbers follow the P2 result)

| ref | URL | tier |
|---|---|---|
| [3] | https://www.trueachievements.com/game/The-Witness/walkthrough/5 | progression |
| [7] | https://www.trueachievements.com/game/The-Witness/walkthrough/9 | progression |
| [10] | https://www.trueachievements.com/game/The-Witness/walkthrough/12 | progression |
| [d1] | https://github.com/ArchipelagoMW/Archipelago/blob/main/worlds/witness/data/WitnessLogicVanilla.txt (every panel and door of the unmodified game, from a community randomizer) | progression |
| [30] | https://thewitness.fandom.com/wiki/Audio_Logs | progression |

_source: https://www.trueachievements.com/game/The-Witness/walkthrough/9 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:editorial-en]
