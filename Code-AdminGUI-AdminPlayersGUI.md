# AdminPlayersGUI — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/AdminGUI/AdminPlayersGUI.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/AdminGUI/AdminPlayersGUI.java` · **Package:** `AdminGUI` · **Lines:** 198.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onClick` | `InventoryClickEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `TITLE_PREFIX` | `String` | `ChatColor.DARK_RED + "" + ChatColor.BOLD + "Admin » Players"` |
| `SIZE` | `int` | `54` |

## Persistent data keys

| PDC key |
| --- |
| `admin_target` |
| `admin_page` |
| `admin_players_action` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `setMainPanelGUI(AdminMainPanelGUI mainPanelGUI)` | `void` | public |
| `open(Player admin, int page)` | `void` | public |
| `onClick(InventoryClickEvent e)` | `void` | public |
| `playerHead(Player target)` | `ItemStack` | private |
| `navButton(Material mat, String name, int page)` | `ItemStack` | private |
| `actionButton(Material mat, String name, String lore, String action)` | `ItemStack` | private |
| `infoButton(int count, int page)` | `ItemStack` | private |
| `filler()` | `ItemStack` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
