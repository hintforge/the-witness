# Nav -- Glass Factory (z-glass)

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-24
**research_run:** P2 (2026-12-09)

**Type:** tutorial zone (no laser; teaches symmetry)
**Linear?:** yes
**Chapter:** none (open world)

The building on a cliffy beach next to Symmetry Island. Names: Glass Factory (wiki), "boathouse" (TrueAchievements), "Waterside workshop" (GamePressure), "Warsztat na nabrzezu" (GRYOnline contents list), "Дом на воде" (StopGame). It is a different place from the Symmetry Island laser area: "Rock" is the Symmetry Island chapter and "Waterside workshop" is this factory (settled, see `architecture.md`). Rows carry a `tier`; reference numbers resolve in the Sources table at the end.

## Entry and outgoing edges

| Edge | To | Type | Condition | tier | refs |
|---|---|---|---|---|---|
| E3 | from z-entry | optional | Beach path from the entry area | none | [20][21] |
| E4 | z-symm | story-gate | Wire and green floor line from the factory to the first gate of Symmetry Island | none | [5][20][21] |
| E24 | z-lake | conditional | Boat dock "T3" beside the factory on the TrueAchievements map; needs the boat | late-game | [1][33] |
| E21 | z-orch | optional | Walk | late-game | [25] |

_source: https://thewitness.fandom.com/wiki/Glass_Factory , https://www.trueachievements.com/game/The-Witness/walkthrough/7 , https://www.trueachievements.com/game/The-Witness/walkthrough/3 , https://www.gamepressure.com/thewitness/walkthrough-waterside-workshop-in/z78465 , https://thewitness.fandom.com/wiki/Orchard 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Single source -- verify · class:community-wiki] (E4 has two sources, TrueAchievements and the wiki, one language)

## Sequential gates

| # | Gate | tier | refs |
|---|---|---|---|
| 1 | Front door of the factory: a blue-grid symmetry panel (two mirrored lines) | none | [5][21][33][38] |
| 2 | Back-room sequence: follow the floor lines to the back room; five plate panels in a row, each solved moves you to the next | none | [5][21][38] |
| 3 | The back wall drops, revealing a buoy and another deactivated panel (its purpose comes later). TrueAchievements calls the building a boathouse and its panel the way to the boat dock labelled T3 | none | [3][5][21] |
| 4 | Newly lit wire to the front of the factory; the floor line turns green; central construct, first face: three symmetry tiles | none | [5][21][38] |
| 5 | Central construct, far face: three "melted" (distorted) symmetry tiles; the last one powers a wire that runs out along the cliffsides and lights the first gate on Symmetry Island | none | [5][20][21] |

_source: https://www.trueachievements.com/game/The-Witness/walkthrough/7 , https://thewitness.fandom.com/wiki/Glass_Factory , https://thewitness.fandom.com/wiki/Glass_Factory_(Walkthrough) 2026-12-09 · capture: browser_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language] (rows 1, 2 and 4 also have a Russian or GamePressure source)

The panels that open the first Symmetry Island gate (the P1 open question) are the three distorted tiles on the far side of the central construct, specifically the last of them. Hazard: the Glass Factory panels stay locked until the earlier sets are solved; a panel with a blocking object over its monitor is not broken.

## Optional branches and warnings

| Fact | tier | refs |
|---|---|---|
| A discarded triangle panel lies at the water's edge below the roof stairs: from the entrance go back up the path toward the entry area, onto the rocks to the roof, then down the stairs to the water's edge | late-game | [20] |
| GamePressure puts a triangle panel on the workshop's roof, reached from the rocks beside the path | late-game | [33][20] |
| The panel by the water behind the back wall calls the boat, but only once the boat has been started at the Quarry boathouse, the Jungle beach, the Marsh or the Treehouse | progression | [33][d1] |

_source: https://github.com/ArchipelagoMW/Archipelago/blob/main/worlds/witness/data/WitnessLogicVanilla.txt , https://thewitness.fandom.com/wiki/Glass_Factory , https://www.gamepressure.com/thewitness/walkthrough-waterside-workshop-in/z78465 2026-12-24 · capture: browser_fetch · confidence: high · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: late-game_ [Confirmed: 2 sources, 1 language] (the first row is [Single source -- verify · class:community-wiki])

> **Cross-system dependency** -- see `dependencies.md` DEP-002: the last distorted tile on the central construct powers the first gate of Symmetry Island.

_source: dependencies.md DEP-002 (derived from the files the row cites) 2026-12-09 · capture: derived · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_

## Sources (capture date 2026-12-09; reference numbers follow the P2 result)

| ref | URL | tier |
|---|---|---|
| [1] | https://www.trueachievements.com/game/The-Witness/walkthrough/3 | progression |
| [3] | https://www.trueachievements.com/game/The-Witness/walkthrough/5 | none |
| [5] | https://www.trueachievements.com/game/The-Witness/walkthrough/7 | none |
| [20] | https://thewitness.fandom.com/wiki/Glass_Factory | late-game |
| [21] | https://thewitness.fandom.com/wiki/Glass_Factory_(Walkthrough) | none |
| [25] | https://thewitness.fandom.com/wiki/Orchard | late-game |
| [33] | https://www.gamepressure.com/thewitness/walkthrough-waterside-workshop-in/z78465 | late-game |
| [38] | https://stopgame.ru/show/81230/the_witness_prohozhdenie (Russian) | none |
| [d1] | https://github.com/ArchipelagoMW/Archipelago/blob/main/worlds/witness/data/WitnessLogicVanilla.txt (every panel and door of the unmodified game, from a community randomizer) | progression |

_source: https://thewitness.fandom.com/wiki/Glass_Factory 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Single source -- verify · class:community-wiki]
