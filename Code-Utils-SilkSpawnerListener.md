# SilkSpawnerListener — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Utils/SilkSpawnerListener.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Utils/SilkSpawnerListener.java` · **Package:** `Utils` · **Lines:** 217.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onSpawnerBreak` | `BlockBreakEvent` |
| `onSpawnerPlace` | `BlockPlaceEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `REQUIRED_MINING_LEVEL` | `int` | `20` |

## Persistent data keys

| PDC key |
| --- |
| `silk_spawner_type` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onSpawnerBreak(BlockBreakEvent event)` | `void` | public |
| `onSpawnerPlace(BlockPlaceEvent event)` | `void` | public |
| `createSpawnerItem(JavaPlugin plugin, EntityType type)` | `ItemStack` | public |
| `getSavedSpawnerType(ItemStack item)` | `EntityType` | private |
| `formatEntityName(EntityType type)` | `String` | private |
| `sendActionBar(Player player, String message)` | `void` | private |
| `color(String message)` | `String` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ExpSystem.SkillType` |
| `ExpSystem.SkillXPManager` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
