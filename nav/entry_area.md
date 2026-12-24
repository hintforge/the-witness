# Nav -- Underground start and Entry Area (z-start, z-entry)

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-24
**research_run:** P2 (2026-12-09)

**Type:** main-story zone (the tutorial start; every laser area opens once its gate is passed)
**Linear?:** yes
**Chapter:** none (the game has no chapters; see `architecture.md`)

Also called "The fort" (GamePressure), "Fort" (GRYOnline) and the starting courtyard. Rows carry a `tier`; a row above the player's puzzle tier is not shown. Reference numbers resolve in the Sources table at the end. Directions are anchored to features, never left or right.

## Entry

| Fact | tier | refs |
|---|---|---|
| Entry is the start of the game, in a dark underground hallway; it ends in a courtyard whose exit is a gate held by a laser force field | none | [2][19][38] |

_source: https://www.trueachievements.com/game/The-Witness/walkthrough/4 , https://thewitness.fandom.com/wiki/Entry_Area , https://stopgame.ru/show/81230/the_witness_prohozhdenie 2026-12-09 · capture: browser_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 3 sources, 2 languages] [translated from: Russian] for the StopGame page

## Outgoing edges

Every edge below is declared in `architecture.md` (E-numbers are its edge IDs).

| Edge | To | Type | Condition | tier | refs |
|---|---|---|---|---|---|
| E1 | from z-start | one-way | The dark underground hallway ends in the courtyard (gates 1 and 2 below) | none | [2][19][38] |
| E2 | every laser area | story-gate | Open the courtyard laser gate (gate 7 below); after that every laser area is open | none | [2][19] |
| E3 | z-glass | optional | Walk the beach path from the entry area | none | [4][19] |

_source: https://www.trueachievements.com/game/The-Witness/walkthrough/4 , https://thewitness.fandom.com/wiki/Entry_Area 2026-12-09 · capture: browser_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

| Edge | To | Type | Condition | tier | refs |
|---|---|---|---|---|---|
| E5 | z-desert | hub-spoke | Walk (declared; the P2 sources add nothing) | none | [19] |
| E9 | z-entry-side (the cliffside gate area) | conditional | After the laser gate is open, choose the top exit of the two-exit courtyard panel (gate 6) | late-game | [2][19] |
| E20 | z-orch | optional | Path from the entry area | late-game | [4][25] |
| E23 | z-wind | optional | Across the open island | late-game | [24] |
| E19 | alternate passage | conditional | See `architecture.md` | story | [29] |

_source: https://thewitness.fandom.com/wiki/Entry_Area , https://thewitness.fandom.com/wiki/Orchard , https://thewitness.fandom.com/wiki/Windmill , https://thewitness.fandom.com/wiki/Caves 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: story_ [Single source -- verify · class:community-wiki]

## Sequential gates (the courtyard chain)

| # | Gate | tier | refs |
|---|---|---|---|
| 1 | Tunnel door 1: the first panel at the start of the dark underground hallway (a plain line across; the tutorial states the start circle and the end cap) | none | [2][19][38] |
| 2 | Tunnel door 2 at the top of the hallway, then steps up out of the cave into the courtyard of a small castle | none | [2][19][38] |
| 3 | Courtyard laser gate: a force-field gate whose gate panel (a diamond grid beside it) is blocked by three latches, each with a cable running to a panel in a corner tower of the fort | none | [2][19][32][38] |
| 4 | Latch 1: a sequence of three panels (progressively larger mazes); only a rounded end cap counts as an exit | none | [2][19] |
| 5 | Latch 2: one panel with two start circles, only one of which connects to the exit | none | [2][19][38] |
| 6a | Latch 3: one panel with two exits; solving it powers the cable that frees the gate panel | none | [2][19][32] |
| 7 | Gate panel beside the gate: solvable once all three latches are open; GamePressure says the route drawn does not matter | none | [2][19][32] |

_source: https://www.trueachievements.com/game/The-Witness/walkthrough/4 , https://thewitness.fandom.com/wiki/Entry_Area , https://www.gamepressure.com/thewitness/walkthrough-the-fort-in/z6845e , https://stopgame.ru/show/81230/the_witness_prohozhdenie 2026-12-09 · capture: browser_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language] [translated from: Russian] for the StopGame page (the table carries its lowest count; rows 1 to 3 and 5 have three or more sources)

| # | Gate | tier | refs |
|---|---|---|---|
| 6b | Latch 3, the other exit: the top exit opens a door on the outside of the castle | late-game | [2][19][32] |

_source: https://www.trueachievements.com/game/The-Witness/walkthrough/4 , https://thewitness.fandom.com/wiki/Entry_Area , https://www.gamepressure.com/thewitness/walkthrough-the-fort-in/z6845e 2026-12-09 · capture: browser_fetch · confidence: high · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: late-game_ [Confirmed: 3 sources, 1 language]

The courtyard chain is three latch panels in the three corner towers, a two-exit panel, then the gate panel. The game shows no names; speedrunners call the three-panel latch Front Center, Center Left and Front Left, the two-start panel Back Right and the two-exit panel Back Left (seen from where you come out of the tunnel).

## Further routes

| # | Branch | tier | refs |
|---|---|---|---|
| 8 | Door behind the fort (needs gate 7 done first), opened by choosing the top exit of the two-exit courtyard panel so the top wire lights. Route: leave the courtyard, go down the path, pass the bunker door, go up the hill past the crumbling wall toward the cliff; the locked wooden gate there is now open, and the trail round the walls leads to a door with its own panel, a wire hanging from a window above it. Inside, by a broken wall and a tree: an audio log, a discarded triangle panel and a second panel whose door leads back out | late-game | [2][19][30][d1][d2] |
| 10a | Hill vault door right after the courtyard gate, beside the path: a panel of black-and-white squares and small hexagon dots | late-game | [19][38] |
| 10b | The vault holds a briefcase (blueprints) | story | [19][38] |
| 11 | The white shed (green panels) and the row of blue panels further down the path (one panel of the row starts active). These are the "T1" practice panels; TrueAchievements counts 9 blue and 5 green, StopGame the same | none | [4][19][38] |

_source: https://github.com/ArchipelagoMW/Archipelago/blob/main/worlds/witness/data/WitnessLogicVanilla.txt , https://docs.google.com/document/d/1juOzHm_D-33poSXdtiRp14-yMCEAm1pjd-eVrT2DzcY/edit , https://thewitness.fandom.com/wiki/Audio_Logs , https://www.trueachievements.com/game/The-Witness/walkthrough/4 , https://www.trueachievements.com/game/The-Witness/walkthrough/6 , https://thewitness.fandom.com/wiki/Entry_Area , https://stopgame.ru/show/81230/the_witness_prohozhdenie 2026-12-24 · capture: browser_fetch · confidence: high · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: story_ [Confirmed: 2 sources, 1 language] [translated from: Russian] for the StopGame page (row 8 has two English sources; rows 10 and 11 have a second language)

| # | Branch | tier | refs |
|---|---|---|---|
| 12 | Pillar and floor puzzle: a pillar covered in triangle symbols switches on a larger floor puzzle beside it; both count toward the panel total. Both are in the walled courtyard itself, by its patio, and can be done before the laser gate is opened | late-game | [19][d1][d2] |

_source: https://github.com/ArchipelagoMW/Archipelago/blob/main/worlds/witness/data/WitnessLogicVanilla.txt , https://docs.google.com/document/d/1juOzHm_D-33poSXdtiRp14-yMCEAm1pjd-eVrT2DzcY/edit , https://thewitness.fandom.com/wiki/Entry_Area 2026-12-24 · capture: web_fetch · confidence: high · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: late-game_ [Confirmed: 3 sources, 1 language]

## Common confusions and warnings

| Warning | tier | refs |
|---|---|---|
| If you plan to explore further, re-solve the two-exit panel after taking the top exit, because the top exit alone leaves the bottom part of the panel unopened (TrueAchievements' advice) | late-game | [2] |
| The "cliffside door" and the "side gate" of different guides are one place (row 8). The two-exit courtyard panel has two results only: the bottom exit helps free the laser gate, the top exit opens the way behind the fort | late-game | [d1][d2] |
| The gate panel can also shut the courtyard gate again, with the code from the seventh box (`nav/late_area.md`) | story | [29][30][d1][d2] |

_source: https://github.com/ArchipelagoMW/Archipelago/blob/main/worlds/witness/data/WitnessLogicVanilla.txt , https://docs.google.com/document/d/1juOzHm_D-33poSXdtiRp14-yMCEAm1pjd-eVrT2DzcY/edit , https://www.trueachievements.com/game/The-Witness/walkthrough/4 , https://thewitness.fandom.com/wiki/Entry_Area , https://thewitness.fandom.com/wiki/Caves , https://thewitness.fandom.com/wiki/Audio_Logs 2026-12-24 · capture: browser_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Confirmed: 2 sources, 1 language] (the first row is [Single source -- verify · class:editorial-en])

## Save and return

After the gate opens everything is open. There is no manual save: see the Support Topology section of `architecture.md`.

> **Cross-system dependency** -- see `dependencies.md` DEP-001: the three corner-tower latch panels, then the gate panel, open the laser gate and with it every laser area.

_source: dependencies.md DEP-001 (derived from the files the row cites) 2026-12-09 · capture: derived · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_

> **Cross-system dependency** -- see `dependencies.md` DEP-019: the top exit of the two-exit tower panel opens the cliffside door behind the fort.
> **Cross-system dependency** -- see `dependencies.md` DEP-020: solving the courtyard sun opens an alternate passage you cannot leave until you restart or re-solve the panel.
> **Cross-system dependency** -- see `dependencies.md` DEP-022: the seventh box's code shuts the first courtyard gate again.

_source: dependencies.md DEP-019, DEP-020, DEP-022 (derived from the files each row cites) 2026-12-09 · capture: derived · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: story_

## Sources (capture date 2026-12-09; reference numbers follow the P2 result)

| ref | URL | tier |
|---|---|---|
| [2] | https://www.trueachievements.com/game/The-Witness/walkthrough/4 | late-game |
| [4] | https://www.trueachievements.com/game/The-Witness/walkthrough/6 | none |
| [19] | https://thewitness.fandom.com/wiki/Entry_Area | late-game |
| [24] | https://thewitness.fandom.com/wiki/Windmill | late-game |
| [25] | https://thewitness.fandom.com/wiki/Orchard | late-game |
| [29] | https://thewitness.fandom.com/wiki/Caves | story |
| [30] | https://thewitness.fandom.com/wiki/Audio_Logs | late-game |
| [32] | https://www.gamepressure.com/thewitness/walkthrough-the-fort-in/z6845e | late-game |
| [38] | https://stopgame.ru/show/81230/the_witness_prohozhdenie (Russian) | story |
| [d1] | https://github.com/ArchipelagoMW/Archipelago/blob/main/worlds/witness/data/WitnessLogicVanilla.txt (every panel and door of the unmodified game, from a community randomizer) | story |
| [d2] | https://docs.google.com/document/d/1juOzHm_D-33poSXdtiRp14-yMCEAm1pjd-eVrT2DzcY/edit (speedrunners' route document, version 6) | story |

_source: https://thewitness.fandom.com/wiki/Entry_Area 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Single source -- verify · class:community-wiki]
