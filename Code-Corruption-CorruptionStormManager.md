# CorruptionStormManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Corruption/CorruptionStormManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Corruption/CorruptionStormManager.java` · **Package:** `Corruption` · **Lines:** 849.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `CONFIG_PATH` | `String` | `"Corruption.Hive-Mind.Storms."` |
| `STAGE_PATH` | `String` | `"Corruption.Hive-Mind.Stages."` |

## Configuration paths read directly

| Path |
| --- |
| `Corruption.Natural-Outbreaks.World` |
| `Corruption.Enabled` |
| `Corruption.Hive-Mind.Enabled` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `start()` | `void` | public |
| `stop()` | `void` | public |
| `onHiveStageChanged(CorruptionHiveStage oldStage, CorruptionHiveStage newStage)` | `void` | public |
| `tryStartStorm()` | `void` | private |
| `startStorm(Player target, CorruptionHiveStage stage)` | `void` | private |
| `tickStorms()` | `void` | private |
| `updateStorm(ActiveStorm storm, long now)` | `void` | private |
| `enterStormVisuals(Player player, ActiveStorm storm)` | `void` | private |
| `ambientPulse(ActiveStorm storm, List<Player> playersInside)` | `void` | private |
| `applyPlayerEffects(Player player, CorruptionHiveStage stage)` | `void` | private |
| `spawnStormMobPulse(ActiveStorm storm, List<Player> playersInside)` | `void` | private |
| `findMobSpawn(Player anchor, ActiveStorm storm)` | `Location` | private |
| `countStormbornMobs(ActiveStorm storm)` | `int` | private |
| `getEligiblePlayers()` | `List<Player>` | private |
| `endStorm(ActiveStorm storm, boolean announce, boolean hiveWeakened)` | `void` | private |
| `removeStormbornMobs(ActiveStorm storm)` | `void` | private |
| `announceStormStart(ActiveStorm storm)` | `void` | private |
| `notifyDiscordStormStarted(ActiveStorm storm)` | `void` | private |
| `notifyDiscordStormEnded(ActiveStorm storm, boolean hiveWeakened)` | `void` | private |
| `getBossBarTitle(ActiveStorm storm)` | `String` | private |
| `isInsideStorm(Player player, ActiveStorm storm)` | `boolean` | private |
| `isInsideStorm(Location location, ActiveStorm storm)` | `boolean` | private |
| `distanceSquared2D(Location location, double x, double z)` | `double` | private |
| `randomPointNear(Location center, double minRadius, double maxRadius)` | `Location` | private |
| `isUnsafeGround(Material material)` | `boolean` | private |
| `randomStormMobType()` | `EntityType` | private |
| `isAllowedWorld(World world)` | `boolean` | private |
| `resetWeatherForPlayersOutsideStorms()` | `void` | private |
| `resetAllControlledWeather()` | `void` | private |
| `getMinimumStage()` | `CorruptionHiveStage` | private |
| `stagePath(CorruptionHiveStage stage)` | `String` | private |
| `getStageInt(CorruptionHiveStage stage, String key, int fallback)` | `int` | private |
| `getStageLong(CorruptionHiveStage stage, String key, long fallback)` | `long` | private |
| `getStageDouble(CorruptionHiveStage stage, String key, double fallback)` | `double` | private |
| `getStormExtraLevelBoost(CorruptionHiveStage stage)` | `int` | public |
| `getStormMobHealthMultiplier(CorruptionHiveStage stage)` | `double` | public |
| `getStormMobDamageMultiplier(CorruptionHiveStage stage)` | `double` | public |
| `getStormMobPrefix()` | `String` | public |
| `isEnabled()` | `boolean` | public |
| `clamp01(double value)` | `double` | private |
| `defaultStormChance(CorruptionHiveStage stage)` | `double` | private |
| `defaultRadius(CorruptionHiveStage stage)` | `int` | private |
| `defaultDurationSeconds(CorruptionHiveStage stage)` | `long` | private |
| `defaultMaxActive(CorruptionHiveStage stage)` | `int` | private |
| `defaultMinGapSeconds(CorruptionHiveStage stage)` | `long` | private |
| `defaultMobPulseSeconds(CorruptionHiveStage stage)` | `int` | private |
| `defaultMobsPerPulse(CorruptionHiveStage stage)` | `int` | private |
| `defaultMaxMobs(CorruptionHiveStage stage)` | `int` | private |
| `defaultStormExtraLevel(CorruptionHiveStage stage)` | `int` | private |
| `defaultStormHealthMultiplier(CorruptionHiveStage stage)` | `double` | private |
| `defaultStormDamageMultiplier(CorruptionHiveStage stage)` | `double` | private |
| `lightningChance(CorruptionHiveStage stage)` | `double` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
