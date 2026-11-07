# CorruptionMobListener — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Corruption/CorruptionMobListener.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Corruption/CorruptionMobListener.java` · **Package:** `Corruption` · **Lines:** 600.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onPlayerHitCorruptedMob` | `EntityDamageByEntityEvent` |
| `onCorruptedMobDamaged` | `EntityDamageEvent` |
| `onSunlightBurn` | `EntityCombustEvent` |
| `onSpawn` | `CreatureSpawnEvent` |
| `onMobDamage` | `EntityDamageByEntityEvent` |
| `onCorruptedAnimalHit` | `EntityDamageByEntityEvent` |

## Persistent data keys

| PDC key |
| --- |
| `corrupted_mob` |
| `corruption_guardian` |
| `corruption_id` |
| `corruption_prefix` |
| `corruption_mob_level` |

## Configuration paths read directly

| Path |
| --- |
| `Corruption.Mobs.Prevent-Sunlight-Burn` |
| `Corruption.Enabled` |
| `Corruption.Mobs.Remove-When-Far-Away` |
| `Corruption.Mobs.Corrupted-Animals.Enabled` |
| `Corruption.Mobs.Health-Multiplier` |
| `Corruption.Mobs.Max-Health-Cap` |
| `Corruption.Mobs.Damage-Multiplier` |
| `Corruption.Mobs.Level-Per-Core-Level` |
| `Corruption.Mobs.Base-Level` |
| `Corruption.Mobs.Random-Level-Bonus` |
| `Mob-Scaling.Max-Lvl` |
| `Corruption.Mobs.Prefixes` |
| `Corruption.Mobs.Rename-Mobs` |
| `Corruption.Mobs.Name-Format` |
| `Corruption.Performance.Corrupted-Animal-AI-Per-Tick` |
| `Corruption.Mobs.Corrupted-Animals.Chase-Speed` |
| `Corruption.Mobs.Corrupted-Animals.Attack-Cooldown-Ms` |
| `Corruption.Mobs.Corrupted-Animals.Damage` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onPlayerHitCorruptedMob(EntityDamageByEntityEvent event)` | `void` | public |
| `onCorruptedMobDamaged(EntityDamageEvent event)` | `void` | public |
| `onSunlightBurn(EntityCombustEvent event)` | `void` | public |
| `onSpawn(CreatureSpawnEvent event)` | `void` | public |
| `applyCorruption(LivingEntity entity)` | `void` | private |
| `applyHealthBoost(LivingEntity entity, CorruptionData data)` | `void` | private |
| `onMobDamage(EntityDamageByEntityEvent event)` | `void` | public |
| `getCorruptionData(LivingEntity entity)` | `CorruptionData` | private |
| `getLevelPath(CorruptionData data)` | `String` | private |
| `calculateCorruptedMobLevel(CorruptionData data)` | `int` | private |
| `getRandomPrefix()` | `String` | private |
| `queueNameUpdate(LivingEntity entity)` | `void` | private |
| `updateCorruptedName(LivingEntity entity)` | `void` | private |
| `getDisplayHealth(LivingEntity entity)` | `double` | private |
| `getDisplayMaxHealth(LivingEntity entity)` | `double` | private |
| `formatMobName(EntityType type)` | `String` | private |
| `isSunlightSensitive(EntityType type)` | `boolean` | private |
| `startCorruptedAnimalAI(Animals animal, CorruptionData data)` | `void` | private |
| `stopCorruptedAnimalAI(Animals animal)` | `void` | private |
| `ensureAnimalAITask()` | `void` | private |
| `runCorruptedAnimalAITick()` | `void` | private |
| `processCorruptedAnimal(UUID uuid)` | `void` | private |
| `findNearestPlayer(Location loc, double radius)` | `Player` | private |
| `chaseTarget(Animals animal, Player target)` | `void` | private |
| `onCorruptedAnimalHit(EntityDamageByEntityEvent event)` | `void` | public |
| `attackPlayer(Animals animal, Player target, CorruptionData data)` | `void` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `PrestigeSystem.PrestigeManager` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
