# QuestEditorGUI — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Quests/QuestEditorGUI.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Quests/QuestEditorGUI.java` · **Package:** `Quests` · **Lines:** 2544.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onClick` | `InventoryClickEvent` |
| `onChatInput` | `AsyncPlayerChatEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `MAIN_TITLE` | `String` | `"Quest Editor"` |
| `LINE_LIST_TITLE` | `String` | `"Questline List"` |
| `LINE_EDIT_TITLE` | `String` | `"Edit Questline"` |
| `QUEST_LIST_TITLE` | `String` | `"Questline Quests"` |
| `QUEST_EDIT_TITLE` | `String` | `"Edit Quest"` |
| `TYPE_TITLE` | `String` | `"Quest Type"` |
| `TARGET_TITLE` | `String` | `"Quest Target"` |
| `TIER_TITLE` | `String` | `"Quest Tier"` |
| `SKILL_TITLE` | `String` | `"Skill XP Rewards"` |
| `ITEMS_TITLE` | `String` | `"Item Rewards"` |
| `COMMANDS_TITLE` | `String` | `"Command Rewards"` |
| `DELETE_QUEST_TITLE` | `String` | `"Delete Quest"` |
| `DELETE_LINE_TITLE` | `String` | `"Delete Questline"` |

## Persistent data keys

| PDC key |
| --- |
| `quest_editor_id` |
| `quest_editor_line_id` |
| `quest_editor_type` |
| `quest_editor_target` |
| `quest_editor_tier` |
| `quest_editor_skill` |
| `quest_editor_item_index` |
| `quest_editor_command_index` |

## Configuration paths read directly

| Path |
| --- |
| `Prefix` |
| `Quest-Lines.` |
| `Quest-Lines` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `PendingInput(InputType type, ReturnMenu returnMenu)` | `record` | private |
| `prefix()` | `String` | private |
| `colour(String text)` | `String` | private |
| `openMain(Player player)` | `void` | public |
| `openLineList(Player player)` | `void` | private |
| `openLineList(Player player, int requestedPage)` | `void` | private |
| `openLineEditor(Player player, QuestLineEditorSession session)` | `void` | private |
| `openQuestList(Player player, String lineId)` | `void` | private |
| `openQuestList(Player player, String lineId, int requestedPage)` | `void` | private |
| `openQuestEditor(Player player, QuestEditorSession session)` | `void` | private |
| `openTypeMenu(Player player)` | `void` | private |
| `openTargetMenu(Player player, int page)` | `void` | private |
| `openTierMenu(Player player)` | `void` | private |
| `openSkillMenu(Player player)` | `void` | private |
| `openItemsMenu(Player player)` | `void` | private |
| `openItemsMenu(Player player, int requestedPage)` | `void` | private |
| `openCommandsMenu(Player player)` | `void` | private |
| `openCommandsMenu(Player player, int requestedPage)` | `void` | private |
| `openQuestDeleteConfirm(Player player)` | `void` | private |
| `openLineDeleteConfirm(Player player)` | `void` | private |
| `onClick(InventoryClickEvent event)` | `void` | public |
| `handleMainClick(Player player, int slot)` | `void` | private |
| `handleLineListClick(Player player, ItemStack clicked, int slot, ClickType click)` | `void` | private |
| `handleLineEditClick(Player player, int slot)` | `void` | private |
| `handleQuestListClick(Player player, ItemStack clicked, int slot)` | `void` | private |
| `handleQuestEditClick(Player player, int slot, ClickType click)` | `void` | private |
| `handleTypeClick(Player player, ItemStack clicked, int slot)` | `void` | private |
| `handleTargetClick(Player player, ItemStack clicked, int slot)` | `void` | private |
| `handleTierClick(Player player, ItemStack clicked, int slot)` | `void` | private |
| `handleSkillClick(Player player, ItemStack clicked, int slot, ClickType click)` | `void` | private |
| `handleItemsClick(Player player, ItemStack clicked, int slot)` | `void` | private |
| `handleCommandsClick(Player player, ItemStack clicked, int slot)` | `void` | private |
| `handleQuestDeleteClick(Player player, int slot)` | `void` | private |
| `handleLineDeleteClick(Player player, int slot)` | `void` | private |
| `onChatInput(AsyncPlayerChatEvent event)` | `void` | public |
| `applyInput(Player player, PendingInput pending, String input)` | `void` | private |
| `applyLineId(Player player, String input)` | `void` | private |
| `applyLineDisplayName(Player player, String input)` | `void` | private |
| `applyLineDescription(Player player, String input)` | `void` | private |
| `applyLineIcon(Player player, String input)` | `void` | private |
| `applyLineSlot(Player player, String input)` | `void` | private |
| `applyQuestId(Player player, String input)` | `void` | private |
| `applyQuestDisplayName(Player player, String input)` | `void` | private |
| `applyQuestTarget(Player player, String input)` | `void` | private |
| `applyQuestAmount(Player player, String input)` | `void` | private |
| `applyQuestLineOrder(Player player, String input)` | `void` | private |
| `applyEconomyAmount(Player player, String input)` | `void` | private |
| `applySkillAmount(Player player, String input)` | `void` | private |
| `applyAddItem(Player player, String input)` | `void` | private |
| `applyAddCommand(Player player, String input)` | `void` | private |
| `saveQuestLine(Player player, QuestLineEditorSession session)` | `void` | private |
| `saveQuest(Player player, QuestEditorSession session)` | `void` | private |
| `askInput(Player player, InputType type, ReturnMenu returnMenu, String message)` | `void` | private |
| `reopenFromPending(Player player, ReturnMenu returnMenu)` | `void` | private |
| `getQuestSession(Player player)` | `QuestEditorSession` | private |
| `getLineSession(Player player)` | `QuestLineEditorSession` | private |
| `isEditorTitle(String title)` | `boolean` | private |
| `buildEditorLinePages()` | `List<List<QuestLine>>` | private |
| `getEditorTierOrder(QuestTier tier)` | `int` | private |
| `getEditorLineOrderWithinTier(QuestLine line)` | `int` | private |
| `lineItem(QuestLine line)` | `ItemStack` | private |
| `questItem(Quest quest)` | `ItemStack` | private |
| `tierItem(QuestTier tier, String name, String... extraLore)` | `ItemStack` | private |
| `getTierMaterial(QuestTier tier)` | `Material` | private |
| `getTypeMaterial(QuestType type)` | `Material` | private |
| `getTargetOptions(QuestType type)` | `List<TargetOption>` | private |
| `addAnyTarget(List<TargetOption> options, QuestType type)` | `void` | private |
| `addMobTargets(List<TargetOption> options)` | `void` | private |
| `addPlayerKillTargets(List<TargetOption> options)` | `void` | private |
| `addBossTargets(List<TargetOption> options)` | `void` | private |
| `addMiningTargets(List<TargetOption> options)` | `void` | private |
| `addLogTargets(List<TargetOption> options)` | `void` | private |
| `addAllItemTargets(List<TargetOption> options)` | `void` | private |
| `addLevelCraftItemTargets(List<TargetOption> options)` | `void` | private |
| `addMaterialTargets(List<TargetOption> options, List<Material> materials)` | `void` | private |
| `addSpellTargets(List<TargetOption> options)` | `void` | private |
| `addCorruptionCoreTargets(List<TargetOption> options)` | `void` | private |
| `addStatisticTargets(List<TargetOption> options)` | `void` | private |
| `addWorldTargets(List<TargetOption> options)` | `void` | private |
| `commonDigTargets()` | `List<Material>` | private |
| `commonCropTargets()` | `List<Material>` | private |
| `commonSmithTargets()` | `List<Material>` | private |
| `addIfMaterialExists(List<Material> materials, String materialName)` | `void` | private |
| `targetIcon(Material material)` | `Material` | private |
| `materialOrFallback(String materialName, Material fallback)` | `Material` | private |
| `defaultTargetForType(QuestType type)` | `String` | private |
| `TargetOption(String target, Material icon, String displayName, List<String> lore)` | `record` | private |
| `countQuestsInLine(String lineId)` | `int` | private |
| `getNextLineOrder(String lineId)` | `int` | private |
| `addQuestToQuestLine(FileConfiguration config, String lineId, String questId)` | `void` | private |
| `removeQuestFromAllQuestLines(FileConfiguration config, String questId)` | `void` | private |
| `lowerList(List<String> list)` | `List<String>` | private |
| `yesNo(boolean value)` | `String` | private |
| `format(String text)` | `String` | private |
| `strip(String text)` | `String` | private |
| `sanitizeId(String input)` | `String` | private |
| `parseInteger(String input)` | `Integer` | private |
| `parsePositiveInt(String input)` | `Integer` | private |
| `parseNonNegativeInt(String input)` | `Integer` | private |
| `isValidItemReward(String input)` | `boolean` | private |
| `getString(ItemStack item, NamespacedKey key)` | `String` | private |
| `getInteger(ItemStack item, NamespacedKey key)` | `Integer` | private |
| `item(Material material, String name, String... lore)` | `ItemStack` | private |
| `fill(Inventory inv)` | `void` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ExpSystem.SkillType` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
