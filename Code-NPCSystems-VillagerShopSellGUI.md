# VillagerShopSellGUI — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/NPCSystems/VillagerShopSellGUI.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/NPCSystems/VillagerShopSellGUI.java` · **Package:** `NPCSystems` · **Lines:** 492.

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
| `sell(Player player, VillagerShopNPC npc, int buySlot, int requestedAmount, int page)` | `void` | private |
| `sellAll(Player player, VillagerShopNPC npc, int page)` | `void` | private |
| `processSale(Player player, VillagerShopNPC npc, Integer targetBuySlot, int requestedAmount)` | `SaleResult` | private |
| `scan(Player player, VillagerShopNPC npc)` | `List<AcceptedEntry>` | private |
| `resolveBuyEntry(VillagerShopNPC npc, ItemStack stack)` | `ResolvedBuy` | private |
| `displayEntry(AcceptedEntry accepted)` | `ItemStack` | private |
| `summarize(List<AcceptedEntry> entries)` | `Summary` | private |
| `money(double amount)` | `String` | private |
| `readableName(ItemStack item)` | `String` | private |
| `trimTitle(String value)` | `String` | private |
| `denied(Player player)` | `void` | private |
| `playConfigured(Player player, String path, Sound fallback, float volume, float pitch)` | `void` | private |
| `filler()` | `ItemStack` | private |
| `item(Material material, String name, String... lore)` | `ItemStack` | private |
| `ResolvedBuy(int slot, VillagerBuyEntry entry)` | `record` | private |
| `AcceptedEntry(int buySlot, VillagerBuyEntry entry, int amount)` | `record` | private |
| `Summary(int totalCount, double totalValue)` | `record` | private |
| `SaleResult(int soldCount, double totalPaid, String failureReason)` | `record` | private |
| `getInventory()` | `Inventory` | public |
| `getInventory()` | `Inventory` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
