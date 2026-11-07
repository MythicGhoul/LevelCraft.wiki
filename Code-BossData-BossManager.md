# BossManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/BossData/BossManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/BossData/BossManager.java` · **Package:** `BossData` · **Lines:** 685.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `BOSS_BAR_VIEW_RANGE` | `double` | `40.0D` |
| `BOSS_BAR_VIEW_RANGE_SQUARED` | `double` | `BOSS_BAR_VIEW_RANGE * BOSS_BAR_VIEW_RANGE` |

## Persistent data keys

| PDC key |
| --- |
| `levelcraft_boss` |
| `levelcraft_boss_id` |
| `levelcraft_boss_level` |
| `levelcraft_boss_base_name` |
| `mob_level` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `config()` | `FileConfiguration` | private |
| `getPlugin()` | `Main` | public |
| `registerAbilities()` | `void` | private |
| `registerAbility(BossAbility ability)` | `void` | public |
| `getAbilities()` | `Collection<BossAbility>` | public |
| `getAbility(String id)` | `BossAbility` | public |
| `reload()` | `void` | public |
| `getConfig()` | `FileConfiguration` | public |
| `getBossIds()` | `Set<String>` | public |
| `isAlwaysAggressive(LivingEntity boss)` | `boolean` | public |
| `getAggroRange(LivingEntity boss)` | `int` | public |
| `spawnBoss(String bossId, Location location)` | `LivingEntity` | public |
| `updateBossName(LivingEntity boss)` | `void` | public |
| `updateBossBar(LivingEntity boss)` | `void` | public |
| `removeBossBar(LivingEntity boss)` | `void` | public |
| `removeBossBar(UUID bossUuid)` | `void` | private |
| `startBossBarTask()` | `void` | private |
| `getHealthColor(double health, double maxHealth)` | `ChatColor` | private |
| `getDisplayHealth(LivingEntity boss)` | `double` | private |
| `getDisplayMaxHealth(LivingEntity boss)` | `double` | private |
| `applyEquipment(LivingEntity boss, String path)` | `void` | private |
| `setArmorPiece(LivingEntity boss, String path, ArmorSlot slot)` | `void` | private |
| `applyScaledStats(LivingEntity boss, int level)` | `void` | private |
| `isBoss(LivingEntity entity)` | `boolean` | public |
| `getBossId(LivingEntity entity)` | `String` | public |
| `getBossLevel(LivingEntity entity)` | `int` | public |
| `abilityEnabled(LivingEntity boss, String ability)` | `boolean` | public |
| `abilityChance(LivingEntity boss, String ability)` | `double` | public |
| `abilityInt(LivingEntity boss, String ability, String key, int def)` | `int` | public |
| `abilityDouble(LivingEntity boss, String ability, String key, double def)` | `double` | public |
| `abilityString(LivingEntity boss, String ability, String key, String def)` | `String` | public |
| `isOnCooldown(LivingEntity boss, String ability)` | `boolean` | public |
| `setCooldown(LivingEntity boss, String ability, int seconds)` | `void` | public |
| `colour(String text)` | `String` | private |
| `runLootTable(LivingEntity boss, Player killer)` | `void` | public |
| `hasDirectRewards(String bossId)` | `boolean` | private |
| `runDirectRewards(LivingEntity boss, Player killer, String bossId)` | `void` | private |
| `dropRewardItem(Location location, ItemStack base, int amount)` | `void` | private |
| `applyRewardPlaceholders(String command, String bossId, String bossName, int level, Player killer)` | `String` | private |
| `getCleanBossName(LivingEntity boss)` | `String` | public |
| `clamp(double value, double min, double max)` | `double` | private |
| `runLegacyLootTable(LivingEntity boss, Player killer, String bossId)` | `void` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `Utils.MobScaling` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
