# MobScaling — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Utils/MobScaling.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Utils/MobScaling.java` · **Package:** `Utils` · **Lines:** 509.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `REAL_BUKKIT_HEALTH_CAP` | `double` | `1024.0D` |
| `HARDCODED_HEALTH_CAP` | `double` | `25000.0D` |
| `HARDCODED_BOSS_LEVEL_CAP` | `int` | `25000` |
| `PLAYER_SCALING_RADIUS` | `double` | `128.0D` |
| `PLAYER_SCALING_RADIUS_SQUARED` | `double` | `PLAYER_SCALING_RADIUS * PLAYER_SCALING_RADIUS` |
| `MAX_TOTAL_LEVEL` | `int` | `SkillType.values().length * 50` |

## Persistent data keys

| PDC key |
| --- |
| `levelcraft_boss` |
| `levelcraft_boss_level` |
| `mob_level` |
| `corruption_guardian` |

## Configuration paths read directly

| Path |
| --- |
| `Mob-Scaling.Max-Lvl` |
| `Mob-Scaling.Spawn-Range.Min-Factor` |
| `Mob-Scaling.Spawn-Range.Max-Factor` |
| `Mob-Scaling.Progression.Enabled` |
| `Mob-Scaling.Progression.Challenge-Starts-At` |
| `Mob-Scaling.Base-Health.` |
| `Mob-Scaling.Base-Damage.` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `getMobLevel(Location loc)` | `int` | public |
| `getStoredOrDistanceLevel(LivingEntity entity)` | `int` | public |
| `applyScaling(LivingEntity entity)` | `void` | public |
| `applyScaling(LivingEntity entity, int level)` | `void` | public |
| `getProgressionMultiplier(String stat, int level, double earlyDefault, double lateDefault, double maxDefault)` | `double` | private |
| `getProgressionBonus(String stat, int level, double earlyDefault, double lateDefault, double maxDefault)` | `double` | private |
| `getChallengeStartLevel()` | `int` | private |
| `getNonNegativeSetting(String path, double fallback)` | `double` | private |
| `applyLevelCraftHealth(LivingEntity entity, double wantedHealth)` | `void` | private |
| `isLevelCraftBoss(LivingEntity entity)` | `boolean` | private |
| `getForcedBossLevel(LivingEntity entity)` | `int` | private |
| `isForcedBoss(LivingEntity entity)` | `boolean` | private |
| `getEliteHealthMultiplier(LivingEntity entity)` | `double` | private |
| `getEliteDamageMultiplier(LivingEntity entity)` | `double` | private |
| `getHealthCap(LivingEntity entity)` | `double` | private |
| `getDamageCap(LivingEntity entity)` | `double` | private |
| `getArmorCap(LivingEntity entity)` | `double` | private |
| `getToughnessCap(LivingEntity entity)` | `double` | private |
| `getKnockbackCap(LivingEntity entity)` | `double` | private |
| `getEliteArmorBonus(LivingEntity entity)` | `double` | private |
| `getEliteToughnessBonus(LivingEntity entity)` | `double` | private |
| `getBaseHealth(LivingEntity entity)` | `double` | private |
| `getBaseDamage(LivingEntity entity)` | `double` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ExpSystem.SkillXPManager` |
| `ExpSystem.SkillType` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
