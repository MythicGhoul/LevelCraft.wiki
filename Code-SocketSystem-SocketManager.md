# SocketManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/SocketSystem/SocketManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/SocketSystem/SocketManager.java` · **Package:** `SocketSystem` · **Lines:** 802.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `NAMESPACE` | `String` | `"levelcraft"` |
| `GEM_KEY_NAME` | `String` | `"socket_gem"` |

## Persistent data keys

| PDC key |
| --- |
| `socket_count` |
| `socket_gem` |
| `levelcraft_socket_damage` |
| `levelcraft_socket_health` |
| `levelcraft_socket_speed` |

## Configuration paths read directly

| Path |
| --- |
| `Resource-Pack.Enabled` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `getPlugin()` | `Main` | public |
| `isSocketable(ItemStack item)` | `boolean` | public |
| `isWeapon(ItemStack item)` | `boolean` | public |
| `isTool(ItemStack item)` | `boolean` | public |
| `isArmor(ItemStack item)` | `boolean` | public |
| `isArmor(Material type)` | `boolean` | private |
| `isGemAllowedOnItem(GemType gem, ItemStack item)` | `boolean` | public |
| `getGemRestrictionMessage(GemType gem)` | `String` | public |
| `getSocketsForRarity(String rarityName)` | `int` | public |
| `setSocketsFromRarity(ItemStack item, String rarityName)` | `void` | public |
| `setSockets(ItemStack item, int sockets)` | `void` | public |
| `getMaxSockets(ItemStack item)` | `int` | public |
| `hasEmptySocket(ItemStack item)` | `boolean` | public |
| `getGemInSocket(ItemStack item, int socket)` | `GemType` | public |
| `insertGem(ItemStack item, GemType gem)` | `boolean` | public |
| `removeGem(ItemStack item, int socket)` | `GemType` | public |
| `getSocketedGems(ItemStack item)` | `List<GemType>` | public |
| `getSocketKey(int slot)` | `NamespacedKey` | private |
| `createGem(GemType gem)` | `ItemStack` | public |
| `getGemFromItem(ItemStack item)` | `GemType` | public |
| `getGem(ItemStack item)` | `GemType` | public |
| `updateSocketLore(ItemStack item)` | `void` | public |
| `updateSocketLoreFallback(ItemStack item)` | `void` | private |
| `refreshToolGemAttributes(ItemStack item)` | `void` | public |
| `countGem(ItemStack item, GemType gem)` | `int` | public |
| `countGemPower(ItemStack item, GemType gem)` | `int` | public |
| `getDamageBonus(ItemStack item)` | `double` | public |
| `getHealthBonus(ItemStack item)` | `double` | public |
| `getXpBonus(ItemStack item)` | `double` | public |
| `getXpMultiplier(ItemStack item)` | `double` | public |
| `getXPMultiplier(ItemStack item)` | `double` | public |
| `getXPBonus(ItemStack item)` | `double` | public |
| `getSpeedBonus(ItemStack item)` | `double` | public |
| `getToolMiningEfficiencyBonus(ItemStack item)` | `double` | public |
| `getDurabilitySaveChance(ItemStack item)` | `double` | public |
| `getDoubleDropChance(ItemStack item)` | `double` | public |
| `getAutoSmeltChance(ItemStack item)` | `double` | public |
| `getWoodcuttingDropChance(ItemStack item)` | `double` | public |
| `getExcavationDropChance(ItemStack item)` | `double` | public |
| `getHarvestDropChance(ItemStack item)` | `double` | public |
| `getFishingXpBonus(ItemStack item)` | `double` | public |
| `getFishingExtraFishChance(ItemStack item)` | `double` | public |
| `getFishingRareFishChance(ItemStack item)` | `double` | public |
| `getSpeedMultiplier(ItemStack item)` | `double` | public |
| `getFishingXpMultiplier(ItemStack item)` | `double` | public |
| `getExtraFishChance(ItemStack item)` | `double` | public |
| `getFishingTreasureChanceBonus(ItemStack item)` | `double` | public |
| `getFishWeightMultiplier(ItemStack item)` | `double` | public |
| `getMinimumFishWeightBonus(ItemStack item)` | `double` | public |
| `sumGemBonus(ItemStack item, GemType family, double tierOne, double tierTwo, double tierThree, double max)` | `double` | private |
| `getTierBonus(GemType gem, double tierOne, double tierTwo, double tierThree)` | `double` | private |
| `cap(double value, double max)` | `double` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `Utils.ItemLoreManager` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
