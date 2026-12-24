# Nav -- Town (z-town)

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-24
**research_run:** P2 (2026-12-09)

**Type:** main-story zone (laser area; console achievement "Town")
**Linear?:** no (four cables up the centre tower, mostly in any order)
**Chapter:** none (open world)

Names: Town, "Miasteczko" (GRYOnline), "Gorod" in a Russian guide. Entry: central, near the harbour pier and a concrete pier, reached on foot from most areas; the laser is in the centre tower. TrueAchievements says to take the Town last. Rows carry a `tier`; reference numbers resolve in the Sources table at the end.

## Entry and outgoing edges

| Edge | To | Type | Condition | tier | refs |
|---|---|---|---|---|---|
| E38 | z-monast | optional | Walk | progression | [13][15] |
| E12 | the Desert laser | conditional | Turn the rotating redirect panel on a roof here (gate 4) | late-game | [15][30][40][43] |
| E40 | z-wind | optional | The Windmill tunnel to the Town docks | late-game | [24] |
| E42 | z-lake | optional | Walk or by boat | late-game | [15] |

_source: https://www.trueachievements.com/game/The-Witness/walkthrough/17 , https://thewitness.fandom.com/wiki/Windmill , https://www.trueachievements.com/game/The-Witness/walkthrough/15 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Single source -- verify · class:editorial-en] (E40 is [Single source -- verify · class:community-wiki]; E12 has four sources)

## Sequential gates (by cable)

| # | Gate | tier | refs |
|---|---|---|---|
| 1 | Tower cables: the laser is in the centre tower; four cables open its four doors, one above the other, and the sections are self-contained, mostly in any order (which panel opens which door: `puzzles/town.md`) | progression | [15][d1] |
| 2 | Cable 1 start: the concrete pier by the water, a translucent blue panel by bright green-yellow trees; the next panel; a crosshair panel with ticks (it resembles the apple tutorial) | progression | [15] |
| 3 | The building next to it: a door panel with three distinct solutions, all required to power the next panel; its cable leads to the roof | progression | [15] |
| 5 | Cables 1 and 2: the building behind with blue pillars; its door panel lowers stairs to the roof; a bridge panel to the building opposite; a window with a view; five symmetry panels power the next cable | progression | [15] |
| 6 | Cable 3: the church door's star panel is unsolvable as shown; a yellow-glass building beside it has a star-and-block panel whose glass recolours what you see; standing behind the glass shows the right colours on the church door | progression | [15] |
| 7 | Church interior: a Monastery-like alignment panel | progression | [15] |
| 8 | Cable 4: the ruined building behind the church; five lower-floor panels lower stairs to one more upstairs panel | progression | [15] |
| 9 | Climb the tower and flip the laser switch | progression | [15] |

_source: https://github.com/ArchipelagoMW/Archipelago/blob/main/worlds/witness/data/WitnessLogicVanilla.txt , https://www.trueachievements.com/game/The-Witness/walkthrough/17 2026-12-24 · capture: browser_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:editorial-en]

| # | Gate | tier | refs |
|---|---|---|---|
| 4 | The roof of that group: a rotating panel | progression | [15][30][40][43] |
| 4b | The rotating panel on that roof sends the Desert laser at the mountain | late-game | [15][30][40][43] |

_source: https://www.trueachievements.com/game/The-Witness/walkthrough/17 , https://thewitness.fandom.com/wiki/Audio_Logs , https://steamcommunity.com/app/210970/discussions/0/3201496051826557147 , https://www.speedrun.com/thewitness/guides/tso34 2026-12-09 · capture: browser_fetch · confidence: high · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Confirmed: 4 sources, 1 language]

## Optional

| Fact | tier | refs |
|---|---|---|
| In the same yellow-glass building: a sound panel with a broken speaker and a three-switch light panel | late-game | [15] |
| TrueAchievements says to take the Town last; GamePressure says the Mountain is "similar to the Town" in using every puzzle type | late-game | [15][31] |

_source: https://www.trueachievements.com/game/The-Witness/walkthrough/17 , https://www.gamepressure.com/thewitness/guide/z8856e 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: late-game_ [Single source -- verify · class:editorial-en]

> **Cross-system dependency** -- see `dependencies.md` DEP-007: the Desert laser needs the Town reflector turned before it reaches the Mountain.
> **Cross-system dependency** -- see `dependencies.md` DEP-014: one Town-monolith puzzle needs the Desert laser redirected.

_source: dependencies.md DEP-007, DEP-014 (derived from the files each row cites) 2026-12-09 · capture: derived · confidence: low · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: late-game_

## Sources (capture date 2026-12-09; reference numbers follow the P2 result)

| ref | URL | tier |
|---|---|---|
| [13] | https://www.trueachievements.com/game/The-Witness/walkthrough/15 | progression |
| [15] | https://www.trueachievements.com/game/The-Witness/walkthrough/17 | late-game |
| [24] | https://thewitness.fandom.com/wiki/Windmill | late-game |
| [30] | https://thewitness.fandom.com/wiki/Audio_Logs | late-game |
| [31] | https://www.gamepressure.com/thewitness/guide/z8856e | late-game |
| [40] | https://steamcommunity.com/app/210970/discussions/0/3201496051826557147 | late-game |
| [43] | https://www.speedrun.com/thewitness/guides/tso34 | progression |
| [d1] | https://github.com/ArchipelagoMW/Archipelago/blob/main/worlds/witness/data/WitnessLogicVanilla.txt (every panel and door of the unmodified game, from a community randomizer) | progression |

_source: https://www.trueachievements.com/game/The-Witness/walkthrough/17 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Single source -- verify · class:editorial-en]
