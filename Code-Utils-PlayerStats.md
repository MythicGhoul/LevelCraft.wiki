# PlayerStats — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Utils/PlayerStats.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Utils/PlayerStats.java` · **Package:** `Utils` · **Lines:** 64.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onJoin` | `PlayerJoinEvent` |
| `onQuit` | `PlayerQuitEvent` |

## Configuration paths read directly

| Path |
| --- |
| `Player-Stats.` |
| `Souls.Starting` |
| `Mana-Settings.Starting` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onJoin(PlayerJoinEvent e)` | `void` | public |
| `onQuit(PlayerQuitEvent e)` | `void` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ExpSystem.SkillType` |
| `ExpSystem.SkillXPManager` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
