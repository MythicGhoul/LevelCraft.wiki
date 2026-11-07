# AmbientMobListener — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/AmbientMobs/AmbientMobListener.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/AmbientMobs/AmbientMobListener.java` · **Package:** `AmbientMobs` · **Lines:** 256.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onSpawn` | `CreatureSpawnEvent` |
| `onAmbientMobCombust` | `EntityCombustEvent` |

## Configuration paths read directly

| Path |
| --- |
| `Goblins.Movement-Speed.Warrior` |
| `Goblins.Movement-Speed.Scout` |
| `Goblins.Movement-Speed.Normal` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onSpawn(CreatureSpawnEvent event)` | `void` | public |
| `spawnGoblinNear(Location origin)` | `void` | private |
| `rollGoblinRole()` | `String` | public |
| `makeGoblin(Zombie zombie, String role)` | `void` | public |
| `applyMovementSpeedMultiplier(LivingEntity entity, double multiplier)` | `void` | private |
| `onAmbientMobCombust(EntityCombustEvent event)` | `void` | public |
| `findSafeNearby(Location start)` | `Location` | private |
| `equip(LivingEntity entity, Material weapon, Material helmet, Material chest)` | `void` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
