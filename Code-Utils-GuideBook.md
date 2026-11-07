# GuideBook — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Utils/GuideBook.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Utils/GuideBook.java` · **Package:** `Utils` · **Lines:** 79.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onJoin` | `PlayerJoinEvent` |

## Persistent data keys

| PDC key |
| --- |
| `lc_guide` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onJoin(PlayerJoinEvent event)` | `void` | public |
| `createGuideItem()` | `ItemStack` | public |
| `openGuide(Player player)` | `void` | public |
| `getPages()` | `List<String>` | private |
| `page(String text)` | `String` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
