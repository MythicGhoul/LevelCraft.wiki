# AdminTogglesGUI — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/AdminGUI/AdminTogglesGUI.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/AdminGUI/AdminTogglesGUI.java` · **Package:** `AdminGUI` · **Lines:** 251.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onClick` | `InventoryClickEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `TITLE` | `String` | `"Admin » Toggles"` |
| `SIZE` | `int` | `54` |

## Persistent data keys

| PDC key |
| --- |
| `admin_toggle_action` |
| `admin_toggle_path` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `setMainPanelGUI(AdminMainPanelGUI mainPanelGUI)` | `void` | public |
| `open(Player admin)` | `void` | public |
| `onClick(InventoryClickEvent event)` | `void` | public |
| `header()` | `ItemStack` | private |
| `toggleButton(ToggleOption option)` | `ItemStack` | private |
| `getDisplayMaterial(ToggleOption option, boolean enabled)` | `Material` | private |
| `actionButton(String action, Material material, String name, String... loreLines)` | `ItemStack` | private |
| `item(Material material, String name, String... loreLines)` | `ItemStack` | private |
| `filler()` | `ItemStack` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
