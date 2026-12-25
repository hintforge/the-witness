# Puzzles -- Index

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-24

Keyword to file mapping for puzzle-class questions, plus visual identification ("if you see X on screen, look in Y"). The Witness is a line-drawing puzzle game of 523 panels whose rules the game teaches wordlessly. Each row carries a `tier`; a row above the player's puzzle tier is not shown. Hint ladders (Lvl 1 / 2 / 3) are composed live from the facts in these files.

Note: the per-area files here describe what the panels are and how they work; the same areas' route files in `nav/` give the order of gates. Where both mention the same chain, that is on purpose (different entry points for the reader). The broad rules live in `panel_rules.md`, and the `sections/` files summarise across areas.

| Keyword / what the player sees | File | tier |
|---|---|---|
| Symbols, rules, "what does this mark mean", exceptions | [`panel_rules.md`](panel_rules.md) | none |
| Fort courtyard, white shed, first gate | [`entry_area.md`](entry_area.md) | none |
| Glass Factory, mirrored line, Symmetry Island, blue and yellow lines | [`glass_factory_symmetry_island.md`](glass_factory_symmetry_island.md) | none |
| Sun, scratches, water and reflections, ship-wheel panels | [`desert_ruins.md`](desert_ruins.md) | progression |
| Shadows, light on orange metal, timed door in the forest | [`shady_trees.md`](shady_trees.md) | progression |
| Machinery, ramps, lift, elimination mark, logging building | [`quarry.md`](quarry.md) | progression |
| Hedge mazes, life-size puzzles on platforms | [`keep.md`](keep.md) | progression |
| Village by the water, colour tiles, pink console, shack door | [`treehouse.md`](treehouse.md) | progression |
| Tram, underwater lairs, green and red tiles, tetris pieces | [`swamp.md`](swamp.md) | progression |
| Coloured glass, multicolour squares, elevator with six wires | [`bunker.md`](bunker.md) | progression |
| Pitch, sound, line graphs, bamboo maze | [`jungle.md`](jungle.md) | progression |
| Zen garden, tree cutout, bonsai, temple doors | [`monastery.md`](monastery.md) | progression |
| Town houses, tower with four doors, reflecting panel | [`town.md`](town.md) | progression |
| Summit, statues, light bridges, pillars, the way in to the Mountain | [`final_area.md`](final_area.md) | late-game |
| Timed sequence with music, record player, the cavern | [`late_puzzle.md`](late_puzzle.md) | story |
| Lines you trace in the world itself, black monoliths | [`late_discovery.md`](late_discovery.md) | late-game |

_source: https://thewitness.fandom.com/wiki/Puzzle_elements , https://thewitness.fandom.com/wiki/Getting_started 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Confirmed: 2 sources, 1 language]

## Panels per area

Every panel that exists in the area, laser panels included. A few stray panels that are not part of an area's own puzzles are left out of its row and counted in rows of their own at a higher tier. All the rows together are higher than the save screen's 523, because some panels do not count (it is not recorded which).

| Area | Panels | tier | refs |
|---|---|---|---|
| Entry courtyard and the hallway before it | 11 | none | [d1] |
| Glass Factory | 13 | none | [d1] |

_source: https://github.com/ArchipelagoMW/Archipelago/blob/main/worlds/witness/data/WitnessLogicVanilla.txt 2026-12-24 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:datamining]

| Area | Panels | tier | refs |
|---|---|---|---|
| Symmetry Island | 32 | progression | [d1] |
| Desert Ruins | 44 | progression | [d1] |
| Quarry | 53 | progression | [d1] |
| Shady Trees | 24 | progression | [d1] |
| Keep | 16 | progression | [d1] |
| Monastery | 12 | progression | [d1] |
| Town | 30 | progression | [d1] |
| Jungle | 20 | progression | [d1] |
| Bunker | 20 | progression | [d1] |
| Marsh | 58 | progression | [d1] |
| Treehouse | 63 | progression | [d1] |

_source: https://github.com/ArchipelagoMW/Archipelago/blob/main/worlds/witness/data/WitnessLogicVanilla.txt 2026-12-24 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:datamining]

| Area | Panels | tier | refs |
|---|---|---|---|
| Outside the courtyard: shed, long panel, vault, room behind the fort | 18 | late-game | [d1] |
| Orchard | 5 | late-game | [d1] |
| Shipwreck | 2 | late-game | [d1] |
| Windmill and cinema | 12 | late-game | [d1] |
| Mountain, outside | 6 | late-game | [d1] |
| Mountain, inside | 56 | late-game | [d1] |
| Discarded panels, left out of the rows above: one each in the room behind the fort, the Glass Factory, the Desert, the Quarry, the Keep, the Shipwreck, the cinema, the Jungle, the outside of the Mountain and its elevator; two each in the Town and the Treehouse | 14 | late-game | [d1] |

_source: https://github.com/ArchipelagoMW/Archipelago/blob/main/worlds/witness/data/WitnessLogicVanilla.txt 2026-12-24 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: late-game_ [Single source -- verify · class:datamining]

| Area | Panels | tier | refs |
|---|---|---|---|
| Caves, Challenge and tunnels | 75 | story | [d1] |
| The panel by the seated statue at the bottom of the Mountain, left out of the Mountain row | 1 | story | [d1] |

_source: https://github.com/ArchipelagoMW/Archipelago/blob/main/worlds/witness/data/WitnessLogicVanilla.txt 2026-12-24 · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: story_ [Single source -- verify · class:datamining]
