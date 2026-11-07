# GuildLootBuyerGUI — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/NPCSystems/GuildLootBuyerGUI.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/NPCSystems/GuildLootBuyerGUI.java` · **Package:** `NPCSystems` · **Lines:** 458.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onClick` | `InventoryClickEvent` |
| `onConfirmClick` | `InventoryClickEvent` |
| `onDrag` | `InventoryDragEvent` |
| `onClose` | `InventoryCloseEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `PAGE_SIZE` | `int` | `36` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `open(Player player, VillagerShopNPC npc)` | `void` | public |
| `open(Player player, VillagerShopNPC npc, int requestedPage, boolean internal)` | `void` | private |
| `onClick(InventoryClickEvent event)` | `void` | public |
| `onConfirmClick(InventoryClickEvent event)` | `void` | public |
| `onDrag(InventoryDragEvent event)` | `void` | public |
| `onClose(InventoryCloseEvent event)` | `void` | public |
| `openConfirm(Player player, VillagerShopNPC npc, int returnPage)` | `void` | private |
| `sellLootId(Player player, VillagerShopNPC npc, String lootId, int requestedAmount, int page)` | `void` | private |
| `sellAll(Player player, VillagerShopNPC npc, int page)` | `void` | private |
| `processSale(Player player, VillagerShopNPC npc, String lootId, int requestedAmount)` | `SaleResult` | private |
| `scan(Player player, VillagerShopNPC npc)` | `List<LootStack>` | private |
| `summarize(List<LootStack> stacks, VillagerShopNPC npc)` | `Summary` | private |
| `displayStack(LootStack stack, VillagerShopNPC npc)` | `ItemStack` | private |
| `denied(Player player)` | `void` | private |
| `playConfigured(Player player, String path, Sound fallback, float volume, float pitch)` | `void` | private |
| `filler()` | `ItemStack` | private |
| `item(Material material, String name, String... lore)` | `ItemStack` | private |
| `LootStack(String lootId, LootDefinition definition, ItemStack sample, int amount)` | `record` | private |
| `Summary(int totalCount, double totalValue)` | `record` | private |
| `SaleResult(int soldCount, double totalPaid, String failureReason)` | `record` | private |
| `getInventory()` | `Inventory` | public |
| `getInventory()` | `Inventory` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `EconomyHandlers.GuildLootConfig` |
| `EconomyHandlers.GuildLootManager` |
| `EconomyHandlers.GuildLootManager.LootDefinition` |
| `PrestigeSystem.PrestigeManager` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
