# DCC Source & Campaign Compendiums

**Preview v1.5.2** for the official `dungeon-crawler-carl` Foundry system. This module contains native Actors, Items, and RollTables transcribed from the source books supplied by the owner. It contains no PDFs or book-reference Journal packs.

## Pack inventory

- **Core Rulebook:** Races (30), Classes (51 source-defined entries + 1 custom build example), Skills (67), Spells (54), named magical Gear (37), consumables and supplies (10), Achievements (91), Mobs and Bosses (147), sample loot boxes (5), and source roll-or-choose tables (61).
- **Core Animal Skills:** Animal Handling, Back Claw, Bite, and Slice Attack (4). Animal Handling was moved out of Core Skills and the Shepherd grant now points to this pack.
- **Core Weapons:** 36 Items in one dedicated compendium: 18 official Weapon Items plus 18 matching Attack Skill Items. Weapon Items carry the official schema's skill name, attack stat, damage die/stat/bonus/type, and range. Matching Skills carry the source Rank 5/10/15 damage/effect upgrades.
- **Core Armor:** 4 source-defined starting-loot quality entries (Bronze, Silver, Gold, Platinum). Armor form and slot remain customizable as described by the source.
- **Campaign Custom Achievements:** 104 total campaign entries across the existing First Blood milestone and the new 103-entry pack. The new pack covers Floor 1 (51), Floors 2–5 (10 each), and 12 generic achievements.
- **Crawlers & Customization:** Skills (40) and Background RollTables (11), including Hobby Skills.
- **Game Master's Campaign Toolkit:** Mobs and Bosses (79), Achievements (35), and RollTables (15).
- **Atlas: Tutorial Floors:** named Gear (15) and Loot RollTables (5).
- **Core Mundane Gear:** 5 Items: Rope, Torch, Bicycle, Canoe and Paddle, and Hang Glider.
- **Par For The Course:** Mobs/NPCs (3), Gear and Loot Boxes (6), and Achievements (8).

**Total:** 28 registered packs and 1,027 records: 229 Actors, 701 Items, and 97 RollTables. There are 238 Achievement Items total: 134 book-derived entries and 104 campaign-custom entries. The new Campaign Custom Loot Boxes pack has 67 records, and Campaign Custom Reward Items has 36 records. Intentional duplicate tables are kept in their existing canonical pack when the source outcomes and ranges match.

## v1.4.5 work

- Added the Core Rulebook's 61 extracted roll-or-choose tables. Deterministic lookups and the non-random concoction check table remain out of RollTables.
- Added the missing Hobby Skills 1d12 table.
- Added source-backed Par For The Course actors, named gear/loot boxes, and the Not Jumpman achievement.
- Added 12 Core consumables and supplies with source-backed descriptions and page flags.
- Removed the false-positive Core achievement “Pebbles reads a book passage to the Drek”.
- Added a dedicated Core Armor compendium with the source-defined Bronze, Silver, Gold, and Platinum starting-loot benefits. Armor form and slot remain player-customizable; no fixed armor catalog or unsupported resistance type was invented.
- Added the 18 source-defined Weapon Items and 18 matching Attack Skill Items to a dedicated Core Weapons compendium, using the official DCC 2.0.0 Weapon schema. Weapon Items store damage and attack defaults; matching Skills store weapon-specific Rank upgrades. Removed duplicate gear-only weapon stubs from Core Mundane Gear. Runtime rolls still require Foundry validation.
- Added First Blood: Dungeon Welcome to a new Campaign Custom Achievements compendium. It triggers on the crawler's first hostile-creature kill inside the dungeon and has no separate mechanical item reward.
- Normalized top-level and embedded RollTable result IDs to 16-character hexadecimal IDs and removed known PDF extraction markers.

## Phase 1 status

This is a **static preview, not a Phase 1 accepted release**. Static checks found valid JSON lines, unique 16-character IDs within each pack, complete nonoverlapping die ranges for every single-die RollTable, and all declared pack files present in the archive. These checks do not establish source completeness or runtime compatibility.

Open acceptance work includes entry-by-entry reconciliation across all six books; structured class/race choices and grants; item and achievement boundary review; review of creature variants and missing attacks; correction of any remaining extraction spillover; and clean-install/update testing in Foundry 14 with the official DCC system. The official system environment is not available in this workspace, so no live import, drag/drop, actor, item, or draw behavior is claimed as tested.

## Install

Copy this folder to `Data/modules/dcc-private-compendiums` in a world using the official `dungeon-crawler-carl` system, then enable the module. The source-derived pack is published in the user-authorized public GitHub repository.


## v1.5.2 class reconciliation
- Split Gladiator into its own class Item and removed its stats/text from Boring Ol’ Barbarian.
- Added PDF viewer and printed-page provenance for class entries. Marked Dungeon Dad as a custom-build example from Core p. 162.
- Corrected totals to 28 packs and 1,027 records.

## v1.5.0 campaign compendiums

- Added **Campaign Custom — Achievements**, with 51 new Floor 1 achievements, 10 each for Floors 2–5, and 12 generic achievements. Every entry includes a trigger, short announcer-style punchline, reward-box reference, minimum-floor metadata, achievement-type metadata, and the supplied badge image.
- Added **Campaign Custom — Loot Boxes**, with six generic rarity tiers, floor-specific themed boxes, and referenced generic thematic boxes spanning Floors 1–5. Each box lists its exact custom item choices and Gold add-on in its description and records linked item IDs.
- Added **Campaign Custom — Reward Items**, with 28 original gear/consumable/armor entries and four usable weapon Items with matching Attack Skill Items. Weapon attack defaults specify stat, damage die, damage stat, damage type, range, and hand/limitation notes.
- Added four top-level Compendium Directory folders via Foundry `packFolders`: Core Rulebook, Tutorial Floors & GM Toolkit, Additional Books & Customization, and Campaign Custom.
- Added floor and category internal folder-source manifests beside the two campaign packs. Item records carry the corresponding folder IDs and structured metadata. Foundry runtime acceptance is still needed to confirm internal folders are surfaced when the legacy NeDB packs migrate; the top-level pack folders are declared in the manifest.
- Campaign content is homebrew inspired by the books’ themes and reward structures. It does not copy book achievement text or claim to recreate the inaccessible exact list from the linked chat.

## v1.5.1 publication metadata

- Updated the manifest and package description to match the user-approved public GitHub repository. 
- GitHub manifest: https://raw.githubusercontent.com/Kellender13/dcc-private-compendiums/main/module.json
- GitHub download: https://github.com/Kellender13/dcc-private-compendiums/raw/main/DCC-Private-Compendiums-v1.5.2.zip

## Phase 1 scope note

v1.5.2 reconciles the Core class list: the book front matter says 49 ready-to-play classes, while the detailed class section contains 51 Class Type entries. The module now has all 51 defined entries, including a separate Gladiator record that had been merged into Boring Ol’ Barbarian, plus the Dungeon Dad custom-build example. Class viewer-page and printed-page references are recorded. Live class-choice automation remains a separate QA gate.
