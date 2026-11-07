# VillagerShopBuyEditorGUI — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/NPCSystems/VillagerShopBuyEditorGUI.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/NPCSystems/VillagerShopBuyEditorGUI.java` · **Package:** `NPCSystems` · **Lines:** 253.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onClick` | `InventoryClickEvent` |
| `onDrag` | `InventoryDragEvent` |
| `onClose` | `InventoryCloseEvent` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `open(Player admin, VillagerShopNPC npc)` | `void` | public |
| `onClick(InventoryClickEvent event)` | `void` | public |
| `onDrag(InventoryDragEvent event)` | `void` | public |
| `onClose(InventoryCloseEvent event)` | `void` | public |
| `editPrice(Player admin, VillagerShopNPC npc, int slot)` | `void` | private |
| `saveFromInventory(VillagerShopNPC npc, Inventory inventory, BuyEditorHolder holder)` | `void` | private |
| `priceLabel(double price)` | `String` | private |
| `filler()` | `ItemStack` | private |
| `item(Material material, String name, String... lore)` | `ItemStack` | private |
| `getInventory()` | `Inventory` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `Utils.SkillMessageNotifire` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
