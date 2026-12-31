# DCC Source & Campaign Compendiums

**v1.6.3** for the official `dungeon-crawler-carl` Foundry system. This module contains native Actors, Items, and RollTables transcribed from the source books supplied by the owner. It contains no PDFs or book-reference Journal packs.

## Pack inventory

- **Core Rulebook:** Races (30), Classes (51 source-defined entries + 1 custom build example), Skills (67), Spells (54), named magical Gear (37), consumables and supplies (10), Achievements (91), Mobs and Bosses (147), sample loot boxes (5), and source roll-or-choose tables (61).
- **Core Animal Skills:** Animal Handling, Back Claw, Bite, and Slice Attack (4). Animal Handling was moved out of Core Skills and the Shepherd grant now points to this pack.
- **Core Weapons:** 36 Items in one dedicated compendium: 18 official Weapon Items plus 18 matching Attack Skill Items. Weapon Items carry the official schema's skill name, attack stat, damage die/stat/bonus/type, and range. Matching Skills carry the source Rank 5/10/15 damage/effect upgrades.
- **Core Armor:** 4 source-defined starting-loot quality entries (Bronze, Silver, Gold, Platinum). Armor form and slot remain customizable as described by the source.
- **Campaign Custom Achievements:** 104 total campaign entries across the existing First Blood milestone and the new 103-entry pack. The new pack covers Floor 1 (51), Floors 2-5 (10 each), and 12 generic achievements.
- **Crawlers & Customization:** Skills (40) and Background RollTables (11), including Hobby Skills.
- **Game Master's Campaign Toolkit:** Mobs and Bosses (79), Achievements (35), and RollTables (15).
- **Atlas: Tutorial Floors:** named Gear (15) and Loot RollTables (5).
- **Core Mundane Gear:** 5 Items: Rope, Torch, Bicycle, Canoe and Paddle, and Hang Glider.
- **Par For The Course:** Mobs/NPCs (3), Gear and native Lootbox Items (6), and Achievements (8).
- **Homebrew Magical Gear:** 428 original and book-reward Items, including upgrade patches, armor, accessories, weapons, potions, scrolls, and generic enchanted roll templates.

**Total:** 30 registered packs and 1,813 records: 229 Actors, 1,481 Item documents, and 103 RollTables. There are 238 Achievement Items total: 134 book-derived entries and 104 campaign-custom entries. The Campaign Custom Loot Boxes pack has 403 native Lootbox records; Par For The Course has 4 more native Lootbox Items. Campaign Custom Reward Items has 36 records. Intentional duplicate tables are kept in their existing canonical pack when the source outcomes and ranges match.

## v1.6.3 official-system tools

- Added GM Toolbox launchers to the Items and Actors directories, with shortcuts for the Loot Box Builder, Item Creator, Achievement Wizard, Crawler Creation Wizard, and RollTable roller. These tools use official `dungeon-crawler-carl` Item and PC Actor types.
- Fixed multi-step dialog navigation for the crawler, achievement, and item wizards. Back and Next keep the current form open; successful Create actions close it after saving.
- New Achievements created by the Achievement Wizard or Item Creator use the standard achievement badge by default.
- The Loot Box Builder prepares native `lootBox` Items with tier and direct Item UUID contents. Six tier-specific RollTables contain only eligible Gear and Weapon Items. The builder rolls from the selected tier or lets the GM choose same-tier rewards. Events and complications never enter the reward pool. Opening and claiming stays with the official Lootbox sheet; the tables are used only to prepare direct Item contents.
- The Item Creator builds native Gear, Weapon, Skill, Spell, Lootbox, and Achievement Items. It can add DCC stat/skill Effects, create a paired Attack Skill for a Weapon, place Items in world/PC/Item compendium destinations, and use imported PDF compendium Items as templates or rewards.
- The crawler creation wizard follows a guided start, identity, race/class, skills/gear, stats, and review flow. It embeds the selected PDF-derived Race, Class, Skill, Spell, Gear, and Weapon Items on the official PC Actor.
- The PDF-derived Item compendiums remain included: Core Gear, Core Supplies, Core Mundane Gear, Core Armor, Core Weapons, Atlas Gear, Par Gear, and the other source packs. The module contains the extracted Item data; it does not bundle the book PDFs.
- Removed unsupported Wisdom stat-bonus templates because the official system's character flow uses five Stats.

## v1.5.9 additions

- Added 255 generic enchanted gear and attack templates based on Core Rulebook Tables 25 and 38-42: stat-bonus clothing, accessories, and armor; skill-bonus accessories; typed-resistance clothing; Damage Resistance clothing; and configurable buff, passive-skill, inherent-spell, recovery, and unique-effect templates.
- Added 24 native DCC Weapon Items, each paired with a working Attack Skill, for enchanted daggers, short swords, axes, maces, spears, and bows at bronze through platinum tiers. Their damage dice, stats, types, ranges, and enchantment damage bonuses are stored in the system's weapon fields.
- Replaced an appropriate item in 53 existing Campaign Lootboxes with a tier-matched enchanted armor/accessory/clothing item or a native enchanted weapon. Each Lootbox still has direct Item UUID contents and a distinct complete contents set.
- Generic names are designed for personalization. Rename, for example, "+2 CHA Enchanted Clothing" to "Enchanted Shirt"; its Active Effect remains attached.
- Effects for stat and skill bonuses are represented as native DCC Active Effects. Open-ended table outcomes remain clearly labeled GM-editable templates so the GM can set a specific buff, passive-skill rank, inherent spell/cooldown, or unique feature before play.

## v1.5.8 additions

- Added the Homebrew Magical Gear compendium: 12 original upgrade patches, 10 magical armor/accessory pieces, 8 weapons, 24 potions, and 20 scrolls.
- Added 70 book-specified achievement reward Items from Core Rulebook and GM Toolkit reward text, plus Par For The Course reward gear.
- Converted campaign and Par For The Course loot boxes to native `lootBox` Items using the DCC system sheet. Each Achievement reward that names a lootbox links a dedicated box; each of 407 boxes has a distinct set of linked Item UUIDs.
- Lootboxes contain Items, not RollTables, so the system can grant contents when a PC opens a box.
- Every Item document has a loot tier. Rules-only Item documents and Lootboxes carry a non-distribution flag so they do not enter item selection pools.

## v1.4.5 work

- Added the Core Rulebook's 61 extracted roll-or-choose tables. Deterministic lookups and the non-random concoction check table remain out of RollTables.
- Added the missing Hobby Skills 1d12 table.
- Added source-backed Par For The Course actors, named gear/loot boxes, and the Not Jumpman achievement.
- Added 12 Core consumables and supplies with source-backed descriptions and page flags.
- Removed the false-positive Core achievement "Pebbles reads a book passage to the Drek".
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
- Split Gladiator into its own class Item and removed its stats/text from Boring Ol' Barbarian.
- Added PDF viewer and printed-page provenance for class entries. Marked Dungeon Dad as a custom-build example from Core p. 162.
- Corrected totals to 28 packs and 1,043 records.

## v1.5.0 campaign compendiums

- Added **Campaign Custom - Achievements**, with 51 new Floor 1 achievements, 10 each for Floors 2-5, and 12 generic achievements. Every entry includes a trigger, short announcer-style punchline, reward-box reference, minimum-floor metadata, achievement-type metadata, and the supplied badge image.
- Added **Campaign Custom - Loot Boxes**, with six generic rarity tiers, floor-specific themed boxes, and referenced generic thematic boxes spanning Floors 1-5. Each box lists its exact custom item choices and Gold add-on in its description and records linked item IDs.
- Added **Campaign Custom - Reward Items**, with 28 original gear/consumable/armor entries and four usable weapon Items with matching Attack Skill Items. Weapon attack defaults specify stat, damage die, damage stat, damage type, range, and hand/limitation notes.
- Added four top-level Compendium Directory folders via Foundry `packFolders`: Core Rulebook, Tutorial Floors & GM Toolkit, Additional Books & Customization, and Campaign Custom.
- Added floor and category internal folder-source manifests beside the two campaign packs. Item records carry the corresponding folder IDs and structured metadata. Foundry runtime acceptance is still needed to confirm internal folders are surfaced when the legacy NeDB packs migrate; the top-level pack folders are declared in the manifest.
- Campaign content is homebrew inspired by the books' themes and reward structures. It does not copy book achievement text or claim to recreate the inaccessible exact list from the linked chat.

## v1.5.1 publication metadata

- Updated the manifest and package description to match the user-approved public GitHub repository. 
- GitHub manifest: https://raw.githubusercontent.com/Kellender13/dcc-private-compendiums/main/module.json
- GitHub download: https://github.com/Kellender13/dcc-private-compendiums/raw/main/DCC-Private-Compendiums-v1.5.7.zip

## Phase 1 scope note

v1.5.2 reconciles the Core class list: the book front matter says 49 ready-to-play classes, while the detailed class section contains 51 Class Type entries. The module now has all 51 defined entries, including a separate Gladiator record that had been merged into Boring Ol' Barbarian, plus the Dungeon Dad custom-build example. Class viewer-page and printed-page references are recorded. Live class-choice automation remains a separate QA gate.


## v1.5.3 source and actor reconciliation

- Added source-backed embedded attacks to the six Core and three Toolkit Mob Actors that were missing them (17 attacks total).
- Replaced extraction-spillover text on seven of those Actors with their own source-backed special rules.
- Added printed source-page metadata for those Actors and the valid same-name variants Razor Fox, Giant Frenzied Gerbil, and Rat Hooligan.
- Corrected four Atlas table labels to the source headings, corrected the Dungeon MallT table typo, and added printed-page references to the manually reconciled armor, gear, and sample tables.
- Classified all same-name groups as intentional weapon/skill pairs or distinct source stat-block variants.
- Current ledger has 20 active nonliteral title/source entries; all 20 are manually reconciled. The older 30 count is stale after ten page-flow/normalization false positives were cleared. The remaining source-derived records still need full mechanic-by-mechanic comparison.
- The v1.5.5 visual audit checked every MOB, named item/weapon, and loot-box illustration. It corrected or refreshed 78 named item images, added distinct art for 18 Core weapons and paired skill entries, and replaced 53 mismatched or missing MOB portraits. See `assets/image-audit-v1.5.6.csv` for the complete review ledger.

See `DCC-Phase1-Source-Audit-v1.5.3.md` and `downloads/reconcile/DCC-Source-Reconciliation-v1.5.3.csv` for detailed dispositions.


## Individual artwork (v1.5.5)

This release includes 417 distinct WebP illustrations: 229 creature portraits, 121 named item/weapon illustrations, and 67 loot-box illustrations. The v1.5.5 image audit visually checked all 417 images. Clear mismatches and both missing MOB portraits were replaced with name-matched art; all 67 loot-box illustrations match their tier and floor themes. The mapping is in `assets/art-manifest.json`; the 435-row review ledger is `assets/image-audit-v1.5.6.csv`, including paired weapon-skill image references.

## v1.5.5 visual audit

- Replaced the missing Flavisham the Tinkerer and Drake Bitch portraits.
- Reviewed 229 MOB portraits, 121 named item/weapon illustrations, and 67 loot-box images; replaced 53 mismatched or missing MOB portraits, refreshed 78 named item images, and added specific art for 18 Core weapons and their paired skills.
- Added `assets/image-audit-v1.5.6.csv` so every retained and replaced MOB/item image is recorded.
- Updated all item and MOB art while keeping loot-box art and its tier/floor mapping intact.


## v1.5.7 item and source audit update

This update structures supported item bonuses as native DCC Effects, adds loot-tier flags, adds the missing Attack of Opportunity Skill, and structures Race/Class skill grants and selectable choices. See `DCC-Phase1-Source-Audit-v1.5.7.md` and `DCC-Source-Reconciliation-v1.5.7.csv` for validation status. Ambiguous source pages and full contextual mechanics review remain open; the Foundry world was left closed and live v1.5.7 behavior was not tested.

- Item Creator: choose an existing gear or weapon as the base. Created items inherit the base image, system fields, and effects, with name and description editable before saving.


