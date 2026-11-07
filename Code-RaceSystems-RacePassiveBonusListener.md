# RacePassiveBonusListener — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/RaceSystems/RacePassiveBonusListener.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/RaceSystems/RacePassiveBonusListener.java` · **Package:** `RaceSystems` · **Lines:** 418.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onJoin` | `PlayerJoinEvent` |
| `onRespawn` | `PlayerRespawnEvent` |
| `onChangedWorld` | `PlayerChangedWorldEvent` |
| `onMove` | `PlayerMoveEvent` |
| `onDealDamage` | `EntityDamageByEntityEvent` |
| `onEntityDamageTaken` | `EntityDamageByEntityEvent` |
| `onGenericDamage` | `EntityDamageEvent` |
| `onHeal` | `EntityRegainHealthEvent` |
| `onHunger` | `FoodLevelChangeEvent` |
| `onOreDrops` | `BlockDropItemEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `STONEBLOOD_COOLDOWN` | `long` | `90_000L` |
| `BLESSED_GRACE_COOLDOWN` | `long` | `120_000L` |

## Persistent data keys

| PDC key |
| --- |
| `corrupted_mob` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onJoin(PlayerJoinEvent event)` | `void` | public |
| `onRespawn(PlayerRespawnEvent event)` | `void` | public |
| `onChangedWorld(PlayerChangedWorldEvent event)` | `void` | public |
| `onMove(PlayerMoveEvent event)` | `void` | public |
| `onDealDamage(EntityDamageByEntityEvent event)` | `void` | public |
| `onEntityDamageTaken(EntityDamageByEntityEvent event)` | `void` | public |
| `onGenericDamage(EntityDamageEvent event)` | `void` | public |
| `onHeal(EntityRegainHealthEvent event)` | `void` | public |
| `onHunger(FoodLevelChangeEvent event)` | `void` | public |
| `onOreDrops(BlockDropItemEvent event)` | `void` | public |
| `refreshRaceAttributes(Player player)` | `void` | private |
| `tickBeastkinRegeneration()` | `void` | private |
| `tryStoneblood(Player player, EntityDamageEvent event)` | `void` | private |
| `tryBlessedGrace(Player player, EntityDamageEvent event)` | `void` | private |
| `isOnCooldown(Map<UUID, Long> map, UUID uuid, long cooldown)` | `boolean` | private |
| `getAttackingPlayer(Entity damager)` | `Player` | private |
| `getLivingSource(Entity damager)` | `LivingEntity` | private |
| `isCorrupted(LivingEntity entity)` | `boolean` | private |
| `isForestBiome(Player player)` | `boolean` | private |
| `isFireDamage(EntityDamageEvent.DamageCause cause)` | `boolean` | private |
| `isArcaneDamage(EntityDamageEvent.DamageCause cause)` | `boolean` | private |
| `isUndead(EntityType type)` | `boolean` | private |
| `isOre(Material material)` | `boolean` | private |
| `getMaxHealth(Player player)` | `double` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
