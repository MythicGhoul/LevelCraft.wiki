# NametagManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Utils/NametagManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Utils/NametagManager.java` · **Package:** `Utils` · **Lines:** 610.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onJoin` | `PlayerJoinEvent` |
| `onRespawn` | `PlayerRespawnEvent` |
| `onChangedWorld` | `PlayerChangedWorldEvent` |
| `onDeath` | `PlayerDeathEvent` |
| `onQuit` | `PlayerQuitEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `CFG` | `String` | `"Nametags."` |
| `LEGACY_FORMAT` | `String` | `"[%levelcraft_total_level%] {rank} {name} [%levelcraft_health%❤]"` |
| `DEFAULT_NAME_FORMAT` | `String` | `"{name} {rank}"` |
| `DEFAULT_STATS_FORMAT` | `String` | `"Lv. {level} • {health_color}{health}❤"` |

## Persistent data keys

| PDC key |
| --- |
| `nametag_stats_display` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `reload()` | `void` | public |
| `shutdown()` | `void` | public |
| `stopTask()` | `void` | private |
| `getGuildRank(Player player)` | `String` | public |
| `getGuildRankDisplay(Player player)` | `String` | public |
| `getCachedGuildRank(Player player)` | `String` | public |
| `permissionProvider()` | `Permission` | private |
| `resolveGroup(Player player)` | `String` | private |
| `knownGroup(String group)` | `boolean` | private |
| `canonicalGroup(String group)` | `String` | private |
| `findKey(String group)` | `String` | private |
| `rankBadge(String group)` | `String` | private |
| `refreshAll()` | `void` | private |
| `buildTag(Player player)` | `TagData` | private |
| `healthColour(double current, double maximum)` | `String` | private |
| `resolveVariables(Player player, String value, int level, int hp, int maxHP, String group, String healthColor)` | `String` | private |
| `eligibleTarget(Player target)` | `boolean` | private |
| `heightOffset()` | `double` | private |
| `displayLocation(Player target)` | `Location` | private |
| `updateStatsDisplay(Player target, String rendered)` | `void` | private |
| `updateStatsVisibility(Player viewer, Player target)` | `void` | private |
| `followPlayers()` | `void` | private |
| `removeStatsDisplay(UUID id)` | `void` | private |
| `removeAllStatsDisplays()` | `void` | private |
| `cleanupOrphanDisplays()` | `void` | private |
| `apply(Scoreboard board, Player target, Parts parts)` | `void` | private |
| `borrowedFor(Scoreboard board, String entry)` | `BorrowedTeam` | private |
| `decorateSoloTeam(Scoreboard board, Team team, String entry, Parts parts)` | `void` | private |
| `releaseBorrowed(Scoreboard board, String entry)` | `void` | private |
| `clearBoard(Scoreboard board)` | `void` | private |
| `clearOurTeams()` | `void` | private |
| `onJoin(PlayerJoinEvent event)` | `void` | public |
| `onRespawn(PlayerRespawnEvent event)` | `void` | public |
| `onChangedWorld(PlayerChangedWorldEvent event)` | `void` | public |
| `onDeath(PlayerDeathEvent event)` | `void` | public |
| `onQuit(PlayerQuitEvent event)` | `void` | public |
| `Parts(String prefix, String suffix)` | `record` | private |
| `TagData(Parts name, String statsLine)` | `record` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ExpSystem.SkillXPManager` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
