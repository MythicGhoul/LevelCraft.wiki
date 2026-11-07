# OnboardingManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/OnboardingSystem/OnboardingManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/OnboardingSystem/OnboardingManager.java` · **Package:** `OnboardingSystem` · **Lines:** 626.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Configuration paths read directly

| Path |
| --- |
| `Onboarding.Promote-Command` |
| `Onboarding.Enabled` |
| `Onboarding.Bypass-Permission` |
| `Onboarding.Messages.Completed` |
| `Onboarding.Messages.Race-Blocked` |
| `Onboarding.Messages.Path-Blocked` |
| `Onboarding.Reset-Command` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `getConfigKey()` | `String` | public |
| `getDisplayName()` | `String` | public |
| `fromInput(String input)` | `AreaType` | public |
| `init(Main main)` | `void` | public |
| `ensureDefaults()` | `void` | public |
| `setIfMissing(FileConfiguration config, String path, Object value)` | `boolean` | private |
| `isEnabled()` | `boolean` | public |
| `hasBypass(Player player)` | `boolean` | public |
| `isComplete(Player player)` | `boolean` | public |
| `initialiseNewPlayer(Player player)` | `void` | public |
| `setComplete(Player player, boolean complete)` | `void` | public |
| `hasChosenRace(Player player)` | `boolean` | public |
| `hasChosenPath(Player player)` | `boolean` | public |
| `hasFinishedChoices(Player player)` | `boolean` | public |
| `getExpectedArea(Player player)` | `AreaType` | public |
| `completeOnboarding(Player player)` | `void` | public |
| `forceCompleteOnboarding(Player player)` | `void` | public |
| `resetPlayer(Player player)` | `void` | public |
| `dispatchConfiguredCommand(String path, String fallback, Player player)` | `void` | private |
| `isRegionConfigured(AreaType area)` | `boolean` | public |
| `areAllRegionsConfigured()` | `boolean` | public |
| `isInside(AreaType area, Location location)` | `boolean` | public |
| `getAreaContaining(Location location)` | `AreaType` | public |
| `setCorner(AreaType area, String id, Location location)` | `void` | public |
| `setReturnLocation(AreaType area, Location location)` | `void` | public |
| `getReturnLocation(AreaType area)` | `Location` | public |
| `getCorner(AreaType area, String id)` | `Location` | private |
| `areaBase(AreaType area)` | `String` | private |
| `getBlockedMessage(AreaType area)` | `String` | public |
| `isRegionConfigured()` | `boolean` | public |
| `isInside(Location location)` | `boolean` | public |
| `setCorner(String id, Location location)` | `void` | public |
| `setReturnLocation(Location location)` | `void` | public |
| `getReturnLocation()` | `Location` | public |
| `getBlockedMessage()` | `String` | public |
| `handleAdminCommand(CommandSender sender, String[] args)` | `boolean` | public |
| `handleAreaCommand(CommandSender sender, String[] args, AreaType area)` | `boolean` | private |
| `sendInfo(CommandSender sender)` | `void` | private |
| `sendAreaInfo(CommandSender sender, AreaType area)` | `void` | private |
| `sendAreaUsage(CommandSender sender, AreaType area)` | `void` | private |
| `sendUsage(CommandSender sender)` | `void` | private |
| `playerPath(Player player, String key)` | `String` | private |
| `formatLocation(Location location)` | `String` | private |
| `colour(String input)` | `String` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `RaceSystems.RaceManager` |
| `RankManagement.RankManager` |
| `Utils.StatsConfig` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
