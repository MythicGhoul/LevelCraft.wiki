# MobHealth — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Utils/MobHealth.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Utils/MobHealth.java` · **Package:** `Utils` · **Lines:** 413.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onEntitySpawn` | `CreatureSpawnEvent` |
| `onEntityDamage` | `EntityDamageEvent` |
| `onEntityHeal` | `EntityRegainHealthEvent` |
| `onEntityDeath` | `EntityDeathEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `NAME_VIEW_DISTANCE` | `double` | `20.0` |

## Persistent data keys

| PDC key |
| --- |
| `levelcraft_boss` |
| `mob_level` |
| `levelcraft_scaled_mob` |
| `corruption_guardian` |
| `corrupted_mob` |
| `corruption_prefix` |
| `ambient_rpg_name` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `startNameVisibilityTask()` | `void` | private |
| `isCorruptionGuardian(LivingEntity entity)` | `boolean` | private |
| `isManagedVillagerNpc(LivingEntity entity)` | `boolean` | private |
| `getHealthColor(double health, double maxHealth)` | `ChatColor` | public |
| `updateEntityName(LivingEntity entity)` | `void` | public |
| `getDisplayHealth(LivingEntity entity)` | `double` | private |
| `getDisplayMaxHealth(LivingEntity entity)` | `double` | private |
| `getPrettyMobName(LivingEntity entity)` | `String` | private |
| `onEntitySpawn(CreatureSpawnEvent event)` | `void` | public |
| `scaleAndName(LivingEntity entity)` | `void` | private |
| `onEntityDamage(EntityDamageEvent event)` | `void` | public |
| `onEntityHeal(EntityRegainHealthEvent event)` | `void` | public |
| `onEntityDeath(EntityDeathEvent event)` | `void` | public |
| `getLevelColor(int level)` | `ChatColor` | public |
| `isLevelledHostileMob(Entity entity)` | `boolean` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `NPCSystems.VillagerShopManager` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
