# AdminTargetSelectorGUI — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/AdminGUI/AdminTargetSelectorGUI.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/AdminGUI/AdminTargetSelectorGUI.java` · **Package:** `AdminGUI` · **Lines:** 166.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onClick` | `InventoryClickEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `TITLE` | `String` | `"Admin » Select Target"` |
| `SIZE` | `int` | `54` |
| `PER_PAGE` | `int` | `45` |

## Persistent data keys

| PDC key |
| --- |
| `admin_target_picker_target` |
| `admin_target_picker_page` |
| `admin_target_picker_action` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `setMainPanelGUI(AdminMainPanelGUI mainPanelGUI)` | `void` | public |
| `open(Player admin, int page)` | `void` | public |
| `onClick(InventoryClickEvent event)` | `void` | public |
| `playerHead(Player player)` | `ItemStack` | private |
| `pageButton(String name, int page)` | `ItemStack` | private |
| `actionButton(String action, Material material, String name, String... lore)` | `ItemStack` | private |
| `infoButton(int count, int page, int maxPage)` | `ItemStack` | private |
| `item(Material material, String name, String... lore)` | `ItemStack` | private |
| `filler()` | `ItemStack` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
