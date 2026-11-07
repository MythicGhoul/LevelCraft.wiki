# ItemDrops — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/EconomyHandlers/ItemDrops.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/EconomyHandlers/ItemDrops.java` · **Package:** `EconomyHandlers` · **Lines:** 173.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onEntityDeath` | `EntityDeathEvent` |

## Persistent data keys

| PDC key |
| --- |
| `mob_level` |

## Configuration paths read directly

| Path |
| --- |
| `Coin-Economy.Bosses.` |
| `Coin-Economy.Drops.` |
| `Coin-Economy.Animals.` |
| `Coin-Economy.Animals` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onEntityDeath(EntityDeathEvent e)` | `void` | public |
| `getMobLevel(LivingEntity entity)` | `int` | private |
| `applyMobLevelCoinBonus(int baseValue, int mobLevel)` | `int` | private |
| `getDropValue(String path)` | `int` | private |
| `formatKey(String raw)` | `String` | private |
| `tryMergeCoin(Entity entity, int newValue)` | `boolean` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
