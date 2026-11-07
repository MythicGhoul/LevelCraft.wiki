# RankPathSignListener — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/RankManagement/RankPathSignListener.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/RankManagement/RankPathSignListener.java` · **Package:** `RankManagement` · **Lines:** 558.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onInteract` | `PlayerInteractEvent` |
| `onBreak` | `BlockBreakEvent` |
| `onBlockExplode` | `BlockExplodeEvent` |
| `onEntityExplode` | `EntityExplodeEvent` |

## Configuration paths read directly

| Path |
| --- |
| `Path-Signs` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `handleAdminCommand(CommandSender sender, String[] args)` | `boolean` | public |
| `onInteract(PlayerInteractEvent event)` | `void` | public |
| `onBreak(BlockBreakEvent event)` | `void` | public |
| `onBlockExplode(BlockExplodeEvent event)` | `void` | public |
| `onEntityExplode(EntityExplodeEvent event)` | `void` | public |
| `showDivinePreview(Player player, String rankId)` | `void` | private |
| `playAwakening(Player player, String rankId)` | `void` | private |
| `spawnPathParticles(Player player, String rankId, int amount)` | `void` | private |
| `updateSignText(Sign sign, String rankId)` | `void` | private |
| `registerSign(String rankId, Location location)` | `void` | private |
| `unregister(String rankId)` | `void` | private |
| `isRegistered(String rankId)` | `boolean` | public |
| `getRegisteredRankIds()` | `List<String>` | public |
| `getRegisteredPathNames()` | `List<String>` | public |
| `getRankForLocation(Location location)` | `String` | private |
| `resolveRankId(String input)` | `String` | private |
| `refreshRegisteredSignText()` | `void` | public |
| `sendRegisteredSigns(CommandSender sender)` | `void` | private |
| `sendHelp(CommandSender sender)` | `void` | private |
| `PendingChoice(String rankId, long expiresAt)` | `record` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
