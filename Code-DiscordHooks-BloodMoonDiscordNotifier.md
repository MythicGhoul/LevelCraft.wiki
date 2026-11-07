# BloodMoonDiscordNotifier — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/DiscordHooks/BloodMoonDiscordNotifier.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/DiscordHooks/BloodMoonDiscordNotifier.java` · **Package:** `DiscordHooks` · **Lines:** 191.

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
| `sendEventStarted(World world, long timeLeftSeconds, double chancePercent, int validPlayers)` | `void` | public |
| `sendEventEnded(World world, boolean removedZombies)` | `void` | public |
| `sendHordeSpawned(Player target, int spawned, long nearbyZombies, long timeLeftSeconds)` | `void` | public |
| `createEmbed(String title, String description, int color)` | `DiscordEmbed` | private |
| `send(DiscordEmbed embed)` | `void` | private |
| `formatWorld(World world)` | `String` | private |
| `formatChance(double chance)` | `String` | private |
| `formatSeconds(long seconds)` | `String` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
