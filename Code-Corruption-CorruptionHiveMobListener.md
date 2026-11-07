# CorruptionHiveMobListener — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Corruption/CorruptionHiveMobListener.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Corruption/CorruptionHiveMobListener.java` · **Package:** `Corruption` · **Lines:** 345.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onSpawn` | `CreatureSpawnEvent` |
| `onHiveMobDamage` | `EntityDamageByEntityEvent` |
| `onSunlightBurn` | `EntityCombustEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `CONFIG_PATH` | `String` | `"Corruption.Hive-Mind.Global-Mobs."` |

## Persistent data keys

| PDC key |
| --- |
| `corrupted_mob` |
| `corruption_global_hive` |
| `corruption_stormborn` |
| `corruption_storm_damage_mult` |
| `corruption_guardian` |
| `levelcraft_boss` |
| `corruption_prefix` |
| `corruption_mob_level` |
| `mob_level` |

## Configuration paths read directly

| Path |
| --- |
| `Corruption.Mobs.Prefixes` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onSpawn(CreatureSpawnEvent event)` | `void` | public |
| `applyHiveMutation(LivingEntity entity)` | `void` | private |
| `applyStormMutation(LivingEntity entity, CorruptionHiveStage stormStage)` | `boolean` | public |
| `applyMutation(LivingEntity entity, CorruptionHiveStage mutationStage, boolean stormborn)` | `boolean` | private |
| `applyHealthBoost(LivingEntity entity, double multiplier)` | `void` | private |
| `onHiveMobDamage(EntityDamageByEntityEvent event)` | `void` | public |
| `onSunlightBurn(EntityCombustEvent event)` | `void` | public |
| `getLivingAttacker(Entity damager)` | `LivingEntity` | private |
| `isEligibleMonster(LivingEntity entity)` | `boolean` | private |
| `isBlockedSpawnReason(String reason)` | `boolean` | private |
| `getRandomHivePrefix()` | `String` | private |
| `getStormbornKey()` | `NamespacedKey` | public |
| `isSunlightSensitive(EntityType type)` | `boolean` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `PrestigeSystem.PrestigeManager` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
