# BossSpawnerManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/BossSpawnerHandlers/BossSpawnerManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/BossSpawnerHandlers/BossSpawnerManager.java` · **Package:** `BossSpawnerHandlers` · **Lines:** 147.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Persistent data keys

| PDC key |
| --- |
| `boss_spawner_id` |

## Configuration paths read directly

| Path |
| --- |
| `BossSpawners` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `loadSpawners()` | `void` | public |
| `createSpawner(String id, String bossId, Location location)` | `void` | public |
| `removeSpawner(String id)` | `void` | public |
| `getSpawners()` | `Map<String, BossSpawner>` | public |
| `getSpawner(String id)` | `BossSpawner` | public |
| `spawnBoss(BossSpawner spawner)` | `void` | public |
| `cleanupOldSpawnerBosses()` | `void` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `BossData.BossManager` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
