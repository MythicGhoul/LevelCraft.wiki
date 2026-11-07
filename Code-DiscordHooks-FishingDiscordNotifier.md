# FishingDiscordNotifier — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/DiscordHooks/FishingDiscordNotifier.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/DiscordHooks/FishingDiscordNotifier.java` · **Package:** `DiscordHooks` · **Lines:** 216.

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
| `sendEventStarted(int durationMinutes)` | `void` | public |
| `sendNewBestCatch(Player player, Material fishType, double weight, int catches, int currentRank)` | `void` | public |
| `sendEventEnded(List<FishingEventEntry> sorted, int durationMinutes, int nextEventMinutes)` | `void` | public |
| `sendNoWinners(int durationMinutes, int nextEventMinutes)` | `void` | public |
| `createEmbed(String title, String description, int color)` | `DiscordEmbed` | private |
| `send(DiscordEmbed embed)` | `void` | private |
| `formatWeight(double weight)` | `String` | private |
| `formatFishName(Material type)` | `String` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `WorldEvents.FishingEventManager.FishingEventEntry` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
