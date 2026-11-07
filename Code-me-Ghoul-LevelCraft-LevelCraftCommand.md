# LevelCraftCommand — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/me/Ghoul/LevelCraft/LevelCraftCommand.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/me/Ghoul/LevelCraft/LevelCraftCommand.java` · **Package:** `me/Ghoul/LevelCraft` · **Lines:** 3733.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Persistent data keys

| PDC key |
| --- |
| `scythe` |
| `scythe_model` |
| `bomb_tier` |
| `silk_spawner_type` |

## Configuration paths read directly

| Path |
| --- |
| `Souls.Maximum` |
| `Mob-Scaling.BloodEffects.Mobs` |
| `Mob-Scaling.BloodEffects.Player` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onCommand(CommandSender sender, Command cmd, String label, String[] args)` | `boolean` | public |
| `handleSpellbookCommand(CommandSender sender, Player p)` | `boolean` | private |
| `handleSocketCommand(CommandSender sender, Player p, String[] args)` | `boolean` | private |
| `sendSocketHelp(CommandSender sender)` | `void` | private |
| `showSocketList(Player player, ItemStack item)` | `void` | private |
| `removeSocketedGem(Player player, ItemStack item, int slotNumber)` | `void` | private |
| `removeAllSocketedGems(Player player, ItemStack item)` | `void` | private |
| `handleQuestCommand(CommandSender sender, Player p, String[] args)` | `boolean` | private |
| `isConvertibleRarityItem(Material material)` | `boolean` | private |
| `getSkillForConvertedItem(Material material)` | `SkillType` | private |
| `clearLockedMilestones(Player player, SkillType skillType, int currentLevel)` | `void` | private |
| `sendBossHelp(CommandSender sender)` | `void` | private |
| `sendBossSpawnerHelp(CommandSender sender)` | `void` | private |
| `TopPlayer(String name, int totalLevel)` | `record` | private |
| `showTopTotalLevels(Player viewer)` | `void` | private |
| `getTieredFurnaceIds()` | `List<String>` | private |
| `getTieredFurnaceTier(String id)` | `TieredFurnaceTier` | private |
| `getMiscItemIds()` | `List<String>` | private |
| `getMiscItemById(String id)` | `ItemStack` | private |
| `createAdminScythe(Rarity rarity, String crafterName)` | `ItemStack` | private |
| `getScytheModelForRarity(Rarity rarity)` | `int` | private |
| `createAdminBomb(BombTier tier)` | `ItemStack` | private |
| `getBombTierById(String id)` | `BombTier` | private |
| `giveItemSafely(Player player, ItemStack item)` | `void` | private |
| `getTopPlayers()` | `List<TopPlayer>` | private |
| `setPlayerScale(Player player, double scale)` | `boolean` | private |
| `getForgeCoreRarity(String id)` | `Rarity` | private |
| `getForgeCoreDisplayName(Rarity rarity)` | `String` | private |
| `createMobSpawnerItem(EntityType type)` | `ItemStack` | private |
| `formatSpawnerMobName(EntityType type)` | `String` | private |
| `resolveInternalRankPath(String input)` | `String` | private |
| `getPublicRankPathName(Player player)` | `String` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `AdminGUI.AdminGUIManager` |
| `BossSpawnerHandlers.BossSpawner` |
| `BossSpawnerHandlers.BossSpawnerData` |
| `EconomyHandlers.StatsItem` |
| `ExpSystem.MilestoneManager` |
| `ExpSystem.SkillType` |
| `ExpSystem.SkillXPManager` |
| `ExpSystem.XPEventManager` |
| `Furnaces.TieredFurnaceItems` |
| `Furnaces.TieredFurnaceTier` |
| `ItemHandlers.MiscItems` |
| `ItemHandlers.BombsManager.BombTier` |
| `ItemHandlers.Rarity` |
| `ItemHandlers.RarityApplier` |
| `MagicItems.SpellData` |
| `MagicItems.SpellDiscoveryManager` |
| `MagicItems.SpellRegistry` |
| `ManaSystem.ManaManager` |
| `PlayerSkills.Combat` |
| `PlayerSkills.Exploration` |
| `PrestigeSystem.PrestigeGUI` |
| `Quests.Quest` |
| `Quests.QuestConfig` |
| `Quests.QuestData` |
| `Quests.QuestManager` |
| `RankManagement.RankGUI` |
| `RankManagement.RankManager` |
| `RankManagement.RankPathSignListener` |
| `RaceSystems.RaceManager` |
| `RaceSystems.RaceSignListener` |
| `RaceSystems.RaceType` |
| `OnboardingSystem.OnboardingManager` |
| `SocketSystem.GemType` |
| `SocketSystem.SocketManager` |
| `SoulSystem.SoulType` |
| `SoulSystem.SoulsManager` |
| `Structures.ShrineManager` |
| `Utils.CombatUtil` |
| `Utils.GuiMenu` |
| `Utils.GuideBook` |
| `Utils.StarterKit` |
| `Utils.StatsConfig` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
