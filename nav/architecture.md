# The Witness -- Architecture

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-09
**research_run:** P1 (2026-12-09), P2 (2026-12-09)

Cross-zone structural primitives. The persona reads this file for all cross-zone reasoning -- lookahead warnings (Rule 2), backtrack queries (Rule 3), reachability checks (Rule 4), locks-and-keys notifications (Rule 5). Per-zone gate lists live in `nav/<zone>.md` (created at P2, indexed in `nav/index.md`) and reference this file's graph by edge ID. Drift between this file and per-zone files is a bug; run a consistency pass after each ingestion.

Every table row carries its own `tier` value (the `spoiler:` vocabulary); the table's `_source:` line carries the strictest tier in the table. Reference numbers in the `refs` column resolve in the Sources table at the end of this file.

## Hintforge manifest

<!-- Read by the reader at session start (see docs/corpus-format.md §3). Bump corpus-core-version only when a change to docs/corpus-format.md would break an older reader; see the Versioning subsection in that doc. game-version-* fields describe the game build the corpus was authored against (player-supplied at setup; required as of v3); they are orthogonal to corpus-core-version (which is the schema axis). -->

```
corpus-core-version: 6
game-version: "latest"
game-version-platform: "PC / Steam"
game-version-as-of: 2026-12-09
vector-extensions: puzzles
```

Build note: no semantic version string was found; the latest Steam record seen at research time was changenumber 41020336, updated 16 November 2026. No DLC was found (absence of mention, not proof); the successor game announced on Steam is a separate title, not DLC.

_source: https://steamdb.info/app/210970/ , https://store.steampowered.com/app/210970/The_Witness/ , https://en.wikipedia.org/wiki/The_Witness_(2016_video_game) 2026-12-09 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 3 sources, 1 language]

## Vector extensions

<!-- Wizard populates from Step 7 conditional-creation decisions. One entry per extension created. Reader uses this list to route topical questions to the right folder. Semantics are one line each; folders may be absent if the game does not need them. -->

- `puzzles/` -- puzzle-rule and per-area puzzle files with hint-ladder material, indexed by `puzzles/index.md`

## Zone Graph

**Game-type label:** open-world-explorative-only (Stage 0 prior confirmed by P1, 2026-12-09)
**Localization-mechanism class:** hybrid (P1 corrects the Stage 0 prior "landmark": there is no standard map screen, but the boat's control panel carries a simple island map, and navigation is otherwise by landmark names; see `nav/localization.md`, filled at P2)
**Entry node:** z-start, then z-entry
**Hub nodes:** none (every area opens off the island and can be done in any order once the first courtyard gate is open)
**Source-language set:** English (developer Thekla, Inc.); Polish read at P1 (gry-online.pl); Russian pages found but not read; Japanese not tried.

_source: https://store.steampowered.com/app/210970/The_Witness/ , https://www.gry-online.pl/poradniki/the-witness/mapa-wyspy/zf142bf , https://thewitness.fandom.com/wiki/Getting_started 2026-12-09 · capture: browser_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 3 sources, 2 languages] [translated from: Polish] for the Polish page

**Nodes** (zone-ids were minted by P1 for this guide; they are not game data):

| zone-id | Zone | Laser area | tier | refs |
|---|---|---|---|---|
| z-start | Underground start and tube passage | no | none | [41][52] |
| z-entry | Entry Area (fort courtyard, white shed) | no | none | [10] |
| z-glass | Glass Factory (symmetry tutorial) | no | none | [2][17] |
| z-symm | Symmetry Island | yes | progression | [17] |
| z-desert | Desert Ruins (exterior, interior, elevator) | yes | progression | [18] |
| z-quarry | Quarry including the Logging Facility | yes | progression | [24] |
| z-shady | Shady Trees (left gate, right gate, laser room) | yes | progression | [19] |
| z-keep | Keep (hedge mazes, life-size puzzles, tower) | yes | progression | [20] |
| z-tree | Treehouse (village, burned treehouse, back exit to the Keep) | yes | progression | [23] |
| z-swamp | Swamp / Marsh (tram, underwater lairs, centre house) | yes | progression | [21] |
| z-bunker | Bunker / Greenhouse (lab, elevator) | yes | progression | [22] |
| z-jungle | Jungle including the bamboo forest | yes | progression | [26] |
| z-monast | Monastery (zen garden, temple interior) | yes | progression | [25] |
| z-town | Town (terrace, houses, laser tower) | yes | progression | [27] |
| z-entry-side | Entry Area cliffside gate area | no | late-game | [10] |
| z-mount | Mountain exterior (summit, statues, box, three latches) | no | late-game | [31][6] |
| z-end | The End: the Mountain interior (top, middle and ground floors, final area) | no | late-game | [6] |
| z-caves | Caves (cavern, Challenge, music box, shortcuts) | no | late-game | [5] |
| z-wind | Windmill and the underground theatre | no | late-game | [8][11] |
| z-ship | Shipwreck | no | late-game | [8][14] |
| z-orch | Orchard (optional) | no | late-game | [3][16] |
| z-lake | Lake, River, Peninsula and The Bay (wiki "other areas"; P2 gave the boundaries of the first three in `nav/lake_group.md`; The Bay stays unread, [location inventory incomplete]) | no | late-game | [3][37] |

_source: https://thewitness.fandom.com/wiki/Areas , https://www.gry-online.pl/poradniki/the-witness/mapa-wyspy/zf142bf , https://www.gamepressure.com/thewitness/game-guide/z28e05 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: late-game_ [Single source -- verify · class:community-wiki]

**Edges:**

| Edge | From | To | Type | Direction | Condition | Point of no return | Notes | tier | refs |
|---|---|---|---|---|---|---|---|---|---|
| E1 | z-start | z-entry | one-way | forward | Tube passage, then the first two line puzzles | none | The player emerges from an underground bunker | none | [41][52] |
| E2 | z-entry (courtyard) | all laser zones | story-gate | forward | Solve the courtyard panel chain; its last panel opens the gate held by a laser force field and accepts any path | none | | none | [10][52] |
| E3 | z-entry | z-glass | optional | forward | Walk the path; tutorial panels in the white shed and the long panel beyond it | none | | none | [10][2] |
| E4 | z-glass | z-symm | story-gate | forward | Activate the first gate in the Glass Factory; Symmetry Island has a second gate opened by its required Part 2 panels | none | | none | [17] |
| E5 | z-entry | z-desert | hub-spoke | both | Walk | none | | none | [18][30][37] |
| E6 | z-shady | z-quarry | conditional | both | Two ways in: through the Shady Trees forest, or through two locked doors | none | | progression | [24] |
| E7 | z-tree | z-keep | optional | forward | Back exit: rearrange the 4th and 10th panels on the top-right orange path and solve a new panel to drop a bridge | none | | progression | [23] |
| E8 | boat docks (near z-town, z-glass, z-tree, z-quarry, z-swamp and the jungle beach) | boat docks | fast-travel | both | The boat must be unlocked first; a map panel selects the dock and a side panel sets the speed. Where the boat is first unlocked is disputed, and P2 made it six claims: south of the Jungle (GRYOnline); a dock past the Town with a boat-shaped panel (wiki); an early Quarry visit, the boathouse panel outlined as a boat (TrueAchievements); a switch inside the Glass Factory (GamePressure); "the pier from which you can call the boat the first time; also at the sawmill" (StopGame); a Marsh door pair that opens a dock. No first-hand source says which comes first. Reading, [Hypothesis -- unverified]: each dock end has its own summon panel, and the first dock a player reaches depends on the route (the Glass Factory is nearest the start). A destination is chosen by dragging a line on the boat's map panel; this is transport between unlocked docks, not a teleport | none | | progression | [37][16][30][p2-1][p2-10][p2-33][p2-35][p2-38][p2-11] |
| E9 | z-entry (courtyard) | z-entry-side | conditional | forward | After the laser door is open, set the two-solution courtyard maze so the top wire lights; exit, pass the bunker door, climb the hill past the crumbling wall; two panel doors inside | none | The area holds an audio log and a discarded triangle panel. P2: this is the cliffside gate, a different door from the side gate (a locked wooden gate near the entry area, reached through the other switch of the two-exit courtyard panel, also with an audio log and a discarded triangle panel); both hang off the same two-exit panel. See `nav/entry_area.md` | late-game | [10][7][p2-2][p2-19][p2-30] |
| E10 | z-keep | z-ship | optional | forward | Doorway behind the Keep, past the floor mazes, left tower and metal walkway | none | Also reachable by boat | late-game | [8][14] |
| E11 | any laser zones | z-mount | story-gate | forward | Fire enough lasers at the Mountain: seven per GRYOnline, GamePressure, the wiki, the speedrun category "7 Lasers" (a digest, not page text) and a Steam answer; eight per TrueAchievements alone. P2 weight: seven. The Desert laser does not hit the Mountain until a Town reflector is turned (E12) | none | | late-game | [37][30][31][48][p2-3][p2-22][p2-31][p2-35][p2-40][p2-44] |
| E12 | z-town (reflector) | z-desert laser to z-mount | conditional | forward | Rotate the Town's reflecting panel so the Desert laser reaches the Mountain | none | | late-game | [31][16] |
| E13 | z-mount (summit box) | z-end | story-gate | forward | Solve the box switch, then the floor puzzle with three starting points and three latches, each drawn from a fixed viewing angle; the stairs open | none | | late-game | [31][6][34] |
| E14 | z-end (first rooms) | z-end (final area) | story-gate | forward | Light-bridge rooms, elevator, ground-floor room puzzle, timed-door puzzles, then eight pillars | none | | late-game | [6][32][34] |
| E15 | z-mount (underside of the summit box) | z-caves | story-gate | forward | All 11 lasers must point at the Mountain; a second line exit on the underside of the box lights a cable to a screen before the end area and opens a timed door. Whether the main finish must come first is disputed (wiki: yes; TrueAchievements: either). P2 weight: not required, a save from before the final elevator is enough (TrueAchievements, GRYOnline, the speedrun "All Lasers" rules digest and a Steam reader); the wiki says the reverse and no first-hand source settles it. In P2's reading the exit is the second branch of the fork at the statue (E45) | none | | late-game | [5][31][34][p2-16][p2-17][p2-29][p2-36][p2-40][p2-44] |
| E16 | z-caves | z-swamp, z-town, z-desert, z-wind | one-way | both | Cavern elevator shortcut to the swamp; passage above the theatre; left shortcut to the Town (a puzzle); right shortcut to the windmill and the desert ruins. P2 adds a door in the wall of the mining building (the Quarry) and a hidden path down the side of the river area (E43, E44); every one opens only from inside | none | | late-game | [5][7][p2-29] |
| E17 | z-wind | theatre videos 1 to 6 | optional | forward | Door unlocked and the Windmill powered; briefcase diagrams unlock the matching video puzzle | none | | late-game | [8][11][37] |
| E18 | z-end (final area) | the ending | story-gate | forward | Activate the box that rises from the water | none; the game then places the player back at the start, so reload the last autosave to continue | | story | [6][32][34] |
| E19 | z-entry (courtyard gate) | alternate passage | conditional | forward | Line the sun up with the end of the white pole above the gate and "solve" the sun | point-of-divergence: you are trapped in the passage until you restart; re-solving the courtyard panel relocks the gate | | story | [10][9][16][52] |

_source: https://thewitness.fandom.com/wiki/Entry_Area_(Walkthrough) , https://www.gry-online.pl/poradniki/the-witness/mapa-wyspy/zf142bf , https://www.trueachievements.com/game/The-Witness/walkthrough/18 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Single source -- verify · class:community-wiki] [Contradicted across sources -- see notes] for E8, E11, E15; E8 and E11 disagree on the figures named in their rows; E15 disagrees on the order of the main finish; P2 added sources to E8, E11 and E15 and the disagreement stays on all three

P2 edges (the adjacencies the per-zone files in this folder list; IDs continue the table above). Edges marked "both" can be walked either way.

| Edge | From | To | Type | Direction | Condition | Point of no return | Notes | tier | refs |
|---|---|---|---|---|---|---|---|---|---|
| E26 | z-symm | z-desert | hub-spoke | both | Along the coast | none | | progression | [p2-5][p2-6] |
| E27 | z-desert | z-shady | hub-spoke | both | Walk | none | | progression | [p2-6][p2-8] |
| E28 | z-shady | z-keep | hub-spoke | both | Walk | none | | progression | [p2-8][p2-9] |
| E29 | z-keep | z-swamp | hub-spoke | both | The white-foliage path | none | | progression | [p2-11][p2-26] |
| E30 | z-quarry | z-tree | conditional | both | By boat | none | The boat has to be unlocked first (E8) | progression | [p2-7][p2-10] |
| E31 | z-quarry | z-lake | optional | both | Walk or by boat | none | | late-game | [p2-7] |
| E32 | z-tree | z-lake | optional | both | Boat from the Treehouse dock | none | | late-game | [p2-10] |
| E33 | z-swamp | z-lake | optional | both | Dock opened by the door pair on the Marsh observation level | none | | late-game | [p2-11] |
| E34 | z-swamp | z-bunker | optional | both | The optional connection bridge | none | | progression | [p2-11][p2-12] |
| E35 | z-swamp | z-jungle | optional | both | Boat dock | none | | progression | [p2-14] |
| E36 | z-monast | z-jungle | optional | both | Walk; the Monastery is next to the Jungle | none | | progression | [p2-13][p2-14] |
| E37 | z-jungle | z-lake | optional | both | The Peninsula beach | none | | late-game | [p2-14][p2-27] |
| E38 | z-town | z-monast | optional | both | Walk | none | | progression | [p2-13][p2-15] |
| E39 | z-monast | z-lake | optional | both | The River field behind the Monastery | none | | late-game | [p2-28] |
| E42 | z-town | z-lake | optional | both | Walk or by boat | none | | late-game | [p2-15] |
| E24 | z-glass | z-lake | conditional | both | Boat dock "T3" beside the Glass Factory | none | | late-game | [p2-1][p2-33] |

_source: https://www.trueachievements.com/game/The-Witness/walkthrough/3 , https://www.trueachievements.com/game/The-Witness/walkthrough/9 , https://www.trueachievements.com/game/The-Witness/walkthrough/12 , https://www.trueachievements.com/game/The-Witness/walkthrough/13 , https://www.trueachievements.com/game/The-Witness/walkthrough/16 , https://thewitness.fandom.com/wiki/River 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Single source -- verify · class:editorial-en] (E28, E37, E39 differ in source class; E37 and E39 name the Lake group, which is late-game)

| Edge | From | To | Type | Direction | Condition | Point of no return | Notes | tier | refs |
|---|---|---|---|---|---|---|---|---|---|
| E20 | z-entry | z-orch | optional | both | Path from the entry area | none | | late-game | [p2-25] |
| E21 | z-orch | z-glass | optional | both | Walk | none | | late-game | [p2-25] |
| E22 | z-orch | z-wind | optional | both | Walk | none | | late-game | [p2-24][p2-25] |
| E23 | z-entry | z-wind | optional | both | Across the open island | none | | late-game | [p2-24] |
| E25 | z-symm | z-orch | hub-spoke | both | Coast path | none | | late-game | [p2-25] |
| E40 | z-town | z-wind | optional | both | The Windmill tunnel to the Town docks; any one of two panels at the underground back door opens it | none | | late-game | [p2-24] |
| E41 | z-wind | z-lake | optional | both | Walk | none | | late-game | [p2-24] |
| E43 | z-caves | z-quarry | one-way | one-way z-caves to z-quarry | A door in the wall of the mining building, opened from inside | none | | story | [p2-29] |
| E44 | z-caves | z-lake | one-way | one-way z-caves to z-lake | A hidden path down the side of the river area, opened from inside | none | | story | [p2-29] |
| E45 | z-end | z-caves | story-gate | forward | The second branch of the fork at the statue (the first branch is the main finish, E18) | none; the first branch ends the game | | story | [p2-18][p2-36] |

_source: https://thewitness.fandom.com/wiki/Orchard , https://thewitness.fandom.com/wiki/Windmill , https://thewitness.fandom.com/wiki/Caves , https://www.trueachievements.com/game/The-Witness/walkthrough/20 , https://www.gry-online.pl/poradniki/the-witness/wyzwanie/zd142ea 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: story_ [Single source -- verify · class:community-wiki] [translated from: Polish] for the GRYOnline page (E45 has two sources, TrueAchievements and GRYOnline)

**Edge types:**
- `story-gate` -- passing this edge advances the story; usually one-way at time of passing
- `one-way` -- direction is permanently fixed
- `optional` -- player's choice; access is permanent
- `hub-spoke` -- connection between hub node and a dungeon/zone; usually bidirectional
- `fast-travel` -- fast-travel network edge
- `conditional` -- access depends on a flag (item, story progress, NG+)

**Point-of-no-return subtypes:**
- `permanent` -- passing locks out the source zone forever
- `chapter-bound` -- access ends at chapter transition, may resume later
- `missable-trigger` -- passing locks out a missable item or quest in another zone
- `point-of-divergence` -- choice gate; alternative branch becomes unreachable

## Chapter ↔ Zone Mapping

There are no chapters or missions. Eleven laser areas stand open once the first courtyard gate is passed, and their order is the player's choice.

_source: https://www.trueachievements.com/game/The-Witness/walkthrough/1 , https://www.gry-online.pl/poradniki/the-witness/mapa-wyspy/zf142bf 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:editorial-en]

Area names: the console achievement name is the canonical name here; the other columns are aliases found in sources.

| zone-id | Canonical (console name) | Wiki name | GamePressure (en) | GRYOnline (pl) | Other aliases | tier | refs |
|---|---|---|---|---|---|---|---|
| z-desert | Desert Ruin | Desert Ruins | Temple of the Sun | Swiatynia slonca | Sand temple, Sun Temple | progression | [18][33][37][53][46] |
| z-quarry | Quarry | Quarry (+ Logging Facility) | Quarry | Kamieniolom | Quarry/Logging | progression | [24][33][37][53] |
| z-shady | Shady Trees | Shady Trees | Forest | Las | Orange tree grove, Orange Trees | progression | [19][33][37][46] |
| z-keep | Keep | Keep | Keep | Zamek | Hedge tower, Hedge Maze | progression | [20][33][37][46] |
| z-tree | Treehouses | Treehouse | Tree house | Domki na drzewach | Tree village | progression | [23][33][37][46] |
| z-swamp | Marsh | Swamp | Swamp | Bagna | Color Swamp is an unverified link | progression | [21][33][37][46] |
| z-bunker | Bunker | Bunker (Greenhouse) | Greenhouse | Szklarnia | Greenhouse Lab | progression | [22][33][37][46] |
| z-jungle | Jungle | Jungle | Jungle | Dzungla | Tropical Forest, Bamboo Forest, Sound Garden | progression | [26][33][37][46] |
| z-monast | Monastery | Monastery | Monastery | Kapliczka | Tree temple, Red Tree Temple | progression | [25][33][37][46] |
| z-town | Town | Town | The Town | Miasteczko | Town Square, Hub | progression | [27][33][37][46] |

_source: https://thewitness.fandom.com/wiki/Areas , https://www.gamepressure.com/thewitness/game-guide/z28e05 , https://www.gry-online.pl/poradniki/the-witness/mapa-wyspy/zf142bf , https://gamesradar.com/the-witness-walkthrough-puzzle-solutions-guide/21 2026-12-09 · capture: browser_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Confirmed: 4 sources, 2 languages] [translated from: Polish] for the GRYOnline column

| zone-id | Canonical (console name) | Wiki name | GamePressure (en) | GRYOnline (pl) | Other aliases | tier | refs |
|---|---|---|---|---|---|---|---|
| z-symm | Symmetry | Symmetry Island (after the Glass Factory) | Rock | Skala | Water house, Red gate, Pottery; a Russian guide numbers it fifth, the first laser | progression | [17][33][37][53][46][p2-5][p2-33][p2-35][p2-38] |
| z-glass | none (a tutorial area, no laser) | Glass Factory | Waterside workshop | Warsztat na nabrzezu | "boathouse" (TrueAchievements); a Russian guide numbers it fourth | none | [p2-20][p2-33][p2-35][p2-38] |

_source: https://thewitness.fandom.com/wiki/Glass_Factory_(Walkthrough) , https://www.gamepressure.com/thewitness/walkthrough-waterside-workshop-in/z78465 , https://www.gry-online.pl/poradniki/the-witness/mapa-wyspy/zf142bf , https://stopgame.ru/show/81230/the_witness_prohozhdenie 2026-12-09 · capture: browser_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Confirmed: 4 sources, 3 languages] [translated from: Polish] for the GRYOnline column and [translated from: Russian] for the StopGame column. P2 settled the P1 question: "Waterside workshop" is the Glass Factory and "Rock" is Symmetry Island, two different places (GamePressure's workshop chapter says its panels supply power to the rock; the wiki and StopGame order the factory first). The P1 note that the two aliases belonged to Symmetry Island is superseded.

| zone-id | Canonical (console name) | Wiki name | Notes | tier | refs |
|---|---|---|---|---|---|
| z-mount | Endgame (achievement name) | Mountain ("The End" is its interior) | GamePressure "Mountain", GRYOnline "Gora" | late-game | [6][33][37][46] |
| z-caves | Challenge (achievement name) | Caves (Challenge) | GamePressure chapter "Challenge", GRYOnline "Wyzwanie" | late-game | [5][34][46] |

_source: https://thewitness.fandom.com/wiki/Mountain_(Walkthrough) , https://thewitness.fandom.com/wiki/Caves_(Walkthrough) , https://www.gamepressure.com/thewitness/challenge/z88574 2026-12-09 · capture: browser_fetch · confidence: high · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: late-game_ [Confirmed: 3 sources, 2 languages] [translated from: Polish] for the GRYOnline names

Laser order (all sources agree it is free; they differ on whether a recommended order matters). TrueAchievements gives the clockwise order met from the Entry exit as Symmetry, Desert, Quarry, Shady Trees, Keep, Treehouse, Marsh, Bunker, Jungle, Monastery, Town, and a "learning order" of Symmetry, Desert, Shady Trees, Marsh, Treehouse, Keep, Bunker, Jungle, Monastery, Quarry, Town, with an early short dip into the Quarry to get the boat. GRYOnline says the activation order is completely free. GamesBeat and GamesRadar list areas in yet different page orders; none is a rule.

_source: https://www.trueachievements.com/game/The-Witness/walkthrough/5 , https://www.gry-online.pl/poradniki/the-witness/mapa-wyspy/zf142bf , https://gamesradar.com/the-witness-walkthrough-puzzle-solutions-guide/21 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Contradicted across sources -- see notes] [translated from: Polish] for the GRYOnline claim

## Optional Content

| Name | Unlock condition | Access window | Parent zone | Recommended point | Failure mode | tier | refs |
|---|---|---|---|---|---|---|---|
| Audio logs (49 listed by the wiki, 41 per GRYOnline; the P2 reading of the difference is in `items/audio_logs.md`) | Location-specific; see `items/audio_logs.md` | permanent | island-wide | any | always-available | progression | [7][37] |

_source: https://thewitness.fandom.com/wiki/Audio_Logs , https://www.gry-online.pl/poradniki/the-witness/mapa-wyspy/zf142bf 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Contradicted across sources -- see notes] [translated from: Polish] for the GRYOnline figure

| Name | Unlock condition | Access window | Parent zone | Recommended point | Failure mode | tier | refs |
|---|---|---|---|---|---|---|---|
| Optional panels: Symmetry Island Part 1 panels, the Swamp red tiles at the doorway, the Town darkroom, orange container tiles | none | permanent | z-symm, z-swamp, z-town, z-shady | any | easily missed only for a 100% count | progression | [4][49][17][21][27] |
| Discarded triangle panels (the wiki Lake page counts 14; GRYOnline says "a few dozen" arrow puzzles; unresolved, see `items/briefcases_and_videos.md`) | scattered around the island; practice for later panels | permanent | island-wide | any | always-available | late-game | [37][49][4] |
| Optional puzzles: the Orchard, Caves cavern puzzles, elevator panels (ride every elevator both up and down) | various | permanent | z-orch, z-caves, elevators | any | easily missed for a 100% count | late-game | [4][49][5] |
| Environmental puzzles (135) and six obelisks; see `puzzles/environmental_puzzles.md` | Find the first one; each solved one lights its obelisk | permanent; a few have timing windows or need a boat, the Desert laser redirect, a theatre video or the Challenge tunnel | island-wide | any time after seeing an area | always-available; some need other unlocks | late-game | [1][4][37] |
| Briefcases and the six theatre videos; see `items/briefcases_and_videos.md` | Vault door puzzles; the Windmill must be powered | permanent | z-entry, z-desert, z-monast, z-ship, z-mount, z-caves | any; vault 4 only after the Challenge | always-available except vault 4 (late) | late-game | [8][37] |
| The Challenge (the hidden Steam achievement, per secondary sources); see `puzzles/the_challenge.md` | All 11 lasers on the Mountain, the Mountain entry, the Caves puzzle chain | repeatable | z-caves | after the main game | repeatable by reloading the last autosave | late-game | [5][31][34][39][50] |

_source: https://thewitness.fandom.com/wiki/Getting_started , https://steamcommunity.com/app/210970/discussions/4/3060743663463229387 , https://www.gry-online.pl/poradniki/the-witness/mapa-wyspy/zf142bf , https://www.gamepressure.com/thewitness/challenge/z88574 2026-12-09 · capture: browser_fetch · confidence: high · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: late-game_ [Confirmed: 2 sources, 1 language] [translated from: Polish] for GRYOnline figures; [Contradicted across sources -- see notes] for the discarded-triangle count (14 against "a few dozen"; wiki Lake page [p2-23] and GRYOnline [p2-35])

| Name | Unlock condition | Access window | Parent zone | Recommended point | Failure mode | tier | refs |
|---|---|---|---|---|---|---|---|
| Alternate ending; see `sections/endings.md` | Courtyard gate sun alignment | any time; can be undone | z-entry | usually done early | point-of-divergence until a restart or a relock | story | [10][9][16][52] |

_source: https://thewitness.fandom.com/wiki/Entry_Area_(Walkthrough) , https://www.escapistmagazine.com/see-with-jonathan-blows-eyes-in-this-crazy-the-witness-secret-ending 2026-12-09 · capture: browser_fetch · confidence: high · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: story_ [Confirmed: 2 sources, 1 language]

| Name | Unlock condition | Access window | Parent zone | Recommended point | Failure mode | tier | refs |
|---|---|---|---|---|---|---|---|
| Perspective easter eggs (25 listed), a secret sandcastle, a dog statue; see `sections/story_notes.md` | explore | permanent | island-wide | any | none | late-game | [9] |

_source: https://thewitness.fandom.com/wiki/Easter_Eggs 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: late-game_ [Single source -- verify · class:community-wiki]

## Support Topology

### Save stations

There are no save stations. The game autosaves. P2 reference numbers are written `[p2-n]` and resolve in the second Sources table at the end of this file.

| Fact | tier | refs |
|---|---|---|
| The game autosaves; there is no manual save and no quit-to-save option. A 2016 Steam reply from the developer account says Steam Cloud is supported "so it should be automatic"; a player describes the only way to switch saves as "start new game" then "load a game"; a Push Square report says the game neither backs saves up automatically nor rotates multiple saves, and that loading another save when stuck overwrites the stuck state | none | [p2-39][p2-46] |
| Save location on PC: Windows `%APPDATA%\The Witness\`; macOS `$HOME/Library/Application Support/The Witness/`; Steam Cloud syncs up to 100 MB | none | [p2-39][p2-45] |
| The boat moves between unlocked docks (a destination is chosen by dragging a line on its panel); it is transport, not a teleport | none | [p2-1][p2-35] |

_source: https://steamcommunity.com/app/210970/discussions/0/458607518209693084 , https://www.pushsquare.com/news/2016/01/try_not_to_witness_this_game-breaking_bug_in_the_witness , https://www.pcgamingwiki.com/wiki/The_Witness , https://www.trueachievements.com/game/The-Witness/walkthrough/3 , https://www.gry-online.pl/poradniki/the-witness/mapa-wyspy/zf142bf 2026-12-09 · capture: browser_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language] [translated from: Polish] for the GRYOnline page (the boat row has two sources in two languages)

| Fact | tier | refs |
|---|---|---|
| How a player can tell a save happened: no page read describes a save icon, message or sound. A Steam thread suggests picking the save with the highest number of solved puzzles as the latest, so the load menu shows a puzzle counter | progression | [p2-39] |

_source: https://steamcommunity.com/app/210970/discussions/0/458607518209693084 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:forum]

| Fact | tier | refs |
|---|---|---|
| The counter on the load menu is shaped "523 + 135 + 6", which hints at what else the island holds | late-game | [p2-39] |

_source: https://steamcommunity.com/app/210970/discussions/0/458607518209693084 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: late-game_ [Single source -- verify · class:forum]

| Fact | tier | refs |
|---|---|---|
| Autosave triggers: "autosaves after puzzles" and "a new save slot every 100 panels" appear only in a search summary of a Giant Bomb thread (the page asks for a login); no page read states a trigger | none | [p2-48] |
| Per-area save points were not found in any page read [location inventory incomplete] | none | [p2-39] |

_source: https://www.giantbomb.com/forums/the-witness-4252/how-do-you-save-1791024/ 2026-12-09 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Hypothesis -- unverified] (search-result summary only; the page was not read)

| Fact | tier | refs |
|---|---|---|
| Save near the end: Steam users report a save is written at the final elevator and that the elevator can be opened again from inside by a puzzle; the ending then resets the island (the "ride" can be restored with an earlier save). TrueAchievements and GRYOnline both tell players to load the last autosave after the ending. The only locatable save is at the final elevator | story | [p2-17][p2-36][p2-39][p2-40] |

_source: https://www.trueachievements.com/game/The-Witness/walkthrough/19 , https://www.gry-online.pl/poradniki/the-witness/wyzwanie/zd142ea , https://steamcommunity.com/app/210970/discussions/0/458607518209693084 , https://steamcommunity.com/app/210970/discussions/0/3201496051826557147 2026-12-09 · capture: browser_fetch · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Contradicted across sources -- see notes] [translated from: Polish] for the GRYOnline page

### Fast-travel network

| Fact | tier | refs |
|---|---|---|
| None: no fast-travel in this game (absence of mention in every page read; not proof). The boat (edge E8) is a transport between unlocked docks, not a teleport | none | [p2-1][p2-35] |

_source: https://www.trueachievements.com/game/The-Witness/walkthrough/3 , https://www.gry-online.pl/poradniki/the-witness/mapa-wyspy/zf142bf 2026-12-09 · capture: browser_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Hypothesis -- unverified] for the "none" half (absence of mention); the boat panel half is confirmed by two sources [translated from: Polish] for the GRYOnline page

### Hub access

| Fact | tier | refs |
|---|---|---|
| There is no central return point: no hub and no bed. Practical orientation points: the Town is "practically in the center of the map" and the Mountain is "the focal point of the island" | none | [p2-1][p2-15] |

_source: https://www.trueachievements.com/game/The-Witness/walkthrough/3 , https://www.trueachievements.com/game/The-Witness/walkthrough/17 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:editorial-en]

How to get back from each area (exits and shortcuts found; `nav/<zone>.md` carries the detail):

| Zone | Return, exits and shortcuts | tier | refs |
|---|---|---|---|
| z-desert | The elevator at the laser room; a door at the back of the structure | progression | [p2-6] |
| z-quarry | A cyan panel on the walkway returns the lift to ground level; the boathouse boat | progression | [p2-7][p2-10] |
| z-shady | An open island, no gates after the laser building opens | progression | [p2-8] |
| z-tree | Boat from the dock, or the orange bridge to a drawbridge by the Keep; a switch to reopen a closed door | progression | [p2-10] |
| z-swamp | Raise the platform again by its middle panel, then walk out or take the boat; the dock is opened by the door pair on the observation level | progression | [p2-11] |
| z-bunker | The elevator (mistakes send it down); the connection bridge to the Marsh | progression | [p2-11][p2-12] |
| z-jungle | An exit switch beside the laser | progression | [p2-14] |
| z-monast | The front gate; the Town side | progression | [p2-13] |

_source: https://www.trueachievements.com/game/The-Witness/walkthrough/8 , https://www.trueachievements.com/game/The-Witness/walkthrough/9 , https://www.trueachievements.com/game/The-Witness/walkthrough/10 , https://www.trueachievements.com/game/The-Witness/walkthrough/12 , https://www.trueachievements.com/game/The-Witness/walkthrough/13 , https://www.trueachievements.com/game/The-Witness/walkthrough/14 , https://www.trueachievements.com/game/The-Witness/walkthrough/15 , https://www.trueachievements.com/game/The-Witness/walkthrough/16 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:editorial-en]

| Zone | Return, exits and shortcuts | tier | refs |
|---|---|---|---|
| z-glass, z-symm | The wire and floor line lead out; boat dock "T3" at the Glass Factory (TrueAchievements map) and a boat-summon switch inside the workshop (GamePressure) | progression | [p2-1][p2-33] |
| z-town | The Windmill tunnel back passage to the Town docks | late-game | [p2-24] |
| z-wind | A back door passage to the Town docks (either of two panels) | late-game | [p2-24] |
| z-keep, z-ship | A walkway to the wreck; the Marsh by the white-foliage path | late-game | [p2-11][p2-26] |

_source: https://www.trueachievements.com/game/The-Witness/walkthrough/3 , https://www.gamepressure.com/thewitness/walkthrough-waterside-workshop-in/z78465 , https://thewitness.fandom.com/wiki/Windmill , https://thewitness.fandom.com/wiki/Shipwreck , https://www.trueachievements.com/game/The-Witness/walkthrough/13 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Single source -- verify · class:community-wiki] (the first and last rows have two sources)

| Zone | Return, exits and shortcuts | tier | refs |
|---|---|---|---|
| z-mount, z-end | The elevator can be ridden back up (a discarded panel on the way); the ending box can be left through a floor line panel before it closes | story | [p2-17][p2-22] |
| z-caves | Shortcuts to the Swamp, the Town, the mining building, the river area and the theatre walkway; all open from inside only | story | [p2-29] |
| z-entry, z-start | After the gate opens everything is open; the courtyard gate can be re-locked after the ending (the seventh box in the Caves) | story | [p2-29] |

_source: https://www.trueachievements.com/game/The-Witness/walkthrough/19 , https://thewitness.fandom.com/wiki/Mountain , https://thewitness.fandom.com/wiki/Caves 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: story_ [Single source -- verify · class:community-wiki] (the first row has two sources, TrueAchievements and the wiki)

| Fact | tier | refs |
|---|---|---|
| Pausing during the Challenge stops its music and clock; the speedrun Safety Strats page documents a "Challenge Pause Glitch" that shuts panels but lets pillars finish powering | story | [p2-18][p2-36][p2-43] |

_source: https://www.trueachievements.com/game/The-Witness/walkthrough/20 , https://www.gry-online.pl/poradniki/the-witness/wyzwanie/zd142ea , https://www.speedrun.com/thewitness/guides/tso34 2026-12-09 · capture: browser_fetch · confidence: high · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: story_ [Confirmed: 3 sources, 2 languages] [translated from: Polish] for the GRYOnline page

## Locks and Keys

Every row names the matched key or unlock condition and a page, or records `key: unknown` with its gap. Row numbers follow the P2 result. The tables are grouped by corroboration label; the numbers keep the order. P2 reference numbers are written `[p2-n]`.

| # | Lock location | Key required | Key source | Visible before key? | Notes | tier | refs |
|---|---|---|---|---|---|---|---|
| 1 | z-entry: courtyard laser force-field gate | Three latches, each fed by a corner-tower panel, then the gate panel | z-entry towers | yes (latches and cables are seen) | one tower panel has two exits | none | [p2-2][p2-19][p2-32][p2-38] |
| 5 | z-glass: front door, blue-grid symmetry panel | Panel on the door | z-glass | yes | mirrored line | none | [p2-5][p2-21] |
| 6 | z-glass to z-symm: first gate of the island | Three distorted tiles on the far face of the central construct | z-glass | yes (the gate is visible from the island) | the wire runs along the cliffsides | none | [p2-5][p2-20][p2-38] |
| 7 | z-symm: upper gate | Sets A, B and C of the island | z-symm | yes | | progression | [p2-5][p2-38] |

_source: https://www.trueachievements.com/game/The-Witness/walkthrough/4 , https://www.trueachievements.com/game/The-Witness/walkthrough/7 , https://thewitness.fandom.com/wiki/Entry_Area , https://thewitness.fandom.com/wiki/Glass_Factory , https://thewitness.fandom.com/wiki/Glass_Factory_(Walkthrough) , https://www.gamepressure.com/thewitness/walkthrough-the-fort-in/z6845e , https://stopgame.ru/show/81230/the_witness_prohozhdenie 2026-12-09 · capture: browser_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Confirmed: 2 sources, 1 language] [translated from: Russian] for the StopGame page

| # | Lock location | Key required | Key source | Visible before key? | Notes | tier | refs |
|---|---|---|---|---|---|---|---|
| 8 | z-quarry: entrance doors | Two panels at the dam (colour squares; Tetris blocks) | z-quarry | yes | the back door from Shady Trees avoids them | progression | [p2-7][p2-10] |
| 10 | z-shady: laser building gates | The Section 2 and Section 3 chains, one gate each | z-shady | yes | the laser panel can be solved from outside | progression | [p2-8] |
| 11 | z-keep: central tower | Hedge panel 4 or glass-path panel 4 | z-keep | yes | either side is enough | progression | [p2-9] |
| 12 | z-tree: door across a gap to the laser building | The switch at the top of the centre stairs | z-tree | yes | | progression | [p2-10] |
| 13 | z-swamp: dock door on the observation level | Two panels on the door | z-swamp | yes | opens the shore and boat dock | progression | [p2-11] |
| 14 | z-bunker: elevator floor 5 | Understanding how coloured lights interact with the panel (the cable that would raise it is "broken"; see the conflict in `nav/bunker.md`) | z-bunker | yes | a mistake returns the elevator to the bottom | progression | [p2-12] |
| 15 | z-town: church door | Recolour the star panel's colours by standing behind the yellow glass of the neighbouring building | z-town | yes | the star panel is unsolvable as seen | progression | [p2-15] |
| 24 | z-tree: a closed door after you leave the entry room | A switch to reopen it | z-tree | yes | | progression | [p2-10] |

_source: https://www.trueachievements.com/game/The-Witness/walkthrough/9 , https://www.trueachievements.com/game/The-Witness/walkthrough/10 , https://www.trueachievements.com/game/The-Witness/walkthrough/11 , https://www.trueachievements.com/game/The-Witness/walkthrough/12 , https://www.trueachievements.com/game/The-Witness/walkthrough/13 , https://www.trueachievements.com/game/The-Witness/walkthrough/14 , https://www.trueachievements.com/game/The-Witness/walkthrough/17 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:editorial-en]

| # | Lock location | Key required | Key source | Visible before key? | Notes | tier | refs |
|---|---|---|---|---|---|---|---|
| 16 | The Desert laser beam to the Mountain | Rotate the redirect panel on the Town roof | z-town | no (the Desert laser simply does not point up) | needed for "all eleven" | late-game | [p2-15][p2-30][p2-40][p2-43] |
| 2 | z-entry: cliffside hidden door behind the fort | The top exit of the two-exit tower panel (top wire lit) | z-entry courtyard | yes (a wire hangs from a window) | only after row 1 is open | late-game | [p2-2][p2-19] |
| 4 | z-entry: hill vault door (black-and-white squares, hexagon dots) | A panel on the door itself | z-entry | yes | | late-game | [p2-19][p2-38] |
| 22 | z-caves: island-side doors | Reach the cave side; they open from inside | z-caves | yes (hidden, but the doors are seen) | "every single one of them has a lock panel on the opposite side" | story | [p2-29][p2-40] |
| 18 | z-mount: underside exit of the box | All eleven lasers lit and aimed at the peak | all laser areas, with row 16 | no (it appears only when satisfied) | needed for the Caves and the Challenge | story | [p2-16][p2-29][p2-36] |
| 4b | The briefcase inside the hill vault | It is the key to a video in the Windmill theatre (row 21) | z-entry | n/a | a withheld discovery | story | [p2-19][p2-38][p2-24] |
| 21 | z-wind: video tiles in front of the A/V projector | Briefcase codes from six vaults (the Entry hill, the Mountain side entrance, the Shipwreck, and others) plus one more code | various | yes (the tiles are seen) | exact vault list [location inventory incomplete]; 3 of 6 located | story | [p2-24][p2-35][p2-38] |

_source: https://www.trueachievements.com/game/The-Witness/walkthrough/17 , https://thewitness.fandom.com/wiki/Audio_Logs , https://steamcommunity.com/app/210970/discussions/0/3201496051826557147 , https://www.speedrun.com/thewitness/guides/tso34 , https://thewitness.fandom.com/wiki/Entry_Area , https://thewitness.fandom.com/wiki/Caves , https://www.trueachievements.com/game/The-Witness/walkthrough/18 , https://www.gry-online.pl/poradniki/the-witness/wyzwanie/zd142ea , https://thewitness.fandom.com/wiki/Windmill , https://stopgame.ru/show/81230/the_witness_prohozhdenie 2026-12-09 · capture: browser_fetch · confidence: high · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: story_ [Confirmed: 2 sources, 1 language] [translated from: Polish] for the GRYOnline page and [translated from: Russian] for the StopGame page (the rows are ordered by tier, not by number)

| # | Lock location | Key required | Key source | Visible before key? | Notes | tier | refs |
|---|---|---|---|---|---|---|---|
| 3 | z-entry: side gate and wooden gate near the entry area | The other switch of the two-exit tower panel (it leads out the back of the tower) | z-entry courtyard | yes | after row 1; leads to an audio log and a discarded panel | late-game | [p2-19][p2-30] |
| 25 | z-wind: windmill entrance | The second tile panel; one of its two solutions activates the windmill | z-wind | yes | | late-game | [p2-24] |
| 27 | z-ship: doorway and walkway from the Keep | key: unknown (no panel or switch named by the wiki) | z-keep | yes | [unlock-chain incomplete] | late-game | [p2-26] |
| 23 | z-orch: small gate with bonsai and diagrams | The final tree panel of the sequence | z-orch | yes (found by following the wire) | nothing else is activated | story | [p2-25] |
| 26 | z-entry: courtyard gate re-lock after the ending | The code in the Caves "seventh box" | z-caves | no | key: unknown (the re-lock panel's location is not described) | story | [p2-29] |

_source: https://thewitness.fandom.com/wiki/Entry_Area , https://thewitness.fandom.com/wiki/Audio_Logs , https://thewitness.fandom.com/wiki/Windmill , https://thewitness.fandom.com/wiki/Shipwreck , https://thewitness.fandom.com/wiki/Orchard , https://thewitness.fandom.com/wiki/Caves 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: story_ [Single source -- verify · class:community-wiki]

| # | Lock location | Key required | Key source | Visible before key? | Notes | tier | refs |
|---|---|---|---|---|---|---|---|
| 9 | Boat (all docks) | The boat panel (outline of a boat) at a pier or boathouse: the first unlock site is disputed (edge E8) | z-quarry, z-glass, the Jungle pier, the Town docks | the summon panel is visible | key: first-use site unresolved | none | [p2-10][p2-33][p2-35][p2-38] |
| 17 | z-mount: the end box | At least seven lasers lit (TrueAchievements: eight) | all laser areas | yes (the box is visible; its switch is "fully visible" after seven lasers) | | progression | [p2-3][p2-22][p2-31][p2-35][p2-44] |
| 17b | z-mount: the floor panel after the box | Three further locks on the floor panel | z-mount | yes | | late-game | [p2-3][p2-22][p2-31][p2-35][p2-44] |
| 28 | z-end: the seventh box and the sixth video code room | key: unknown | z-caves | no | GRYOnline and the wiki disagree on what the seventh vault holds | story | [p2-29][p2-35] |
| 19 | z-end: the seated statue's triangle panel | The underside exit done (row 18) | z-mount | no (unlit otherwise) | | story | [p2-18] |
| 20 | z-end: the timed rock-wall door (Challenge branch) | Solve the triangle panel; the door is on a timer | z-end | no | solve again if it shuts | story | [p2-18] |

_source: https://www.trueachievements.com/game/The-Witness/walkthrough/12 , https://www.gamepressure.com/thewitness/walkthrough-waterside-workshop-in/z78465 , https://www.gry-online.pl/poradniki/the-witness/mapa-wyspy/zf142bf , https://stopgame.ru/show/81230/the_witness_prohozhdenie , https://www.trueachievements.com/game/The-Witness/walkthrough/5 , https://thewitness.fandom.com/wiki/Mountain , https://www.speedrun.com/api/v1/games/thewitness/categories , https://thewitness.fandom.com/wiki/Caves , https://www.trueachievements.com/game/The-Witness/walkthrough/20 2026-12-09 · capture: browser_fetch · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: story_ [Contradicted across sources -- see notes] for rows 9, 17 and 28 [translated from: Polish] for the GRYOnline page and [translated from: Russian] for the StopGame page; rows 19 and 20 are [Single source -- verify · class:editorial-en]

> **Cross-system dependency** -- see `dependencies.md` DEP-005: the Treehouse is reached by boat; where the boat is first unlocked is disputed.
> **Cross-system dependency** -- see `dependencies.md` DEP-007: the Desert laser needs the Town reflector turned before it reaches the Mountain.
> **Cross-system dependency** -- see `dependencies.md` DEP-013: several world-traced puzzles need the boat.

_source: dependencies.md DEP-005, DEP-007, DEP-013 (derived from the files each row cites) 2026-12-09 · capture: derived · confidence: low · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: late-game_

> **Cross-system dependency** -- see `dependencies.md` DEP-001: the three corner-tower latch panels, then the gate panel, open the laser gate and with it every laser area.

_source: dependencies.md DEP-001 (derived from the files the row cites) 2026-12-09 · capture: derived · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_

## Sources (refs used above; capture date 2026-12-09)

| ref | URL | tier |
|---|---|---|
| [1] | https://thewitness.fandom.com/wiki/Environmental_Puzzles | late-game |
| [2] | https://thewitness.fandom.com/wiki/Puzzle_elements | none |
| [3] | https://thewitness.fandom.com/wiki/Areas | none |
| [4] | https://thewitness.fandom.com/wiki/Getting_started | none |
| [5] | https://thewitness.fandom.com/wiki/Caves_(Walkthrough) | late-game |
| [6] | https://thewitness.fandom.com/wiki/Mountain_(Walkthrough) | late-game |
| [7] | https://thewitness.fandom.com/wiki/Audio_Logs | none |
| [8] | https://thewitness.fandom.com/wiki/Briefcases | late-game |
| [9] | https://thewitness.fandom.com/wiki/Easter_Eggs | late-game |
| [10] | https://thewitness.fandom.com/wiki/Entry_Area_(Walkthrough) | none |
| [11] | https://thewitness.fandom.com/wiki/Desert_Obelisk | late-game |
| [14] | https://thewitness.fandom.com/wiki/Tree_House_Obelisk | late-game |
| [16] | https://thewitness.fandom.com/wiki/Town_Obelisk | late-game |
| [17] | https://thewitness.fandom.com/wiki/Symmetry_Island_(Walkthrough) | none |
| [18] | https://thewitness.fandom.com/wiki/Desert_Ruins_(Walkthrough) | none |
| [19] | https://thewitness.fandom.com/wiki/Shady_Trees_(Walkthrough) | none |
| [20] | https://thewitness.fandom.com/wiki/Keep_(Walkthrough) | none |
| [21] | https://thewitness.fandom.com/wiki/Swamp_(Walkthrough) | none |
| [22] | https://thewitness.fandom.com/wiki/Bunker_(Walkthrough) | none |
| [23] | https://thewitness.fandom.com/wiki/Treehouse_(Walkthrough) | none |
| [24] | https://thewitness.fandom.com/wiki/Quarry_(Walkthrough) | none |
| [25] | https://thewitness.fandom.com/wiki/Monastery_(Walkthrough) | none |
| [26] | https://thewitness.fandom.com/wiki/Jungle_(Walkthrough) | none |
| [27] | https://thewitness.fandom.com/wiki/Town_(Walkthrough) | none |
| [30] | https://www.trueachievements.com/game/The-Witness/walkthrough/5 | none |
| [31] | https://www.trueachievements.com/game/The-Witness/walkthrough/18 | late-game |
| [32] | https://www.trueachievements.com/game/The-Witness/walkthrough/19 | story |
| [33] | https://www.gamepressure.com/thewitness/game-guide/z28e05 | none |
| [34] | https://www.gamepressure.com/thewitness/challenge/z88574 | late-game |
| [37] | https://www.gry-online.pl/poradniki/the-witness/mapa-wyspy/zf142bf (Polish) | none |
| [39] | https://www.gry-online.pl/poradniki/the-witness/trofea-i-osiagniecia/z8188fa (Polish) | late-game |
| [41] | https://en.wikipedia.org/wiki/The_Witness_(2016_video_game) | none |
| [46] | https://gamesradar.com/the-witness-walkthrough-puzzle-solutions-guide/21 | none |
| [48] | https://speedrun.com/sv-SE/thewitness/guides/udpsx | none |
| [49] | https://steamcommunity.com/app/210970/discussions/4/3060743663463229387 | late-game |
| [50] | https://steamcommunity.com/app/210970/discussions/0/1520386297696345520 | late-game |
| [52] | https://www.escapistmagazine.com/see-with-jonathan-blows-eyes-in-this-crazy-the-witness-secret-ending | story |
| [53] | https://gamesbeat.com/the-witness-walkthrough/ | none |

_source: https://thewitness.fandom.com/wiki/Areas 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Single source -- verify · class:community-wiki]

## Sources, P2 (refs written `[p2-n]` above; capture date 2026-12-09; the numbering is the P2 result's)

| ref | URL | tier |
|---|---|---|
| [p2-1] | https://www.trueachievements.com/game/The-Witness/walkthrough/3 | progression |
| [p2-2] | https://www.trueachievements.com/game/The-Witness/walkthrough/4 | late-game |
| [p2-3] | https://www.trueachievements.com/game/The-Witness/walkthrough/5 | late-game |
| [p2-5] | https://www.trueachievements.com/game/The-Witness/walkthrough/7 | progression |
| [p2-6] | https://www.trueachievements.com/game/The-Witness/walkthrough/8 | progression |
| [p2-7] | https://www.trueachievements.com/game/The-Witness/walkthrough/9 | progression |
| [p2-8] | https://www.trueachievements.com/game/The-Witness/walkthrough/10 | progression |
| [p2-9] | https://www.trueachievements.com/game/The-Witness/walkthrough/11 | progression |
| [p2-10] | https://www.trueachievements.com/game/The-Witness/walkthrough/12 | progression |
| [p2-11] | https://www.trueachievements.com/game/The-Witness/walkthrough/13 | progression |
| [p2-12] | https://www.trueachievements.com/game/The-Witness/walkthrough/14 | progression |
| [p2-13] | https://www.trueachievements.com/game/The-Witness/walkthrough/15 | progression |
| [p2-14] | https://www.trueachievements.com/game/The-Witness/walkthrough/16 | progression |
| [p2-15] | https://www.trueachievements.com/game/The-Witness/walkthrough/17 | late-game |
| [p2-16] | https://www.trueachievements.com/game/The-Witness/walkthrough/18 | story |
| [p2-17] | https://www.trueachievements.com/game/The-Witness/walkthrough/19 | story |
| [p2-18] | https://www.trueachievements.com/game/The-Witness/walkthrough/20 | story |
| [p2-19] | https://thewitness.fandom.com/wiki/Entry_Area | late-game |
| [p2-20] | https://thewitness.fandom.com/wiki/Glass_Factory | none |
| [p2-21] | https://thewitness.fandom.com/wiki/Glass_Factory_(Walkthrough) | none |
| [p2-22] | https://thewitness.fandom.com/wiki/Mountain (the address The_End redirects here) | late-game |
| [p2-23] | https://thewitness.fandom.com/wiki/Lake | late-game |
| [p2-24] | https://thewitness.fandom.com/wiki/Windmill | story |
| [p2-25] | https://thewitness.fandom.com/wiki/Orchard | story |
| [p2-26] | https://thewitness.fandom.com/wiki/Shipwreck | late-game |
| [p2-27] | https://thewitness.fandom.com/wiki/Peninsula | late-game |
| [p2-28] | https://thewitness.fandom.com/wiki/River | late-game |
| [p2-29] | https://thewitness.fandom.com/wiki/Caves | story |
| [p2-30] | https://thewitness.fandom.com/wiki/Audio_Logs | late-game |
| [p2-31] | https://www.gamepressure.com/thewitness/guide/z8856e | progression |
| [p2-32] | https://www.gamepressure.com/thewitness/walkthrough-the-fort-in/z6845e | none |
| [p2-33] | https://www.gamepressure.com/thewitness/walkthrough-waterside-workshop-in/z78465 | progression |
| [p2-35] | https://www.gry-online.pl/poradniki/the-witness/mapa-wyspy/zf142bf (Polish) | progression |
| [p2-36] | https://www.gry-online.pl/poradniki/the-witness/wyzwanie/zd142ea (Polish) | story |
| [p2-38] | https://stopgame.ru/show/81230/the_witness_prohozhdenie (Russian) | progression |
| [p2-39] | https://steamcommunity.com/app/210970/discussions/0/458607518209693084 | story |
| [p2-40] | https://steamcommunity.com/app/210970/discussions/0/3201496051826557147 | story |
| [p2-43] | https://www.speedrun.com/thewitness/guides/tso34 | progression |
| [p2-44] | https://www.speedrun.com/api/v1/games/thewitness/categories (digest only, not page text) | progression |
| [p2-45] | https://www.pcgamingwiki.com/wiki/The_Witness | none |
| [p2-46] | https://www.pushsquare.com/news/2016/01/try_not_to_witness_this_game-breaking_bug_in_the_witness | none |
| [p2-48] | https://www.giantbomb.com/forums/the-witness-4252/how-do-you-save-1791024/ (search summary only; login wall) | none |

_source: https://www.trueachievements.com/game/The-Witness/walkthrough/3 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Single source -- verify · class:editorial-en]
