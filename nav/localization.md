# Localization toolkit -- The Witness

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-09
**research_run:** P2 (2026-12-09)

The persona reads this file when CHECKPOINT.md's `player_position.confidence < high`. It tells the persona how to ask the player where they are, and how to map their answer to a `current_zone` in `architecture.md`.

The Witness is a `hybrid` localization class (settled at P1): there is no standard map screen, two in-world map surrogates exist (below), and everything else is navigated by landmark. Rows carry a `tier`; a row above the player's puzzle tier is not shown, and a prompt is asked only at a tier the player's dials cover. Reference numbers resolve in the Sources table at the end.

## The two in-world map surrogates

| Surrogate | What it shows | tier | refs |
|---|---|---|---|
| Boat control panel | A simple island map: drag a line from the boat's circle to a dock endpoint; a second panel sets the speed. Docks on the TrueAchievements map: T3 beside the Glass Factory, 3 and 4 at the Quarry and Shady Trees, 6 Treehouse, 7 Marsh, 10 Jungle, 11 Town | progression | [1][35] |
| TrueAchievements community map (page 3) | The page says its map image "is on the boat" and numbers areas 1 to 11 plus T1 to T3, S and M; the image is not in the fetched text | none | [1] |

_source: https://www.trueachievements.com/game/The-Witness/walkthrough/3 , https://www.gry-online.pl/poradniki/the-witness/mapa-wyspy/zf142bf 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:editorial-en] [translated from: Polish] for the GRYOnline page (the boat panel row has two sources in two languages)

| Surrogate | What it shows | tier | refs |
|---|---|---|---|
| The Lake | A model of the island near the Windmill and the Town (GRYOnline) or between the Shady Trees forest, the Town and the Quarry (wiki). Lantern = laser; fountain = monolith; flower = audio log (yellow flowers for the Caves); clam = vault (video code); triangular orange leaf = discarded panel (greyed when solved) | late-game | [23][35][42] |

_source: https://thewitness.fandom.com/wiki/Lake , https://www.gry-online.pl/poradniki/the-witness/mapa-wyspy/zf142bf , https://steamcommunity.com/app/210970/discussions/4/3060743663463229387 2026-12-09 · capture: browser_fetch · confidence: high · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: late-game_ [Confirmed: 3 sources, 2 languages] [translated from: Polish] for the GRYOnline page

| Surrogate | What it shows | tier | refs |
|---|---|---|---|
| The Lake, statue | A Steam player describes a female statue holding a lantern on the lake that flickers after the lasers and has a second unlit lantern | story | [40] |

_source: https://steamcommunity.com/app/210970/discussions/0/3201496051826557147 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: story_ [Single source -- verify · class:forum]

## Landmark → zone resolution

Each area has 3 to 6 landmarks that resolve to it; the last column says how to tell it from a look-alike.

| Landmark / feature | Resolves to zone-id | Notes | tier | refs |
|---|---|---|---|---|
| A long dark underground hallway; a courtyard with a laser force field and three corner towers; a white shed with green panels; a row of blue panels | z-start, z-entry | The white shed and the blue row are practice panels, not a laser area | none | [2][19][38] |
| A building on a cliffy beach with rows of vases inside; a buoy behind a dropped wall; a central construct with melting tiles | z-glass | Looks like the Symmetry Island interior (also mirrored panels): the vases and the melted tiles are the Glass Factory | none | [5][20][38] |
| A gated island reached by wire from the factory; blue and yellow mirrored lines; steps up to a laser | z-symm | "Rock" in GamePressure; do not confuse with the Glass Factory | progression | [5][33][38] |
| A stark contrast to the orange trees; a ruined structure with a sun-lit courtyard; a round reflector on a ruined wall; a blue wet room | z-desert | Contrasts with the orange leaves of Shady Trees nearby | progression | [6][30] |
| A white and grey concrete building; a dam and doors; a boathouse with rails; elevated scaffolding; a wooden door with two panels | z-quarry | The boathouse here is not the Glass Factory "boathouse" in TrueAchievements' wording | progression | [7][10] |
| Orange and dark-orange foliage; a small temple with the laser panel visible; a metal plate with a blue panel | z-shady | Next to the Quarry dam; the laser building is visible from the start | progression | [7][8] |
| A field of grass and flowers; a short staircase and a tower; hedge mazes; glass floor paths; statues (a guitarist, a throne) | z-keep | The hedge mazes look like the Orchard only in colour; the glass floor is unique | progression | [9][30] |
| White foliage; metal grates over water; a red-panelled entry door; a rotating four-way platform; coloured pools | z-swamp | The Treehouse has water too, but no grates or pools | progression | [11] |
| Tall trees surrounded by water; docks only; panels that unfold into bridges (orange, purple, green) | z-tree | The Marsh's slow bridges look similar, but the Treehouse bridges are drawn per panel | progression | [10] |
| A building with colour-tinted glass; a pink room; an elevator that visits coloured rooms | z-bunker | Called Greenhouse by the wiki and TrueAchievements, "Szklarnia" by GRYOnline | progression | [12][22][35] |
| A large tree rising above the forest; a hidden path in the plants; a bamboo forest; a river behind the Monastery | z-jungle | The forest next to the Monastery; beach to the south | progression | [14] |
| A closed front door with a tree panel at the back of the room; four pillars; a pile of rubble; a small building behind | z-monast | The Town church also has a Monastery-like panel; the Monastery is outside the Town | progression | [13][15] |
| A tower in the centre with cables on its walls; a church; ruined buildings; a yellow-glass building; a roof with a rotating reflective panel; a concrete pier | z-town | Central, near the harbour pier | progression | [15][24][30] |
| A summit with stone arches and human statues, snow; a box held by two statues | z-mount | Do not mistake the Bunker laser cliff for the summit; a large statue of a woman is passed on the way up | progression | [16][22][39] |

_source: https://www.trueachievements.com/game/The-Witness/walkthrough/4 , https://www.trueachievements.com/game/The-Witness/walkthrough/7 , https://www.trueachievements.com/game/The-Witness/walkthrough/14 , https://thewitness.fandom.com/wiki/Entry_Area , https://thewitness.fandom.com/wiki/Glass_Factory , https://thewitness.fandom.com/wiki/Audio_Logs , https://www.gamepressure.com/thewitness/walkthrough-waterside-workshop-in/z78465 , https://stopgame.ru/show/81230/the_witness_prohozhdenie 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:editorial-en] [translated from: Russian] for the StopGame page (the entry, factory, Symmetry, Bunker, Keep, Desert, Town and Mountain rows have two or three sources; the Quarry, Shady, Marsh, Treehouse, Jungle and Monastery rows have one)

| Landmark / feature | Resolves to zone-id | Notes | tier | refs |
|---|---|---|---|---|
| A vault carved into the hill beside the path just after the courtyard gate | z-entry | A hidden optional place | late-game | [19][38] |
| Bright pink cherry-blossom trees; tree-shaped panels | z-orch | The pink trees also mark T2 (the same place); not the pink room in the Bunker | late-game | [4][25][38] |
| A wrecked ship behind the Keep; a metal walkway; a raised cabin | z-ship | The Treehouse dock overlooks it | late-game | [26] |
| A windmill east of the Orchard; a hexagonal corridor underground; a projector room with six tiles; the Town tunnel | z-wind | The Mountain also has an A/V-like "model room" | late-game | [24][38] |
| A lake shaped like the island; a river field with a bridge; steps, a small building and a statue on a peninsula | z-lake | The Lake is the in-world map | late-game | [23][28][35] |
| The final white glass rooms with light bridges; a tall column full of office furniture | z-end | Later rooms of the Mountain interior | late-game | [16][22] |
| A bonsai gate inside the pink grove | z-orch | Behind the grove's final panel | story | [25] |
| A blue-lit tunnel with rails; a cavern with two alcoves; a music box and a record player; a mine cart | z-caves | The hidden zone | story | [29] |

_source: https://thewitness.fandom.com/wiki/Entry_Area , https://www.trueachievements.com/game/The-Witness/walkthrough/6 , https://thewitness.fandom.com/wiki/Orchard , https://thewitness.fandom.com/wiki/Shipwreck , https://thewitness.fandom.com/wiki/Windmill , https://thewitness.fandom.com/wiki/Lake , https://thewitness.fandom.com/wiki/River , https://thewitness.fandom.com/wiki/Mountain , https://thewitness.fandom.com/wiki/Caves 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: story_ [Single source -- verify · class:community-wiki]

## Ask-the-player prompts

When `confidence < high` and the player asks a nav-class question, ask one of these before answering. Pick the prompt that fits what the player has volunteered. The tier is the strictest of any zone, landmark or term the prompt names; the persona asks only prompts whose tier the player's dials already cover.

- "Roughly which area are you in? If you're not sure, what's the most distinctive thing you can see around you?" (tier: none)
- "What is the biggest structure you can see right now?" (tier: none)
- "Did you arrive by boat, through a tunnel, or on foot, and which dock did you use?" (tier: none)
- "Can you see the mountain, and is it ahead, behind, or to one side of you?" (tier: none)
- "What colour are the trees or the ground around you (orange leaves, sand, grass, snow)?" (tier: progression)
- "Is there water close by: the sea at a dock, or a marsh with metal grates?" (tier: progression)
- "Is there a tall tower or a church in sight?" (tier: progression)
- "Are there pink blossoms on the trees?" (tier: late-game)
- "Is the water a lake or a river rather than the sea?" (tier: late-game)
- "Is there a mill or a ship in sight?" (tier: late-game)
- "Are you indoors, and what is the floor and wall like (glass, concrete, white rock)?" (tier: late-game)
- "Do you see a lake that looks like the island, with lanterns and flowers on it?" (tier: late-game)

Match the player's response against the table above to resolve `current_zone`. If multiple landmarks could match, ask one disambiguating follow-up -- don't guess.

## Map-element prompts (`hybrid` games only)

- "Which dock does the boat's map panel show you at, if you have used the boat?" (tier: progression)
- "If you have found the lake that models the island, which of its lights or flowers is unlit near you?" (tier: late-game)

## Sources (capture date 2026-12-09; reference numbers follow the P2 result)

| ref | URL | tier |
|---|---|---|
| [1] | https://www.trueachievements.com/game/The-Witness/walkthrough/3 | progression |
| [2] | https://www.trueachievements.com/game/The-Witness/walkthrough/4 | none |
| [4] | https://www.trueachievements.com/game/The-Witness/walkthrough/6 | late-game |
| [5] | https://www.trueachievements.com/game/The-Witness/walkthrough/7 | none |
| [6] | https://www.trueachievements.com/game/The-Witness/walkthrough/8 | progression |
| [7] | https://www.trueachievements.com/game/The-Witness/walkthrough/9 | progression |
| [8] | https://www.trueachievements.com/game/The-Witness/walkthrough/10 | progression |
| [9] | https://www.trueachievements.com/game/The-Witness/walkthrough/11 | progression |
| [10] | https://www.trueachievements.com/game/The-Witness/walkthrough/12 | progression |
| [11] | https://www.trueachievements.com/game/The-Witness/walkthrough/13 | progression |
| [12] | https://www.trueachievements.com/game/The-Witness/walkthrough/14 | progression |
| [13] | https://www.trueachievements.com/game/The-Witness/walkthrough/15 | progression |
| [14] | https://www.trueachievements.com/game/The-Witness/walkthrough/16 | progression |
| [15] | https://www.trueachievements.com/game/The-Witness/walkthrough/17 | progression |
| [16] | https://www.trueachievements.com/game/The-Witness/walkthrough/18 | late-game |
| [19] | https://thewitness.fandom.com/wiki/Entry_Area | late-game |
| [20] | https://thewitness.fandom.com/wiki/Glass_Factory | none |
| [22] | https://thewitness.fandom.com/wiki/Mountain | late-game |
| [23] | https://thewitness.fandom.com/wiki/Lake | late-game |
| [24] | https://thewitness.fandom.com/wiki/Windmill | late-game |
| [25] | https://thewitness.fandom.com/wiki/Orchard | story |
| [26] | https://thewitness.fandom.com/wiki/Shipwreck | late-game |
| [28] | https://thewitness.fandom.com/wiki/River | late-game |
| [29] | https://thewitness.fandom.com/wiki/Caves | story |
| [30] | https://thewitness.fandom.com/wiki/Audio_Logs | progression |
| [33] | https://www.gamepressure.com/thewitness/walkthrough-waterside-workshop-in/z78465 | progression |
| [35] | https://www.gry-online.pl/poradniki/the-witness/mapa-wyspy/zf142bf (Polish) | late-game |
| [38] | https://stopgame.ru/show/81230/the_witness_prohozhdenie (Russian) | late-game |
| [39] | https://steamcommunity.com/app/210970/discussions/0/458607518209693084 | progression |
| [40] | https://steamcommunity.com/app/210970/discussions/0/3201496051826557147 | story |
| [42] | https://steamcommunity.com/app/210970/discussions/4/3060743663463229387 | late-game |

_source: https://www.trueachievements.com/game/The-Witness/walkthrough/3 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Single source -- verify · class:editorial-en]
