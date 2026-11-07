# VillagerShopEditorGUI — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/NPCSystems/VillagerShopEditorGUI.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/NPCSystems/VillagerShopEditorGUI.java` · **Package:** `NPCSystems` · **Lines:** 676.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onClick` | `InventoryClickEvent` |
| `onDrag` | `InventoryDragEvent` |
| `onClose` | `InventoryCloseEvent` |

## Persistent data keys

| PDC key |
| --- |
| `rarity` |
| `spell_tome_spell` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `open(Player admin, VillagerShopNPC npc)` | `void` | public |
| `openCategory(Player admin, VillagerShopNPC npc, String category)` | `void` | private |
| `onClick(InventoryClickEvent event)` | `void` | public |
| `onDrag(InventoryDragEvent event)` | `void` | public |
| `onClose(InventoryCloseEvent event)` | `void` | public |
| `editPrice(Player admin, VillagerShopNPC npc, String category, int slot)` | `void` | private |
| `editStock(Player admin, VillagerShopNPC npc, String category, int slot)` | `void` | private |
| `editFarewell(Player admin, VillagerShopNPC npc, Runnable returnAction)` | `void` | private |
| `saveFromInventory(VillagerShopNPC npc, String category, Inventory inventory, CategoryHolder holder)` | `void` | private |
| `autoSortUnsorted(VillagerShopNPC npc)` | `int` | private |
| `detectCategory(VillagerShopLayout layout, ItemStack item)` | `String` | private |
| `firstFreeSlot(Map<Integer, VillagerShopEntry> target, int preferred)` | `int` | private |
| `validateCategoryItem(VillagerShopLayout layout, String category, ItemStack item)` | `String` | private |
| `readRarity(ItemStack item)` | `String` | private |
| `categoryRuleLore(VillagerShopLayout layout, String category)` | `String` | private |
| `layoutIcon(VillagerShopLayout layout)` | `Material` | private |
| `categoryButton(String category, int count, VillagerShopLayout layout)` | `ItemStack` | private |
| `categorySlots(VillagerShopLayout layout)` | `int[]` | private |
| `priceLabel(double price)` | `String` | private |
| `filler()` | `ItemStack` | private |
| `item(Material material, String name, String... lore)` | `ItemStack` | private |
| `getInventory()` | `Inventory` | public |
| `getInventory()` | `Inventory` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `SocketSystem.GemType` |
| `SocketSystem.SocketManager` |
| `Utils.SkillMessageNotifire` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
