# CorruptionChunkVisualRepairTask — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Corruption/CorruptionChunkVisualRepairTask.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Corruption/CorruptionChunkVisualRepairTask.java` · **Package:** `Corruption` · **Lines:** 110.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onChunkLoad` | `ChunkLoadEvent` |

## Configuration paths read directly

| Path |
| --- |
| `Corruption.Performance.Visual-Repair-Chunks-Per-Run` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `start()` | `void` | public |
| `run()` | `void` | public |
| `onChunkLoad(ChunkLoadEvent event)` | `void` | public |
| `repairAround(Chunk center, int radius)` | `void` | private |
| `repairChunk(Chunk chunk)` | `boolean` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
