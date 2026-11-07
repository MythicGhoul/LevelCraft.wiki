# LevelCraftBlueMapHook — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/MapIntergration/LevelCraftBlueMapHook.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/MapIntergration/LevelCraftBlueMapHook.java` · **Package:** `MapIntergration` · **Lines:** 345.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `CLANS` | `String` | `"levelcraft_clans"` |
| `CORRUPTION` | `String` | `"levelcraft_corruption"` |
| `SHRINES` | `String` | `"levelcraft_shrines"` |
| `NPCS` | `String` | `"levelcraft_npcs"` |
| `DIAGNOSTICS` | `String` | `"levelcraft_diagnostics"` |

## Configuration paths read directly

| Path |
| --- |
| `Map-Integration.BlueMap.` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onEnable(BlueMapAPI instance)` | `void` | private |
| `refreshSoon()` | `void` | public |
| `refreshAll()` | `void` | public |
| `countMarkers(MarkerSet set)` | `int` | private |
| `buildSets(World world)` | `Map<String, MarkerSet>` | private |
| `rectangle(World world, String label, String detail, double minX, double minZ, double maxX, double maxZ, int color, double fill, double border)` | `ShapeMarker` | private |
| `point(String label, String detail, Location pos)` | `POIMarker` | private |
| `markerSet(String label, boolean hidden)` | `MarkerSet` | private |
| `option(String path, boolean defaultValue)` | `boolean` | private |
| `opacity(String path, double defaultValue)` | `double` | private |
| `corruptionColor(int level)` | `int` | private |
| `html(String value)` | `String` | public |
| `shutdown()` | `void` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `Clans.ClanData` |
| `Corruption.CorruptionData` |
| `Corruption.CorruptionManager` |
| `NPCSystems.VillagerShopNPC` |
| `Structures.ShrineManager` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
