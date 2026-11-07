# Updates, Configuration Migration and Backups

*[Administration](Home) · [All articles](All-Pages)*

> **Source of truth:** `ConfigUpdater.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

## Recommended upgrade process

1. **Stop** the server rather than replacing the plugin live.
2. Back up `plugins/LevelCraft/`, player data, quest progress, clan territory storage, boss/spawner data and any SQL databases used by the server.
3. Replace the JAR with a build compiled for your actual server.
4. Check `ConfigUpdater.java` for key migrations; compare current YAML with new default templates.
5. Restart and check the console for version mismatches, file-write errors, missing enum values or broken integrations.
6. Test representative player data before inviting players online.

## Internal storage

The code uses YAML and potentially SQL-backed stats, depending on configuration. `ConfigUpdater` maintains backups/migrations for supported keys but does not replace a full administrator backup.

**Do not** delete `players`, `data`, clan, quest or transmutation storage when merely updating documentation.

[Configuration](Configuration-Files) · [Installation](Installation-and-Requirements)

---

[← Wiki home](Home) · [All pages](All-Pages)
