# RaceSignListener — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/RaceSystems/RaceSignListener.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/RaceSystems/RaceSignListener.java` · **Package:** `RaceSystems` · **Lines:** 451.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onInteract` | `PlayerInteractEvent` |
| `onBreak` | `BlockBreakEvent` |
| `onSignChange` | `SignChangeEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `CONFIRMATION_WINDOW_MS` | `long` | `12_000L` |
| `CONFIRMATION_WINDOW_TICKS` | `long` | `20L * 12L` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `handleAdminCommand(CommandSender sender, String[] args)` | `boolean` | public |
| `getRegisteredRaceIds()` | `List<String>` | public |
| `reloadRegisteredSigns()` | `void` | public |
| `onInteract(PlayerInteractEvent event)` | `void` | public |
| `previewRace(Player player, RaceType race)` | `void` | private |
| `onBreak(BlockBreakEvent event)` | `void` | public |
| `onSignChange(SignChangeEvent event)` | `void` | public |
| `handleAdmin(CommandSender sender, String[] args)` | `boolean` | private |
| `sendHelp(CommandSender sender)` | `void` | private |
| `sendList(CommandSender sender)` | `void` | private |
| `registerSign(Block block, RaceType race)` | `void` | private |
| `unregisterAt(Block block)` | `void` | private |
| `removeSignsForRace(RaceType race)` | `int` | private |
| `reloadData()` | `void` | private |
| `updateAllSigns()` | `void` | private |
| `updateSign(Sign sign, RaceType race)` | `void` | private |
| `clearPhysicalSign(RegisteredRaceSign registered)` | `void` | private |
| `saveData()` | `void` | private |
| `locationKey(Block block)` | `String` | private |
| `PendingRaceConfirmation(RaceType race, long expiresAt)` | `record` | private |
| `RegisteredRaceSign(String id, String world, int x, int y, int z, RaceType race)` | `record` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
