# WolfLevelManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Pets/WolfLevelManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Pets/WolfLevelManager.java` · **Package:** `Pets` · **Lines:** 506.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `MAX_LEVEL` | `int` | `600` |
| `OWNER_XP_SHARE` | `double` | `0.40` |
| `XP_RADIUS_XZ` | `double` | `48.0` |
| `XP_RADIUS_Y` | `double` | `24.0` |
| `BASE_HEALTH` | `double` | `50.0` |
| `HEALTH_PER_LEVEL` | `double` | `3.5` |
| `BASE_DAMAGE` | `double` | `10.0` |
| `DAMAGE_PER_LEVEL` | `double` | `0.55` |
| `SHOW_LEVEL_NAME` | `boolean` | `true` |
| `WOLF_REGEN_ENABLED` | `boolean` | `true` |
| `SHOW_HEALTH_IN_NAME` | `boolean` | `true` |
| `BASE_REGEN` | `double` | `2.0` |
| `REGEN_PER_LEVEL` | `double` | `0.04` |
| `REGEN_MAX_HEALTH_PERCENT` | `double` | `0.02` |

## Persistent data keys

| PDC key |
| --- |
| `wolf_managed` |
| `wolf_level` |
| `wolf_xp` |
| `wolf_owner` |
| `wolf_original_name` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `getPlugin()` | `JavaPlugin` | public |
| `refreshName(Wolf wolf)` | `void` | public |
| `getMaxLevel()` | `int` | public |
| `initializeWolf(Wolf wolf, Player owner)` | `void` | public |
| `isManaged(Wolf wolf)` | `boolean` | public |
| `isOwnedBy(Wolf wolf, UUID playerUuid)` | `boolean` | public |
| `getOwnerUuid(Wolf wolf)` | `UUID` | public |
| `renameWolf(Wolf wolf, String newName)` | `void` | public |
| `regenerateWolf(Wolf wolf)` | `void` | public |
| `getRegenForLevel(int level)` | `double` | public |
| `getLevel(Wolf wolf)` | `int` | public |
| `getXP(Wolf wolf)` | `double` | public |
| `getRequiredXP(int level)` | `double` | public |
| `getMaxHealthForLevel(int level)` | `double` | public |
| `getDamageForLevel(int level)` | `double` | public |
| `getScaledDamage(Wolf wolf)` | `double` | public |
| `giveNearbyOwnedWolvesXP(Player owner, double ownerXp, String source)` | `void` | public |
| `giveXP(Wolf wolf, Player owner, double amount, String source)` | `void` | public |
| `applyStats(Wolf wolf, boolean heal)` | `void` | public |
| `showStats(Player player, Wolf wolf)` | `void` | public |
| `getEntityMaxHealth(LivingEntity entity)` | `double` | public |
| `updateName(Wolf wolf)` | `void` | private |
| `getStoredWolfName(Wolf wolf)` | `String` | private |
| `stripLevelPrefix(String name)` | `String` | private |
| `hasFormatting(String name)` | `boolean` | private |
| `setAttributeBase(Wolf wolf, Attribute attribute, double value)` | `void` | private |
| `getCurrentMaxHealth(Wolf wolf)` | `double` | private |
| `setHealthSafely(Wolf wolf, double health)` | `void` | private |
| `resolveAttribute(String currentName, String legacyName)` | `Attribute` | private |
| `format(double value)` | `String` | private |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
