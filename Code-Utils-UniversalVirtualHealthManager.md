# UniversalVirtualHealthManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Utils/UniversalVirtualHealthManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Utils/UniversalVirtualHealthManager.java` · **Package:** `Utils` · **Lines:** 369.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onCreatureSpawn` | `CreatureSpawnEvent` |
| `onVirtualHealthDamage` | `EntityDamageEvent` |
| `onVirtualHealthRegain` | `EntityRegainHealthEvent` |
| `onVirtualHealthDeath` | `EntityDeathEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `REAL_HEALTH_CAP` | `double` | `1024.0D` |
| `MIN_HEALTH` | `double` | `1.0D` |

## Persistent data keys

| PDC key |
| --- |
| `virtual_health` |
| `virtual_max_health` |
| `virtual_health_enabled` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `setMaxHealth(LivingEntity entity, double wantedHealth)` | `void` | public |
| `setMaxHealth(LivingEntity entity, double wantedHealth, boolean healToFull)` | `void` | public |
| `setMaxHealth(LivingEntity entity, double wantedMaxHealth, double wantedCurrentHealth)` | `void` | public |
| `setCurrentHealth(LivingEntity entity, double wantedCurrentHealth)` | `void` | public |
| `hasVirtualHealth(LivingEntity entity)` | `boolean` | public |
| `getCurrentHealth(LivingEntity entity)` | `double` | public |
| `getMaxHealth(LivingEntity entity)` | `double` | public |
| `getHealthPercent(LivingEntity entity)` | `double` | public |
| `clearVirtualHealth(LivingEntity entity)` | `void` | public |
| `onCreatureSpawn(CreatureSpawnEvent event)` | `void` | public |
| `onVirtualHealthDamage(EntityDamageEvent event)` | `void` | public |
| `onVirtualHealthRegain(EntityRegainHealthEvent event)` | `void` | public |
| `onVirtualHealthDeath(EntityDeathEvent event)` | `void` | public |
| `stabiliseVirtualEntity(LivingEntity entity)` | `void` | private |
| `startSafetyTask()` | `void` | private |
| `setRealHealthSafely(LivingEntity entity, double health)` | `void` | private |
| `sanitiseHealth(double value)` | `double` | private |
| `clamp(double value, double min, double max)` | `double` | private |
| `getMaxHealthAttribute()` | `Attribute` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
