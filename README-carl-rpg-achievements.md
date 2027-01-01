# Carl-RPG achievement import

This is a Foundry Item document JSON array for the Carl-RPG system. It includes all achievement entries currently in the DCC module: Core Rulebook, Game Master's Campaign Toolkit, Par for the Course, and Campaign Custom.

The export maps each item to Carl-RPG's `achievement` type and its required fields: `description`, `reward`, `grade`, `lootBox`, and `category`. A `lootBox: true` flag is set when the source achievement links a lootbox or its reward text names a box. The matching box tier becomes `grade`, which Carl-RPG uses when awarding the box. `awardedFloor` is null and `seen` is true because these are reusable definitions, not already-awarded copies.

Categories already present on Campaign Custom achievements are preserved. Older official achievements did not store categories, so the export assigns one from the achievement text and uses `general` if no category signal is clear. Source pack, source book, and source item ID are retained under `flags.dcc-private-compendiums`.

## Import

In a Carl-RPG world, create or open an Item compendium that uses the `carl-rpg` system. Use Foundry's compendium **Import Data** action and select `carl-rpg-achievements-import.json`. Imported documents are type `achievement`; the system should show each achievement's category and whether awarding it gives a loot box.

If your Foundry build does not show **Import Data** for the compendium, import the array with the system's Item document import workflow or ask the GM to use the file with an Item compendium.

