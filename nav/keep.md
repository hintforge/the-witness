# Nav -- Keep (z-keep)

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-24
**research_run:** P2 (2026-12-09)

**Type:** main-story zone (laser area; console achievement "Keep")
**Linear?:** no (two sides, either completes the laser)
**Chapter:** none (open world)

Names: Keep, "Zamek" (GRYOnline contents list), a Russian guide's fourth laser. Entry: a field of grass and flowers, a short staircase and a tower ahead. Rows carry a `tier`; reference numbers resolve in the Sources table at the end.

## Entry and outgoing edges

| Edge | To | Type | Condition | tier | refs |
|---|---|---|---|---|---|
| E28 | from z-shady | hub-spoke | Walk | progression | [9] |
| E29 | z-swamp | hub-spoke | The white-foliage path | progression | [11][26] |
| E7 | from z-tree | optional | The Treehouse land exit (a drawbridge by the Keep) | progression | [10] |
| E10 | z-ship | optional | Doorway behind the first floor puzzle (no panel of its own) | late-game | [26][d1] |

_source: https://www.trueachievements.com/game/The-Witness/walkthrough/11 , https://www.trueachievements.com/game/The-Witness/walkthrough/13 , https://www.trueachievements.com/game/The-Witness/walkthrough/12 , https://thewitness.fandom.com/wiki/Shipwreck 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Single source -- verify · class:editorial-en]

## Sequential gates (two sides, either completes the laser)

| # | Gate | tier | refs |
|---|---|---|---|
| 1 | Staircase into the keep and the tower; two sides each four panels long, either side completes the laser | progression | [9] |
| 2 | Side 1, hedge mazes: four hedge panels (the fourth opens the centre tower), then the hedge laser panel, which needs all four answers | progression | [9][d1] |
| 3 | Side 2, floor puzzles you walk (glass paths): yellow (dots), purple (black and white squares), green (blocks), blue (blocks with symmetry). The yellow one is directly behind you when facing the first hedge maze. Each starts from its own reset plate; the fourth also opens the centre tower; then the second laser panel, which needs all four answers | progression | [9][d1][d2] |
| 4 | The top of the tower holds two laser panels, one for each side; either one fires the laser. A second door there opens a short way out | progression | [9][d1] |

_source: https://github.com/ArchipelagoMW/Archipelago/blob/main/worlds/witness/data/WitnessLogicVanilla.txt , https://docs.google.com/document/d/1juOzHm_D-33poSXdtiRp14-yMCEAm1pjd-eVrT2DzcY/edit , https://www.trueachievements.com/game/The-Witness/walkthrough/11 2026-12-24 · capture: browser_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Confirmed: 2 sources, 1 language]

| # | Branch | tier | refs |
|---|---|---|---|
| 5 | Audio logs mark the same floor puzzles: by the yellow one with a guitarist statue and a throne, and by a man with two bags on the way from the purple to the green one | progression | [30] |

_source: https://thewitness.fandom.com/wiki/Audio_Logs 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:community-wiki]

## Common confusions

| Fact | tier | refs |
|---|---|---|
| Exception to the rule "finish every part of an area": the Keep needs only one of its two sides | progression | [9] |
| The glass floor paths are unique to the Keep | progression | [9][30] |

_source: https://www.trueachievements.com/game/The-Witness/walkthrough/11 , https://thewitness.fandom.com/wiki/Audio_Logs 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:editorial-en] (the second row has two sources, TrueAchievements and the wiki)

> **Cross-system dependency** -- see `dependencies.md` DEP-004: only one of the Keep's two sets of puzzles is needed to fire its laser.
> **Cross-system dependency** -- see `dependencies.md` DEP-006: the Treehouse's back exit drops a bridge to the Keep.
> **Cross-system dependency** -- see `dependencies.md` DEP-018: the Shipwreck is reached from behind the Keep or by boat and holds a vault, a discarded panel, an audio log and ten world-traced puzzles.

_source: dependencies.md DEP-004, DEP-006, DEP-018 (derived from the files each row cites) 2026-12-09 · capture: derived · confidence: low · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: late-game_

## Sources (capture date 2026-12-09; reference numbers follow the P2 result)

| ref | URL | tier |
|---|---|---|
| [9] | https://www.trueachievements.com/game/The-Witness/walkthrough/11 | progression |
| [10] | https://www.trueachievements.com/game/The-Witness/walkthrough/12 | progression |
| [11] | https://www.trueachievements.com/game/The-Witness/walkthrough/13 | progression |
| [26] | https://thewitness.fandom.com/wiki/Shipwreck | late-game |
| [30] | https://thewitness.fandom.com/wiki/Audio_Logs | progression |
| [d1] | https://github.com/ArchipelagoMW/Archipelago/blob/main/worlds/witness/data/WitnessLogicVanilla.txt (every panel and door of the unmodified game, from a community randomizer) | progression |
| [d2] | https://docs.google.com/document/d/1juOzHm_D-33poSXdtiRp14-yMCEAm1pjd-eVrT2DzcY/edit (speedrunners' route document, version 6) | progression |

_source: https://www.trueachievements.com/game/The-Witness/walkthrough/11 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Single source -- verify · class:editorial-en]
