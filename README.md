# DCC Source & Campaign Compendiums

**v1.6.5** for the official `dungeon-crawler-carl` Foundry system. The module contains native Actors, Items, and RollTables derived from the source books supplied by the owner. It does not include PDF reference Journals.

## v1.6.5 changes

- Reconciled the Core Rulebook's 147 mob and boss stat blocks against the source text, including type/size descriptors and attacks.
- Rebuilt Toolkit mob attacks from source text and restored descriptors. Added Gnawtria with its bite attack.
- Reconciled the three Par For The Course mob records manually, including Derrick Qu's special unarmed attack.
- Updated the listed mob portraits using the supplied descriptions and generated matching original art.
- Added `carl-rpg-achievements-import.json` and `README-carl-rpg-achievements.md` for importing all 237 achievements into Carl-RPG. Each record includes its category and loot-box flag.

## Pack inventory

- Core Rulebook: Races (30), Classes (51 source entries plus one custom build example), Skills (67), Spells (54), Magical Gear (37), Supplies (10), Achievements (91), Mobs and Bosses (147), Lootbox samples (5), RollTables (61), Animal Skills (4), Mundane Gear (5), Armor (4), Weapons (36).
- GM Campaign Toolkit: Mobs and Bosses (80), Achievements (35), RollTables (15).
- Crawlers & Customization: Skills (40), Background RollTables (11).
- Atlas: Tutorial Floors: Gear (15), Loot RollTables (5).
- Par For The Course: Mobs/NPCs (3), Gear and Lootboxes (6), Achievements (8).
- Campaign Custom: Achievements (104), Lootboxes (403), Reward Items (36), plus tiered loot tables.
- Homebrew Magical Gear: 428 Items.

## Carl-RPG achievement export

The root-level JSON export is a Foundry Item document array using Carl-RPG's `achievement` type. It contains 237 records (Core, Toolkit, Par For The Course, and campaign custom). Every record has `system.category` and `system.lootBox`; category values include `combat`, `survival`, `exploration`, `teamwork`, `crafting-skills`, `social`, `floor-progression`, `weird-hidden`, and `general`.

Open an Item compendium in a Carl-RPG world and use Foundry's **Import Data** action to select `carl-rpg-achievements-import.json`. The accompanying README has the field mapping and import notes.

## Verification

`DCC-Mob-Stat-Audit-v1.6.5.md` records the stat/attack/source review. Core Rulebook: 147/147 matched; Toolkit: 79 source blocks plus the added Gnawtria entry; Par For The Course: all 3 records reconciled. Source-dependent quirks and audit limits are recorded in that report.

