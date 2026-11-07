# SurfaceSlimeTask — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/AmbientMobs/SurfaceSlimeTask.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/AmbientMobs/SurfaceSlimeTask.java` · **Package:** `AmbientMobs` · **Lines:** 100.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Configuration paths read directly

| Path |
| --- |
| `Surface-Slimes.Attempt-Chance-Per-Player` |
| `Surface-Slimes.Nearby-Cap` |
| `Surface-Slimes.Min-Size` |
| `Surface-Slimes.Max-Size` |
| `Surface-Slimes.Min-Distance` |
| `Surface-Slimes.Max-Distance` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `run()` | `void` | public |
| `eligible(Player player)` | `boolean` | private |
| `countNearbyAmbientSlimes(Player player, double radius)` | `int` | private |
| `findSurface(Player player)` | `Location` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
