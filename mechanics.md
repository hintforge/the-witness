# The Witness -- Mechanics Reference

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-24
**research_run:** P1 (2026-12-09), P2 (2026-12-09)

Core game-system rules for The Witness. The game has no combat, inventory or crafting. Its systems are the puzzle interface and the island's progression structure. Rows carry a `tier`; the table's `_source:` line carries the strictest. Reference numbers resolve in the Sources table at the end.

## Panel interaction

How panels are started, drawn and read is in `controls.md` and `puzzles/panel_rules.md`. In short: walking mode and path-drawing mode are separate and the screen border turns white while you draw; nearly all panels give immediate feedback.

_source: https://en.wikipedia.org/wiki/The_Witness_(2016_video_game) , https://thewitness.fandom.com/wiki/Getting_started 2026-12-09 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

## Lasers and progression

| Fact | tier | refs |
|---|---|---|
| There are eleven lasers, one per laser area; solving an area's panels lets you fire its laser toward the Mountain. The areas can be done in any order once the first courtyard gate is open | none | [41][37][4] |
| Gating inside the open island: the Mountain needs seven lasers (TrueAchievements alone says eight; the Desert laser also needs a Town reflector turned toward the Mountain) | late-game | [37][30][31][48][p2-22][p2-31][p2-40][d1][d2] |
| Activating all eleven opens further content beyond the Mountain | late-game | [41][5] |

_source: https://github.com/ArchipelagoMW/Archipelago/blob/main/worlds/witness/data/WitnessLogicVanilla.txt , https://docs.google.com/document/d/1juOzHm_D-33poSXdtiRp14-yMCEAm1pjd-eVrT2DzcY/edit , https://en.wikipedia.org/wiki/The_Witness_(2016_video_game) , https://www.gry-online.pl/poradniki/the-witness/mapa-wyspy/zf142bf , https://thewitness.fandom.com/wiki/Getting_started , https://www.trueachievements.com/game/The-Witness/walkthrough/5 2026-12-24 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Confirmed: 3 sources, 2 languages] for the first row; [Confirmed: 5 sources, 2 languages] for the second; [translated from: Polish] for the GRYOnline claims

## Further pointers

| Where to look | tier | refs |
|---|---|---|
| `puzzles/late_discovery.md` | late-game | [1][4] |
| `items/briefcases_and_videos.md` | late-game | [8] |
| `puzzles/late_puzzle.md` | story | [5] |
| `sections/endings.md` | story | [10][52] |

_source: https://thewitness.fandom.com/wiki/Getting_started , https://thewitness.fandom.com/wiki/Environmental_Puzzles , https://thewitness.fandom.com/wiki/Caves_(Walkthrough) , https://thewitness.fandom.com/wiki/Briefcases 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: story_ [Single source -- verify · class:community-wiki]

## Persistence, saving and settings behavior

| Fact | tier | refs |
|---|---|---|
| The Load Game screen (pause menu) shows a number next to each save: the count of panels solved. A full game shows 523. Some players stall at 520 of 523 and cannot find the last three (their position is unexplained by any guide read) | progression | [4][49] |
| The Load Game number has two more parts, "+135 +6": the world-traced puzzles and the monoliths completed | late-game | [4][49] |
| A game-file counter quirk: riding every elevator both up and down matters for the last panels | late-game | [49] |
| After the main finish the game puts the player back at the start; load the last autosave (before the final box) to continue | story | [32][34] |

_source: https://thewitness.fandom.com/wiki/Getting_started , https://steamcommunity.com/app/210970/discussions/4/3060743663463229387 , https://www.trueachievements.com/game/The-Witness/walkthrough/19 , https://www.gamepressure.com/thewitness/challenge/z88574 2026-12-24 · capture: browser_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Confirmed: 2 sources, 1 language] for the first two rows; [Single source -- verify · class:forum] for the third row; [Confirmed: 2 sources, 1 language] for the last row. P2 added the save facts: the game autosaves with no manual save and no save indicator found, the ending leaves older saves alone, and the trigger timing was not found in any page read ([Hypothesis -- unverified]); see Support Topology in `nav/architecture.md`.

> **Cross-system dependency** -- see `dependencies.md` DEP-008: the summit box needs seven lasers.
> **Cross-system dependency** -- see `dependencies.md` DEP-021: after the main finish, load the last autosave to keep playing.
> **Cross-system dependency** -- see `dependencies.md` DEP-024: ride every elevator both ways for a 100% count.

_source: dependencies.md DEP-008, DEP-021, DEP-024 (derived from the files each row cites) 2026-12-09 · capture: derived · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: story_

## Sources (capture date 2026-12-09)

| ref | URL | tier |
|---|---|---|
| [1] | https://thewitness.fandom.com/wiki/Environmental_Puzzles | late-game |
| [4] | https://thewitness.fandom.com/wiki/Getting_started | none |
| [5] | https://thewitness.fandom.com/wiki/Caves_(Walkthrough) | story |
| [8] | https://thewitness.fandom.com/wiki/Briefcases | late-game |
| [d1] | https://github.com/ArchipelagoMW/Archipelago/blob/main/worlds/witness/data/WitnessLogicVanilla.txt (every panel and door of the unmodified game, from a community randomizer) | story |
| [d2] | https://docs.google.com/document/d/1juOzHm_D-33poSXdtiRp14-yMCEAm1pjd-eVrT2DzcY/edit (speedrunners' route document, version 6) | story |
| [10] | https://thewitness.fandom.com/wiki/Entry_Area_(Walkthrough) | story |
| [30] | https://www.trueachievements.com/game/The-Witness/walkthrough/5 | none |
| [31] | https://www.trueachievements.com/game/The-Witness/walkthrough/18 | late-game |
| [32] | https://www.trueachievements.com/game/The-Witness/walkthrough/19 | story |
| [34] | https://www.gamepressure.com/thewitness/challenge/z88574 | story |
| [37] | https://www.gry-online.pl/poradniki/the-witness/mapa-wyspy/zf142bf (Polish) | none |
| [41] | https://en.wikipedia.org/wiki/The_Witness_(2016_video_game) | none |
| [48] | https://speedrun.com/sv-SE/thewitness/guides/udpsx | none |
| [49] | https://steamcommunity.com/app/210970/discussions/4/3060743663463229387 | late-game |
| [p2-22] | https://thewitness.fandom.com/wiki/Mountain | late-game |
| [p2-31] | https://www.gamepressure.com/thewitness/guide/z8856e | late-game |
| [p2-40] | https://steamcommunity.com/app/210970/discussions/0/3201496051826557147 | late-game |
| [52] | https://www.escapistmagazine.com/see-with-jonathan-blows-eyes-in-this-crazy-the-witness-secret-ending | story |

_source: https://thewitness.fandom.com/wiki/Getting_started 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Single source -- verify · class:community-wiki]
