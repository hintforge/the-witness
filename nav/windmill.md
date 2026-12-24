---
min-enemy-tier: 2
min-puzzle-tier: 2
---
# Nav -- Windmill and underground theatre (z-wind)

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-24
**research_run:** P2 (2026-12-09)

**Type:** optional zone (no laser)
**Linear?:** yes
**Chapter:** none (open world)

Names: Windmill (wiki), "wiatrak" (GRYOnline), a Russian guide's "mill" (area 21). Entry: east of the Orchard, between the Town, the Lake and the Orchard. Every row here is late-game or higher: the underground room holds the theatre that plays the briefcase videos. Reference numbers resolve in the Sources table at the end.

## Entry and outgoing edges

| Edge | To | Type | Condition | tier | refs |
|---|---|---|---|---|---|
| E22 | z-orch | optional | Walk | late-game | [24] |
| E23 | from z-entry | optional | Across the open island | late-game | [24] |
| E40 | z-town | optional | A back passage from the underground room to the Town docks (any one of the two panels at the back door opens it) | late-game | [24] |
| E41 | z-lake | optional | Walk | late-game | [24] |
| E17 | the theatre videos | optional | The windmill powered and the underground door open; each video needs a briefcase code (gate 3) | late-game | [24][35][38] |

_source: https://thewitness.fandom.com/wiki/Windmill 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: late-game_ [Single source -- verify · class:community-wiki]

## Gates

| # | Gate | tier | refs |
|---|---|---|---|
| 1 | Entrance tile puzzle (the second tile has two solutions; one of them activates the windmill) | late-game | [24] |
| 2 | Underground A/V room: one entrance panel, one triangle panel, and two at the back door (any one opens a passage to the Town docks). Both back-door panels count toward the panel total | late-game | [24][d1] |
| 4 | A discarded panel at the bottom of the hexagon-shaped corridor | late-game | [24] |

_source: https://thewitness.fandom.com/wiki/Windmill 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: late-game_ [Single source -- verify · class:community-wiki]

| # | Gate | tier | refs |
|---|---|---|---|
| 3 | Six tiles in front of the A/V projector; each video needs a solution found in a briefcase in a secret room elsewhere | story | [24][35][38] |

_source: https://thewitness.fandom.com/wiki/Windmill , https://www.gry-online.pl/poradniki/the-witness/mapa-wyspy/zf142bf , https://stopgame.ru/show/81230/the_witness_prohozhdenie 2026-12-09 · capture: browser_fetch · confidence: high · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: story_ [Confirmed: 3 sources, 3 languages] [translated from: Polish] for the GRYOnline page and [translated from: Russian] for the StopGame page

## How many vaults and videos

| Source | Count | tier | refs |
|---|---|---|---|
| Wiki Lake page | six videos, six vaults, six clams on the lake map | late-game | [23] |
| Settled 2026-12-24 | Six vaults and six videos, all placed in `items/briefcases_and_videos.md`. The seventh box holds no film code | story | [d1][23][35] |
| Wiki Caves page, the game's panel table | the seventh box holds the code that shuts the entry gate again | story | [29][d1] |
| A Steam player | "5 out of 6 lines" found | late-game | [40] |

_source: https://github.com/ArchipelagoMW/Archipelago/blob/main/worlds/witness/data/WitnessLogicVanilla.txt , https://thewitness.fandom.com/wiki/Lake , https://www.gry-online.pl/poradniki/the-witness/mapa-wyspy/zf142bf , https://thewitness.fandom.com/wiki/Caves , https://steamcommunity.com/app/210970/discussions/0/3201496051826557147 2026-12-24 · capture: browser_fetch · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: story_ [Confirmed: 2 sources, 1 language] (GRYOnline's seven counts the seventh box)

> **Cross-system dependency** -- see `dependencies.md` DEP-011: each theatre video needs a briefcase solution, and the windmill must be powered first.
> **Cross-system dependency** -- see `dependencies.md` DEP-012: three world-traced puzzles need the windmill blades after the windmill is powered.
> **Cross-system dependency** -- see `dependencies.md` DEP-015: several Town-monolith puzzles need a theatre video, and one of them is timed by the video.

_source: dependencies.md DEP-011, DEP-012, DEP-015 (derived from the files each row cites) 2026-12-09 · capture: derived · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: story_

## Sources (capture date 2026-12-09; reference numbers follow the P2 result)

| ref | URL | tier |
|---|---|---|
| [23] | https://thewitness.fandom.com/wiki/Lake | late-game |
| [24] | https://thewitness.fandom.com/wiki/Windmill | story |
| [29] | https://thewitness.fandom.com/wiki/Caves | story |
| [35] | https://www.gry-online.pl/poradniki/the-witness/mapa-wyspy/zf142bf (Polish) | story |
| [38] | https://stopgame.ru/show/81230/the_witness_prohozhdenie (Russian) | story |
| [40] | https://steamcommunity.com/app/210970/discussions/0/3201496051826557147 | late-game |
| [d1] | https://github.com/ArchipelagoMW/Archipelago/blob/main/worlds/witness/data/WitnessLogicVanilla.txt (every panel and door of the unmodified game, from a community randomizer) | story |

_source: https://thewitness.fandom.com/wiki/Windmill 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: story_ [Single source -- verify · class:community-wiki]
