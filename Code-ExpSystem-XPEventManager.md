# XPEventManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/ExpSystem/XPEventManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/ExpSystem/XPEventManager.java` · **Package:** `ExpSystem` · **Lines:** 374.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `DURATION_PART` | `Pattern` | `Pattern.compile("(\\d+)([smhd])")` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `start()` | `void` | public |
| `startEvent(long durationSeconds, double multiplier)` | `void` | public |
| `stopEvent(boolean announce)` | `void` | public |
| `shutdown()` | `void` | public |
| `isActive()` | `boolean` | public |
| `applyMultiplier(int amount)` | `int` | public |
| `getMultiplier()` | `double` | public |
| `getRemainingSeconds()` | `long` | public |
| `formatMultiplier()` | `String` | public |
| `startTicker()` | `void` | private |
| `cancelTicker()` | `void` | private |
| `ensureBossBar()` | `void` | private |
| `updateBossBar()` | `void` | private |
| `announceStart(long durationSeconds)` | `void` | private |
| `announceEnd()` | `void` | private |
| `loadState()` | `void` | private |
| `saveState()` | `void` | private |
| `parseDurationSeconds(String input)` | `long` | public |
| `formatDuration(long totalSeconds)` | `String` | public |
| `formatMultiplier(double value)` | `String` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
