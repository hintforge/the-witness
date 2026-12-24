# Nav -- Index

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-15

Sequential gate lists per zone. The persona consults files in this folder first for nav-class questions ("where do I go?", "how do I get to X?", "I'm stuck at Y", "I just entered <zone>").

For the cross-zone structural backbone -- zone graph, edges, support topology, locks-and-keys -- see [`architecture.md`](architecture.md). For underlying puzzle mechanics, boss strategies, and per-zone hint ladders, see the relevant content folder (e.g. `puzzles/`, `<zones>/`). For per-region missables, see `sections/`. **This folder is routing only.**

Note: each zone file here has a same-zone file in `puzzles/` (what the panels are), and the collectibles and cross-cutting summaries sit in `items/` and `sections/`. The overlap is on purpose, because the files answer different questions: the route in order (here), the puzzle content (`puzzles/`), collectibles by area (`items/`), time- or order-limited things (`sections/`). `architecture.md` mirrors every per-zone edge by ID.

## Files in this folder

Rows carry a `tier` (the `spoiler:` vocabulary): the tier of the strictest name the row shows. A file can hold stricter rows than its index row; each of those carries its own tier.

| File | Type | Linear? | tier | Status |
|---|---|---|---|---|
| [`architecture.md`](architecture.md) | zone graph + cascade outputs | n/a | none | research-integrated (P1, P2) |
| [`localization.md`](localization.md) | landmark resolution toolkit | n/a | none | research-integrated (P2) |
| [`entry_area.md`](entry_area.md) | z-start, z-entry | yes | none | research-integrated (P2) |
| [`glass_factory.md`](glass_factory.md) | z-glass | yes | none | research-integrated (P2) |
| [`symmetry_island.md`](symmetry_island.md) | z-symm | yes | progression | research-integrated (P2) |
| [`desert_ruins.md`](desert_ruins.md) | z-desert | yes | progression | research-integrated (P2) |
| [`quarry.md`](quarry.md) | z-quarry | yes | progression | research-integrated (P2) |
| [`shady_trees.md`](shady_trees.md) | z-shady | no | progression | research-integrated (P2) |
| [`keep.md`](keep.md) | z-keep | no | progression | research-integrated (P2) |
| [`treehouse.md`](treehouse.md) | z-tree | yes | progression | research-integrated (P2) |
| [`marsh.md`](marsh.md) | z-swamp | yes | progression | research-integrated (P2) |
| [`bunker.md`](bunker.md) | z-bunker | yes | progression | research-integrated (P2) |
| [`jungle.md`](jungle.md) | z-jungle | yes | progression | research-integrated (P2) |
| [`monastery.md`](monastery.md) | z-monast | yes | progression | research-integrated (P2) |
| [`town.md`](town.md) | z-town | no | progression | research-integrated (P2) |
| [`mountain.md`](mountain.md) | z-mount, z-end | yes | late-game | research-integrated (P2) |
| [`orchard.md`](orchard.md) | z-orch | yes | late-game | research-integrated (P2) |
| [`windmill.md`](windmill.md) | z-wind | yes | late-game | research-integrated (P2) |
| [`shipwreck.md`](shipwreck.md) | z-ship | yes | late-game | research-integrated (P2) |
| [`lake_group.md`](lake_group.md) | z-lake (Lake, River, Peninsula, The Bay) | no | late-game | research-integrated (P2) |
| [`late_area.md`](late_area.md) | z-caves | no | story | research-integrated (P2) |

_source: https://www.trueachievements.com/game/The-Witness/walkthrough/4 , https://thewitness.fandom.com/wiki/Caves 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Single source -- verify · class:editorial-en]

Zone-id matches the canonical id in `architecture.md`.

## Routing rules (apply to ALL nav files in this folder)

### NEVER use left/right -- anchor to features

Left and right are perspective-dependent -- they depend on which way the player is currently facing, which the persona cannot see and the player may not be holding consistently.

**The rule:**
- The **zone entrance** (loading point, first save point, first chamber) is the canonical reference. State it explicitly when giving directions.
- Describe forks by what they *contain* or *lead to*, not by left/right. Examples:
  - ✅ "From the entrance chamber, the path with the **dead-end loot stash** is worth sweeping first; then take the path toward the **first puzzle room**."
  - ✅ "The corridor with the **<distinctive feature>** is the main path; the other is a side stash."
  - ✅ "From the entrance: the **lower path** / **upper path** / **path through the broken wall**." Vertical and feature-based language is fine.
  - ❌ "Go right." (whose right?)
  - ❌ "Take the left fork." (relative to what?)
- If a fork has no distinctive feature to name, ask the player to describe what they see and route from their description -- don't guess.
- Cardinal directions (N/S/E/W) are acceptable when the in-game map shows them; otherwise prefer feature anchors.

### Flag the game's save / checkpoint mechanism on zone entry

The Witness has no save points: it autosaves, with no manual save and no save indicator found in any source (see `architecture.md` Support Topology). Tell the player once that the game saves by itself, and never promise a save point in a zone. Per-area save points were not found in any page read; say so rather than inventing one.

### Hint format on zone entry

When the player arrives at a zone and asks for help, **before any puzzle solutions**, give them **2-3 short navigation/anti-backtrack tips**. Goal: keep the player moving forward on a single path without missing key collectibles or chests, and without spoiling the puzzles themselves.

**Format rules:**
- Lead with the collectible/chest order if the zone has one (e.g. Bronze → Silver → Gold, or game-equivalent).
- Call out any "tempting shortcut that skips a collectible" -- alternate doors, bypass paths, etc. Tell the player *which* path forfeits *which* loot. Do not explain how to solve the puzzle, only what choice forfeits loot.
- Call out any "non-obvious correct exit" -- hidden doors, specific drops, center holes -- when missing it would force a long backtrack.
- Keep it to **3 numbered tips max**. Spoiler discipline: route hints, not solutions. The player will ask for hint-ladder solutions room by room as they hit them -- those live in the relevant content folder.

## Scaffold-file fallback

When the player asks about a zone whose nav file is still a scaffold (no gates yet), **web-search before asking a clarifying question**. Nav-class questions default search-first. Every zone file listed above is populated.

## Localization toolkit (landmark / hybrid games only)

For games where the persona must figure out player position from in-game landmarks (rather than a map system), keep a short reference at [`localization.md`](localization.md): which landmarks resolve to which zones, what to ask the player when CHECKPOINT's `player_position` confidence is below `high`.
