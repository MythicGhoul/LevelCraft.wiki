# QuestListener — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Quests/QuestListener.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Quests/QuestListener.java` · **Package:** `Quests` · **Lines:** 729.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onPlayerKill` | `PlayerDeathEvent` |
| `onMobKill` | `EntityDeathEvent` |
| `onBlockBreak` | `BlockBreakEvent` |
| `onCraft` | `CraftItemEvent` |
| `onSmith` | `SmithItemEvent` |
| `onSmeltExtract` | `FurnaceExtractEvent` |
| `onFish` | `PlayerFishEvent` |
| `onPickup` | `EntityPickupItemEvent` |
| `onDoorOpen` | `PlayerInteractEvent` |
| `onMove` | `PlayerMoveEvent` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onPlayerKill(PlayerDeathEvent event)` | `void` | public |
| `onMobKill(EntityDeathEvent event)` | `void` | public |
| `onBlockBreak(BlockBreakEvent event)` | `void` | public |
| `onCraft(CraftItemEvent event)` | `void` | public |
| `onSmith(SmithItemEvent event)` | `void` | public |
| `onSmeltExtract(FurnaceExtractEvent event)` | `void` | public |
| `onFish(PlayerFishEvent event)` | `void` | public |
| `onPickup(EntityPickupItemEvent event)` | `void` | public |
| `onDoorOpen(PlayerInteractEvent event)` | `void` | public |
| `onMove(PlayerMoveEvent event)` | `void` | public |
| `getCustomItemQuestTargets(Set<String> targets)` | `Set<String>` | private |
| `getCraftResult(CraftItemEvent event)` | `ItemStack` | private |
| `calculateCraftAmount(CraftItemEvent event, ItemStack result)` | `int` | private |
| `isLog(Material material)` | `boolean` | private |
| `isMatureCrop(Block block)` | `boolean` | private |
| `isDiggable(Material material)` | `boolean` | private |
| `isSmithingCraftResult(Material material)` | `boolean` | private |
| `isMineable(Material material)` | `boolean` | private |
| `getBossId(LivingEntity entity)` | `String` | private |
| `getCorruptionCoreTarget(Entity entity)` | `CoreTarget` | private |
| `getCorruptionCoreTarget(Block block)` | `CoreTarget` | private |
| `normalizeEntityNameOrType(LivingEntity entity)` | `String` | private |
| `getPdcString(PersistentDataContainer container, String... keys)` | `String` | private |
| `getPdcInteger(PersistentDataContainer container, String... keys)` | `Integer` | private |
| `hasPdcFlag(PersistentDataContainer container, String... keys)` | `boolean` | private |
| `getMetadataString(Entity entity, String... keys)` | `String` | private |
| `getMetadataInteger(Entity entity, String... keys)` | `Integer` | private |
| `hasMetadata(Entity entity, String... keys)` | `boolean` | private |
| `normalizeTarget(String input)` | `String` | private |
| `parseInt(String input)` | `Integer` | private |
| `resolvePlugin()` | `Plugin` | private |
| `CoreTarget(String id, int level)` | `record` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
