# VillagerAdminGUI — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/NPCSystems/VillagerAdminGUI.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/NPCSystems/VillagerAdminGUI.java` · **Package:** `NPCSystems` · **Lines:** 164.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onClick` | `InventoryClickEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `PAGE_SIZE` | `int` | `45` |

## Persistent data keys

| PDC key |
| --- |
| `villager_admin_npc_id` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `open(Player admin, int requestedPage)` | `void` | public |
| `onClick(InventoryClickEvent event)` | `void` | public |
| `pretty(String value)` | `String` | private |
| `filler()` | `ItemStack` | private |
| `item(Material material, String name, String... lore)` | `ItemStack` | private |
| `getInventory()` | `Inventory` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
