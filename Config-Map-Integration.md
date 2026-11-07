# config.yml — Map-Integration

*[Configuration](Home) · [All articles](All-Pages)*

> **Source of truth:** `config.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

These are **all leaf values** under `Map-Integration` in the supplied source archive's `config.yml`. Dotted paths are shown relative to that root. For example, `Enabled` here corresponds to `Map-Integration.Enabled` in `config.yml`.

| Relative YAML key | Actual shipped value |
| --- | --- |
| BlueMap.Enabled | Yes |
| BlueMap.Clans.Enabled | Yes |
| BlueMap.Clans.Fill-Opacity | 0.2 |
| BlueMap.Clans.Border-Opacity | 0.85 |
| BlueMap.Corruption.Enabled | Yes |
| BlueMap.Corruption.Fill-Opacity | 0.25 |
| BlueMap.Corruption.Border-Opacity | 0.9 |
| BlueMap.Corruption.Show-Cores | Yes |
| BlueMap.Shrines.Enabled | Yes |
| BlueMap.Shrines.Discovered-Only | Yes |
| BlueMap.Shrines.Hide-Collapsed | Yes |
| BlueMap.Shrines.Hidden-By-Default | No |
| BlueMap.NPCs.Enabled | Yes |
| BlueMap.NPCs.Hidden-By-Default | No |
| Dynmap.Enabled | Yes |
| Dynmap.Shrines.Enabled | Yes |
| Dynmap.Shrines.Discovered-Only | Yes |
| Dynmap.Shrines.Hide-Collapsed | Yes |
| Dynmap.NPCs.Enabled | Yes |

Defaults are not necessarily equal to the operator's live-server settings. To change settings safely, stop the server, edit YAML, restart or use the supported reload command, and retain a backup.

[Configuration index](Configuration-Files) · [Administration](Admin-Commands)

---

[← Wiki home](Home) · [All pages](All-Pages)
