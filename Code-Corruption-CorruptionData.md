# CorruptionData — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Corruption/CorruptionData.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Corruption/CorruptionData.java` · **Package:** `Corruption` · **Lines:** 159.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `MIN_CORE_LEVEL` | `int` | `1` |
| `MAX_CORE_LEVEL` | `int` | `10` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `clampLevel(int level)` | `int` | public |
| `getId()` | `String` | public |
| `getWorldName()` | `String` | public |
| `getWorld()` | `World` | public |
| `getCoreLocation()` | `Location` | public |
| `getCoreX()` | `int` | public |
| `getCoreY()` | `int` | public |
| `getCoreZ()` | `int` | public |
| `getCreatedAt()` | `long` | public |
| `setCreatedAt(long createdAt)` | `void` | public |
| `getLevel()` | `int` | public |
| `setLevel(int level)` | `void` | public |
| `isActive()` | `boolean` | public |
| `setActive(boolean active)` | `void` | public |
| `getGuardianUuid()` | `java.util.UUID` | public |
| `setGuardianUuid(java.util.UUID guardianUuid)` | `void` | public |
| `isGuardianDefeated()` | `boolean` | public |
| `setGuardianDefeated(boolean guardianDefeated)` | `void` | public |
| `hasGuardianCurrentHealth()` | `boolean` | public |
| `getGuardianCurrentHealth()` | `double` | public |
| `setGuardianCurrentHealth(double guardianCurrentHealth)` | `void` | public |
| `clearGuardianCurrentHealth()` | `void` | public |
| `getChunks()` | `Set<String>` | public |
| `containsChunk(String key)` | `boolean` | public |
| `addChunk(String key)` | `void` | public |
| `removeChunk(String key)` | `void` | public |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
