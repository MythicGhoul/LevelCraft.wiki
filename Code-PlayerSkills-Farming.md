# Farming — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/PlayerSkills/Farming.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/PlayerSkills/Farming.java` · **Package:** `PlayerSkills` · **Lines:** 1014.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onCropHarvest` | `BlockBreakEvent` |
| `onShearSheep` | `PlayerShearEntityEvent` |
| `onMilkCow` | `PlayerInteractEntityEvent` |
| `onAnimalBreed` | `EntityBreedEvent` |
| `onCookingExtract` | `FurnaceExtractEvent` |
| `onCampfireFoodPlace` | `PlayerInteractEvent` |
| `onCampfireCook` | `BlockCookEvent` |
| `onTrackedCampfireBreak` | `BlockBreakEvent` |
| `onFarmingFoodCraft` | `CraftItemEvent` |
| `onCropPlant` | `PlayerInteractEvent` |
| `onPlantCrop` | `BlockPlaceEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `XP_SHEAR_SHEEP_MIN` | `int` | `10` |
| `XP_SHEAR_SHEEP_MAX` | `int` | `20` |
| `XP_MILK_COW_MIN` | `int` | `7` |
| `XP_MILK_COW_MAX` | `int` | `15` |
| `XP_BREED_DEFAULT_MIN` | `int` | `15` |
| `XP_BREED_DEFAULT_MAX` | `int` | `25` |

## Configuration paths read directly

| Path |
| --- |
| `Farming.Crop-Requirements.` |
| `Farming.Crops.` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onCropHarvest(BlockBreakEvent event)` | `void` | public |
| `sendCastBar(Player player, String message)` | `void` | private |
| `onShearSheep(PlayerShearEntityEvent event)` | `void` | public |
| `onMilkCow(PlayerInteractEntityEvent event)` | `void` | public |
| `onAnimalBreed(EntityBreedEvent event)` | `void` | public |
| `randomRange(int min, int max)` | `int` | private |
| `onCookingExtract(FurnaceExtractEvent event)` | `void` | public |
| `onCampfireFoodPlace(PlayerInteractEvent event)` | `void` | public |
| `onCampfireCook(BlockCookEvent event)` | `void` | public |
| `onTrackedCampfireBreak(BlockBreakEvent event)` | `void` | public |
| `onFarmingFoodCraft(CraftItemEvent event)` | `void` | public |
| `getFarmingCookingXP(Material material)` | `int` | private |
| `isFarmingCookableInput(Material material)` | `boolean` | private |
| `isCookingBlockEnabled(Material material)` | `boolean` | private |
| `isCampfire(Material material)` | `boolean` | private |
| `hasFreeCampfireSlot(Block block)` | `boolean` | private |
| `pollCampfireOwner(Block block)` | `UUID` | private |
| `blockKey(Block block)` | `String` | private |
| `getCraftedFoodAmount(CraftItemEvent event)` | `int` | private |
| `getPossibleCrafts(ItemStack[] matrix)` | `int` | private |
| `getInventorySpaceForResult(Player player, ItemStack result)` | `int` | private |
| `getFarmingCraftXP(Material material)` | `int` | private |
| `getBreedingXP(EntityType type)` | `int` | private |
| `onCropPlant(PlayerInteractEvent event)` | `void` | public |
| `harvestNearbyCrops(Block origin, Material cropType, Player player)` | `void` | private |
| `onPlantCrop(BlockPlaceEvent event)` | `void` | public |
| `tryEarlyAutoReplant(Block block, Material harvestedCrop, Player player)` | `void` | private |
| `boostCropAge(Block block)` | `void` | private |
| `getSeedFromCrop(Material crop)` | `Material` | private |
| `tryAutoReplant(Block block, Material harvestedCrop, Player player)` | `void` | private |
| `hasRequiredReplantSupport(Block block, Material harvestedCrop)` | `boolean` | private |
| `getReplantItem(Material harvestedCrop)` | `Material` | private |
| `getReplantCrop(Material harvestedCrop)` | `Material` | private |
| `removeOneFromInventory(Player player, Material material)` | `boolean` | private |
| `rollBonusHarvest(Block block, Material type)` | `void` | private |
| `rollBlessedHarvest(Block block, Material type)` | `void` | private |
| `handleFarmingXP(Player player, Block block)` | `void` | public |
| `getFarmingXP(Block block)` | `int` | private |
| `isCrop(Material material)` | `boolean` | private |
| `isMatureCrop(Block block)` | `boolean` | private |
| `isSameCropType(Material found, Material original)` | `boolean` | private |
| `getAdjacentCrops(Block block)` | `List<Block>` | private |
| `drop(Block block, Material mat, int min, int max)` | `void` | private |
| `getCropFromSeed(Material seed)` | `Material` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ExpSystem.MilestoneManager` |
| `ExpSystem.SkillToggleManager` |
| `ExpSystem.SkillType` |
| `ExpSystem.SkillXPManager` |
| `Quests.QuestType` |
| `Utils.Lang` |
| `Utils.PlacedBlockTracker` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
