# LevelCraftVillagerRarityTradeListener — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/ItemHandlers/LevelCraftVillagerRarityTradeListener.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/ItemHandlers/LevelCraftVillagerRarityTradeListener.java` · **Package:** `ItemHandlers` · **Lines:** 427.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onVillagerAcquireTrade` | `VillagerAcquireTradeEvent` |
| `onVillagerOpen` | `PlayerInteractEntityEvent` |

## Persistent data keys

| PDC key |
| --- |
| `lc_villager_rarity_processed` |
| `lc_villager_rarity_trade` |
| `lc_shop_npc_id` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onVillagerAcquireTrade(VillagerAcquireTradeEvent event)` | `void` | public |
| `onVillagerOpen(PlayerInteractEntityEvent event)` | `void` | public |
| `isValidVillager(Villager villager)` | `boolean` | private |
| `convertExistingTrades(Villager villager)` | `void` | private |
| `createLevelCraftTradeItem(ItemStack item)` | `UpgradedTradeItem` | private |
| `rollNaturalTradeRarity()` | `Rarity` | private |
| `copyRecipeWithResult(MerchantRecipe original, ItemStack newResult, Rarity rarity)` | `MerchantRecipe` | private |
| `getAdjustedIngredients(List<ItemStack> originalIngredients, Rarity rarity)` | `List<ItemStack>` | private |
| `addEmeraldPriceToIngredients(List<ItemStack> adjusted, int price)` | `void` | private |
| `getRealisticEmeraldPrice(int originalAmount, Rarity rarity)` | `int` | private |
| `isEligibleTradeResult(ItemStack item)` | `boolean` | private |
| `isAlreadyProcessed(ItemStack item)` | `boolean` | private |
| `tagAsProcessed(ItemStack item)` | `void` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
