# SocketListener — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/SocketSystem/SocketListener.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/SocketSystem/SocketListener.java` · **Package:** `SocketSystem` · **Lines:** 161.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onSocketGem` | `InventoryClickEvent` |
| `onGemDrag` | `InventoryDragEvent` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onSocketGem(InventoryClickEvent event)` | `void` | public |
| `onGemDrag(InventoryDragEvent event)` | `void` | public |
| `fail(Player player, Inventory clickedInventory, int slot, ItemStack originalTarget, ItemStack originalCursor)` | `void` | private |
| `success(Player player, Inventory clickedInventory, int slot, ItemStack updatedTarget, ItemStack newCursor, GemType gem)` | `void` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
