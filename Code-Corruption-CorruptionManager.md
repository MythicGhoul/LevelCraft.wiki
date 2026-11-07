# CorruptionManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Corruption/CorruptionManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Corruption/CorruptionManager.java` · **Package:** `Corruption` · **Lines:** 1227.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Configuration paths read directly

| Path |
| --- |
| `Corruptions` |
| `Corruption.Core.Start-Radius-Chunks` |
| `Corruption.Core.Material` |
| `Corruption.Cleansing.Blocks-Per-Tick` |
| `Corruption.Cleansing.Tick-Delay` |
| `Corruption.Performance.Cleansing-Chunks-Scanned-Per-Tick` |
| `Corruption.Cleansing.Particles` |
| `Corruption.Cleansing.Sounds` |
| `Corruption.Terrain.Mutation-Columns-Base` |
| `Corruption.Terrain.Mutation-Columns-Per-Level` |
| `Corruption.Terrain.Max-Mutation-Columns` |
| `Corruption.Terrain.Patch-Count` |
| `Corruption.Terrain.Patch-Neighbor-Chance` |
| `Corruption.Performance.Mutation-Columns-Per-Tick` |
| `Corruption.Terrain.Mutation-Depth` |
| `Corruption.Terrain.Mutation-Height` |
| `Corruption.Terrain.Decoration-Chance` |
| `Corruption.Spread.Max-Chunks-Per-Corruption` |
| `Corruption.Spread.Chance` |
| `Corruption.Performance.Spread-Attempts-Per-Core` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `setup()` | `void` | private |
| `save()` | `void` | public |
| `saveSoon()` | `void` | public |
| `load()` | `void` | public |
| `rollNaturalCoreLevel()` | `int` | public |
| `createCorruption(String id, Location loc, int level)` | `boolean` | public |
| `setCorruptionLevel(String id, int level)` | `boolean` | public |
| `corruptStartArea(CorruptionData data)` | `void` | private |
| `placeCore(CorruptionData data)` | `void` | public |
| `removeCorruption(String id, boolean cleanse)` | `boolean` | public |
| `cleanseCorruption(CorruptionData data)` | `void` | public |
| `cleanseCorruption(CorruptionData data, Player cleanser)` | `void` | public |
| `getCleansableBlocks(Chunk chunk)` | `List<Block>` | private |
| `isCorruptionBlock(Material type)` | `boolean` | private |
| `cleanseBlock(Block block)` | `void` | private |
| `corruptChunk(CorruptionData data, Chunk chunk)` | `void` | public |
| `corruptChunk(CorruptionData data, Chunk chunk, ChunkKey sourceChunk)` | `void` | private |
| `mutateChunk(Chunk chunk)` | `void` | public |
| `mutateChunk(Chunk chunk, int level, ChunkKey sourceChunk)` | `void` | private |
| `createMutationColumns(Chunk chunk, int level, ChunkKey sourceChunk)` | `List<Integer>` | private |
| `addMutationColumn(Set<Integer> selected, int localX, int localZ)` | `void` | private |
| `startMutationWorker()` | `void` | private |
| `processMutationQueue()` | `void` | private |
| `stopMutationWorker()` | `void` | private |
| `finishMutationJob(ChunkMutationJob job)` | `void` | private |
| `mutateColumn(World world, ChunkMutationJob job, int column)` | `void` | private |
| `cleanseChunk(Chunk chunk)` | `void` | public |
| `spread(CorruptionData data)` | `void` | public |
| `isValidCorruptionChunk(Chunk chunk)` | `boolean` | private |
| `isInsideWorldBorder(Location loc)` | `boolean` | public |
| `isInsideWorldBorderWithBuffer(Location loc, double buffer)` | `boolean` | public |
| `isChunkInsideWorldBorder(Chunk chunk)` | `boolean` | private |
| `isChunkInsideWorldBorder(World world, int chunkX, int chunkZ)` | `boolean` | private |
| `isBlockColumnInsideWorldBorder(World world, int x, int z)` | `boolean` | private |
| `isCore(Location loc)` | `boolean` | public |
| `getCorruptionByCore(Location loc)` | `CorruptionData` | public |
| `getChunkKey(Chunk chunk)` | `String` | public |
| `getChunkKey(String worldName, int x, int z)` | `String` | public |
| `getChunkFromKey(String key)` | `Chunk` | public |
| `getLoadedChunkFromKey(String key)` | `Chunk` | public |
| `parseChunkKey(String key)` | `ChunkKey` | public |
| `isCorrupted(Chunk chunk)` | `boolean` | public |
| `getCorruptionByChunk(Chunk chunk)` | `CorruptionData` | public |
| `getCorruption(String id)` | `CorruptionData` | public |
| `getCorruptions()` | `Collection<CorruptionData>` | public |
| `rebuildChunkMap()` | `void` | private |
| `refreshDynmap()` | `void` | public |
| `getWorldName()` | `String` | public |
| `getX()` | `int` | public |
| `getZ()` | `int` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
