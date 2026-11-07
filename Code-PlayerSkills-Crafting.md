# Crafting — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/PlayerSkills/Crafting.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/PlayerSkills/Crafting.java` · **Package:** `PlayerSkills` · **Lines:** 541.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onCraft` | `CraftItemEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `RNG` | `Random` | `new Random()` |
| `MASTERWORK_COOLDOWNS` | `HashMap<UUID, Long>` | `new HashMap<>()` |
| `MASTERWORK_COOLDOWN_MS` | `long` | `30000L` |

## Configuration paths read directly

| Path |
| --- |
| `Crafting-EXP.Netherite` |
| `Crafting-EXP.Diamond` |
| `Crafting-EXP.Iron` |
| `Crafting-EXP.Gold` |
| `Crafting-EXP.Stone` |
| `Crafting-EXP.Wood` |
| `Crafting-EXP.Leather` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `handleCraftingXP(Player player, ItemStack craftedItem, int multiplier)` | `void` | public |
| `getMaxCraftAmount(CraftingInventory inv)` | `int` | private |
| `onCraft(CraftItemEvent event)` | `void` | public |
| `run()` | `void` | public |
| `run()` | `void` | public |
| `applyEarlyCraftingPerks(Player player, ItemStack result, ItemStack[] matrixSnapshot, int multiplier, boolean rarityItem)` | `void` | private |
| `rollFineAssemblyReward(Player player)` | `void` | private |
| `sendCastBar(Player player, String message)` | `void` | private |
| `isAllowedCraftClick(CraftItemEvent event)` | `boolean` | private |
| `isUnsafeRewardRecipe(ItemStack result, ItemStack[] matrix)` | `boolean` | private |
| `isDuplicateRewardBlocked(ItemStack result, ItemStack[] matrix)` | `boolean` | private |
| `isStorageBlock(Material mat)` | `boolean` | private |
| `isReversibleMaterial(Material mat)` | `boolean` | private |
| `isShulkerBox(Material type)` | `boolean` | private |
| `isToolArmorOrWeapon(Material type)` | `boolean` | private |
| `consumeIngredients(CraftingInventory inv, int crafts)` | `void` | private |
| `getCraftingXP(ItemStack item)` | `int` | private |
| `cloneMatrix(ItemStack[] matrix)` | `ItemStack[]` | private |
| `getRefundMaterial(ItemStack[] matrix)` | `ItemStack` | private |
| `canUseMasterwork(Player player)` | `boolean` | private |
| `rollMasterworkReward(Player player)` | `void` | private |
| `give(Player player, Material mat, int min, int max)` | `void` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ExpSystem.MilestoneManager` |
| `ExpSystem.SkillType` |
| `ExpSystem.SkillXPManager` |
| `ItemHandlers.LevelCraftRepairListener` |
| `ItemHandlers.RarityApplier` |
| `Quests.QuestType` |
| `Utils.Lang` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
