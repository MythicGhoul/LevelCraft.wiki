# TieredFurnaceListener — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Furnaces/TieredFurnaceListener.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Furnaces/TieredFurnaceListener.java` · **Package:** `Furnaces` · **Lines:** 348.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onCraft` | `CraftItemEvent` |
| `onPlace` | `BlockPlaceEvent` |
| `onOpen` | `PlayerInteractEvent` |
| `onBreak` | `BlockBreakEvent` |
| `onFurnaceStart` | `FurnaceStartSmeltEvent` |
| `onFurnaceSmelt` | `FurnaceSmeltEvent` |
| `onEntityExplode` | `EntityExplodeEvent` |
| `onBlockExplode` | `BlockExplodeEvent` |
| `onPrepareCraft` | `PrepareItemCraftEvent` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onCraft(CraftItemEvent event)` | `void` | public |
| `onPlace(BlockPlaceEvent event)` | `void` | public |
| `onOpen(PlayerInteractEvent event)` | `void` | public |
| `onBreak(BlockBreakEvent event)` | `void` | public |
| `onFurnaceStart(FurnaceStartSmeltEvent event)` | `void` | public |
| `onFurnaceSmelt(FurnaceSmeltEvent event)` | `void` | public |
| `onEntityExplode(EntityExplodeEvent event)` | `void` | public |
| `onBlockExplode(BlockExplodeEvent event)` | `void` | public |
| `getTier(Block block)` | `TieredFurnaceTier` | private |
| `getAllowedResultAmount(Block block, ItemStack result, int bonusAmount)` | `int` | private |
| `dropTieredFurnaceAndContents(Block block, TieredFurnaceTier tier)` | `void` | private |
| `canUseTier(Player player, TieredFurnaceTier tier)` | `boolean` | private |
| `sendLevelRequirement(Player player, TieredFurnaceTier tier, String action)` | `void` | private |
| `roll(double chance)` | `boolean` | private |
| `randomBetween(int min, int max)` | `int` | private |
| `onPrepareCraft(PrepareItemCraftEvent event)` | `void` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ExpSystem.SkillType` |
| `ExpSystem.SkillXPManager` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
