# FishingEventManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/WorldEvents/FishingEventManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/WorldEvents/FishingEventManager.java` · **Package:** `WorldEvents` · **Lines:** 443.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Configuration paths read directly

| Path |
| --- |
| `Fishing-Event.Minimum-Catch-Weight` |
| `Fishing-Event.Personal-Catch-Message.Enabled` |
| `Fishing-Event.Personal-Catch-Message.Only-New-Best` |
| `Fishing-Event.Rewards.Top-` |
| `Fishing-Event.Messages.Leaderboard.Header` |
| `Fishing-Event.Messages.Leaderboard.Footer` |
| `Fishing-Event.Enabled` |
| `Fishing-Event.Interval-Minutes` |
| `Fishing-Event.Duration-Minutes` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `getInstance()` | `FishingEventManager` | public |
| `start()` | `void` | public |
| `shutdown()` | `void` | public |
| `startEvent()` | `void` | public |
| `endEvent()` | `void` | public |
| `recordCatch(Player player, double weight)` | `void` | public |
| `recordCatch(Player player, Material fishType, double weight)` | `void` | public |
| `rewardTopPlayers(List<FishingEventEntry> sorted)` | `void` | private |
| `broadcastLeaderboard(List<FishingEventEntry> sorted)` | `void` | private |
| `getSortedEntries()` | `List<FishingEventEntry>` | public |
| `getCurrentRank(UUID uuid)` | `int` | private |
| `isActive()` | `boolean` | public |
| `getTimeLeftSeconds()` | `long` | public |
| `getNextStartSeconds()` | `long` | public |
| `isEnabled()` | `boolean` | private |
| `getIntervalMinutes()` | `int` | private |
| `getDurationMinutes()` | `int` | private |
| `getConfig()` | `FileConfiguration` | private |
| `getString(String path, String fallback)` | `String` | private |
| `applyPlaceholders(String text, String playerName, int place, FishingEventEntry entry, Material caughtFishType, double caughtWeight)` | `String` | private |
| `broadcast(String message)` | `void` | private |
| `playGlobalSound(Sound sound, float volume, float pitch)` | `void` | private |
| `colour(String message)` | `String` | private |
| `format(double value)` | `String` | private |
| `formatFishName(Material type)` | `String` | private |
| `recordCatch(Material fishType, double weight)` | `boolean` | public |
| `getUuid()` | `UUID` | public |
| `getLastKnownName()` | `String` | public |
| `getBiggestFishType()` | `Material` | public |
| `getBiggestWeight()` | `double` | public |
| `getCatches()` | `int` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `DiscordHooks.DiscordSRVHook` |
| `DiscordHooks.FishingDiscordNotifier` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
