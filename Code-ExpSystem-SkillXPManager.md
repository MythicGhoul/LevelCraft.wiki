# SkillXPManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/ExpSystem/SkillXPManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/ExpSystem/SkillXPManager.java` · **Package:** `ExpSystem` · **Lines:** 438.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `SPAWN_XP_BLOCK_RADIUS` | `double` | `125.0` |
| `SPAWN_XP_BLOCK_RADIUS_SQUARED` | `double` | `SPAWN_XP_BLOCK_RADIUS * SPAWN_XP_BLOCK_RADIUS` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `initializeSkill(Player player, SkillType skillType)` | `void` | public |
| `getLevel(Player player, SkillType skillType)` | `int` | public |
| `setLevel(Player player, SkillType skillType, int level)` | `void` | public |
| `getXP(Player player, SkillType skillType)` | `int` | public |
| `setXP(Player player, SkillType skillType, int xp)` | `void` | public |
| `getRequiredXP(Player player, SkillType skillType)` | `int` | public |
| `isPartyXpGranting()` | `boolean` | public |
| `addXP(Player player, SkillType skillType, int amount)` | `void` | public |
| `addXP(Player player, SkillType skillType, int amount, boolean partySharedXP)` | `void` | public |
| `isSpawnProtectedSkill(SkillType skillType)` | `boolean` | private |
| `isInsideSpawnXPRadius(Player player)` | `boolean` | private |
| `sharePartyXP(Player player, SkillType skillType, int amount)` | `void` | private |
| `sendDiscordLevelEmbeds(Player player, SkillType skillType, int oldLevel, int newLevel, int oldTotalLevel, int newTotalLevel)` | `void` | private |
| `getExpToNextLevel(int level)` | `int` | public |
| `sendLevelUpMessage(Player player, SkillType skillType, int level)` | `void` | private |
| `getProgress(Player player, SkillType skillType)` | `double` | public |
| `sendXPActionBar(Player player, SkillType skillType, int gainedXP)` | `void` | private |
| `buildProgressBar(int current, int required, int bars)` | `String` | private |
| `formatSkillName(SkillType skillType)` | `String` | private |
| `resetSkill(Player player, SkillType skillType)` | `void` | public |
| `calculateTotalLevel(int sumOfSkillLevels, int skillCount)` | `int` | public |
| `calculateTotalLevelProgress(int sumOfSkillLevels, int skillCount)` | `double` | public |
| `getTotalLevelProgress(Player player)` | `double` | public |
| `getTotalLevel(Player player)` | `int` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `PrestigeSystem.PrestigeManager` |
| `RaceSystems.RaceManager` |
| `Utils.StatsConfig` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
