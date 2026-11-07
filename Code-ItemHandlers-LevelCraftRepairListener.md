# LevelCraftRepairListener — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/ItemHandlers/LevelCraftRepairListener.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/ItemHandlers/LevelCraftRepairListener.java` · **Package:** `ItemHandlers` · **Lines:** 274.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onPrepareRepair` | `PrepareItemCraftEvent` |

## Persistent data keys

| PDC key |
| --- |
| `rarity` |
| `scythe` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onPrepareRepair(PrepareItemCraftEvent event)` | `void` | public |
| `isLevelCraftRepair(CraftingInventory inventory, Plugin plugin)` | `boolean` | public |
| `createRepairResult(ItemStack first, ItemStack second)` | `ItemStack` | private |
| `chooseBaseItem(ItemStack first, ItemStack second)` | `ItemStack` | private |
| `getRarityRank(ItemStack item)` | `int` | private |
| `getRarity(ItemStack item)` | `String` | private |
| `hasRarity(ItemStack item)` | `boolean` | private |
| `hasRarity(ItemStack item, NamespacedKey rarityKey)` | `boolean` | private |
| `hasMatchingCustomIdentity(ItemStack first, ItemStack second)` | `boolean` | private |
| `hasByteOrIntegerOrStringKey(ItemStack item, NamespacedKey key)` | `boolean` | private |
| `getRemainingDurability(ItemStack item, int maxDurability)` | `int` | private |
| `getMaxDurability(Material material)` | `int` | private |
| `getRepairPair(CraftingInventory inventory)` | `RepairPair` | private |
| `findRepairPair(CraftingInventory inventory)` | `RepairPair` | private |
| `RepairPair(ItemStack first, ItemStack second)` | `record` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
