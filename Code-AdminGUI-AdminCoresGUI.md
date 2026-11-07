# AdminCoresGUI — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/AdminGUI/AdminCoresGUI.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/AdminGUI/AdminCoresGUI.java` · **Package:** `AdminGUI` · **Lines:** 446.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onClick` | `InventoryClickEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `TITLE` | `String` | `"Admin » Cores"` |
| `SIZE` | `int` | `54` |
| `PER_PAGE` | `int` | `21` |

## Persistent data keys

| PDC key |
| --- |
| `admin_core_action` |
| `admin_core_id` |
| `admin_core_page` |

## Configuration paths read directly

| Path |
| --- |
| `Corruptions` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `setMainPanelGUI(AdminMainPanelGUI mainPanelGUI)` | `void` | public |
| `open(Player admin, int page)` | `void` | public |
| `onClick(InventoryClickEvent event)` | `void` | public |
| `hasSelected(Player admin, String selected)` | `boolean` | private |
| `selectedLine(String selected)` | `String` | private |
| `findCore(String id)` | `CoreEntry` | private |
| `getCurrentPage(Inventory inv)` | `int` | private |
| `header(int count, String selected)` | `ItemStack` | private |
| `coreButton(CoreEntry core, boolean selected)` | `ItemStack` | private |
| `actionButton(String action, Material material, String name, String... loreLines)` | `ItemStack` | private |
| `pageButton(String action, Material material, String name, int page)` | `ItemStack` | private |
| `infoButton(int page, int maxPage)` | `ItemStack` | private |
| `item(Material material, String name, String... loreLines)` | `ItemStack` | private |
| `filler()` | `ItemStack` | private |
| `loadCores()` | `List<CoreEntry>` | private |
| `getCoreLocation(CoreEntry core)` | `Location` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
