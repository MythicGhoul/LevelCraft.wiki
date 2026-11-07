# AdminDialogController — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/AdminGUI/AdminDialogController.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/AdminGUI/AdminDialogController.java` · **Package:** `AdminGUI` · **Lines:** 2137.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onCustomClick` | `PlayerCustomClickEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `PLAYERS_PER_PAGE` | `int` | `8` |
| `CORES_PER_PAGE` | `int` | `8` |
| `YAML_ENTRIES_PER_PAGE` | `int` | `8` |
| `CONFIG_RESULTS_PER_PAGE` | `int` | `8` |
| `YAML_FILES_PER_PAGE` | `int` | `8` |
| `TOGGLES_PER_PAGE` | `int` | `8` |
| `SPELLS_PER_PAGE` | `int` | `8` |
| `RARITY_ITEMS_PER_PAGE` | `int` | `8` |
| `BUTTON_WIDTH` | `int` | `150` |
| `MAX_DIALOG_COLUMNS` | `int` | `2` |
| `TEXT_INPUT_WIDTH` | `int` | `300` |

## Configuration paths read directly

| Path |
| --- |
| `Player-Stats.` |
| `Souls.Starting` |
| `Corruptions` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onCustomClick(PlayerCustomClickEvent event)` | `void` | public |
| `openMain(Player admin)` | `void` | public |
| `openPlayers(Player admin, int requestedPage)` | `void` | public |
| `openPlayer(Player admin, Player target)` | `void` | private |
| `openPlayerSkills(Player admin, Player target)` | `void` | private |
| `openSkillEditor(Player admin, Player target, SkillType type)` | `void` | private |
| `openPlayerRaces(Player admin, Player target)` | `void` | private |
| `openPlayerPaths(Player admin, Player target)` | `void` | private |
| `openPlayerMeta(Player admin, Player target)` | `void` | private |
| `openPlayerUtility(Player admin, Player target)` | `void` | private |
| `openCores(Player admin, int requestedPage)` | `void` | public |
| `openCore(Player admin, String coreId, int returnPage)` | `void` | private |
| `openCoreLevelEditor(Player admin, String coreId, int returnPage)` | `void` | private |
| `openItemsHub(Player admin)` | `void` | private |
| `openGems(Player admin, int requestedPage)` | `void` | public |
| `openGem(Player admin, GemType gem, int returnPage)` | `void` | private |
| `openForgeCores(Player admin)` | `void` | public |
| `openForgeCore(Player admin, Rarity rarity)` | `void` | private |
| `openRarityItemsHub(Player admin)` | `void` | private |
| `openRarityTargetPicker(Player admin, int requestedPage)` | `void` | private |
| `openItemTargetPicker(Player admin, int requestedPage)` | `void` | private |
| `openRarityMaterialList(Player admin, String category, int requestedPage)` | `void` | private |
| `openRarityPicker(Player admin, Material material, String category, int returnPage)` | `void` | private |
| `getRarityGearMaterials(String category)` | `List<Material>` | private |
| `isConvertibleRarityItem(Material material)` | `boolean` | private |
| `rarityCategoryTitle(String category)` | `String` | private |
| `rarityButtonColour(Rarity rarity)` | `ChatColor` | private |
| `openSystemsHub(Player admin)` | `void` | private |
| `openToggles(Player admin)` | `void` | public |
| `openToggles(Player admin, int requestedPage)` | `void` | private |
| `openQuestHub(Player admin)` | `void` | private |
| `openMagicHub(Player admin)` | `void` | private |
| `openMagicTargetPicker(Player admin, int requestedPage)` | `void` | private |
| `openMagicSpells(Player admin, int requestedPage)` | `void` | private |
| `openMagicSpell(Player admin, String spellId, int returnPage)` | `void` | private |
| `getSpellDiscovery(Player admin)` | `SpellDiscoveryManager` | private |
| `openConfigCategory(Player admin, String title, List<String> keywords, int requestedPage)` | `void` | private |
| `openTools(Player admin)` | `void` | private |
| `openDiagnostics(Player admin)` | `void` | private |
| `openCommandConsole(Player admin)` | `void` | private |
| `openYamlFiles(Player admin)` | `void` | private |
| `openYamlFiles(Player admin, int requestedPage)` | `void` | private |
| `openYamlSection(Player admin, File file, String sectionPath, int requestedPage)` | `void` | private |
| `openYamlValueEditor(Player admin, File file, String path, Runnable back)` | `void` | private |
| `openYamlListEditor(Player admin, File file, String path, Runnable back)` | `void` | private |
| `beginPage(Player admin)` | `void` | private |
| `button(Player admin, String label, ChatColor colour, String tooltip, DialogActionHandler handler)` | `ActionButton` | private |
| `show(Player admin, String title, List<ActionButton> buttons, int columns, List<DialogInput> inputs)` | `void` | private |
| `confirm(Player admin, String title, String yesText, Runnable yes, Runnable no)` | `void` | private |
| `close(Player admin)` | `void` | private |
| `canUse(Player admin)` | `boolean` | private |
| `getSkillLevel(Player target, SkillType type)` | `int` | private |
| `getSkillXp(Player target, SkillType type)` | `int` | private |
| `setSkill(Player target, SkillType type, int level, int xp)` | `void` | private |
| `resetAllSkills(Player target)` | `void` | private |
| `displaySkill(SkillType type)` | `String` | private |
| `selectedTarget(Player admin)` | `Player` | private |
| `giveGem(Player admin, Player target, GemType gem, int amount, boolean message)` | `void` | private |
| `giveForgeCore(Player admin, Player target, Rarity rarity, int amount, boolean message)` | `void` | private |
| `giveRarityItem(Player admin, Player target, Material material, Rarity rarity)` | `void` | private |
| `giveItem(Player target, ItemStack item)` | `void` | private |
| `loadCores()` | `List<CoreEntry>` | private |
| `findCore(String id)` | `CoreEntry` | private |
| `configFile()` | `File` | private |
| `listYamlFiles()` | `List<File>` | private |
| `collectYamlFiles(File directory, List<File> result, int depth)` | `void` | private |
| `isSafeDataFile(File file)` | `boolean` | private |
| `relativePath(File file)` | `String` | private |
| `saveYaml(File file, YamlConfiguration yaml)` | `void` | private |
| `collectLeaves(ConfigurationSection section, String prefix, List<ConfigLeaf> out)` | `void` | private |
| `coerceValue(String raw, Object oldValue)` | `Object` | private |
| `runAdminCommand(Player admin, String command)` | `void` | private |
| `matchesAny(String path, List<String> keywords)` | `boolean` | private |
| `parentPath(String path)` | `String` | private |
| `shorten(String text, int max)` | `String` | private |
| `formatEnum(String raw)` | `String` | private |
| `stripColours(String text)` | `String` | private |
| `legacy(String text)` | `BaseComponent` | private |
| `formString(PlayerCustomClickEvent event, String key)` | `String` | private |
| `formFloat(PlayerCustomClickEvent event, String key, float fallback)` | `float` | private |
| `formObject(PlayerCustomClickEvent event)` | `JsonObject` | private |
| `parseInt(String value, int fallback)` | `int` | private |
| `CoreEntry(String id, String worldName, int x, int y, int z, int level, boolean active, int chunks)` | `record` | private |
| `ToggleOption(String path, String name)` | `record` | private |
| `ConfigLeaf(String path, Object value)` | `record` | private |
| `YamlEntry(String key, String fullPath, Object value, boolean section)` | `record` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `PrestigeSystem.PrestigeManager` |
| `ExpSystem.MilestoneManager` |
| `ExpSystem.SkillType` |
| `ExpSystem.SkillXPManager` |
| `ForgeSystem.ForgeCoreItems` |
| `ItemHandlers.Rarity` |
| `MagicItems.SpellData` |
| `MagicItems.SpellDiscoveryManager` |
| `MagicItems.SpellRegistry` |
| `RaceSystems.RaceManager` |
| `RaceSystems.RaceType` |
| `RankManagement.RankConfig` |
| `RankManagement.RankManager` |
| `SocketSystem.GemType` |
| `SocketSystem.SocketManager` |
| `Utils.CombatUtil` |
| `Utils.StatsConfig` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
