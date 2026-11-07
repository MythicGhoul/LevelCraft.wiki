# SlimeSplitScalingListener — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Utils/SlimeSplitScalingListener.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Utils/SlimeSplitScalingListener.java` · **Package:** `Utils` · **Lines:** 186.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onSlimeSplit` | `SlimeSplitEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `LEVEL_MULTIPLIER_PER_SPLIT` | `double` | `0.65D` |
| `HEALTH_MULTIPLIER_PER_SPLIT` | `double` | `0.60D` |
| `MINIMUM_CHILD_LEVEL` | `int` | `1` |

## Persistent data keys

| PDC key |
| --- |
| `mob_level` |
| `slime_split_generation` |
| `levelcraft_boss` |
| `corruption_guardian` |
| `encounter_mob` |
| `ambient_rpg_mob` |
| `ambient_rpg_type` |
| `ambient_rpg_name` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onSlimeSplit(SlimeSplitEvent event)` | `void` | public |
| `spawnReducedChild(Slime parent, Location origin, int childSize, int childLevel, int generation, LivingEntity target)` | `void` | private |
| `getCurrentMaxHealth(Slime child)` | `double` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
