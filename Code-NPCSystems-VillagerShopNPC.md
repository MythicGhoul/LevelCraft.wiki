# VillagerShopNPC — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/NPCSystems/VillagerShopNPC.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/NPCSystems/VillagerShopNPC.java` · **Package:** `NPCSystems` · **Lines:** 283.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `getId()` | `String` | public |
| `getEntityUuid()` | `UUID` | public |
| `setEntityUuid(UUID entityUuid)` | `void` | public |
| `getDisplayName()` | `String` | public |
| `setDisplayName(String displayName)` | `void` | public |
| `getLocation()` | `Location` | public |
| `setLocation(Location location)` | `void` | public |
| `getProfession()` | `Villager.Profession` | public |
| `setProfession(Villager.Profession profession)` | `void` | public |
| `getVillagerType()` | `Villager.Type` | public |
| `setVillagerType(Villager.Type villagerType)` | `void` | public |
| `getVillagerLevel()` | `int` | public |
| `setVillagerLevel(int villagerLevel)` | `void` | public |
| `isLookAtPlayers()` | `boolean` | public |
| `setLookAtPlayers(boolean lookAtPlayers)` | `void` | public |
| `getNpcType()` | `VillagerNPCType` | public |
| `setNpcType(VillagerNPCType npcType)` | `void` | public |
| `getShopTitle()` | `String` | public |
| `setShopTitle(String shopTitle)` | `void` | public |
| `getShopLayout()` | `VillagerShopLayout` | public |
| `setShopLayout(VillagerShopLayout shopLayout)` | `void` | public |
| `getShopType()` | `VillagerShopType` | public |
| `setShopType(VillagerShopType shopType)` | `void` | public |
| `getShopPriceMultiplier()` | `double` | public |
| `setShopPriceMultiplier(double shopPriceMultiplier)` | `void` | public |
| `getFarewellMessage()` | `String` | public |
| `setFarewellMessage(String farewellMessage)` | `void` | public |
| `getDialogMessage()` | `String` | public |
| `setDialogMessage(String dialogMessage)` | `void` | public |
| `isCustomBuyingEnabled()` | `boolean` | public |
| `setCustomBuyingEnabled(boolean customBuyingEnabled)` | `void` | public |
| `getCustomBuyEntries()` | `Map<Integer, VillagerBuyEntry>` | public |
| `getCustomBuyEntryCount()` | `int` | public |
| `getActiveCustomBuyEntryCount()` | `int` | public |
| `hasActiveCustomBuying()` | `boolean` | public |
| `getGuildBuyerTitle()` | `String` | public |
| `setGuildBuyerTitle(String guildBuyerTitle)` | `void` | public |
| `getGuildBuyerPayoutMultiplier()` | `double` | public |
| `setGuildBuyerPayoutMultiplier(double guildBuyerPayoutMultiplier)` | `void` | public |
| `getGuildBuyerAcceptedRarities()` | `Set<GuildLootRarity>` | public |
| `acceptsGuildRarity(GuildLootRarity rarity)` | `boolean` | public |
| `setGuildRarityAccepted(GuildLootRarity rarity, boolean accepted)` | `void` | public |
| `clearGuildAcceptedRarities()` | `void` | public |
| `acceptAllGuildRarities()` | `void` | public |
| `getQuestFarewellMessage()` | `String` | public |
| `setQuestFarewellMessage(String questFarewellMessage)` | `void` | public |
| `getShopEntries()` | `Map<Integer, VillagerShopEntry>` | public |
| `getShopEntries(String category)` | `Map<Integer, VillagerShopEntry>` | public |
| `getShopCategories()` | `Map<String, Map<Integer, VillagerShopEntry>>` | public |
| `getShopItemCount(String category)` | `int` | public |
| `getTotalShopItems()` | `int` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `EconomyHandlers.GuildLootRarity` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
