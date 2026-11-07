# AmbientMobManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/AmbientMobs/AmbientMobManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/AmbientMobs/AmbientMobManager.java` · **Package:** `AmbientMobs` · **Lines:** 154.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Persistent data keys

| PDC key |
| --- |
| `ambient_rpg_mob` |
| `ambient_rpg_type` |
| `ambient_rpg_name` |

## Configuration paths read directly

| Path |
| --- |
| `Enabled` |
| `Surface-Slimes.King-Slime-Chance` |
| `Surface-Slimes.King-Slime-Min-Size` |
| `Surface-Slimes.King-Slime-Max-Size` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `load()` | `void` | public |
| `getConfig()` | `FileConfiguration` | public |
| `enabled()` | `boolean` | public |
| `enabled(String path)` | `boolean` | public |
| `chance(String path, double fallback)` | `double` | public |
| `minGroup(String path, int fallback)` | `int` | public |
| `maxGroup(String path, int fallback)` | `int` | public |
| `randomGroup(String path, int fallbackMin, int fallbackMax)` | `int` | public |
| `mark(LivingEntity entity, String type, String displayName)` | `void` | public |
| `isAmbient(LivingEntity entity)` | `boolean` | public |
| `getDisplayName(LivingEntity entity)` | `String` | public |
| `getType(LivingEntity entity)` | `String` | public |
| `slimeName(Location location)` | `String` | public |
| `markSlime(Slime slime, boolean allowKing)` | `void` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
