# AmbientSurfaceMobTask — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/AmbientMobs/AmbientSurfaceMobTask.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/AmbientMobs/AmbientSurfaceMobTask.java` · **Package:** `AmbientMobs` · **Lines:** 193.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Configuration paths read directly

| Path |
| --- |
| `Surface-Creatures.Nearby-Cap` |
| `Surface-Creatures.Cap-Radius` |
| `Goblins.Surface-Weight` |
| `Hobgoblins.Surface-Weight` |
| `Bandits.Surface-Weight` |
| `Bandits.Group-Min` |
| `Bandits.Group-Max` |
| `Bandits.Marauder-Chance` |
| `Surface-Creatures.Min-Distance` |
| `Surface-Creatures.Max-Distance` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `run()` | `void` | public |
| `spawnOne(Location at)` | `void` | private |
| `spawnGoblinGroup(Location origin)` | `void` | private |
| `spawnHobgoblin(Location at)` | `void` | private |
| `spawnBanditGroup(Location origin)` | `void` | private |
| `eligible(Player player)` | `boolean` | private |
| `countNearby(Player player, double radius)` | `int` | private |
| `findSurface(Player player)` | `Location` | private |
| `nearbySurface(Location origin, int radius)` | `Location` | private |
| `surfaceAt(World world, int x, int z)` | `Location` | private |
| `clamp(double value)` | `double` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
