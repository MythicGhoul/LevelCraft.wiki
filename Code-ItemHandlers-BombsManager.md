# BombsManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/ItemHandlers/BombsManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/ItemHandlers/BombsManager.java` · **Package:** `ItemHandlers` · **Lines:** 798.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onPlayerDropBomb` | `PlayerDropItemEvent` |

## Persistent data keys

| PDC key |
| --- |
| `bomb_tier` |
| `ember_bomb` |
| `blazefury_bomb` |
| `inferno_bomb` |
| `aetherburst_bomb` |
| `cataclysm_bomb` |
| `ragnarok_bomb` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `getTier()` | `int` | public |
| `getDisplayName()` | `String` | public |
| `getModelName()` | `String` | public |
| `getExplosionPower()` | `float` | public |
| `getMobDamage()` | `double` | public |
| `getPlayerDamage()` | `double` | public |
| `getDamageRadius()` | `double` | public |
| `getKnockbackStrength()` | `double` | public |
| `causesFire()` | `boolean` | public |
| `getRarityLine()` | `String` | public |
| `fromTier(int tier)` | `BombTier` | public |
| `createBomb(BombTier tier)` | `ItemStack` | public |
| `formatDamage(double damage)` | `String` | private |
| `getBombTier(ItemStack item)` | `BombTier` | public |
| `isBomb(ItemStack item)` | `boolean` | public |
| `registerRecipes()` | `void` | private |
| `registerEmberRecipe()` | `void` | private |
| `registerBlazefuryRecipe()` | `void` | private |
| `registerInfernoRecipe()` | `void` | private |
| `registerAetherburstRecipe()` | `void` | private |
| `registerCataclysmRecipe()` | `void` | private |
| `registerRagnarokRecipe()` | `void` | private |
| `onPlayerDropBomb(PlayerDropItemEvent event)` | `void` | public |
| `run()` | `void` | public |
| `spawnFuseEffects()` | `void` | private |
| `explode()` | `void` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
