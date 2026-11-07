# TransmutationAccountStore — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/TransmutationSystem/TransmutationAccountStore.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/TransmutationSystem/TransmutationAccountStore.java` · **Package:** `TransmutationSystem` · **Lines:** 100.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `get(UUID uuid)` | `long` | public |
| `add(UUID uuid, long amount)` | `long` | public |
| `take(UUID uuid, long amount)` | `boolean` | public |
| `set(UUID uuid, long value)` | `void` | public |
| `aetherPath(UUID uuid)` | `String` | private |
| `tvPath(UUID uuid)` | `String` | private |
| `migrateLegacyData()` | `void` | private |
| `safeAdd(long a, long b)` | `long` | private |
| `save()` | `void` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
