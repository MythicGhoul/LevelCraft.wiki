# TransmutationBlockStore — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/TransmutationSystem/TransmutationBlockStore.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/TransmutationSystem/TransmutationBlockStore.java` · **Package:** `TransmutationSystem` · **Lines:** 237.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `BUFFER_SIZE` | `int` | `27` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `contains(Block block)` | `boolean` | public |
| `add(Block block, UUID owner)` | `void` | public |
| `add(Block block)` | `void` | public |
| `remove(Block block)` | `void` | public |
| `owner(Block block)` | `UUID` | public |
| `owner(String key)` | `UUID` | public |
| `claimIfUnowned(Block block, UUID owner)` | `UUID` | public |
| `buffer(Block block)` | `Inventory` | public |
| `buffer(String key)` | `Inventory` | public |
| `markBufferDirty()` | `void` | public |
| `saveAll()` | `void` | public |
| `keys()` | `Set<String>` | public |
| `location(String key)` | `Location` | public |
| `key(Block block)` | `String` | public |
| `key(Location location)` | `String` | private |
| `loadOwners()` | `void` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
