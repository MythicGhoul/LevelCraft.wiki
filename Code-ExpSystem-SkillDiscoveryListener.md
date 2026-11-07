# SkillDiscoveryListener — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/ExpSystem/SkillDiscoveryListener.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/ExpSystem/SkillDiscoveryListener.java` · **Package:** `ExpSystem` · **Lines:** 457.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onJoin` | `PlayerJoinEvent` |
| `onQuit` | `PlayerQuitEvent` |
| `onMove` | `PlayerMoveEvent` |
| `onBlockBreak` | `BlockBreakEvent` |
| `onFish` | `PlayerFishEvent` |
| `onEntityDeath` | `EntityDeathEvent` |
| `onCraft` | `CraftItemEvent` |
| `onSmith` | `SmithItemEvent` |
| `onFurnaceExtract` | `FurnaceExtractEvent` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onJoin(PlayerJoinEvent event)` | `void` | public |
| `onQuit(PlayerQuitEvent event)` | `void` | public |
| `onMove(PlayerMoveEvent event)` | `void` | public |
| `discoverBiome(Player player, Biome biome)` | `void` | private |
| `getBiomeDiscoveryXP(String biome)` | `int` | private |
| `onBlockBreak(BlockBreakEvent event)` | `void` | public |
| `handleMining(Player player, Material material)` | `void` | private |
| `handleWoodcutting(Player player, Material material)` | `void` | private |
| `handleExcavation(Player player, Material material)` | `void` | private |
| `handleFarming(Player player, BlockBreakEvent event)` | `void` | private |
| `isFullyGrown(BlockBreakEvent event)` | `boolean` | private |
| `onFish(PlayerFishEvent event)` | `void` | public |
| `onEntityDeath(EntityDeathEvent event)` | `void` | public |
| `handleCombatKill(Player player, EntityType type)` | `void` | private |
| `handleHuntingKill(Player player, EntityType type)` | `void` | private |
| `combat(Player player, EntityType type, int xp)` | `void` | private |
| `hunting(Player player, EntityType type, int xp)` | `void` | private |
| `onCraft(CraftItemEvent event)` | `void` | public |
| `onSmith(SmithItemEvent event)` | `void` | public |
| `onFurnaceExtract(FurnaceExtractEvent event)` | `void` | public |
| `discover(Player player, SkillType skill, String id, String title, int xp)` | `void` | private |
| `pretty(String raw)` | `String` | private |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
