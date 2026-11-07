# config.yml — Mana-Settings

*[Configuration](Home) · [All articles](All-Pages)*

> **Source of truth:** `config.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

These are **all leaf values** under `Mana-Settings` in the supplied source archive's `config.yml`. Dotted paths are shown relative to that root. For example, `Enabled` here corresponds to `Mana-Settings.Enabled` in `config.yml`.

| Relative YAML key | Actual shipped value |
| --- | --- |
| Starting | 50 |
| Max | 1000 |
| Regen.Enabled | Yes |
| Regen.Interval-Seconds | 3 |
| Regen.Starting | 3 |
| Regen.Max | 45 |

Defaults are not necessarily equal to the operator's live-server settings. To change settings safely, stop the server, edit YAML, restart or use the supported reload command, and retain a backup.

[Configuration index](Configuration-Files) · [Administration](Admin-Commands)

---

[← Wiki home](Home) · [All pages](All-Pages)
