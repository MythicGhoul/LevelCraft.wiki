# BossSpawnerSignManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/BossSpawnerHandlers/BossSpawnerSignManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/BossSpawnerHandlers/BossSpawnerSignManager.java` · **Package:** `BossSpawnerHandlers` · **Lines:** 370.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onSignCreate` | `SignChangeEvent` |
| `onSignBreak` | `BlockBreakEvent` |

## Configuration paths read directly

| Path |
| --- |
| `Signs` |
| `Bosses.` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `setupFile()` | `void` | private |
| `reload()` | `void` | public |
| `loadSigns()` | `void` | private |
| `save()` | `void` | private |
| `onSignCreate(SignChangeEvent event)` | `void` | public |
| `onSignBreak(BlockBreakEvent event)` | `void` | public |
| `startUpdateTask()` | `void` | private |
| `run()` | `void` | public |
| `updateAllSigns()` | `void` | public |
| `updateSign(BossSpawnerSign bossSign)` | `void` | private |
| `getSpawner(String spawnerId)` | `BossSpawner` | private |
| `getSpawnerStatus(BossSpawner spawner)` | `String` | private |
| `getSpawnerTimer(BossSpawner spawner)` | `String` | private |
| `hasActiveBoss(BossSpawner spawner)` | `boolean` | private |
| `getBossDisplayName(String bossId)` | `String` | private |
| `formatTime(long millis)` | `String` | private |
| `getLocationKey(Location location)` | `String` | private |
| `normalise(String input)` | `String` | private |
| `strip(String input)` | `String` | private |
| `trimLine(String input)` | `String` | private |
| `BossSpawnerSign(String world, int x, int y, int z, String spawnerId)` | `record` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
