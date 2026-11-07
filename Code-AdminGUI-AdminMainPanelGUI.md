# AdminMainPanelGUI — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/AdminGUI/AdminMainPanelGUI.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/AdminGUI/AdminMainPanelGUI.java` · **Package:** `AdminGUI` · **Lines:** 166.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onClick` | `InventoryClickEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `TITLE` | `String` | `"LevelCraft Admin"` |
| `SIZE` | `int` | `54` |

## Persistent data keys

| PDC key |
| --- |
| `admin_hub_action` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `open(Player admin)` | `void` | public |
| `onClick(InventoryClickEvent event)` | `void` | public |
| `getTarget(Player admin)` | `Player` | private |
| `button(String action, Material material, String name, String... lore)` | `ItemStack` | private |
| `item(Material material, String name, String... lore)` | `ItemStack` | private |
| `filler()` | `ItemStack` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
