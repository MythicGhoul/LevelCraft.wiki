# VillagerEditorGUI — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/NPCSystems/VillagerEditorGUI.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/NPCSystems/VillagerEditorGUI.java` · **Package:** `NPCSystems` · **Lines:** 325.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onClick` | `InventoryClickEvent` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `open(Player admin, VillagerShopNPC npc)` | `void` | public |
| `onClick(InventoryClickEvent event)` | `void` | public |
| `functionDescription(VillagerNPCType type)` | `String` | private |
| `functionIcon(VillagerNPCType type)` | `Material` | private |
| `previewName(VillagerNPCType type)` | `String` | private |
| `shortMessage(String value)` | `String` | private |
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
