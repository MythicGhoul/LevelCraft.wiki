# CorruptionHiveManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Corruption/CorruptionHiveManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Corruption/CorruptionHiveManager.java` · **Package:** `Corruption` · **Lines:** 335.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `CONFIG_PATH` | `String` | `"Corruption.Hive-Mind."` |

## Configuration paths read directly

| Path |
| --- |
| `Corruption.Enabled` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `ensureStarted(Main plugin, CorruptionManager corruptionManager)` | `CorruptionHiveManager` | public |
| `getInstance()` | `CorruptionHiveManager` | public |
| `start()` | `void` | public |
| `stop()` | `void` | public |
| `recalculateNow()` | `void` | public |
| `recalculate(boolean allowAnnouncement)` | `void` | private |
| `resolveStage(int score)` | `CorruptionHiveStage` | private |
| `announceStageChange(CorruptionHiveStage oldStage, CorruptionHiveStage newStage)` | `void` | private |
| `notifyDiscordStageChange(CorruptionHiveStage oldStage, CorruptionHiveStage newStage)` | `void` | private |
| `updateBossBar()` | `void` | private |
| `isEnabled()` | `boolean` | public |
| `getCorePower(int level)` | `int` | public |
| `getThreshold(CorruptionHiveStage hiveStage)` | `int` | public |
| `getGlobalMutationChance()` | `double` | public |
| `getGlobalMobHealthMultiplier()` | `double` | public |
| `getGlobalMobDamageMultiplier()` | `double` | public |
| `getGlobalMobLevelBoost()` | `int` | public |
| `getOutbreakChanceMultiplier()` | `double` | public |
| `getGlobalCorruption()` | `int` | public |
| `getActiveCoreCount()` | `int` | public |
| `getStrongestCoreLevel()` | `int` | public |
| `getStage()` | `CorruptionHiveStage` | public |
| `getStormManager()` | `CorruptionStormManager` | public |
| `stagePath(CorruptionHiveStage hiveStage)` | `String` | private |
| `clamp01(double value)` | `double` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
