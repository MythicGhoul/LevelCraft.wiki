# RaceSelectionEffects — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/RaceSystems/RaceSelectionEffects.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/RaceSystems/RaceSelectionEffects.java` · **Package:** `RaceSystems` · **Lines:** 264.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `DURATION_STEPS` | `int` | `24` |
| `PERIOD_TICKS` | `long` | `2L` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `play(Player player, RaceType race)` | `void` | public |
| `run()` | `void` | public |
| `human(Location base, int step)` | `void` | private |
| `elf(Location base, int step)` | `void` | private |
| `dwarf(Location base, int step)` | `void` | private |
| `beastkin(Location base, int step)` | `void` | private |
| `infernal(Location base, int step)` | `void` | private |
| `celestial(Location base, int step)` | `void` | private |
| `finish(Location base, RaceType race)` | `void` | private |
| `point(Location base, double angle, double radius, double y)` | `Location` | private |
| `spawnDust(World world, Location location, Color color, float size)` | `void` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
