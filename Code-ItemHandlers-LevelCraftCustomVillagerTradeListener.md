# LevelCraftCustomVillagerTradeListener — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/ItemHandlers/LevelCraftCustomVillagerTradeListener.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/ItemHandlers/LevelCraftCustomVillagerTradeListener.java` · **Package:** `ItemHandlers` · **Lines:** 658.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onVillagerAcquireTrade` | `VillagerAcquireTradeEvent` |
| `onVillagerOpen` | `PlayerInteractEntityEvent` |

## Persistent data keys

| PDC key |
| --- |
| `lc_custom_trade_level` |
| `lc_custom_wandering_trades` |
| `lc_custom_trade_id` |
| `lc_shop_npc_id` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onVillagerAcquireTrade(VillagerAcquireTradeEvent event)` | `void` | public |
| `onVillagerOpen(PlayerInteractEntityEvent event)` | `void` | public |
| `injectTrades(Villager villager)` | `void` | private |
| `injectWanderingTrades(WanderingTrader trader)` | `void` | private |
| `isValidVillager(Villager villager)` | `boolean` | private |
| `addProfessionTrades(Villager.Profession profession, List<MerchantRecipe> recipes, int villagerLevel)` | `void` | private |
| `addTrades(List<MerchantRecipe> recipes, int villagerLevel, List<CustomTrade> trades)` | `void` | private |
| `addRandomTrades(List<MerchantRecipe> recipes, int villagerLevel, List<CustomTrade> trades, int amount)` | `void` | private |
| `addTrade(List<MerchantRecipe> recipes, CustomTrade trade, int villagerLevel)` | `boolean` | private |
| `hasTrade(List<MerchantRecipe> recipes, String id)` | `boolean` | private |
| `tagResult(ItemStack result, String id)` | `void` | private |
| `clampStackAmount(int amount)` | `int` | private |
| `forgeCoreTrades()` | `List<CustomTrade>` | private |
| `rareForgeCoreTrades()` | `List<CustomTrade>` | private |
| `soulTrades()` | `List<CustomTrade>` | private |
| `wandTrades()` | `List<CustomTrade>` | private |
| `offensiveWandTrades()` | `List<CustomTrade>` | private |
| `spellTomeTrades()` | `List<CustomTrade>` | private |
| `createUniversalWand()` | `ItemStack` | private |
| `createSpellTome(String spellId)` | `ItemStack` | private |
| `gemTrades(GemCategory category)` | `List<CustomTrade>` | private |
| `createGemItem(GemType gem)` | `ItemStack` | private |
| `getGemPrice(GemType gem)` | `Price` | private |
| `miscTrades()` | `List<CustomTrade>` | private |
| `magicMiscTrades()` | `List<CustomTrade>` | private |
| `clericMiscTrades()` | `List<CustomTrade>` | private |
| `toolMiscTrades()` | `List<CustomTrade>` | private |
| `combatMiscTrades()` | `List<CustomTrade>` | private |
| `armorMiscTrades()` | `List<CustomTrade>` | private |
| `fishingMiscTrades()` | `List<CustomTrade>` | private |
| `farmingMiscTrades()` | `List<CustomTrade>` | private |
| `explorationMiscTrades()` | `List<CustomTrade>` | private |
| `mobilityMiscTrades()` | `List<CustomTrade>` | private |
| `trade(String id, Supplier<ItemStack> resultSupplier, int minVillagerLevel, int emeraldCost, Material secondIngredient, int secondAmount, int maxUses, int villagerXp)` | `CustomTrade` | private |
| `createResult()` | `ItemStack` | private |
| `asWanderingTrade()` | `CustomTrade` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ForgeSystem.ForgeCoreItems` |
| `MagicItems.SpellDiscoveryManager` |
| `MagicItems.WandManager` |
| `SocketSystem.GemType` |
| `SocketSystem.GemType.GemCategory` |
| `SocketSystem.SocketManager` |
| `SoulSystem.SoulType` |
| `SoulSystem.SoulsManager` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
