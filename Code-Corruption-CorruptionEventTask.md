# CorruptionEventTask — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Corruption/CorruptionEventTask.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Corruption/CorruptionEventTask.java` · **Package:** `Corruption` · **Lines:** 319.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `CLAN_SAFE_RADIUS_BLOCKS` | `int` | `1000` |
| `CLAN_SAFE_RADIUS_SQUARED` | `double` | `CLAN_SAFE_RADIUS_BLOCKS * (double) CLAN_SAFE_RADIUS_BLOCKS` |
| `WORLD_BORDER_BUFFER_BLOCKS` | `int` | `128` |
| `HARD_LOCATION_ATTEMPTS` | `int` | `500` |

## Configuration paths read directly

| Path |
| --- |
| `Corruption.Enabled` |
| `Corruption.Natural-Outbreaks.Enabled` |
| `Corruption.Natural-Outbreaks.Interval-Minutes` |
| `Corruption.Natural-Outbreaks.Chance` |
| `Corruption.Natural-Outbreaks.Max-Active-Corruptions` |
| `Corruption.Natural-Outbreaks.World` |
| `Corruption.Natural-Outbreaks.Min-Distance-From-Spawn` |
| `Corruption.Natural-Outbreaks.Max-Distance-From-Spawn` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `start()` | `void` | public |
| `tryStartOutbreak()` | `void` | private |
| `findOutbreakLocation(World world)` | `Location` | private |
| `isSafeOutbreakLocation(Location loc)` | `boolean` | private |
| `isWithinClanSafeZone(Location loc)` | `boolean` | private |
| `isNearClanHome(FileConfiguration clansConfig, String path, String worldName, Location loc)` | `boolean` | private |
| `isNearClanClaim(FileConfiguration clansConfig, String path, String worldName, Location loc)` | `boolean` | private |
| `generateUniqueCoreId()` | `String` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
