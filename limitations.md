# The Witness -- Limitations & Blocked Sources

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->

Sources I found that look useful but couldn't fully fetch -- paywalls, Cloudflare, age gates, video-only content, etc. URLs preserved so the player (or another contributor) can open them in a real browser. Rows carry a `tier` (the `spoiler:` vocabulary); the table's `_source:` line carries the strictest tier of its rows.

## How to read this file
- Each entry: topic, URL, block type, what I could glean, best alternative I did get to.
- Each per-topic file (in `puzzles/`, `[areas]/`, `items/`, `sections/`) also lists its own blocked sources at the bottom -- the player rarely needs to come hunting here.
- This file is the catch-all for sources that didn't fit a specific topic.

## Block types
- **paywall** -- content gated behind a subscription or article limit
- **cloudflare** -- Cloudflare bot challenge / 403 / 503 from WebFetch
- **video-only** -- YouTube or other video where the answer is shown visually; no readable text equivalent
- **age-gate** -- content blocked behind age verification
- **cookie-wall** -- popup or consent flow that broke the fetch
- **search-snippet-only** -- search engine returned a snippet but the page itself wasn't reachable
- **dead-link** -- URL was in another source but no longer resolves

- **robots-restriction** -- the external research runtime reports a robots access restriction
- **terms-restriction** -- a stated retrieval restriction was reported; preserve the actual evidence
- **javascript-dependent** -- useful content requires page execution the available tool did not perform
- **login-required** -- a signed-in session is required
- **access-not-checked** -- no content/access check was performed; never call this robots-blocked

## Companion tools

For every useful map, tracker, database or completion tool supplied, recalled or found. No dedicated interactive tracker for The Witness was found by Stage 0 (one query) or by P1; that does not prove none exists. Unread coverage is not confirmed game data. Dates are 2026-12-09.

| Tool | Coverage and evidence | Status and access check | How a person could use it | tier |
|---|---|---|---|---|
| The Witness Wiki, Audio Logs, https://thewitness.fandom.com/wiki/Audio_Logs (the Stage 0 address on gamepedia.com is the same wiki's older home) | Location-organised audio-log inventory with container names and counts | Read in full at P1 and again at P2 (camoufox, verdict ok). Lists 49; GRYOnline says 41; P2 offers an arithmetic reading of the difference ([Hypothesis -- unverified], `items/audio_logs.md`) | Cross-check a log's spot; see `items/audio_logs.md` | progression |
| GamePressure island map and per-area collectible pages, https://www.gamepressure.com/thewitness/isle-map/z4845c (collectibles chapters such as https://gamepressure.com/thewitness/collectibles-waterside-workshop-in/z48552) | Island map with laser locations and collectibles by area; chapter titles confirmed from the guide index and achievements page | The island map and the collectibles chapters are still NOT read (not fetched at P2 for time). P2 read four other GamePressure pages (the Fort, Waterside workshop and Mountain walkthroughs, and Controls) | A text guide for a second location inventory; its area chapters cover the whole island, so expect wide spoilers | progression |
| TrueAchievements walkthrough "A Map", https://www.trueachievements.com/game/The-Witness/walkthrough/3 | The community island map with a labelling scheme (areas 1 to 11, T1 to T3, S, M, with the image "on the boat") | Pages 3 to 20 were read at P2 (the site returned 403 to WebFetch but opened with the browser fetch); the map image itself is not in the fetched text, so no coordinates | Verify per-area mechanics and laser order; the map image needs a person with a browser | progression |
| GRYOnline island map chapter, https://www.gry-online.pl/poradniki/the-witness/mapa-wyspy/zf142bf (Polish) | Prose map description, no coordinates | Read in full at P1 | Polish cross-check | progression |
| The boat's control-panel map | In-game island map used to pick a dock | Described by GRYOnline; not seen in game | See `nav/architecture.md` edge E8 | progression |
| speedrun.com Resources (13 listed), guides (26 listed), autosplitter threads, route document https://docs.google.com/document/d/1juOzHm_D-33poSXdtiRp14-yMCEAm1pjd-eVrT2DzcY/edit | Speedrun tools and routes | At P2 the Safety Strats guide (https://www.speedrun.com/thewitness/guides/tso34) was read in full and the category list was read as a digest of the speedrun.com API (not page text). The detailed guide https://www.speedrun.com/thewitness/guides/udpsx (WebFetch 403, browser challenge twice), the game page https://www.speedrun.com/thewitness (403) and "All Obelisk Solutions" https://www.speedrun.com/nl-NL/thewitness/guides/vh4f2 (not fetched) are still NOT read | The category list supports seven lasers for the Mountain; the unread guides would give routes and monolith locations | progression |
| Archipelago randomizer page (archipelago.gg, option "Required Lasers for Mountain Entry") | A randomizer, not a tracker | Search summary only (P2); evidence for the seven-laser default only by implication | Do not rely on | progression |
| A save-file analyzer | A 2021 Steam thread says none exists | P2: no tool found in the pages read | Use the in-game load menu instead (see `nav/architecture.md` Support Topology) | progression |
| Randomizer or tracker projects (recalled from general knowledge, not found by search) | Unknown | [Hypothesis -- unverified]; address untraceable | Do not rely on | none |
| YouTube playlists of all puzzles by two players named in a TrueAchievements page | Videos of every panel | Addresses truncated in the page, so untraceable; not viewed | Video-only fallback | none |

_source: https://thewitness.fandom.com/wiki/Audio_Logs , https://www.gry-online.pl/poradniki/the-witness/mapa-wyspy/zf142bf , https://www.trueachievements.com/game/The-Witness/walkthrough/1 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:community-wiki]

| Tool | Coverage and evidence | Status and access check | How a person could use it | tier |
|---|---|---|---|---|
| The Witness Wiki obelisk pages (Desert, River, Monastery, Tree House, Quarry, Town) and the Environmental Puzzles page, https://thewitness.fandom.com/wiki/Environmental_Puzzles | Location-organised inventory of the world-traced puzzles (text; screenshots not read); counts sum to 135 | Read at P1 (camoufox, verdict ok; WebFetch returned 402) | See `puzzles/environmental_puzzles.md` | late-game |
| The Witness Wiki, Briefcases, https://thewitness.fandom.com/wiki/Briefcases | Vault inventory (6 vaults) | Read at P1; 6 versus 7 stashes disagreement | See `items/briefcases_and_videos.md` | late-game |
| The in-world Lake map | Island-shaped lake marking lasers, audio logs, video codes, discarded triangle panels and monoliths | Described by GRYOnline and a Steam thread; not seen in game | A progress check without a guide | late-game |
| The Load Game counter "523 +135 +6" | In-game completion counter | Described by the wiki and a Steam thread; a 520-of-523 case is unexplained | See `mechanics.md` | late-game |
| Reddit "522 club" list of easy-to-miss last panels, https://www.reddit.com/r/TheWitness/comments/43lgdq/522_club_lets_document_easytomiss_last_puzzles/ | Completion-gap list; load-bearing for the 520-of-523 question | [Reddit source unreachable -- canonical URL above]. Ladder run 2026-12-09: old.reddit.com (login wall), .json (login wall), archive.ph (connection refused); reddit-reader 404 | Read it in a logged-in browser; listed in `research_inbox/manual/pages_to_save.md` | late-game |

_source: https://thewitness.fandom.com/wiki/Environmental_Puzzles , https://thewitness.fandom.com/wiki/Briefcases , https://steamcommunity.com/app/210970/discussions/4/3060743663463229387 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: late-game_ [Single source -- verify · class:community-wiki]

## Sources found but not read

Appeared in a search result or table of contents on 2026-12-09; no fetch attempted (time budget; the ladder was spent on higher-value pages) unless noted.

| Name / URL | Apparent coverage | Use | tier |
|---|---|---|---|
| GamesRadar walkthrough pages 1 to 20 (for example https://gamesradar.com/the-witness-walkthrough-puzzle-solutions-guide/17, /2, /14, /16, /18), GamesBeat pages 2 to 18 | Per-area solution pages | Still NOT read after P2 (not fetched, time budget); a second English walkthrough for the gates | progression |
| GamePressure area chapters not read at P2 (Rock, The garden, Temple of the Sun, Monastery, Swamp, Greenhouse, Tree house, Quarry, Forest, Jungle, Keep, The Town, Isle map, Tips and Tricks, Appendix; the Fort, Waterside workshop, Mountain and Controls were read) | Per-area counts, audio logs, area secrets, probably per-area panel counts | Per-area counts; Rock versus Waterside workshop is now settled from the pages read | progression |
| GRYOnline per-area secrets pages (Polish): .../miasteczko-sekrety-i-znajdzki/z314446, .../bagna-sekrety-i-znajdzki/z7157ee, .../las-sekrety-i-znajdzki/zf1444b, .../fort-sekrety-i-znajdzki/za142c0, .../warsztat-na-nabrzezu-sekrety-i-znajdzki/z2142c8, .../skala-sekrety-i-znajdzki/zd142c3, .../swiatynia-slonca-sekrety-i-znajdzki/zf142c5, .../opis-przejscia/z0142e4 (all under https://www.gry-online.pl/poradniki/the-witness/) | Polish per-area secrets and counts | Settle 49 versus 41 audio logs | late-game |
| Russian guides: rutab.net Swamp, Town, Rock and Quarry pages (the Mountain page was read at P2: it is a machine-translated republication of GamePressure's Mountain text and is not counted as a separate source; StopGame's full route and reader comments were read) | Russian per-area guides | Per-area detail for the other areas | none |
| vgtimes.ru, DTF.ru, Giga.de, Shacknews, Prima, Twinfinite, Kotaku guides (for example https://www.giga.de/spiele/the-witness/tipps/the-witness-alle-raetsel-loesungen-und-tipps-zu-den-puzzles-mit-karte/) | Maps and per-area tips (German, English, Russian); P2 did not fetch them | New publishers for a later pass | none |
| Giant Bomb forum thread "how do you save" (https://www.giantbomb.com/forums/the-witness-4252/how-do-you-save-1791024/) | Save behaviour on PS4; login-required: the browser fetch was redirected to a login page (2026-12-09); a search summary says "autosaves after puzzles" and "a new save slot every 100 panels" ([Hypothesis -- unverified]) | A person with an account | none |
| Video walkthroughs (angelsk and RadicalSniper99 Challenge runs linked from a TrueAchievements page, and YouTube missable-puzzle videos named by Steam users) | Challenge routes and missed panels; video-only, no URLs were captured in the fetched text | Transcripts, for a per-area video check | late-game |
| Two Google Docs export links seen in search results | Unknown | Not opened | none |
| speedrun.com category and guide pages, forum.speeddemosarchive.com, fourisland.com sniping blog | Category rules (7 Lasers, All Lasers, 100%), route notes | Settle the laser count from the category rules | late-game |
| https://www.gamerevolution.com FOV guides | Search summary says default FOV 54 and a console command "fov_vertical 59", which contradicts PCGamingWiki's 80 to 120 | Resolve the FOV scale (vertical versus horizontal) | none |
| Other guides not opened: gamezone, tvtropes; the wiki page The Bay (the pages Glass Factory, Windmill, Orchard, Shipwreck, Lake, River and Peninsula were read at P2); the GiantBomb video interview (about the 1 hr mark discusses the final challenge) | Unknown | The Bay's boundaries and contents | late-game |

_source: https://www.trueachievements.com/game/The-Witness/walkthrough/3 , https://www.gamepressure.com/thewitness/game-guide/z28e05 , https://www.gry-online.pl/poradniki/the-witness/ 2026-12-09 · capture: web_fetch · confidence: low · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Hypothesis -- unverified] (search-result evidence only; none of these were read)

## Gaps

| Gap | tier |
|---|---|
| Default PC keyboard and controller bindings were not recovered (glyph tables lost in text; P2 re-read both pages and lost them again). Settings tab names are unverified (no live menu was opened and no source shows one) | none |
| Per-area regular-panel counts were not found in P1 or P2; the only area counted is the Desert (TrueAchievements numbers its panels 1 to 30). The best figure is 523 panels in total | none |
| No video segment was transcribed (no transcript tool) in P1 or P2, for any area. The one video-adjacent evidence is a text speedrun guide | none |
| P2 gaps: per-area autosave points and any save indicator were not found; the Entry pillar and floor puzzle position, the Shipwreck doorway's panel, the Entry courtyard panel names and the vault inventory (4 of 7 located) stay [unlock-chain incomplete] or [location inventory incomplete]; The Bay was not read | late-game |
| No semantic version string was found; only a Steam changenumber. Japanese sources were not searched and Russian pages were identified but not read | none |
| The laser count needed for the Mountain stays disputed (7 per five publications, 8 per one) and the audio-log count (41 or 49) rests only on an arithmetic reading; neither is settled by a first-hand source | late-game |
| The Steam page never displays the second entry's name; the name rests on secondary sources | late-game |
| The ending cutscene itself was not described in any page read | story |
| Glass Factory panel names are still not given by any source; P2 recovered the Mountain interior's door, wire and lift chain at gate level (`nav/mountain.md`) but not the autosave points inside | late-game |

_source: https://thewitness.fandom.com/wiki/Getting_started , https://www.pcgamingwiki.com/wiki/The_Witness 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Single source -- verify · class:community-wiki]

## Conflicts kept (labelled [Contradicted across sources -- see notes] in the corpus)

| Conflict | Values | Where it lives | tier |
|---|---|---|---|
| Panel count | The Stage 0 guess of 670 to 700 has no source; sources give 523 panels (a save counter) or "over 500" (Steam) | `puzzles/index.md` (states 523), `nav/architecture.md` | none |
| Controller support | Steam: "Partial Controller Support"; PCGamingWiki: full | `controls.md` | none |
| Captions | Steam tag "Captions available" versus PCGamingWiki "statement on Steam store page is incorrect" | `settings.md` | none |
| Laser order and recommended order | TrueAchievements gives an order; GRYOnline says free | `nav/architecture.md` | progression |
| Where the boat is first unlocked | Six claims: south of the Jungle (GRYOnline); a dock past the Town (wiki); an early Quarry visit (TrueAchievements); a switch inside the Glass Factory (GamePressure); a pier "and also at the sawmill" (StopGame); a Marsh door pair that opens a dock. No first-hand source; P2's reading (each dock end has its own summon panel) is a hypothesis | `nav/architecture.md` edge E8 | progression |
| Audio-log count | 49 (wiki) versus 41 (GRYOnline); P2 offers a [Hypothesis -- unverified] reading, kept in `items/audio_logs.md` | `items/audio_logs.md`, `nav/architecture.md` | progression |
| Lasers needed for the Mountain | 7 (GRYOnline, GamePressure, the wiki, the speedrun categories, a Steam answer) versus 8 (TrueAchievements alone); P2 weight: seven | `nav/architecture.md` edge E11, `mechanics.md`, `puzzles/mountain_and_the_end.md`, `nav/mountain.md` | late-game |
| Whether the main finish must precede the Challenge and the Caves | Wiki: yes; TrueAchievements, GRYOnline, the speedrun rules digest and a Steam reader: no; P2 weight: not required | `nav/architecture.md` edge E15, `puzzles/the_challenge.md`, `nav/caves.md` | late-game |
| Seventh box and briefcase count | Wiki Lake page: 6 vaults, 6 videos; wiki Caves page: a seventh box that relocks the first courtyard gate; GRYOnline: 7 stashes with the seventh unlocking the cinema; a Steam player reports "5 out of 6 lines" | `items/briefcases_and_videos.md`, `nav/windmill.md` | story |
| Number of discarded triangle panels | 14 (wiki Lake page) versus "a few dozen" (GRYOnline) | `items/briefcases_and_videos.md`, `nav/architecture.md` | late-game |
| Number of monoliths | 6 (GRYOnline, the wiki pages) versus 5 (one 2016 StopGame commenter) | `items/briefcases_and_videos.md` | late-game |
| Which Bunker elevator floor is cut off | The wiki: the fourth wire is broken and the fifth skips it; TrueAchievements: the cable to floor 5 is broken | `nav/bunker.md`, `puzzles/bunker.md`, `sections/missables.md` | progression |
| Whether the game saves right before the end and what the ending resets | A Steam user: it saves at the final elevator; StopGame: everything solved is reset after the end; TrueAchievements and GRYOnline: load the last autosave and arrive in the elevator | `nav/architecture.md` Support Topology, `nav/mountain.md` | story |
| Number of endings | Two confirmed; a third variant (GamesRadar's "secret ending") unconfirmed | `sections/endings.md` | story |

_source: https://store.steampowered.com/app/210970/The_Witness/ , https://www.pcgamingwiki.com/wiki/The_Witness , https://www.gry-online.pl/poradniki/the-witness/mapa-wyspy/zf142bf , https://thewitness.fandom.com/wiki/Briefcases , https://gamesradar.com/the-witness-walkthrough-puzzle-solutions-guide/21 2026-12-09 · capture: browser_fetch · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Contradicted across sources -- see notes]

## Entries

### Steam Community achievements page -- the second entry's name
- Source: https://steamcommunity.com/achievements/210970 (the older address /stats/210970/achievements redirects here)
- Block type: access limit by design (the page conceals a hidden entry's name and percentage until unlocked)
- Why I think it has the answer: it is the platform's canonical list.
- What I could glean before the block: two Steam achievements; "Endgame" is visible (18.8% global at 2026-12-09); the page shows one hidden entry and never its name.
- Best alternative I did get to: GamePressure achievements page (https://www.gamepressure.com/thewitness/achievements-and-trophies/z6bf77) and GRYOnline name it "Challenge"; unconfirmed by Steam. See `achievements.md`.

_source: https://steamcommunity.com/achievements/210970 , https://www.gamepressure.com/thewitness/achievements-and-trophies/z6bf77 2026-12-09 · capture: browser_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Confirmed: 3 sources, 2 languages]

## Always-blocked categories

None identified. Visual-only puzzle solutions (panels whose answer depends on in-world line of sight) may lack text guides; document them here as research finds them.
