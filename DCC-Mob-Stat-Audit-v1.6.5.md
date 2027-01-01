# Mob and boss stat, attack, and portrait audit - v1.6.5

## Stat and attack reconciliation

| Source pack | Actors | Source match | Attack Items | Result |
|---|---:|---:|---:|---|
| Core Rulebook | 147 | 147/147 | 341 | Printed level, surprise, evade, move, DR, five attributes, creature size/type, and attack labels reconciled. The source stat ledger reports zero numeric mismatches and zero missing descriptors. |
| GM Campaign Toolkit | 80 | 79/79 existing source actors; 1 addition | 167 | Existing source actors were reconciled to the Toolkit blocks. Gnawtria was added from its p. 18 description/stat block with a Bite action. |
| Par For The Course | 3 | 3/3 manually reconciled | 5 | The Baboons, Derrick Qu, and General Kong were checked against the printed blocks. Derrick Qu has both Nutcracker and the special unarmed attack. |

All 230 actors now have a non-empty size/type descriptor and at least one attack Item. All attack Items expose a hit value or an explicit no-hit/no-damage flag. Core Rulebook numbers were checked across 147 rows; every five-stat row and five derived values matched after repair. Toolkit and Par entries were checked against their source blocks, including the repeated baboon/Kong section that can confuse a name-only matcher.

The Core attack comparison CSV is included. It has 147 source matches and no missing or extra attack labels after matching the full action names. Some attacks contain riders, areas, or conditional effects; these remain in the attack descriptions so the official sheet can display the complete rule text alongside structured damage fields.

## Portrait review

The Core Rulebook and Toolkit portraits were reviewed against the descriptions supplied in this work and the text available in the local source extracts. Clear mismatches were replaced with new original artwork. The corrected set includes the Core Bugaboo and Krakaren Clone plus the Toolkit creatures and bosses previously called out: Ball of Swine, Bugaboos, Canidna, Critical Consensus, Dread Wizard Grimblegore, Fire-Fighter, Gobblin' Gators, Gnawtria, Grimes, Hide-Hitter Crib Daddy, Hissing Scatterer, Homogenous Humors, Jazmanian Devil, Rayzer, Riff Roughers, Laminak, Mirror Cat, Pack Rat, Prosperity Prophet, Rage Elemental, Ralph, Rot Sticker, Shambling Acid Impaler, Smombie, Stiggy, Spat, Bar Render, Hoarder, Juicer, Vine Creeper, and Whambat.

The Core records retain their official names, including the source spelling `Canidna`. The Toolkit entry previously named `Go of the Past` is now `Spat-Goblin Who Just Can't Seem to Let Go of the Past`; `Socket-Picker` is now `Melon Baller Marvin, Head of the Socket-Pickers`. Pickmees was left as-is per the user's instruction. Unique originals are used for portraits; no protected book art was copied.

## Audit files and limits

- `DCC-Core-Mob-Stat-Values-v1.6.5.csv` lists every Core actor with source page and stat comparison.
- `DCC-Core-Mob-Attack-Audit-v1.6.5.csv` lists source vs. pack attack labels.
- Stat values and type/size labels were checked against local searchable source text. Image matching uses the available written descriptions and the user's supplied creature descriptions; generated artwork is an interpretation where the books do not provide an accessible illustration.

