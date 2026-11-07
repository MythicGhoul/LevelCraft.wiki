# ClanProtectionListener — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Clans/ClanProtectionListener.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Clans/ClanProtectionListener.java` · **Package:** `Clans` · **Lines:** 482.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onCombat` | `EntityDamageByEntityEvent` |
| `onQuit` | `PlayerQuitEvent` |
| `onBreak` | `BlockBreakEvent` |
| `onPlace` | `BlockPlaceEvent` |
| `onInteract` | `PlayerInteractEvent` |
| `onBucketEmpty` | `PlayerBucketEmptyEvent` |
| `onBucketFill` | `PlayerBucketFillEvent` |
| `onPistonExtend` | `BlockPistonExtendEvent` |
| `onPistonRetract` | `BlockPistonRetractEvent` |
| `onLiquidFlow` | `BlockFromToEvent` |
| `onFireSpread` | `BlockSpreadEvent` |
| `onBlockBurn` | `BlockBurnEvent` |
| `onBlockIgnite` | `BlockIgniteEvent` |
| `onRedstone` | `BlockRedstoneEvent` |
| `onExplode` | `BlockExplodeEvent` |
| `onEntityExplode` | `EntityExplodeEvent` |
| `onHostileMobSpawn` | `CreatureSpawnEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `CLAIM_BYPASS_PERMISSION` | `String` | `"lc.clans.admin.bypass"` |
| `COMBAT_WARNING_COOLDOWN_MS` | `long` | `2000L` |

## Configuration paths read directly

| Path |
| --- |
| `Prefix` |
| `Clan-System.Protection.Block-Break` |
| `Clan-System.Protection.Block-Place` |
| `Clan-System.Protection.Interact` |
| `Clan-System.Protection.Buckets` |
| `Clan-System.Protection.Explosions` |
| `Clan-System.Protection.PvP` |
| `Clan-System.Protection.PvE` |
| `Clan-System.Protection.Hostile-Mob-Spawning` |
| `Clan-System.Protection.Hostile-Mob-Spawning-Block-All-Reasons` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `prefix()` | `String` | private |
| `hasClaimBypass(Player player)` | `boolean` | private |
| `sameClan(ClanData a, ClanData b)` | `boolean` | private |
| `isGlobalProtectionEnabled(ClanFlag flag)` | `boolean` | private |
| `canUse(Player player, Chunk chunk, ClanFlag flag)` | `boolean` | private |
| `deny(Player player)` | `void` | private |
| `denyFlag(Player player, ClanFlag flag)` | `void` | private |
| `deny(Player player, Chunk chunk, ClanFlag flag)` | `void` | private |
| `onCombat(EntityDamageByEntityEvent event)` | `void` | public |
| `isMobOrCreature(Entity entity)` | `boolean` | private |
| `resolveCombatAttacker(Entity damager)` | `Entity` | private |
| `combatDisabledAt(Entity entity, ClanFlag flag)` | `boolean` | private |
| `warnCombatFlag(Player player, ClanFlag flag)` | `void` | private |
| `onQuit(PlayerQuitEvent event)` | `void` | public |
| `onBreak(BlockBreakEvent event)` | `void` | public |
| `onPlace(BlockPlaceEvent event)` | `void` | public |
| `onInteract(PlayerInteractEvent event)` | `void` | public |
| `onBucketEmpty(PlayerBucketEmptyEvent event)` | `void` | public |
| `onBucketFill(PlayerBucketFillEvent event)` | `void` | public |
| `onPistonExtend(BlockPistonExtendEvent event)` | `void` | public |
| `onPistonRetract(BlockPistonRetractEvent event)` | `void` | public |
| `shouldCancelPiston(Block pistonBlock, java.util.List<Block> movedBlocks, BlockFace direction, boolean extending)` | `boolean` | private |
| `affectsProtectedClaim(ClanData actorOwner, Chunk affectedChunk)` | `boolean` | private |
| `onLiquidFlow(BlockFromToEvent event)` | `void` | public |
| `onFireSpread(BlockSpreadEvent event)` | `void` | public |
| `onBlockBurn(BlockBurnEvent event)` | `void` | public |
| `onBlockIgnite(BlockIgniteEvent event)` | `void` | public |
| `shouldCancelNaturalSpread(Block source, Block target, ClanFlag flag)` | `boolean` | private |
| `onRedstone(BlockRedstoneEvent event)` | `void` | public |
| `onExplode(BlockExplodeEvent event)` | `void` | public |
| `onEntityExplode(EntityExplodeEvent event)` | `void` | public |
| `onHostileMobSpawn(CreatureSpawnEvent event)` | `void` | public |
| `shouldBlockHostileSpawnReason(CreatureSpawnEvent.SpawnReason reason)` | `boolean` | private |
| `isHostileMob(Entity entity)` | `boolean` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
