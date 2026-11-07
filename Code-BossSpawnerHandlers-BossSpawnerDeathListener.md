# BossSpawnerDeathListener — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/BossSpawnerHandlers/BossSpawnerDeathListener.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/BossSpawnerHandlers/BossSpawnerDeathListener.java` · **Package:** `BossSpawnerHandlers` · **Lines:** 167.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onBossDeath` | `EntityDeathEvent` |

## Persistent data keys

| PDC key |
| --- |
| `boss_spawner_id` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onBossDeath(EntityDeathEvent event)` | `void` | public |
| `getArenaPlayers(BossSpawner spawner)` | `List<UUID>` | private |
| `getReturnLocation(String spawnerId)` | `Location` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `PrestigeSystem.PrestigeManager` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
