# Changelog

## 1.1.0

Adds Ecologics maple support. Existing worlds need no migration.

- New extraction recipe `extraction/compat/ecologics/maple.json`, gated by `neoforge:mod_loaded` for `ecologics`, producing 15 mB of `ecologics:maple_sap` per 500 ticks.
- The trunk matches both `ecologics:maple_log` and `ecologics:sappy_maple_log`. Ecologics replaces part of the trunk with sappy logs through its tree decorator, so a single-id recipe would break the height count wherever the two meet.
- All four foliage variants are accepted: `red_maple_leaves`, `orange_maple_leaves`, `yellow_maple_leaves` and `green_maple_leaves`.
- Height thresholds follow the generated trunk of 7 to 11 blocks: `min_height` 6, `max_height` 16, `min_leaves` 6, `max_leaves` 48.
- No tag change was needed. `ecologics:maple_logs` is part of `minecraft:logs_that_burn`, which is already covered by `#minecraft:logs` in `sap_extractor:tree_logs`.
- Maple sap is the raw fluid. Boiling it into Maple Syrup is still Ecologics' own cauldron chain; this mod only adds the extraction step.

## 1.0.1-hotfix

Fixes two crafting recipes that were wrong in 1.0.0. No world data changes, safe to drop into an existing save.

- Tree Sap Bottle recipe corrected: 4 glass bottles + 1 Tree Sap Bucket now yields 4 Tree Sap Bottles, and the empty bucket is returned. Previously it was 1 bottle + 1 bucket for a single bottle, and the bucket was consumed.
- Rubber recipe corrected: 1 Latex Bucket now yields 4 Rubber, and the empty bucket is returned. Previously it yielded 9 Rubber and consumed the bucket.
- Bucket return is handled by the bucket items' `craftRemainder`, so any other datapack recipe that uses these buckets also gets the empty bucket back.

## 1.0.0

Initial release.

- Side-mounted sap extractor with a 26-direction trunk search, connected leaf counting and per-recipe soil validation.
- Fluid Basin with a real 1000 mB tank, 1 mB precision, comparator output, rain and dripstone filling, snow melting and hot-source handling.
- Tree Sap and Latex fluids with buckets and placeable blocks.
- Rubber chain: Latex to Rubber, Rubber Block, Vulcanized Rubber and Vulcanized Rubber Block.
- 13 extraction recipes: eight vanilla trees, four Tinkers' Construct slime trees and Integrated Dynamics menril.
- Optional integration: Create filling and compacting recipes, Jade overlay, JEI recipe display.
