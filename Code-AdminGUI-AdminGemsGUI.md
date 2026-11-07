# AdminGemsGUI — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/AdminGUI/AdminGemsGUI.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/AdminGUI/AdminGemsGUI.java` · **Package:** `AdminGUI` · **Lines:** 399.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onClick` | `InventoryClickEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `TITLE` | `String` | `"Admin » Gems"` |
| `SIZE` | `int` | `54` |
| `PER_PAGE` | `int` | `21` |

## Persistent data keys

| PDC key |
| --- |
| `admin_gem_action` |
| `admin_gem_type` |
| `admin_gem_page` |

## Configuration paths read directly

| Path |
| --- |
| `Resource-Pack.Enabled` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `setMainPanelGUI(AdminMainPanelGUI mainPanelGUI)` | `void` | public |
| `open(Player admin)` | `void` | public |
| `open(Player admin, int page)` | `void` | public |
| `onClick(InventoryClickEvent event)` | `void` | public |
| `getTarget(Player admin)` | `Player` | private |
| `giveGem(Player admin, Player target, GemType gem, int amount)` | `void` | private |
| `header(Player target, int page, int maxPage, int totalGems)` | `ItemStack` | private |
| `gemButton(GemType gem, Player target)` | `ItemStack` | private |
| `getGemCmdText(ItemStack item, GemType gem)` | `String` | private |
| `getGemIcon(GemType gem)` | `Material` | private |
| `formatGemName(GemType gem)` | `String` | private |
| `getCurrentPage(Inventory inv)` | `int` | private |
| `pageButton(int page, String name)` | `ItemStack` | private |
| `infoButton(int page, int maxPage, int totalGems)` | `ItemStack` | private |
| `actionButton(String action, Material material, String name, String... loreLines)` | `ItemStack` | private |
| `item(Material material, String name, String... loreLines)` | `ItemStack` | private |
| `filler()` | `ItemStack` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `SocketSystem.GemType` |
| `SocketSystem.SocketManager` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
