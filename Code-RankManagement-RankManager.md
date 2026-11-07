# RankManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/RankManagement/RankManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/RankManagement/RankManager.java` · **Package:** `RankManagement` · **Lines:** 313.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `UNCHOSEN` | `String` | `"Unchosen"` |

## Configuration paths read directly

| Path |
| --- |
| `Player-Stats.` |
| `Ranks.` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `setRankPath(Player player, String path)` | `void` | public |
| `getRankPath(Player player)` | `String` | public |
| `hasChosenPath(Player player)` | `boolean` | public |
| `getTotalLevel(Player player)` | `int` | public |
| `getTitle(Player player)` | `String` | public |
| `getNextTitleLevel(Player player)` | `int` | public |
| `getNextTitle(Player player)` | `String` | public |
| `setTitle(Player player, String title)` | `void` | public |
| `refreshStoredTitle(Player player)` | `void` | public |
| `getPathDisplayName(Player player)` | `String` | public |
| `getPrimarySkill(Player player)` | `String` | public |
| `getSecondarySkill(Player player)` | `String` | public |
| `getPassiveSet(Player player)` | `String` | public |
| `getPowerTier(Player player)` | `double` | public |
| `getDamageBonus(Player player)` | `double` | public |
| `getHealthBonus(Player player)` | `double` | public |
| `getDefaultTitle()` | `String` | private |
| `colour(String text)` | `String` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ExpSystem.SkillType` |
| `ExpSystem.SkillXPManager` |
| `Utils.Lang` |
| `Utils.StatsConfig` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
