# QuestManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Quests/QuestManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Quests/QuestManager.java` · **Package:** `Quests` · **Lines:** 1351.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `LISTENER_DUPLICATE_WINDOW_MS` | `long` | `175L` |

## Configuration paths read directly

| Path |
| --- |
| `Quests` |
| `Quest-Lines` |
| `Players.` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `loadQuests()` | `void` | public |
| `readQuestType(FileConfiguration config, String path, String questId)` | `QuestType` | private |
| `inferQuestTypeFromTarget(String target)` | `QuestType` | private |
| `loadConfiguredQuestLines(FileConfiguration config)` | `void` | private |
| `buildAutomaticQuestLines()` | `void` | private |
| `getQuest(String id)` | `Quest` | public |
| `getQuests()` | `Map<String, Quest>` | public |
| `getQuestLines()` | `Map<String, QuestLine>` | public |
| `getQuestLine(String id)` | `QuestLine` | public |
| `getQuestsForLine(String lineId)` | `List<Quest>` | public |
| `hasQuestAccess(Player player, Quest quest)` | `boolean` | public |
| `getRequiredTier(Quest quest)` | `QuestTier` | public |
| `getPlayerTier(Player player)` | `QuestTier` | public |
| `isQuestActive(Player player, String questId)` | `boolean` | public |
| `isQuestReadyToClaim(Player player, String questId)` | `boolean` | public |
| `getQuestProgress(Player player, String questId)` | `int` | public |
| `hasCompletedQuest(Player player, String questId)` | `boolean` | public |
| `getCompletedTimes(Player player, String questId)` | `int` | public |
| `meetsQuestRequirements(Player player, Quest quest)` | `boolean` | public |
| `acceptQuest(Player player, String questId)` | `void` | public |
| `startPassiveObjectiveTracker()` | `void` | private |
| `syncPassiveObjectives(Player player)` | `void` | private |
| `syncStatisticQuest(Player player, Quest quest, String path, int statisticValue, FileConfiguration data)` | `boolean` | private |
| `getStatisticValue(Player player, String rawTarget, FileConfiguration data)` | `int` | private |
| `syncVoteQuest(Player player, Quest quest, String path, int lifetimeVotes, FileConfiguration data)` | `boolean` | private |
| `syncPaymentQuest(Player player, Quest quest, String path, double balance, FileConfiguration data)` | `PaymentSyncResult` | private |
| `getLifetimeVotes(Player player)` | `int` | private |
| `announceQuestComplete(Player player, Quest quest)` | `void` | private |
| `PaymentSyncResult(boolean changed, double withdrawnAmount)` | `record` | private |
| `progressQuest(Player player, QuestType type, String target, int amount)` | `void` | public |
| `progressSkillGeneratedBlock(Player player, QuestType type, Material material, int amount)` | `void` | public |
| `progressQuestAny(Player player, QuestType type, int amount, String... targets)` | `void` | public |
| `progressQuestFromListener(Player player, QuestType type, String target, int amount)` | `void` | public |
| `progressQuestFromListenerAny(Player player, QuestType type, int amount, String... targets)` | `void` | public |
| `progressQuestInternal(Player player, QuestType type, int amount, boolean fromQuestListener, String... targets)` | `void` | private |
| `hasRecentProgressMark(Player player, QuestType type, Set<String> targets)` | `boolean` | private |
| `markRecentProgress(Player player, QuestType type, Set<String> targets)` | `void` | private |
| `progressMarkKey(Player player, QuestType type, String target)` | `String` | private |
| `progressBossKill(Player player, String bossId)` | `void` | public |
| `progressPlayerKill(Player killer, Player victim)` | `void` | public |
| `progressSpellCast(Player player, String spellId)` | `void` | public |
| `progressCorruptionCore(Player player, String coreId, int coreLevel)` | `void` | public |
| `normalizeTargets(String... targets)` | `Set<String>` | private |
| `matchesQuestTarget(Quest quest, Set<String> targets)` | `boolean` | private |
| `normalizeQuestTarget(String input)` | `String` | private |
| `checkQuestMilestone(Player player, Quest quest, String path, int oldProgress, int newProgress)` | `void` | private |
| `sendQuestProgressMessage(Player player, Quest quest, int progress, int required, int percent)` | `void` | private |
| `createProgressBar(int current, int max)` | `String` | public |
| `claimQuest(Player player, String questId)` | `void` | public |
| `getTypeMaterial(QuestType type)` | `Material` | private |
| `colourList(List<String> list)` | `List<String>` | private |
| `lowerList(List<String> list)` | `List<String>` | private |
| `formatMaterial(Material material)` | `String` | private |
| `formatId(String input)` | `String` | private |
| `colour(String msg)` | `String` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ExpSystem.SkillType` |
| `ExpSystem.SkillXPManager` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
