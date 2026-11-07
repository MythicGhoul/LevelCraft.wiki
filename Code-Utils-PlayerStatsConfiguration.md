# PlayerStatsConfiguration — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Utils/PlayerStatsConfiguration.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Utils/PlayerStatsConfiguration.java` · **Package:** `Utils` · **Lines:** 118.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `set(String path, Object value)` | `void` | public |
| `setSilently(String path, Object value)` | `void` | public |
| `beginSilentChanges()` | `void` | public |
| `endSilentChanges()` | `void` | public |
| `markDirty(String uuid)` | `void` | public |
| `markAllDirty()` | `void` | public |
| `isDirty(String uuid)` | `boolean` | public |
| `takeDirty(int maximum)` | `Set<String>` | public |
| `takeAllDirty()` | `Set<String>` | public |
| `restoreDirty(Collection<String> uuids)` | `void` | public |
| `clearDirty(String uuid)` | `void` | public |
| `clearAllDirty()` | `void` | public |
| `markDirtyFromPath(String path)` | `void` | private |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
