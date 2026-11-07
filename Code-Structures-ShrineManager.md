# ShrineManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Structures/ShrineManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Structures/ShrineManager.java` · **Package:** `Structures` · **Lines:** 1489.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Persistent data keys

| PDC key |
| --- |
| `shrine_loot` |
| `shrine_tier` |

## Configuration paths read directly

| Path |
| --- |
| `World-Shrines.Generation.Required-Underground-Depth` |
| `World-Shrines.Admin-Spawn.Min-Radius` |
| `World-Shrines.Admin-Spawn.Max-Radius` |
| `World-Shrines.Admin-Spawn.Attempts` |
| `World-Shrines.Generation.Entrance-Y-Offset` |
| `World-Shrines.Generation.Snapshot-Blocks-Per-Tick` |
| `World-Shrines.Messages.Enter-Title` |
| `World-Shrines.Messages.Enter-Subtitle` |
| `World-Shrines.Collapse.Delay-Seconds` |
| `World-Shrines.Messages.Collapse-Warning` |
| `World-Shrines.Collapse.Blocks-Per-Tick` |
| `World-Shrines.World` |
| `World-Shrines.Generation.Min-Shrine-Separation` |
| `World-Shrines.Generation.World-Border-Margin` |
| `World-Shrines.Generation.Player-Proximity-Enabled` |
| `World-Shrines.Generation.Proximity-Check-Seconds` |
| `World-Shrines.Generation.Exploration-Cell-Size` |
| `World-Shrines.Generation.Exploration-Cell-Chance` |
| `World-Shrines.Generation.Attempts-Per-Shrine` |
| `World-Shrines.Generation.Attempts-Per-Ring` |
| `World-Shrines.Generation.Paste-Blocks-Per-Tick` |
| `World-Shrines.Generation.Natural-Min-Radius` |
| `World-Shrines.Generation.Natural-Max-Radius` |
| `World-Shrines.Generation.Max-Underground-Air-Fraction` |
| `World-Shrines.Generation.Validation-Sample-Step` |
| `World-Shrines.Loot.Loot-Tables` |
| `World-Shrines.Schematic` |
| `World-Shrines.Enabled` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `getId()` | `String` | public |
| `getRing()` | `int` | public |
| `getTier()` | `int` | public |
| `getState()` | `ShrineState` | public |
| `isVisited()` | `boolean` | public |
| `anchor()` | `Location` | public |
| `SavedBlock(short dx, short dy, short dz, String blockData)` | `record` | private |
| `start()` | `void` | public |
| `shutdown()` | `void` | public |
| `getShrines()` | `List<Shrine>` | public |
| `spawnShrineNear(Player player)` | `Shrine` | public |
| `prepareAdminShrine(Player player)` | `void` | private |
| `beginBatchedSnapshot(Player player, Shrine shrine, File schematic)` | `void` | private |
| `handleMove(Player player, Location from, Location to)` | `void` | public |
| `handleQuit(Player player)` | `void` | public |
| `enterShrine(Shrine shrine, Player player)` | `void` | private |
| `leaveShrine(Shrine shrine, Player player)` | `void` | private |
| `scheduleCollapse(Shrine shrine)` | `void` | private |
| `beginCollapse(Shrine shrine)` | `void` | private |
| `spawnStructureBlockCrumble(World world, Block block)` | `void` | private |
| `startBackgroundGeneration()` | `void` | private |
| `tryBackgroundGeneration()` | `void` | private |
| `searchBackgroundPositions(World world, File schematic, WorldEditSchematicAdapter.SchematicInfo info)` | `void` | private |
| `run()` | `void` | public |
| `randomBackgroundAnchor(World world, boolean generatedOnly)` | `Location` | private |
| `hasGeneratedFootprint(World world, Shrine shrine)` | `boolean` | private |
| `playersNear(Shrine shrine, int radius)` | `boolean` | private |
| `checkProximityGeneration(Player player, Location location)` | `void` | private |
| `prepareNaturalShrine(World world, int tier, String generationKey, Location searchCenter)` | `void` | private |
| `beginNaturalBatchedSnapshot(Shrine shrine, File schematic, String generationKey)` | `void` | private |
| `beginBatchedPlacement(Shrine shrine, List<WorldEditSchematicAdapter.SchematicBlock> blocks, Runnable onComplete)` | `void` | private |
| `hasShrineWithin(Location location, int radius)` | `boolean` | private |
| `cellChance(World world, int cellX, int cellZ)` | `double` | private |
| `rollShrineTier()` | `int` | private |
| `randomAnchorNear(World world, Location searchCenter)` | `Location` | private |
| `buildShrineRecord(World world, int ring, Location anchor, WorldEditSchematicAdapter.SchematicInfo info)` | `Shrine` | private |
| `validPlacement(Shrine shrine)` | `boolean` | private |
| `forceLoadChunks(Shrine shrine)` | `void` | private |
| `populateLoot(Shrine shrine)` | `void` | private |
| `handleLootGenerate(LootGenerateEvent event)` | `void` | public |
| `writeSnapshot(Shrine shrine)` | `void` | private |
| `readSnapshot(Shrine shrine)` | `List<SavedBlock>` | private |
| `ensureShrineFiles()` | `void` | private |
| `schematicFiles()` | `List<File>` | private |
| `schematicFile()` | `File` | private |
| `shrineSchematicFolder()` | `File` | private |
| `snapshotFile(Shrine shrine)` | `File` | private |
| `deleteSnapshot(Shrine shrine)` | `void` | private |
| `enabled()` | `boolean` | private |
| `loadShrines()` | `void` | private |
| `saveShrine(Shrine shrine)` | `void` | private |
| `saveData()` | `void` | private |
| `colour(String text)` | `String` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `PrestigeSystem.PrestigeManager` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
