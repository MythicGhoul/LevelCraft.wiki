# EncounterTemplate — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/EncounterSystems/EncounterTemplate.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/EncounterSystems/EncounterTemplate.java` · **Package:** `EncounterSystems` · **Lines:** 239.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `MobEntry(EntityType type, int min, int max)` | `record` | public |
| `getId()` | `String` | public |
| `isEnabled()` | `boolean` | public |
| `getWeight()` | `int` | public |
| `getDisplayName()` | `String` | public |
| `isSunlightImmune()` | `boolean` | public |
| `markAsCorrupted()` | `boolean` | public |
| `isSurfaceOnly()` | `boolean` | public |
| `isEligible(Location location)` | `boolean` | public |
| `getMobEntries()` | `List<MobEntry>` | public |
| `leaderEnabled()` | `boolean` | public |
| `leaderChance()` | `double` | public |
| `leaderType()` | `EntityType` | public |
| `leaderName()` | `String` | public |
| `leaderHealthMultiplier()` | `double` | public |
| `leaderDamageMultiplier()` | `double` | public |
| `leaderArmorBonus()` | `double` | public |
| `leaderAbility()` | `String` | public |
| `leaderAbilityIntervalSeconds()` | `int` | public |
| `leaderGlowing()` | `boolean` | public |
| `rewardCombatXp()` | `int` | public |
| `rewardMoney()` | `double` | public |
| `rewardCommands()` | `List<String>` | public |
| `bossEnabled()` | `boolean` | public |
| `bossChance()` | `double` | public |
| `bossId()` | `String` | public |
| `getSpawnRadius()` | `double` | public |
| `clamp(double value, double min, double max)` | `double` | private |
| `colour(String text)` | `String` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `Corruption.CorruptionHiveManager` |
| `Corruption.CorruptionHiveStage` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
