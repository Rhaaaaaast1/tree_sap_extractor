# Changelog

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
