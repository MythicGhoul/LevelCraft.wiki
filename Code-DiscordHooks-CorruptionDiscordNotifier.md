# CorruptionDiscordNotifier — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/DiscordHooks/CorruptionDiscordNotifier.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/DiscordHooks/CorruptionDiscordNotifier.java` · **Package:** `DiscordHooks` · **Lines:** 437.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `isEnabled()` | `boolean` | public |
| `getWebhookUrl()` | `String` | private |
| `enabled(String section, boolean def)` | `boolean` | private |
| `title(String section, String def)` | `String` | private |
| `color(String section, String def)` | `int` | private |
| `sendTest(Player player)` | `void` | public |
| `sendOutbreak(Location location, int coreLevel, int infectedChunks, boolean natural)` | `void` | public |
| `sendLevelIncreased(Location location, int oldLevel, int newLevel)` | `void` | public |
| `sendSpreadUpdate(Location location, int infectedChunks, int coreLevel)` | `void` | public |
| `sendSpreadUpdate(Location location, int infectedChunks, int coreLevel, int approxRadius)` | `void` | public |
| `sendGuardianAwakened(Location location, LivingEntity guardian, int coreLevel)` | `void` | public |
| `sendGuardianDefeated(Location location, Player killer, String guardianName)` | `void` | public |
| `sendGuardianDefeated(Location location, Player killer, String guardianName, int coreLevel)` | `void` | public |
| `sendCleansingStarted(Location location, Player player, int coreLevel, boolean guardianDefeated)` | `void` | public |
| `sendCleansingCompleted(Location location, Player player, int coreLevel, long durationMillis)` | `void` | public |
| `sendCleansingCompleted(Location location, Player player, int coreLevel, long durationMillis, int restoredChunks)` | `void` | public |
| `sendCleansingFailed(Location location, Player player, String reason)` | `void` | public |
| `sendCleansingFailed(Location location, Player player, String reason, int coreLevel)` | `void` | public |
| `sendHiveStageChange(String oldStage, String newStage, int globalCorruption, int activeCores, int strongestCoreLevel, boolean escalated)` | `void` | public |
| `sendCorruptionStormStarted(Location location, String hiveStage, int radius, long durationSeconds, int globalCorruption, int activeCores)` | `void` | public |
| `sendCorruptionStormEnded(Location location, String hiveStage, boolean hiveWeakened, long durationMillis, int globalCorruption, int activeCores)` | `void` | public |
| `createEmbed(String title, String description, int color)` | `DiscordEmbed` | private |
| `addLocation(DiscordEmbed embed, Location location)` | `void` | private |
| `addCoreLevel(DiscordEmbed embed, int coreLevel)` | `void` | private |
| `formatLocation(Location location)` | `String` | private |
| `getLocationKey(Location location)` | `String` | private |
| `cleanName(String name, String fallback)` | `String` | private |
| `safeStage(String stage)` | `String` | private |
| `formatHealth(double health, double maxHealth)` | `String` | private |
| `formatDuration(long millis)` | `String` | private |
| `send(DiscordEmbed embed)` | `void` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
