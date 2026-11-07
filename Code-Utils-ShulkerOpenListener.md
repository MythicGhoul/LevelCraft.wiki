# ShulkerOpenListener — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Utils/ShulkerOpenListener.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Utils/ShulkerOpenListener.java` · **Package:** `Utils` · **Lines:** 367.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onRightClickAir` | `PlayerInteractEvent` |
| `onInventoryClick` | `InventoryClickEvent` |
| `onInventoryDrag` | `InventoryDragEvent` |
| `onDropItem` | `PlayerDropItemEvent` |
| `onSwapHands` | `PlayerSwapHandItemsEvent` |
| `onShulkerClose` | `InventoryCloseEvent` |

## Persistent data keys

| PDC key |
| --- |
| `open_shulker_session` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onRightClickAir(PlayerInteractEvent event)` | `void` | public |
| `openShulkerFromHand(Player player, ItemStack item)` | `void` | public |
| `onInventoryClick(InventoryClickEvent event)` | `void` | public |
| `onInventoryDrag(InventoryDragEvent event)` | `void` | public |
| `onDropItem(PlayerDropItemEvent event)` | `void` | public |
| `onSwapHands(PlayerSwapHandItemsEvent event)` | `void` | public |
| `onShulkerClose(InventoryCloseEvent event)` | `void` | public |
| `findOpenShulker(Player player, OpenShulker open)` | `ItemStack` | private |
| `isOpenShulker(ItemStack item, OpenShulker open)` | `boolean` | private |
| `cancel(InventoryClickEvent event, Player player)` | `void` | private |
| `isShulkerBox(ItemStack item)` | `boolean` | private |
| `OpenShulker(int slot, Inventory inventory, String sessionId)` | `record` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
