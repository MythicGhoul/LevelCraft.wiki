# VillagerShopGUI — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/NPCSystems/VillagerShopGUI.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/NPCSystems/VillagerShopGUI.java` · **Package:** `NPCSystems` · **Lines:** 750.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onClick` | `InventoryClickEvent` |
| `onDrag` | `InventoryDragEvent` |
| `onClose` | `InventoryCloseEvent` |
| `onQuantityChat` | `AsyncPlayerChatEvent` |
| `onQuit` | `PlayerQuitEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `MAX_PURCHASES` | `int` | `2304` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `open(Player player, VillagerShopNPC npc)` | `void` | public |
| `openMerchantMenu(Player player, VillagerShopNPC npc)` | `void` | private |
| `openBrowse(Player player, VillagerShopNPC npc)` | `void` | private |
| `openSelector(Player player, VillagerShopNPC npc)` | `void` | private |
| `openCategory(Player player, VillagerShopNPC npc, String category, BackTarget backTarget)` | `void` | private |
| `onClick(InventoryClickEvent event)` | `void` | public |
| `onDrag(InventoryDragEvent event)` | `void` | public |
| `onClose(InventoryCloseEvent event)` | `void` | public |
| `openQuantity(Player player, VillagerShopNPC npc, String category, int shopSlot, BackTarget backTarget, int requestedQuantity)` | `void` | private |
| `maxSelectable(VillagerShopEntry entry)` | `int` | private |
| `formatPrice(double amount)` | `String` | private |
| `onQuantityChat(AsyncPlayerChatEvent event)` | `void` | public |
| `onQuit(PlayerQuitEvent event)` | `void` | public |
| `buy(Player player, VillagerShopNPC npc, String category, int slot, VillagerShopEntry entry, BackTarget backTarget, int quantity)` | `void` | private |
| `displayItem(VillagerShopEntry entry)` | `ItemStack` | private |
| `categorySlots(VillagerShopLayout layout)` | `int[]` | private |
| `categoryIcon(String category, int available, VillagerShopLayout layout)` | `ItemStack` | private |
| `availableCount(Map<Integer, VillagerShopEntry> entries)` | `int` | private |
| `shopTitle(VillagerShopNPC npc)` | `String` | private |
| `trimTitle(String value)` | `String` | private |
| `canFit(Player player, ItemStack item, long itemCount)` | `boolean` | private |
| `readableName(ItemStack item)` | `String` | private |
| `denied(Player player)` | `void` | private |
| `playConfigured(Player player, String path, Sound fallback, float volume, float pitch)` | `void` | private |
| `filler()` | `ItemStack` | private |
| `item(Material material, String name, String... loreLines)` | `ItemStack` | private |
| `getInventory()` | `Inventory` | public |
| `getInventory()` | `Inventory` | public |
| `getInventory()` | `Inventory` | public |
| `QuantityRequest(String npcId, String category, int shopSlot, BackTarget backTarget, int previousQuantity)` | `record` | private |
| `getInventory()` | `Inventory` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
