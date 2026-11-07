# config.yml — Nametags

*[Configuration](Home) · [All articles](All-Pages)*

> **Source of truth:** `config.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

These are **all leaf values** under `Nametags` in the supplied source archive's `config.yml`. Dotted paths are shown relative to that root. For example, `Enabled` here corresponds to `Nametags.Enabled` in `config.yml`.

| Relative YAML key | Actual shipped value |
| --- | --- |
| Enabled | Yes |
| Update-Interval-Ticks | 10 |
| First-Line.Format | {name} {rank} |
| Stats-Line.Enabled | Yes |
| Stats-Line.Format | Lv. {level} • {health_color}{health}❤ |
| Stats-Line.Health-Colours.Enabled | Yes |
| Stats-Line.Health-Colours.Green-At-Percent | 75 |
| Stats-Line.Health-Colours.Yellow-At-Percent | 50 |
| Stats-Line.Health-Colours.Orange-At-Percent | 25 |
| Stats-Line.Health-Colours.Green |  |
| Stats-Line.Health-Colours.Yellow |  |
| Stats-Line.Health-Colours.Orange |  |
| Stats-Line.Health-Colours.Red |  |
| Stats-Line.Height-Offset | 2.3 |
| Stats-Line.View-Distance | 48 |
| Stats-Line.Hide-When-Sneaking | Yes |
| Stats-Line.Hide-When-Invisible | Yes |
| Format | [lvl: %levelcraft_total_level%] {rank} {name} [%levelcraft_health%❤] |
| Unknown-Group | [?] |
| Rank-Priority | List of 11 items: GM, Captain, Warden, S, A, B, C, D, E, F, Newcomer |
| Groups.Newcomer | [New] |
| Groups.F | [F] |
| Groups.E | [E] |
| Groups.D | [D] |
| Groups.C | [C] |
| Groups.B | [B] |
| Groups.A | [A] |
| Groups.S | [S] |
| Groups.Warden | [W] |
| Groups.Captain | [C] |
| Groups.GM | [GM] |

Defaults are not necessarily equal to the operator's live-server settings. To change settings safely, stop the server, edit YAML, restart or use the supported reload command, and retain a backup.

[Configuration index](Configuration-Files) · [Administration](Admin-Commands)

---

[← Wiki home](Home) · [All pages](All-Pages)
