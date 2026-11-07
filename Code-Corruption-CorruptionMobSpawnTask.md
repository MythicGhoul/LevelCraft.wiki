# CorruptionMobSpawnTask — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Corruption/CorruptionMobSpawnTask.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Corruption/CorruptionMobSpawnTask.java` · **Package:** `Corruption` · **Lines:** 283.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Persistent data keys

| PDC key |
| --- |
| `corrupted_mob` |
| `corruption_id` |

## Configuration paths read directly

| Path |
| --- |
| `Corruption.Enabled` |
| `Corruption.Mobs.Hostile-Spawning.Enabled` |
| `Corruption.Mobs.Hostile-Spawning.Interval-Seconds` |
| `Corruption.Mobs.Hostile-Spawning.Spawn-Amount-Per-Run` |
| `Corruption.Mobs.Hostile-Spawning.Max-Mobs-Per-Corruption` |
| `Corruption.Mobs.Hostile-Spawning.Spawn-Particles` |
| `Corruption.Mobs.Hostile-Spawning.Spawn-Radius-From-Player` |
| `Corruption.Mobs.Hostile-Spawning.Min-Distance-From-Player` |
| `Corruption.Mobs.Hostile-Spawning.Spawn-Attempts` |
| `Corruption.Mobs.Hostile-Spawning.Types` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `start()` | `void` | public |
| `runSpawnCycle()` | `void` | private |
| `isValidTargetPlayer(Player player)` | `boolean` | private |
| `getMaxMobs(CorruptionData data)` | `int` | private |
| `spawnHostileNear(Player player, CorruptionData data)` | `boolean` | private |
| `findSpawnLocation(Player player, CorruptionData data)` | `Location` | private |
| `isSafeSpawnLocation(Location loc)` | `boolean` | private |
| `countCorruptedHostiles(CorruptionData data)` | `int` | private |
| `getRandomHostileType()` | `EntityType` | private |
| `getHostileTypes()` | `List<EntityType>` | private |
| `getLevelPath(CorruptionData data)` | `String` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
