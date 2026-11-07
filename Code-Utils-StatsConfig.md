# StatsConfig — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Utils/StatsConfig.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Utils/StatsConfig.java` · **Package:** `Utils` · **Lines:** 584.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `LEGACY_FILE_NAME` | `String` | `"PlayerStats.yml"` |
| `BACKUP_FILE_NAME` | `String` | `"PlayerStats-pre-per-player-backup.yml"` |
| `PLAYER_DATA_FOLDER_NAME` | `String` | `"playerdata"` |
| `INDEX_FILE_NAME` | `String` | `"player-index.yml"` |
| `ACTIVE_MARKER_NAME` | `String` | `"PlayerData-PerPlayer.active"` |
| `AUTOSAVE_PROFILES_PER_TICK` | `int` | `5` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `setup()` | `void` | public |
| `getConfig()` | `FileConfiguration` | public |
| `save()` | `void` | public |
| `savePlayer(String uuid)` | `void` | public |
| `savePlayer(org.bukkit.entity.Player player)` | `void` | public |
| `reload()` | `void` | public |
| `reloadPlayerFromDisk(String uuid)` | `boolean` | public |
| `shutdown()` | `void` | public |
| `getPlayerDataFolder()` | `File` | public |
| `getPlayerFile(String uuid)` | `File` | public |
| `findUuidByName(String playerName)` | `String` | public |
| `startAutosaveTask()` | `void` | private |
| `flushDirty(int maximumProfiles)` | `void` | private |
| `flushAll()` | `void` | private |
| `writePlayerFile(String uuid)` | `boolean` | private |
| `loadAllPlayerFiles()` | `void` | private |
| `loadPlayerFile(File file, String uuidFromFile)` | `void` | private |
| `loadPlayerFileInto(PlayerStatsConfiguration destination, File file, String uuidFromFile)` | `void` | private |
| `migrateLegacyStorage()` | `void` | private |
| `validateActiveStorage()` | `void` | private |
| `createLegacyBackup()` | `void` | private |
| `replacePlayerDataFolder(File temporaryFolder)` | `void` | private |
| `writeActiveMarker(int migratedProfiles)` | `void` | private |
| `rebuildAndSaveIndex()` | `void` | private |
| `updateIndex(String uuid, String name)` | `void` | private |
| `setIndexEntry(YamlConfiguration index, String uuid, String name)` | `void` | private |
| `removeFromIndex(String uuid)` | `void` | private |
| `saveIndexIfNeeded()` | `void` | private |
| `normalizeLegacyKeys(YamlConfiguration configuration)` | `void` | private |
| `copySectionToRoot(ConfigurationSection source, YamlConfiguration target)` | `void` | private |
| `atomicSave(YamlConfiguration configuration, File target)` | `void` | private |
| `getLoadedProfileCount()` | `int` | private |
| `deleteDirectory(File directory)` | `void` | private |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
