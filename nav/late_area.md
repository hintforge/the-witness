---
min-enemy-tier: 3
min-puzzle-tier: 3
---
# Nav -- A late area

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-24
**research_run:** P2 (2026-12-09)

**Type:** hidden optional zone (no laser)
**Linear?:** no
**Chapter:** none (open world)

Entry is past the fork in the final cavern described in `nav/mountain.md`. Every cave exit or door on the island is opened from inside, and each shows a lock panel on the cave side. Every row here is story tier: the zone, how to reach it and what it leads to are withheld discoveries. Puzzle detail is in `puzzles/late_puzzle.md`. Reference numbers resolve in the Sources table at the end.

## Entry and outgoing edges

| Edge | To | Type | Condition | tier | refs |
|---|---|---|---|---|---|
| E15 | from z-mount | story-gate | The underside exit of the summit box | story | [16][29][36] |
| E45 | from z-end | story-gate | The second branch of the fork at the statue | story | [18][36] |
| E16 | z-swamp, z-town, z-desert, z-wind | one-way | Shortcuts that open only from inside the caves | story | [29] |
| E43 | z-quarry | one-way | A door in the wall of the mining building, opened from inside | story | [29] |
| E44 | z-lake | one-way | A hidden path down the side of the river area | story | [29] |

_source: https://www.trueachievements.com/game/The-Witness/walkthrough/18 , https://thewitness.fandom.com/wiki/Caves , https://www.gry-online.pl/poradniki/the-witness/wyzwanie/zd142ea 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: story_ [Single source -- verify · class:community-wiki] [translated from: Polish] for the GRYOnline page

## Gates

| # | Gate | tier | refs |
|---|---|---|---|
| 1 | Prerequisite: all lasers on and aimed at the top, then trace the box again to the underside exit; the puzzle further inside, once solved, leads into the Caves | story | [16][29][36] |

_source: https://www.trueachievements.com/game/The-Witness/walkthrough/18 , https://thewitness.fandom.com/wiki/Caves , https://www.gry-online.pl/poradniki/the-witness/wyzwanie/zd142ea 2026-12-09 · capture: browser_fetch · confidence: high · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: story_ [Confirmed: 3 sources, 2 languages] [translated from: Polish] for the GRYOnline page

| # | Gate | tier | refs |
|---|---|---|---|
| 2 | Lower cavern, cavern stairs, upper cavern (two alcoves of green and orange panels), the Swamp shortcut at the top of the cavern elevator, the challenge area with the music box, the Town shortcut overlooking the Windmill theatre, and the seventh box room | story | [29] |
| 2b | The triangle-panel door at the back of the Challenge room leads to the tunnels: the seventh box (no lock of its own) and the shortcuts to the Desert, the Windmill theatre and the Town | story | [29][d1][d2] |
| 3 | Island-side doors that open only from inside: the walkway above the theatre and the door at the Windmill tunnel split, a door in the wall of the mining building, one just after the Swamp laser, and a hidden path down the side of the river area | story | [29] |

_source: https://github.com/ArchipelagoMW/Archipelago/blob/main/worlds/witness/data/WitnessLogicVanilla.txt , https://docs.google.com/document/d/1juOzHm_D-33poSXdtiRp14-yMCEAm1pjd-eVrT2DzcY/edit , https://thewitness.fandom.com/wiki/Caves 2026-12-24 · capture: browser_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: story_ [Single source -- verify · class:community-wiki] (row 2b: [Confirmed: 3 sources, 1 language])

## Must the main ending come first? No

| Fact | tier | refs |
|---|---|---|
| The wiki says "to get this briefcase you need to beat the game" and then "you can go to the bottom of the mountain to try The Challenge" | story | [29] |
| TrueAchievements offers the fork as a free choice ("You can choose either") and says to load the last autosave after the ending; GRYOnline says to reload and appear in the elevator; the speedrun "All Lasers" rules read "activate 11 lasers, pass through the Mountain, and complete the Challenge" without the end box (a digest of the speedrun.com API); a Steam reader was told he "can now trigger the ride at any time and then restore a save from before it" | story | [16][17][36][40][44] |
| Settled 2026-12-24: not required. In the game's panel table the rock wall by the statue opens from the triangle panel there, which lights once all eleven lasers have solved the box; nothing in the chain waits for the ending. The speedrun route goes Mountain, then Challenge | story | [d1][d2][16][17][36] |

_source: https://github.com/ArchipelagoMW/Archipelago/blob/main/worlds/witness/data/WitnessLogicVanilla.txt , https://docs.google.com/document/d/1juOzHm_D-33poSXdtiRp14-yMCEAm1pjd-eVrT2DzcY/edit , https://thewitness.fandom.com/wiki/Caves , https://www.trueachievements.com/game/The-Witness/walkthrough/18 , https://www.trueachievements.com/game/The-Witness/walkthrough/19 , https://www.gry-online.pl/poradniki/the-witness/wyzwanie/zd142ea , https://steamcommunity.com/app/210970/discussions/0/3201496051826557147 , https://www.speedrun.com/api/v1/games/thewitness/categories 2026-12-24 · capture: browser_fetch · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: story_ [Confirmed: 4 sources, 2 languages] [translated from: Polish] for the GRYOnline page

> **Cross-system dependency** -- see `dependencies.md` DEP-009: all eleven lasers, the Desert one via the Town reflector, expose the second exit on the underside of the summit box, which leads on to the Caves.
> **Cross-system dependency** -- see `dependencies.md` DEP-022: the seventh box's code shuts the first courtyard gate again.

_source: dependencies.md DEP-009, DEP-022 (derived from the files each row cites) 2026-12-09 · capture: derived · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: story_

## Sources (capture date 2026-12-09; reference numbers follow the P2 result)

| ref | URL | tier |
|---|---|---|
| [16] | https://www.trueachievements.com/game/The-Witness/walkthrough/18 | story |
| [17] | https://www.trueachievements.com/game/The-Witness/walkthrough/19 | story |
| [18] | https://www.trueachievements.com/game/The-Witness/walkthrough/20 | story |
| [29] | https://thewitness.fandom.com/wiki/Caves | story |
| [36] | https://www.gry-online.pl/poradniki/the-witness/wyzwanie/zd142ea (Polish) | story |
| [40] | https://steamcommunity.com/app/210970/discussions/0/3201496051826557147 | story |
| [44] | https://www.speedrun.com/api/v1/games/thewitness/categories (digest only) | story |
| [d1] | https://github.com/ArchipelagoMW/Archipelago/blob/main/worlds/witness/data/WitnessLogicVanilla.txt (every panel and door of the unmodified game, from a community randomizer) | story |
| [d2] | https://docs.google.com/document/d/1juOzHm_D-33poSXdtiRp14-yMCEAm1pjd-eVrT2DzcY/edit (speedrunners' route document, version 6) | story |

_source: https://thewitness.fandom.com/wiki/Caves 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: story_ [Single source -- verify · class:community-wiki]
