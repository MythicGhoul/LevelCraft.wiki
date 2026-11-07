# LevelCraftAPIImpl — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/api/LevelCraftAPIImpl.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/api/LevelCraftAPIImpl.java` · **Package:** `api` · **Lines:** 1591.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Configuration paths read directly

| Path |
| --- |
| `Coin-Economy.Multipliers.Prestige-Bonus` |
| `Corruption.Core.Levels.` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `plugin()` | `Main` | private |
| `pluginOrNull()` | `Main` | private |
| `internal(SkillType skill)` | `ExpSystem.SkillType` | private |
| `internal(QuestType type)` | `Quests.QuestType` | private |
| `internal(ClanFlag flag)` | `Clans.ClanFlag` | private |
| `internal(RarityType rarity)` | `ItemHandlers.Rarity` | private |
| `internal(GemType gem)` | `SocketSystem.GemType` | private |
| `internal(SoulType soulType)` | `SoulSystem.SoulType` | private |
| `api(ItemHandlers.Rarity rarity)` | `RarityType` | private |
| `api(SocketSystem.GemType gem)` | `GemType` | private |
| `api(Quests.QuestType type)` | `QuestType` | private |
| `api(Quests.QuestTier tier)` | `QuestTier` | private |
| `api(Clans.ClanRole role)` | `ClanRole` | private |
| `socketManager()` | `SocketSystem.SocketManager` | private |
| `questManager()` | `Quests.QuestManager` | private |
| `bossManager()` | `BossData.BossManager` | private |
| `bossSpawnerManager()` | `BossSpawnerHandlers.BossSpawnerManager` | private |
| `clanManager()` | `Clans.ClanManager` | private |
| `corruptionManager()` | `Corruption.CorruptionManager` | private |
| `toQuestInfo(Quests.Quest quest)` | `QuestInfo` | private |
| `toQuestLineInfo(Quests.QuestLine line)` | `QuestLineInfo` | private |
| `toClanInfo(Clans.ClanData clan)` | `ClanInfo` | private |
| `toCorruptionInfo(Corruption.CorruptionData data)` | `CorruptionInfo` | private |
| `toBossSpawnerInfo(BossSpawnerHandlers.BossSpawner spawner)` | `BossSpawnerInfo` | private |
| `key(String key)` | `NamespacedKey` | private |
| `getPlugin()` | `Plugin` | public |
| `isLevelCraftLoaded()` | `boolean` | public |
| `isFeatureEnabled(String configPath)` | `boolean` | public |
| `getLevel(Player player, SkillType skill)` | `int` | public |
| `getXP(Player player, SkillType skill)` | `int` | public |
| `getRequiredXP(Player player, SkillType skill)` | `int` | public |
| `getExpToNextLevel(int level)` | `int` | public |
| `getProgress(Player player, SkillType skill)` | `double` | public |
| `addXP(Player player, SkillType skill, int amount)` | `void` | public |
| `addXP(Player player, SkillType skill, int amount, String source, String reason)` | `void` | public |
| `removeXP(Player player, SkillType skill, int amount)` | `void` | public |
| `setXP(Player player, SkillType skill, int amount)` | `void` | public |
| `setLevel(Player player, SkillType skill, int level)` | `void` | public |
| `resetSkill(Player player, SkillType skill)` | `void` | public |
| `getTotalLevel(Player player)` | `int` | public |
| `hasMilestone(Player player, SkillType skill, int milestone)` | `boolean` | public |
| `syncMilestones(Player player, SkillType skill, int level)` | `void` | public |
| `getDamageMultiplier(Player player)` | `double` | public |
| `getCoinMultiplier(Player player)` | `double` | public |
| `getPrestige(Player player)` | `int` | public |
| `addPrestige(Player player)` | `void` | public |
| `getXPBoost(Player player)` | `double` | public |
| `getXPBoostPercent(Player player)` | `int` | public |
| `getSouls(Player player)` | `int` | public |
| `setSouls(Player player, int amount)` | `void` | public |
| `addSouls(Player player, int amount)` | `void` | public |
| `removeSoul(Player player)` | `boolean` | public |
| `getMaxSouls(Player player)` | `int` | public |
| `getPlaytimeSoulRequiredMinutes()` | `int` | public |
| `getPlaytimeSoulProgress(Player player)` | `int` | public |
| `getPlaytimeSoulRemainingMinutes(Player player)` | `int` | public |
| `setPlaytimeSoulProgress(Player player, int minutes)` | `void` | public |
| `createSoulItem(SoulType soulType)` | `ItemStack` | public |
| `getMana(Player player)` | `int` | public |
| `setMana(Player player, int amount)` | `void` | public |
| `addMana(Player player, int amount)` | `void` | public |
| `removeMana(Player player, int amount)` | `void` | public |
| `hasMana(Player player, int amount)` | `boolean` | public |
| `useMana(Player player, int amount)` | `boolean` | public |
| `getMaxMana(Player player)` | `int` | public |
| `getManaRegen(Player player)` | `int` | public |
| `sendManaBar(Player player)` | `void` | public |
| `createWand(String wandId)` | `ItemStack` | public |
| `isWand(ItemStack item)` | `boolean` | public |
| `getWandSpellId(ItemStack item)` | `String` | public |
| `getWandCastXP(ItemStack item)` | `int` | public |
| `awardSorceryCastXP(Player player, ItemStack wand)` | `void` | public |
| `spellExists(String spellId)` | `boolean` | public |
| `getSpellDisplayName(String spellId)` | `String` | public |
| `getSpellManaCost(String spellId)` | `int` | public |
| `getSpellDamage(String spellId)` | `double` | public |
| `hasChosenRankPath(Player player)` | `boolean` | public |
| `getRankPath(Player player)` | `String` | public |
| `setRankPath(Player player, String pathId)` | `void` | public |
| `getRankPathDisplayName(Player player)` | `String` | public |
| `getRankTitle(Player player)` | `String` | public |
| `setRankTitle(Player player, String title)` | `void` | public |
| `refreshRankTitle(Player player)` | `void` | public |
| `getNextRankTitleLevel(Player player)` | `int` | public |
| `getNextRankTitle(Player player)` | `String` | public |
| `getPrimaryRankSkill(Player player)` | `String` | public |
| `getSecondaryRankSkill(Player player)` | `String` | public |
| `getRankPassiveSet(Player player)` | `String` | public |
| `getRankPowerTier(Player player)` | `double` | public |
| `getRankDamageBonus(Player player)` | `double` | public |
| `getRankHealthBonus(Player player)` | `double` | public |
| `hasVaultEconomy()` | `boolean` | public |
| `getBalance(OfflinePlayer player)` | `double` | public |
| `deposit(OfflinePlayer player, double amount)` | `boolean` | public |
| `withdraw(OfflinePlayer player, double amount)` | `boolean` | public |
| `createCoinBag(int value)` | `ItemStack` | public |
| `isCoinBag(ItemStack item)` | `boolean` | public |
| `getCoinBagValue(ItemStack item)` | `int` | public |
| `isWeapon(ItemStack item)` | `boolean` | public |
| `isTool(ItemStack item)` | `boolean` | public |
| `isArmor(ItemStack item)` | `boolean` | public |
| `isGear(ItemStack item)` | `boolean` | public |
| `getGearTier(ItemStack item)` | `String` | public |
| `rollRarity(int skillLevel)` | `RarityType` | public |
| `applyRarity(ItemStack item, RarityType rarity, String crafterName)` | `void` | public |
| `hasRarity(ItemStack item)` | `boolean` | public |
| `getRarity(ItemStack item)` | `RarityType` | public |
| `getItemPower(ItemStack item)` | `int` | public |
| `getItemEffectiveness(Player player, ItemStack item)` | `double` | public |
| `isSocketable(ItemStack item)` | `boolean` | public |
| `getMaxSockets(ItemStack item)` | `int` | public |
| `setSockets(ItemStack item, int sockets)` | `void` | public |
| `setSocketsFromRarity(ItemStack item, RarityType rarity)` | `void` | public |
| `hasEmptySocket(ItemStack item)` | `boolean` | public |
| `insertGem(ItemStack item, GemType gem)` | `boolean` | public |
| `removeGem(ItemStack item, int socketIndex)` | `GemType` | public |
| `getSocketedGems(ItemStack item)` | `List<GemType>` | public |
| `createGem(GemType gem)` | `ItemStack` | public |
| `getGemFromItem(ItemStack item)` | `GemType` | public |
| `getSocketDamageBonus(ItemStack item)` | `double` | public |
| `getSocketHealthBonus(ItemStack item)` | `double` | public |
| `getSocketXpBonus(ItemStack item)` | `double` | public |
| `getSocketXpMultiplier(ItemStack item)` | `double` | public |
| `getSocketSpeedBonus(ItemStack item)` | `double` | public |
| `getSocketToolMiningEfficiencyBonus(ItemStack item)` | `double` | public |
| `getSocketDurabilitySaveChance(ItemStack item)` | `double` | public |
| `getSocketDoubleDropChance(ItemStack item)` | `double` | public |
| `getSocketAutoSmeltChance(ItemStack item)` | `double` | public |
| `getSocketWoodcuttingDropChance(ItemStack item)` | `double` | public |
| `getSocketExcavationDropChance(ItemStack item)` | `double` | public |
| `getSocketHarvestDropChance(ItemStack item)` | `double` | public |
| `getSocketFishingXpBonus(ItemStack item)` | `double` | public |
| `getSocketFishingExtraFishChance(ItemStack item)` | `double` | public |
| `getSocketFishingRareFishChance(ItemStack item)` | `double` | public |
| `createRandomCorruptionCoreWeapon(int coreLevel)` | `ItemStack` | public |
| `createAllCorruptionCoreWeapons(int coreLevel)` | `List<ItemStack>` | public |
| `getQuestIds()` | `Set<String>` | public |
| `getQuestLineIds()` | `Set<String>` | public |
| `getQuestInfo(String questId)` | `QuestInfo` | public |
| `getQuestLineInfo(String lineId)` | `QuestLineInfo` | public |
| `getQuestsForLine(String lineId)` | `List<QuestInfo>` | public |
| `getPlayerQuestTier(Player player)` | `QuestTier` | public |
| `getRequiredQuestTier(String questId)` | `QuestTier` | public |
| `hasQuestAccess(Player player, String questId)` | `boolean` | public |
| `isQuestActive(Player player, String questId)` | `boolean` | public |
| `isQuestReadyToClaim(Player player, String questId)` | `boolean` | public |
| `getQuestProgress(Player player, String questId)` | `int` | public |
| `hasCompletedQuest(Player player, String questId)` | `boolean` | public |
| `getCompletedQuestTimes(Player player, String questId)` | `int` | public |
| `meetsQuestRequirements(Player player, String questId)` | `boolean` | public |
| `acceptQuest(Player player, String questId)` | `void` | public |
| `progressQuest(Player player, QuestType type, String target, int amount)` | `void` | public |
| `progressQuestAny(Player player, QuestType type, int amount, String... targets)` | `void` | public |
| `progressBossKill(Player player, String bossId)` | `void` | public |
| `progressSpellCast(Player player, String spellId)` | `void` | public |
| `progressCorruptionCore(Player player, String corruptionId, int coreLevel)` | `void` | public |
| `claimQuest(Player player, String questId)` | `void` | public |
| `getBossIds()` | `Set<String>` | public |
| `spawnBoss(String bossId, Location location)` | `LivingEntity` | public |
| `isBoss(LivingEntity entity)` | `boolean` | public |
| `getBossId(LivingEntity entity)` | `String` | public |
| `getBossLevel(LivingEntity entity)` | `int` | public |
| `getBossInfo(LivingEntity entity)` | `BossInfo` | public |
| `isBossAlwaysAggressive(LivingEntity entity)` | `boolean` | public |
| `getBossAggroRange(LivingEntity entity)` | `int` | public |
| `isBossAbilityEnabled(LivingEntity entity, String abilityId)` | `boolean` | public |
| `getBossAbilityChance(LivingEntity entity, String abilityId)` | `double` | public |
| `isBossAbilityOnCooldown(LivingEntity entity, String abilityId)` | `boolean` | public |
| `setBossAbilityCooldown(LivingEntity entity, String abilityId, int seconds)` | `void` | public |
| `updateBossName(LivingEntity entity)` | `void` | public |
| `runBossLootTable(LivingEntity boss, Player killer)` | `void` | public |
| `getBossSpawnerIds()` | `Set<String>` | public |
| `getBossSpawnerInfo(String spawnerId)` | `BossSpawnerInfo` | public |
| `createBossSpawner(String spawnerId, String bossId, Location location)` | `void` | public |
| `removeBossSpawner(String spawnerId)` | `void` | public |
| `spawnBossFromSpawner(String spawnerId)` | `void` | public |
| `getMinCorruptionLevel()` | `int` | public |
| `getMaxCorruptionLevel()` | `int` | public |
| `clampCorruptionLevel(int level)` | `int` | public |
| `rollNaturalCorruptionLevel()` | `int` | public |
| `createCorruption(String id, Location coreLocation, int level)` | `boolean` | public |
| `removeCorruption(String id, boolean cleanseChunks)` | `boolean` | public |
| `setCorruptionLevel(String id, int level)` | `boolean` | public |
| `cleanseCorruption(String id)` | `boolean` | public |
| `cleanseCorruption(String id, Player cleanser)` | `boolean` | public |
| `corruptChunk(String corruptionId, Chunk chunk)` | `boolean` | public |
| `spreadCorruption(String corruptionId)` | `boolean` | public |
| `isCorruptionCore(Location location)` | `boolean` | public |
| `isCorrupted(Chunk chunk)` | `boolean` | public |
| `getCorruption(String id)` | `CorruptionInfo` | public |
| `getCorruptionByCore(Location coreLocation)` | `CorruptionInfo` | public |
| `getCorruptionByChunk(Chunk chunk)` | `CorruptionInfo` | public |
| `getCorruptions()` | `Collection<CorruptionInfo>` | public |
| `getCorruptionLevelName(int level)` | `String` | public |
| `getCorruptionSpreadChance(int level)` | `double` | public |
| `getCorruptionMaxChunks(int level)` | `int` | public |
| `getCorruptionMobHealthMultiplier(int level)` | `double` | public |
| `getCorruptionMobDamageMultiplier(int level)` | `double` | public |
| `getCorruptionGuardianHealth(int level)` | `double` | public |
| `getCorruptionGuardianDamageMultiplier(int level)` | `double` | public |
| `getCorruptionCoreDebuffRadius(int level)` | `int` | public |
| `refreshCorruptionDynmap()` | `void` | public |
| `getClans()` | `Collection<ClanInfo>` | public |
| `getClan(String clanId)` | `ClanInfo` | public |
| `getClanIdFromName(String clanName)` | `String` | public |
| `clanExists(String clanId)` | `boolean` | public |
| `hasClan(UUID playerId)` | `boolean` | public |
| `getPlayerClan(UUID playerId)` | `ClanInfo` | public |
| `getPlayerClanId(UUID playerId)` | `String` | public |
| `createClan(UUID ownerId, String clanName)` | `boolean` | public |
| `inviteToClan(UUID inviterId, UUID targetId)` | `boolean` | public |
| `hasClanInvite(UUID playerId, String clanId)` | `boolean` | public |
| `acceptClanInvite(UUID playerId, String clanId)` | `boolean` | public |
| `promoteClanMember(UUID actorId, UUID targetId)` | `boolean` | public |
| `demoteClanMember(UUID actorId, UUID targetId)` | `boolean` | public |
| `kickClanMember(UUID actorId, UUID targetId)` | `boolean` | public |
| `leaveClan(UUID playerId)` | `boolean` | public |
| `disbandClan(UUID actorId)` | `boolean` | public |
| `getClanRole(UUID playerId)` | `ClanRole` | public |
| `isClanClaimed(Chunk chunk)` | `boolean` | public |
| `getClaimOwner(Chunk chunk)` | `ClanInfo` | public |
| `claimChunk(UUID playerId, Chunk chunk)` | `boolean` | public |
| `unclaimChunk(UUID playerId, Chunk chunk)` | `boolean` | public |
| `getClanTotalLevels(String clanId)` | `int` | public |
| `getMaxClaims(String clanId)` | `int` | public |
| `getClaimMode()` | `String` | public |
| `isEconomyClaimMode()` | `boolean` | public |
| `isClaimLimitEnabled()` | `boolean` | public |
| `isClanFlagEnabled(String clanId, ClanFlag flag)` | `boolean` | public |
| `isClanFlagEnabled(Chunk chunk, ClanFlag flag)` | `boolean` | public |
| `setClanFlag(UUID actorId, ClanFlag flag, boolean enabled)` | `boolean` | public |
| `toggleClanFlag(UUID actorId, ClanFlag flag)` | `boolean` | public |
| `getClanFlagDisplayName(ClanFlag flag)` | `String` | public |
| `getClanFlagConfigKey(ClanFlag flag)` | `String` | public |
| `getDefaultClanFlagValue(ClanFlag flag)` | `boolean` | public |
| `getMobLevel(Location location)` | `int` | public |
| `getStoredOrDistanceMobLevel(LivingEntity entity)` | `int` | public |
| `applyMobScaling(LivingEntity entity)` | `void` | public |
| `applyMobScaling(LivingEntity entity, int level)` | `void` | public |
| `updateMobHealthName(LivingEntity entity)` | `void` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `Quests.QuestManager` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
