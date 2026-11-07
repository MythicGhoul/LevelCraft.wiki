# CorruptionCommands — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Corruption/CorruptionCommands.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Corruption/CorruptionCommands.java` · **Package:** `Corruption` · **Lines:** 746.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `RANDOM_LOCATION_ATTEMPTS` | `int` | `500` |
| `WORLD_BORDER_BUFFER_BLOCKS` | `int` | `128` |
| `CLAN_SAFE_RADIUS_BLOCKS` | `int` | `1000` |
| `CLAN_SAFE_RADIUS_SQUARED` | `double` | `CLAN_SAFE_RADIUS_BLOCKS * CLAN_SAFE_RADIUS_BLOCKS` |

## Configuration paths read directly

| Path |
| --- |
| `Corruption.Natural-Outbreaks.World` |
| `Corruption.Natural-Outbreaks.Min-Distance-From-Spawn` |
| `Corruption.Natural-Outbreaks.Max-Distance-From-Spawn` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `handle(CommandSender sender, String[] args)` | `boolean` | public |
| `findRandomOutbreakLocation(World world)` | `Location` | private |
| `isSafeOutbreakLocation(Location location)` | `boolean` | private |
| `isInsideWorldBorderWithBuffer(Location location, int buffer)` | `boolean` | private |
| `isWithinClanSafeZone(Location location)` | `boolean` | private |
| `isNearClanHome(FileConfiguration clansFile, String basePath, String worldName, Location location)` | `boolean` | private |
| `isNearClanClaim(FileConfiguration clansFile, String basePath, String worldName, Location location)` | `boolean` | private |
| `createCoreWeaponByName(String input, int level)` | `ItemStack` | private |
| `giveOrDrop(Player player, ItemStack item)` | `void` | private |
| `sendHelp(CommandSender sender)` | `void` | private |
| `tabComplete(String[] args)` | `List<String>` | public |
| `getLevelCompletions()` | `List<String>` | private |
| `getWeaponCompletions()` | `List<String>` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ItemHandlers.CorruptionCoreWeapons` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
