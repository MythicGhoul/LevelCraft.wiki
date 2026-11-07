# BossEditorGUI — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/BossData/BossEditorGUI.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/BossData/BossEditorGUI.java` · **Package:** `BossData` · **Lines:** 2207.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onInventoryClick` | `InventoryClickEvent` |
| `onChat` | `AsyncPlayerChatEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `MAIN_TITLE` | `String` | `ChatColor.DARK_RED + "Boss Admin"` |
| `LIST_TITLE` | `String` | `ChatColor.DARK_RED + "Boss List"` |
| `EDIT_TITLE` | `String` | `ChatColor.DARK_RED + "Boss Editor"` |
| `NATURAL_TITLE` | `String` | `ChatColor.DARK_RED + "Natural Spawn"` |
| `ABILITY_TITLE` | `String` | `ChatColor.DARK_RED + "Boss Abilities"` |
| `ABILITY_SETTINGS_TITLE` | `String` | `ChatColor.DARK_RED + "Ability Settings"` |
| `REWARDS_TITLE` | `String` | `ChatColor.DARK_RED + "Boss Rewards"` |
| `ITEM_REWARDS_TITLE` | `String` | `ChatColor.DARK_RED + "Boss Item Rewards"` |
| `COMMAND_REWARDS_TITLE` | `String` | `ChatColor.DARK_RED + "Boss Command Rewards"` |
| `DELETE_TITLE` | `String` | `ChatColor.DARK_RED + "Delete Boss"` |
| `ABILITY_SETTINGS` | `Map<String, List<AbilitySetting>>` | `new LinkedHashMap<>()` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `openMain(Player player)` | `void` | public |
| `openBossList(Player player, int page)` | `void` | public |
| `openBossEditor(Player player, String bossId)` | `void` | public |
| `openNaturalEditor(Player player, String bossId)` | `void` | private |
| `openAbilityEditor(Player player, String bossId)` | `void` | private |
| `openAbilitySettings(Player player, String bossId, String abilityId)` | `void` | private |
| `openRewardsEditor(Player player, String bossId)` | `void` | private |
| `openItemRewardsEditor(Player player, String bossId)` | `void` | private |
| `openCommandRewardsEditor(Player player, String bossId)` | `void` | private |
| `openDeleteConfirm(Player player, String bossId)` | `void` | private |
| `onInventoryClick(InventoryClickEvent event)` | `void` | public |
| `handleMainClick(Player player, int slot)` | `void` | private |
| `handleListClick(Player player, int slot, ItemStack clicked)` | `void` | private |
| `handleEditClick(Player player, int slot, ClickType click)` | `void` | private |
| `handleNaturalClick(Player player, int slot)` | `void` | private |
| `handleArmourClick(Player player, String bossId, ClickType click)` | `void` | private |
| `handleAbilityClick(Player player, int slot, ItemStack clicked, ClickType click)` | `void` | private |
| `handleAbilitySettingsClick(Player player, ItemStack clicked, int slot)` | `void` | private |
| `handleRewardsClick(Player player, int slot)` | `void` | private |
| `handleItemRewardsClick(Player player, ItemStack clicked, ClickType click)` | `void` | private |
| `handleCommandRewardsClick(Player player, ItemStack clicked, ClickType click)` | `void` | private |
| `handleDeleteClick(Player player, int slot)` | `void` | private |
| `onChat(AsyncPlayerChatEvent event)` | `void` | public |
| `handlePrompt(Player player, PendingPrompt prompt, String input)` | `void` | private |
| `createBoss(Player player, String rawId)` | `void` | private |
| `duplicateBoss(Player player, String sourceId, String rawNewId)` | `void` | private |
| `setString(Player player, String bossId, String suffix, String value, String label, EditorReturn editorReturn)` | `void` | private |
| `setEntityType(Player player, String bossId, String input)` | `void` | private |
| `setEntityName(Player player, String bossId, String suffix, String input, String label)` | `void` | private |
| `setInt(Player player, String bossId, String suffix, String input, int min, int max, String label, EditorReturn editorReturn)` | `void` | private |
| `setDouble(Player player, String bossId, String suffix, String input, double min, double max, String label, EditorReturn editorReturn, String abilityId)` | `void` | private |
| `setChance(Player player, String bossId, String suffix, String input, String label, EditorReturn editorReturn)` | `void` | private |
| `setStringList(Player player, String bossId, String suffix, String input, String label, boolean validateBiomes)` | `void` | private |
| `setAbilityChance(Player player, String bossId, String abilityId, String input)` | `void` | private |
| `setAbilityCooldown(Player player, String bossId, String abilityId, String input)` | `void` | private |
| `setAbilitySetting(Player player, String bossId, String abilityId, String settingKey, String input)` | `void` | private |
| `setMaterial(Player player, String bossId, String suffix, String input, String label)` | `void` | private |
| `addItemReward(Player player, String bossId, ItemStack source)` | `void` | private |
| `nextRewardKey(String bossId)` | `String` | private |
| `setItemChance(Player player, String bossId, String rewardKey, String input)` | `void` | private |
| `setItemAmount(Player player, String bossId, String rewardKey, String input, boolean min)` | `void` | private |
| `addCommandReward(Player player, String bossId, String input)` | `void` | private |
| `editCommandReward(Player player, String bossId, String indexText, String input)` | `void` | private |
| `cleanCommand(String input)` | `String` | private |
| `ask(Player player, String bossId, String abilityId, PromptAction action, String extraKey, String message)` | `void` | private |
| `returnToGui(Player player, PendingPrompt prompt)` | `void` | private |
| `openReturn(Player player, String bossId, EditorReturn editorReturn)` | `void` | private |
| `openReturn(Player player, String bossId, EditorReturn editorReturn, String abilityId)` | `void` | private |
| `isNaturalPrompt(PromptAction action)` | `boolean` | private |
| `toggleBoolean(String bossId, String suffix, boolean def)` | `void` | private |
| `ensureAbilityDefaults(String bossId, String abilityId)` | `void` | private |
| `isOurGui(String title)` | `boolean` | private |
| `bossExists(String bossId)` | `boolean` | private |
| `bossPath(String bossId)` | `String` | private |
| `bossItem(String bossId)` | `ItemStack` | private |
| `abilityItem(String bossId, String abilityId)` | `ItemStack` | private |
| `getItemRewardCount(String bossId)` | `int` | private |
| `getRewardIdFromItem(ItemStack item)` | `String` | private |
| `getCommandIndexFromItem(ItemStack item)` | `String` | private |
| `getBossIdFromItem(ItemStack item)` | `String` | private |
| `getAbilityIdFromItem(ItemStack item)` | `String` | private |
| `getAbilitySettingFromItem(ItemStack item)` | `String` | private |
| `getLoreValue(ItemStack item, String key)` | `String` | private |
| `item(Material material, String name, String... lore)` | `ItemStack` | private |
| `fill(Inventory inv)` | `void` | private |
| `fillBottom(Inventory inv)` | `void` | private |
| `entityMaterial(String entityType)` | `Material` | private |
| `abilityDescription(String abilityId)` | `List<String>` | private |
| `abilityMaterial(String abilityId)` | `Material` | private |
| `materialOrFallback(String value, Material fallback)` | `Material` | private |
| `parseLivingEntityType(String input)` | `EntityType` | private |
| `parseChance(String input)` | `Double` | private |
| `normalizeId(String input)` | `String` | private |
| `getAbilitySetting(String abilityId, String key)` | `AbilitySetting` | private |
| `bool(boolean value)` | `String` | private |
| `valueOrNone(String value)` | `String` | private |
| `listValue(List<String> values)` | `String` | private |
| `formatChance(double chance)` | `String` | private |
| `colour(String text)` | `String` | private |
| `PendingPrompt(String bossId, String abilityId, PromptAction action, String extraKey)` | `record` | private |
| `AbilitySetting(String key, SettingType type, Object def, Material material)` | `record` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
