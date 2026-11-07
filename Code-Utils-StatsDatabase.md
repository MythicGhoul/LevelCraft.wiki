# StatsDatabase — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Utils/StatsDatabase.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Utils/StatsDatabase.java` · **Package:** `Utils` · **Lines:** 568.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `SCHEMA_VERSION` | `int` | `1` |
| `BACKUP_TIME` | `DateTimeFormatter` | `DateTimeFormatter.ofPattern("yyyyMMdd-HHmmss")` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `getDatabaseFile()` | `File` | public |
| `initialise()` | `void` | public |
| `openConnection()` | `Connection` | private |
| `isYamlMigrationComplete()` | `boolean` | public |
| `migrateLegacyYaml(File legacyFile)` | `void` | public |
| `createMigrationBackup(File legacyFile)` | `File` | private |
| `resolvePlayerName(String uuidText, String storedName)` | `String` | private |
| `loadInto(SqlStatsConfiguration target)` | `void` | public |
| `setIfNotNull(SqlStatsConfiguration target, String path, ResultSet result, String column)` | `void` | private |
| `writeSnapshots(List<PlayerSnapshot> snapshots)` | `void` | public |
| `writePlayerRow(PreparedStatement statement, PlayerSnapshot snapshot)` | `void` | private |
| `writeSkills(PreparedStatement statement, PlayerSnapshot snapshot)` | `void` | private |
| `writeExtraData(PreparedStatement statement, PlayerSnapshot snapshot)` | `void` | private |
| `isSkillKey(String key)` | `boolean` | private |
| `encodeValue(Object value)` | `EncodedValue` | private |
| `decodeValue(String type, String text)` | `Object` | private |
| `setNullableString(PreparedStatement statement, int index, Object value)` | `void` | private |
| `setNullableInteger(PreparedStatement statement, int index, Object value)` | `void` | private |
| `firstNonNull(Object first, Object second)` | `Object` | private |
| `cleanName(String name)` | `String` | private |
| `getMetadata(String key)` | `String` | private |
| `setMetadata(String key, String value)` | `void` | private |
| `PlayerSnapshot(String uuid, String playerName, Map<String, Object> values)` | `record` | public |
| `EncodedValue(String type, String text)` | `record` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ExpSystem.SkillType` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
