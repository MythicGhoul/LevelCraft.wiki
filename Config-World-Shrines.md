# config.yml — World-Shrines

*[Configuration](Home) · [All articles](All-Pages)*

> **Source of truth:** `config.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

These are **all leaf values** under `World-Shrines` in the supplied source archive's `config.yml`. Dotted paths are shown relative to that root. For example, `Enabled` here corresponds to `World-Shrines.Enabled` in `config.yml`.

| Relative YAML key | Actual shipped value |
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

Defaults are not necessarily equal to the operator's live-server settings. To change settings safely, stop the server, edit YAML, restart or use the supported reload command, and retain a backup.

[Configuration index](Configuration-Files) · [Administration](Admin-Commands)

---

[← Wiki home](Home) · [All pages](All-Pages)
