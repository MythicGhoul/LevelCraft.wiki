# Persistent Boss Spawners, Signs and Arena Triggers

*[Bosses](Home) · [All articles](All-Pages)*

> **Source of truth:** `BossSpawnerHandlers/*` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

LevelCraft supports persistent, named boss spawner points. Each spawner stores an ID, BossData boss ID, location, activation distance, cooldown and last-killed timestamp in the `BossSpawners` data section.

Default spawner values in the manager are a **20-block trigger range** and a **300-second cooldown**, unless overridden.

## Typical commands

`/lc admin boss spawner create ...`, `/lc admin boss spawner remove ...`, `/lc admin boss spawner list`, `/lc admin boss spawner tp ...` and related refresh/registration handlers; use tab completion for available argument ordering.

## Mechanics

- Triggering a spawner creates the assigned configured boss at the saved anchor.
- Bosses store `boss_spawner_id` persistent data to associate death/cooldown with the correct spawner.
- Sign management shows arena/spawner status. Managers persist last-killed time so restarts do not reset the cooldown without reason.

**Source:** `BossSpawnerHandlers/BossSpawnerManager.java`, `BossSpawnerTask.java`, `BossSpawnerSignManager.java`, `BossSpawnerDeathListener.java`.

[All bosses](Bosses-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
