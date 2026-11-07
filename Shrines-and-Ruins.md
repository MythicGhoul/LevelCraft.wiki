# World Shrines, Structure Spawning and Collapse

*[World](Home) · [All articles](All-Pages)*

> **Source of truth:** `Structures/ShrineManager.java / config.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

World Shrines are prebuilt schematic structures placed into world terrain using the WorldEdit/FAWE integration. They store a `Shrine` record with location, tier, visited status and a lifecycle state.

## Lifecycle

1. World eligibility and safe terrain positions are checked.
2. A structure is pasted from a schematic adapter or template.
3. Players can approach/explore the shrine and loot its protected chests.
4. After the configured completion/visit trigger, the shrine may enter its collapse sequence, playing particle and sound effects while deconstructing the placed blocks.
5. The manager persists active and completed shrines for reloads, and provides marker updates to supported maps.

## Configuration

| Setting | Default |
| --- | --- |
| Enabled | Yes |
| World | world |
| Schematic | shrines/ancient_shrine.schem |
| Generation.Exploration-Cell-Size | 2500 |
| Generation.Exploration-Cell-Chance | 0.55 |
| Generation.Min-Shrine-Separation | 1600 |
| Generation.Natural-Min-Radius | 160 |
| Generation.Natural-Max-Radius | 420 |
| Generation.Attempts-Per-Shrine | 30 |
| Generation.Proximity-Check-Seconds | 5 |
| Generation.Entrance-Y-Offset | 1 |
| Generation.Required-Underground-Depth | 12 |
| Generation.World-Border-Margin | 100 |
| Generation.Max-Underground-Air-Fraction | 0.18 |
| Generation.Validation-Sample-Step | 2 |
| Generation.Snapshot-Blocks-Per-Tick | 1500 |
| Generation.Paste-Blocks-Per-Tick | 2500 |
| Generation.Smart-Air-Carving | Yes |
| Loot.Loot-Tables | List of 3 items: chests/simple_dungeon, chests/ruined_portal, chests/ancient_city |
| Loot.Min-Rolls | 3 |
| Loot.Max-Rolls | 6 |
| Collapse.Delay-Seconds | 7 |
| Collapse.Blocks-Per-Tick | 1500 |
| Messages.Enter-Title | ANCIENT SHRINE |
| Messages.Enter-Subtitle | Something ancient stirs beneath the earth... |
| Messages.Collapse-Warning | [Shrine] The ancient stone begins to tremble... |

**Source:** `Structures/ShrineManager.java`, `ShrineSystem.java`, `ShrineListener.java`, `ShrineLootManager.java`, `WorldEditSchematicAdapter.java`.

[Loot conversion](Structure-Loot) · [Maps](Maps-and-Discord)

---

[← Wiki home](Home) · [All pages](All-Pages)
