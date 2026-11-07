# BloodMoonEventManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/WorldEvents/BloodMoonEventManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/WorldEvents/BloodMoonEventManager.java` · **Package:** `WorldEvents` · **Lines:** 823.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onNaturalSpawn` | `CreatureSpawnEvent` |
| `onCombust` | `EntityCombustEvent` |
| `onDeath` | `EntityDeathEvent` |

## Persistent data keys

| PDC key |
| --- |
| `blood_moon_zombie` |

## Configuration paths read directly

| Path |
| --- |
| `Blood-Moon.Check-Interval-Ticks` |
| `Blood-Moon.Chance-Percent` |
| `Blood-Moon.Horde.Enabled` |
| `Blood-Moon.Horde.Interval-Seconds` |
| `Blood-Moon.Horde.Initial-Delay-Seconds` |
| `Blood-Moon.Zombies.Remove-On-End` |
| `Blood-Moon.Horde.Max-Zombies-Near-Player-Radius` |
| `Blood-Moon.Horde.Max-Zombies-Near-Player` |
| `Blood-Moon.Horde.Min-Zombies-Per-Player` |
| `Blood-Moon.Horde.Max-Zombies-Per-Player` |
| `Blood-Moon.Horde.Spawn-Radius-Min` |
| `Blood-Moon.Horde.Spawn-Radius-Max` |
| `Blood-Moon.Horde.Spawn-Attempts` |
| `Blood-Moon.Zombies.Display-Name` |
| `Blood-Moon.Zombies.Show-Name` |
| `Blood-Moon.Zombies.Remove-When-Far-Away` |
| `Blood-Moon.Zombies.Baby-Chance-Percent` |
| `Blood-Moon.Zombies.Health` |
| `Blood-Moon.Zombies.Attack-Damage` |
| `Blood-Moon.Zombies.Movement-Speed` |
| `Blood-Moon.Natural-Spawns.Enabled` |
| `Blood-Moon.Natural-Spawns.Only-From-Zombies` |
| `Blood-Moon.Natural-Spawns.Extra-Zombie-Chance-Percent` |
| `Blood-Moon.Natural-Spawns.Extra-Zombie-Min` |
| `Blood-Moon.Natural-Spawns.Extra-Zombie-Max` |
| `Blood-Moon.Zombies.Fireproof` |
| `Blood-Moon.Natural-Spawns.Allowed-Reasons` |
| `Blood-Moon.Horde.Skip-Creative` |
| `Blood-Moon.Horde.Skip-Spectator` |
| `Blood-Moon.Worlds` |
| `Blood-Moon.Clans.Skip-Hordes-For-Players-In-Claims` |
| `Blood-Moon.Clans.Avoid-Claimed-Chunks` |
| `Blood-Moon.Clans.Block-Natural-Extra-Spawns-In-Claims` |
| `Blood-Moon.Enabled` |
| `Blood-Moon.Start-Tick` |
| `Blood-Moon.End-Tick` |
| `Blood-Moon.Debug` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `getInstance()` | `BloodMoonEventManager` | public |
| `start()` | `void` | public |
| `shutdown()` | `void` | public |
| `checkNightRolls()` | `void` | private |
| `checkHordes()` | `void` | private |
| `startBloodMoon(World world, boolean broadcast)` | `void` | public |
| `endBloodMoon(World world, boolean broadcast)` | `void` | public |
| `forceStartAllConfiguredWorlds()` | `void` | public |
| `forceStopAll(boolean broadcast)` | `void` | public |
| `spawnHordeNear(Player player)` | `void` | private |
| `findSpawnLocation(Location center)` | `Location` | private |
| `spawnBloodMoonZombie(Location location)` | `Zombie` | private |
| `onNaturalSpawn(CreatureSpawnEvent event)` | `void` | public |
| `onCombust(EntityCombustEvent event)` | `void` | public |
| `onDeath(EntityDeathEvent event)` | `void` | public |
| `isAllowedSpawnReason(CreatureSpawnEvent.SpawnReason reason)` | `boolean` | private |
| `canTargetPlayer(Player player)` | `boolean` | private |
| `countValidTargets(World world)` | `int` | private |
| `countNearbyZombies(Location location, double radius)` | `long` | private |
| `removeSpawnedZombies(World world)` | `void` | private |
| `isBloodMoonZombie(Entity entity)` | `boolean` | private |
| `isUnsafeGround(Material material)` | `boolean` | private |
| `isWithinBloodMoonWindow(long time)` | `boolean` | private |
| `ticksUntil(long fromTick, long toTick)` | `long` | private |
| `getConfiguredWorlds()` | `List<World>` | private |
| `isBloodMoonActive(World world)` | `boolean` | public |
| `isBloodMoonActive(String worldName)` | `boolean` | public |
| `getActiveWorlds()` | `Set<String>` | public |
| `getTimeLeftSeconds(World world)` | `long` | public |
| `shouldSkipHordeTargetInsideClaim(Player player)` | `boolean` | private |
| `shouldAvoidClaimedChunk(Location location)` | `boolean` | private |
| `shouldBlockNaturalExtraSpawnInsideClaim(Location location)` | `boolean` | private |
| `isClaimed(Location location)` | `boolean` | private |
| `isEnabled()` | `boolean` | private |
| `getStartTick()` | `long` | private |
| `getEndTick()` | `long` | private |
| `clampTick(long tick)` | `long` | private |
| `clampPercent(double value)` | `double` | private |
| `getConfig()` | `FileConfiguration` | private |
| `broadcastConfigured(String path, List<String> fallback, World world)` | `void` | private |
| `applyPlaceholders(String text, World world)` | `String` | private |
| `playWorldSound(World world, String path, Sound fallback, float volume, float pitch)` | `void` | private |
| `playSound(Player player, String path, Sound fallback, float volume, float pitch)` | `void` | private |
| `getSound(String path, Sound fallback)` | `Sound` | private |
| `getAttribute(LivingEntity entity, String... names)` | `AttributeInstance` | private |
| `setAttribute(LivingEntity entity, double value, String... names)` | `void` | private |
| `findAttribute(String... names)` | `Attribute` | private |
| `colour(String message)` | `String` | private |
| `format(double value)` | `String` | private |
| `formatSeconds(long seconds)` | `String` | private |
| `debug(String message)` | `void` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `Clans.ClanManager` |
| `DiscordHooks.BloodMoonDiscordNotifier` |
| `DiscordHooks.DiscordSRVHook` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
