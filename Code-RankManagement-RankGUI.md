# RankGUI — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/RankManagement/RankGUI.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/RankManagement/RankGUI.java` · **Package:** `RankManagement` · **Lines:** 343.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onClick` | `InventoryClickEvent` |
| `onDrag` | `InventoryDragEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `SIZE` | `int` | `27` |

## Configuration paths read directly

| Path |
| --- |
| `Ranks.` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `open(Player player)` | `void` | public |
| `onClick(InventoryClickEvent event)` | `void` | public |
| `onDrag(InventoryDragEvent event)` | `void` | public |
| `rankItem(Player player, String rankId)` | `ItemStack` | private |
| `infoItem(Player player)` | `ItemStack` | private |
| `filler()` | `ItemStack` | private |
| `getRankBySlot(int slot)` | `String` | private |
| `getPreviewTitle(Player player, String rankId)` | `String` | private |
| `getNextTitleLevelForRank(Player player, String rankId)` | `int` | private |
| `getTitle()` | `String` | private |
| `colour(String text)` | `String` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `Utils.Lang` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
