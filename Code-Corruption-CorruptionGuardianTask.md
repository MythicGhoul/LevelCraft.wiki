# CorruptionGuardianTask — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Corruption/CorruptionGuardianTask.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Corruption/CorruptionGuardianTask.java` · **Package:** `Corruption` · **Lines:** 532.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Persistent data keys

| PDC key |
| --- |
| `corruption_guardian` |
| `corruption_id` |

## Configuration paths read directly

| Path |
| --- |
| `Corruption.Guardian.Enabled` |
| `Corruption.Guardian.Check-Interval-Ticks` |
| `Corruption.Guardian.Spawn-Radius` |
| `Corruption.Guardian.Spawn-Offset-Radius` |
| `Corruption.Guardian.Scan-Radius` |
| `Corruption.Guardian.Repair-Untagged-Radius` |
| `Corruption.Guardian.Name` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `start()` | `void` | public |
| `stopRunningTask()` | `void` | public |
| `runGuardianCheck()` | `void` | private |
| `isPlayerNearby(Location core, int radius)` | `boolean` | private |
| `spawnGuardian(CorruptionData data)` | `void` | private |
| `findSafeSpawnLocation(Location core)` | `Location` | private |
| `isSafeGuardianSpawn(Location loc)` | `boolean` | private |
| `findAndRepairExistingGuardian(CorruptionData data, boolean removeDuplicates)` | `LivingEntity` | private |
| `getGuardianByUuid(CorruptionData data, boolean repairIfPossible)` | `LivingEntity` | private |
| `isRepairableOldGuardian(LivingEntity entity, CorruptionData data)` | `boolean` | private |
| `prepareGuardian(LivingEntity guardian, CorruptionData data)` | `void` | private |
| `applyGuardianStatsAndName(LivingEntity guardian, CorruptionData data)` | `void` | private |
| `saveGuardianCurrentHealth(LivingEntity guardian, CorruptionData data)` | `void` | private |
| `getDisplayHealth(LivingEntity guardian)` | `double` | private |
| `getDisplayMaxHealth(LivingEntity guardian)` | `double` | private |
| `notifyNearbyPlayers(Location core, int radius, String id)` | `void` | private |
| `isGuardianForCorruption(LivingEntity entity, CorruptionData data)` | `boolean` | private |
| `getLevelPath(CorruptionData data)` | `String` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
