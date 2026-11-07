# PrestigeManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/PrestigeSystem/PrestigeManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/PrestigeSystem/PrestigeManager.java` · **Package:** `PrestigeSystem` · **Lines:** 642.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Configuration paths read directly

| Path |
| --- |
| `Prestige.Max-Level` |
| `Prestige.Ascension.Points-Per-Level` |
| `Prestige.Ascension.Bonus-Points-At-Max` |
| `Prestige.Ascension.Rewards.` |
| `Prestige.Ascension.Titles.` |
| `Prestige.Perks.` |
| `Prestige.Perks.POWER.Damage-Percent-Per-Level` |
| `Prestige.Perks.SURVIVAL.Health-Per-Level` |
| `Prestige.Perks.SURVIVAL.Corruption-Resistance-Per-Level` |
| `Prestige.Perks.ARCANE.Mana-Per-Level` |
| `Prestige.Perks.ARCANE.Mana-Regen-Per-Level` |
| `Prestige.Perks.FORTUNE.Coin-Bonus-Per-Level` |
| `Prestige.Perks.FORTUNE.Guild-Loot-Chance-Per-Level` |
| `Prestige.Perks.SOUL.Souls-Per-Level` |
| `Prestige.Requirement.Highest-Skills-Count` |
| `Prestige.Requirement.Required-Score` |
| `Prestige.Requirement.Required-Score-Increase-Per-Prestige` |
| `Prestige.Requirement.Excluded-Skills` |
| `Corruption.Enabled` |
| `World-Shrines.Enabled` |
| `Prestige.Ascension.Require-Race-And-Path` |
| `Prestige.Reset.Mode` |
| `Souls.Starting` |
| `Souls.Per-Prestige` |
| `Souls.Maximum` |
| `Prestige.XP-Boost-Per-Level` |
| `Prestige.Perks.MASTERY.XP-Bonus-Per-Level` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `init(Main main)` | `void` | public |
| `getPrestige(Player p)` | `int` | public |
| `getMaxPrestige()` | `int` | public |
| `addPrestige(Player p)` | `void` | public |
| `performAscension(Player p)` | `boolean` | public |
| `runAscensionCommands(Player p, int prestige)` | `void` | private |
| `getAscensionTitle(Player p)` | `String` | public |
| `getAscensionTitle(int prestige)` | `String` | public |
| `getAscensionPoints(Player p)` | `int` | public |
| `rawAscensionPoints(Player p)` | `int` | private |
| `getTotalAscensionPointsEarned(Player p)` | `int` | public |
| `ensureAscensionPointMigration(Player p)` | `void` | private |
| `syncAscensionPointEntitlement(Player p)` | `void` | public |
| `getPerkLevel(Player p, PrestigePerk perk)` | `int` | public |
| `getPerkMaxLevel(PrestigePerk perk)` | `int` | public |
| `spendAscensionPoint(Player p, PrestigePerk perk)` | `boolean` | public |
| `respecAscensionTree(Player p)` | `void` | public |
| `resetAscensionTree(Player p)` | `void` | public |
| `getPowerDamageBonusPercent(Player p)` | `double` | public |
| `getSurvivalHealthBonus(Player p)` | `double` | public |
| `getCorruptionDamageMultiplier(Player p)` | `double` | public |
| `getArcaneManaBonus(Player p)` | `int` | public |
| `getArcaneManaRegenBonus(Player p)` | `int` | public |
| `getFortuneCoinMultiplier(Player p)` | `double` | public |
| `getFortuneGuildLootMultiplier(Player p)` | `double` | public |
| `getSoulPerkCapacity(Player p)` | `int` | public |
| `getHighestSkillsCount()` | `int` | public |
| `getRequiredPrestigeScore(Player p)` | `int` | public |
| `getPrestigeScore(Player p)` | `int` | public |
| `getCountedPrestigeSkills(Player p)` | `List<SkillType>` | public |
| `isSkillExcluded(SkillType skill)` | `boolean` | public |
| `getExcludedSkillNames()` | `Set<String>` | private |
| `getCountedPrestigeSkillNames(Player p)` | `List<String>` | public |
| `formatSkillName(SkillType skill)` | `String` | private |
| `canPrestige(Player p)` | `boolean` | public |
| `getUnmetRequirements(Player p)` | `List<String>` | public |
| `getRequiredRank(Player p)` | `QuestTier` | public |
| `meetsRankRequirement(Player p)` | `boolean` | public |
| `getRequiredQuestCount(Player p)` | `int` | public |
| `getRequiredBossDefeats(Player p)` | `int` | public |
| `getRequiredCorruptionCores(Player p)` | `int` | public |
| `getRequiredShrines(Player p)` | `int` | public |
| `getRequiredMoney(Player p)` | `double` | public |
| `hasRequiredMoney(Player p)` | `boolean` | public |
| `getBalance(Player p)` | `double` | public |
| `getCompletedQuestCount(Player p)` | `int` | public |
| `getBossDefeats(Player p)` | `int` | public |
| `recordBossDefeat(Player p)` | `void` | public |
| `getCorruptionCoresCleansed(Player p)` | `int` | public |
| `recordCorruptionCoreCleansed(Player p)` | `void` | public |
| `getShrinesDiscovered(Player p)` | `int` | public |
| `recordShrineDiscovered(Player p, String shrineId)` | `void` | public |
| `incrementProgress(Player p, String key)` | `void` | private |
| `isRaceAndPathRequired()` | `boolean` | private |
| `requirementPath(int level)` | `String` | private |
| `defaultRank(int level)` | `String` | private |
| `defaultBosses(int level)` | `int` | private |
| `defaultCores(int level)` | `int` | private |
| `defaultMoney(int level)` | `double` | private |
| `formatMoney(double value)` | `String` | private |
| `resetSkills(Player target)` | `void` | public |
| `getMaxSouls(Player p)` | `int` | public |
| `addSouls(Player p, int amount)` | `void` | public |
| `getXPBoostMultiplier(Player p)` | `double` | public |
| `getXPBoostPercent(Player p)` | `int` | public |
| `base(Player p)` | `String` | private |
| `progressBase(Player p)` | `String` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ExpSystem.SkillType` |
| `ExpSystem.SkillXPManager` |
| `Quests.QuestData` |
| `Quests.QuestTier` |
| `RaceSystems.RaceManager` |
| `RankManagement.RankManager` |
| `SoulSystem.SoulsManager` |
| `Utils.Lang` |
| `Utils.StatsConfig` |
| `api.LevelCraftPrestigeEvent` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
