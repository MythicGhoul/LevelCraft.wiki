# QuestEditorSession — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Quests/QuestEditorSession.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Quests/QuestEditorSession.java` · **Package:** `Quests` · **Lines:** 254.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `createNew()` | `QuestEditorSession` | public |
| `createNew(String questLine, int lineOrder)` | `QuestEditorSession` | public |
| `fromQuest(Quest quest)` | `QuestEditorSession` | public |
| `isCreating()` | `boolean` | public |
| `getOriginalId()` | `String` | public |
| `getId()` | `String` | public |
| `setId(String id)` | `void` | public |
| `getDisplayName()` | `String` | public |
| `setDisplayName(String displayName)` | `void` | public |
| `getType()` | `QuestType` | public |
| `setType(QuestType type)` | `void` | public |
| `getTarget()` | `String` | public |
| `setTarget(String target)` | `void` | public |
| `getAmount()` | `int` | public |
| `setAmount(int amount)` | `void` | public |
| `getQuestLine()` | `String` | public |
| `setQuestLine(String questLine)` | `void` | public |
| `getLineOrder()` | `int` | public |
| `setLineOrder(int lineOrder)` | `void` | public |
| `getPermissionTier()` | `QuestTier` | public |
| `setPermissionTier(QuestTier permissionTier)` | `void` | public |
| `isRepeatable()` | `boolean` | public |
| `setRepeatable(boolean repeatable)` | `void` | public |
| `isEconomyEnabled()` | `boolean` | public |
| `setEconomyEnabled(boolean economyEnabled)` | `void` | public |
| `getEconomyAmount()` | `int` | public |
| `setEconomyAmount(int economyAmount)` | `void` | public |
| `isSkillXpEnabled()` | `boolean` | public |
| `setSkillXpEnabled(boolean skillXpEnabled)` | `void` | public |
| `getSkillXp()` | `Map<String, Integer>` | public |
| `isItemsEnabled()` | `boolean` | public |
| `setItemsEnabled(boolean itemsEnabled)` | `void` | public |
| `getRewardItems()` | `List<String>` | public |
| `isCommandsEnabled()` | `boolean` | public |
| `setCommandsEnabled(boolean commandsEnabled)` | `void` | public |
| `getRewardCommands()` | `List<String>` | public |
| `getPendingSkill()` | `String` | public |
| `setPendingSkill(String pendingSkill)` | `void` | public |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
