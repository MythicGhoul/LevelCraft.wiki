# Exploration — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/PlayerSkills/Exploration.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/PlayerSkills/Exploration.java` · **Package:** `PlayerSkills` · **Lines:** 655.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onMove` | `PlayerMoveEvent` |
| `onQuit` | `PlayerQuitEvent` |
| `onVehicleMove` | `VehicleMoveEvent` |
| `onVillagerTrade` | `InventoryClickEvent` |
| `onFallDamage` | `EntityDamageEvent` |
| `onJoin2` | `PlayerJoinEvent` |
| `onJoin` | `PlayerJoinEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `BASE_SPEED` | `float` | `0.2f` |
| `MAX_SPEED` | `float` | `0.32f` |
| `DISTANCE_TRIGGER` | `int` | `30` |
| `TRAIL_SUSTENANCE_DISTANCE` | `int` | `300` |
| `PATHFINDER_LIGHT_THRESHOLD` | `int` | `7` |
| `FALL_XP_PER_DAMAGE` | `double` | `4.0` |
| `MIN_FALL_DAMAGE_FOR_XP` | `double` | `2.0` |
| `MAX_FALL_XP` | `int` | `120` |
| `MOUNT_DISTANCE_TRIGGER` | `int` | `100` |
| `MOUNT_XP_MIN` | `int` | `10` |
| `MOUNT_XP_MAX` | `int` | `24` |
| `MAX_MOUNT_DISTANCE_PER_EVENT` | `double` | `25.0` |
| `VILLAGER_TRADE_XP_MIN` | `int` | `8` |
| `VILLAGER_TRADE_XP_MAX` | `int` | `18` |
| `VILLAGER_TRADE_XP_COOLDOWN_MS` | `long` | `250L` |
| `RNG` | `Random` | `new Random()` |

## Persistent data keys

| PDC key |
| --- |
| `rarity` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onMove(PlayerMoveEvent e)` | `void` | public |
| `sendCastBar(Player player, String message)` | `void` | private |
| `applyExplorationXPBonuses(Player player, int xp)` | `int` | private |
| `handleTrailSustenance(Player player, int blocksTravelled)` | `void` | private |
| `applyPathfinderSight(Player player)` | `void` | private |
| `onQuit(PlayerQuitEvent event)` | `void` | public |
| `onVehicleMove(VehicleMoveEvent event)` | `void` | public |
| `onVillagerTrade(InventoryClickEvent event)` | `void` | public |
| `getVillagerTradeXP(ItemStack result)` | `int` | private |
| `isTradeGear(Material material)` | `boolean` | private |
| `hasLevelCraftRarity(ItemStack item)` | `boolean` | private |
| `handleMountedDistanceXP(Player player, UUID id, double distance, Entity vehicle)` | `void` | private |
| `getMountedTravelXP(Entity vehicle)` | `int` | private |
| `isRideableMob(Entity entity)` | `boolean` | private |
| `isRideableVehicle(Entity entity)` | `boolean` | private |
| `horizontalDistance(Location from, Location to)` | `double` | private |
| `randomRange(int min, int max)` | `int` | private |
| `onFallDamage(EntityDamageEvent event)` | `void` | public |
| `calculateFallDamageXP(double damageTaken)` | `int` | private |
| `getFallDamageReduction(Player player, int level)` | `double` | private |
| `onJoin2(PlayerJoinEvent e)` | `void` | public |
| `applySpeedScaling(Player player, int level)` | `void` | public |
| `getSocketSpeedMultiplier(Player player)` | `double` | private |
| `onJoin(PlayerJoinEvent e)` | `void` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ExpSystem.SkillToggleManager` |
| `ExpSystem.SkillType` |
| `ExpSystem.SkillXPManager` |
| `Quests.QuestType` |
| `RankManagement.RankGUI` |
| `RankManagement.RankManager` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
