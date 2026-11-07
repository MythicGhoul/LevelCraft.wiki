# Main — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/me/Ghoul/LevelCraft/Main.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/me/Ghoul/LevelCraft/Main.java` · **Package:** `me/Ghoul/LevelCraft` · **Lines:** 1009.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Configuration paths read directly

| Path |
| --- |
| `Surface-Slimes.Task-Interval-Seconds` |
| `Surface-Creatures.Task-Interval-Seconds` |
| `Map-Integration.BlueMap.Enabled` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onEnable()` | `void` | public |
| `colour(String text)` | `String` | public |
| `getSocketManager()` | `SocketManager` | public |
| `getQuestEditorGUI()` | `QuestEditorGUI` | public |
| `getBossSpawnerManager()` | `BossSpawnerManager` | public |
| `getCorruptionSignBoard()` | `CorruptionSignBoard` | public |
| `getCorruptionDiscordNotifier()` | `CorruptionDiscordNotifier` | public |
| `getForgeCoreItems()` | `ForgeCoreItems` | public |
| `getUpgradeForge()` | `UpgradeForge` | public |
| `getWolfLevelManager()` | `WolfLevelManager` | public |
| `getBossEditorGUI()` | `BossEditorGUI` | public |
| `getLevelDiscordNotifier()` | `LevelDiscordNotifier` | public |
| `getDiscordSRVHook()` | `DiscordSRVHook` | public |
| `getQuestGUI()` | `QuestGUI` | public |
| `getClanDynmapHook()` | `ClanDynmapHook` | public |
| `getCorruptionCommands()` | `CorruptionCommands` | public |
| `getCorruptionManager()` | `CorruptionManager` | public |
| `getCorruptionDynmapHook()` | `CorruptionDynmapHook` | public |
| `getWandManager()` | `WandManager` | public |
| `getAdminGUIManager()` | `AdminGUIManager` | public |
| `getWorldEventDataManager()` | `WorldEventDataManager` | public |
| `getFishingEventManager()` | `FishingEventManager` | public |
| `getBossManager()` | `BossManager` | public |
| `getPartyFileManager()` | `PartyFileManager` | public |
| `getPartyManager()` | `PartyManager` | public |
| `getQuestManager()` | `QuestManager` | public |
| `getClanManager()` | `ClanManager` | public |
| `getMobHealth()` | `MobHealth` | public |
| `getEncounterManager()` | `EncounterManager` | public |
| `getVillagerShopManager()` | `VillagerShopManager` | public |
| `getGuildLootManager()` | `GuildLootManager` | public |
| `getScytheRecipes()` | `ScytheRecipes` | public |
| `getBombsManager()` | `BombsManager` | public |
| `getExpCrystalManager()` | `ExpCrystalManager` | public |
| `getXPEventManager()` | `XPEventManager` | public |
| `getNametagManager()` | `NametagManager` | public |
| `getUniversalVirtualHealthManager()` | `UniversalVirtualHealthManager` | public |
| `reloadLevelCraftSystems(CommandSender sender)` | `void` | public |
| `onDisable()` | `void` | public |
| `getBlueMapHook()` | `LevelCraftBlueMapHook` | public |
| `getDynmapPOIHook()` | `LevelCraftDynmapPOIHook` | public |
| `getShrineSystem()` | `ShrineSystem` | public |
| `setupDiscordWebhooks()` | `void` | private |
| `removeLegacyDungeonChestData()` | `void` | private |
| `setupEconomy()` | `boolean` | private |
| `getEconomy()` | `Economy` | public |
| `getInstance()` | `Main` | public |
| `displayFloatingText(Player player, String text)` | `void` | public |
| `run()` | `void` | public |
| `sendStartupBanner()` | `void` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `AdminGUI.AdminGUIManager` |
| `AmbientMobs.AmbientMobListener` |
| `AmbientMobs.AmbientMobManager` |
| `AmbientMobs.AmbientSurfaceMobTask` |
| `AmbientMobs.SurfaceSlimeTask` |
| `BossData.BossAbilityTask` |
| `BossData.BossAggroTask` |
| `BossData.BossCombatListener` |
| `BossData.BossData` |
| `BossData.BossDeathListener` |
| `BossData.BossEditorGUI` |
| `BossData.BossManager` |
| `BossData.BossNaturalSpawnListener` |
| `BossSpawnerHandlers.BossSpawnerData` |
| `BossSpawnerHandlers.BossSpawnerDeathListener` |
| `BossSpawnerHandlers.BossSpawnerManager` |
| `BossSpawnerHandlers.BossSpawnerSignManager` |
| `BossSpawnerHandlers.BossSpawnerTask` |
| `Clans.ClanCommand` |
| `Clans.ClanDynmapHook` |
| `Clans.ClanGUI` |
| `Clans.ClanManager` |
| `Clans.ClanProtectionListener` |
| `Clans.ClanTerritoryListener` |
| `Corruption.CorruptionChunkVisualRepairTask` |
| `Corruption.CorruptionCommands` |
| `Corruption.CorruptionCoreListener` |
| `Corruption.CorruptionCoreWeaponListener` |
| `Corruption.CorruptionDynmapHook` |
| `Corruption.CorruptionEventTask` |
| `Corruption.CorruptionGuardianListener` |
| `Corruption.CorruptionGuardianTask` |
| `Corruption.CorruptionLevelTask` |
| `Corruption.CorruptionManager` |
| `Corruption.CorruptionMobListener` |
| `Corruption.CorruptionMobSpawnTask` |
| `Corruption.CorruptionSignBoard` |
| `Corruption.CorruptionSignBoardTask` |
| `Corruption.CorruptionSpreadTask` |
| `Corruption.CorruptionVisualTask` |
| `DiscordHooks.CorruptionDiscordNotifier` |
| `DiscordHooks.DiscordConfig` |
| `DiscordHooks.DiscordSRVHook` |
| `DiscordHooks.LevelDiscordNotifier` |
| `EconomyHandlers.EconomyHandler` |
| `EconomyHandlers.GuildLootConfig` |
| `EconomyHandlers.GuildLootDropListener` |
| `EconomyHandlers.GuildLootManager` |
| `EconomyHandlers.GuildLootProtectionListener` |
| `EconomyHandlers.ItemBuilder` |
| `EconomyHandlers.ItemDrops` |
| `EconomyHandlers.StatsItem` |
| `EncounterSystems.EncounterManager` |
| `ExpSystem.LevelUp` |
| `ExpSystem.MilestoneManager` |
| `ExpSystem.SkillDiscoveryManager` |
| `ExpSystem.ExpCrystalManager` |
| `ExpSystem.ExpCrystalListener` |
| `ExpSystem.SkillType` |
| `ExpSystem.SkillXPManager` |
| `ExpSystem.XPEventManager` |
| `ForgeSystem.ForgeCoreItems` |
| `ForgeSystem.ForgeStructureListener` |
| `ForgeSystem.UpgradeForge` |
| `Furnaces.TieredFurnaceListener` |
| `Furnaces.TieredFurnaceRecipes` |
| `ItemHandlers.BombsManager` |
| `ItemHandlers.ChainmailRecipes` |
| `ItemHandlers.EnchantLoreListener` |
| `ItemHandlers.ItemRarityListener` |
| `ItemHandlers.LevelCraftCustomVillagerTradeListener` |
| `ItemHandlers.LevelCraftVillagerRarityTradeListener` |
| `ItemHandlers.MiscItems` |
| `ItemHandlers.NaturalLootRarityListener` |
| `ItemHandlers.RarityDurabilityListener` |
| `ItemHandlers.ScytheRecipes` |
| `MagicItems.SpellVisuals` |
| `MagicItems.WandListener` |
| `MagicItems.WandManager` |
| `MagicItems.WandRecipes` |
| `ManaSystem.ManaManager` |
| `ManaSystem.ManaRegenTask` |
| `MapIntergration.LevelCraftBlueMapHook` |
| `MapIntergration.LevelCraftDynmapPOIHook` |
| `NPCSystems.VillagerShopManager` |
| `OnboardingSystem.OnboardingListener` |
| `OnboardingSystem.OnboardingManager` |
| `Party.PartyCommand` |
| `Party.PartyFileManager` |
| `Party.PartyListener` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
