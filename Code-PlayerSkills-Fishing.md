# Fishing — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/PlayerSkills/Fishing.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/PlayerSkills/Fishing.java` · **Package:** `PlayerSkills` · **Lines:** 450.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onFish` | `PlayerFishEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `FISH_XP_PER_KG` | `double` | `6.0` |
| `NON_FISH_CATCH_XP` | `int` | `5` |

## Persistent data keys

| PDC key |
| --- |
| `rarity` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onFish(PlayerFishEvent event)` | `void` | public |
| `recordFishingEventCatch(Player player, Material fishType, double weight)` | `void` | private |
| `sendCastBar(Player player, String message)` | `void` | private |
| `sendFishingChat(Player player, String message)` | `void` | private |
| `repairRodSlightly(ItemStack rod)` | `void` | private |
| `rollLuckyNibble(Player player)` | `void` | private |
| `getFishingRod(Player player)` | `ItemStack` | private |
| `getRodRarity(ItemStack rod)` | `Rarity` | private |
| `getRarityWeightMultiplier(Rarity rarity)` | `double` | private |
| `getSocketWeightMultiplier(ItemStack rod)` | `double` | private |
| `applyFishingXpSocketBonus(ItemStack rod, int xp)` | `int` | private |
| `rollExtraSocketFish(ItemStack rod)` | `boolean` | private |
| `getFishingTreasureBonus(ItemStack rod)` | `double` | private |
| `getMinimumFishWeightBonus(ItemStack rod)` | `double` | private |
| `rollFishWeight(Material type, Rarity rodRarity, ItemStack rod)` | `double` | private |
| `getFishTypeBonus(Material type)` | `int` | private |
| `calculateFishXP(double weight, int typeBonus)` | `int` | private |
| `rollTreasure(Player player)` | `void` | private |
| `rollRelic(Player player)` | `void` | private |
| `isFish(Material mat)` | `boolean` | private |
| `drop(Player player, Material mat, int min, int max)` | `void` | private |
| `randomDouble(double min, double max)` | `double` | private |
| `roundWeight(double value)` | `double` | private |
| `formatWeight(double value)` | `String` | private |
| `formatFishName(Material type)` | `String` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ExpSystem.SkillToggleManager` |
| `ExpSystem.SkillType` |
| `ExpSystem.SkillXPManager` |
| `ItemHandlers.Rarity` |
| `Quests.QuestType` |
| `Utils.Lang` |
| `WorldEvents.FishingEventManager` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
