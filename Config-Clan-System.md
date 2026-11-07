# config.yml — Clan-System

*[Configuration](Home) · [All articles](All-Pages)*

> **Source of truth:** `config.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

These are **all leaf values** under `Clan-System` in the supplied source archive's `config.yml`. Dotted paths are shown relative to that root. For example, `Enabled` here corresponds to `Clan-System.Enabled` in `config.yml`.

| Relative YAML key | Actual shipped value |
| --- | --- |
| Enabled | Yes |
| Claims.Mode | ECONOMY_UNLIMITED |
| Claims.Starting-Claims | 1 |
| Claims.Levels-Per-Claim | 25 |
| Economy.Enabled | Yes |
| Economy.Bypass-Permission | lc.clan.eco.bypass |
| Economy.Create.Enabled | Yes |
| Economy.Create.Cost | 5500.0 |
| Economy.Claim.Base-Cost | 1500.0 |
| Economy.Claim.Increase-Per-Existing-Claim | 500.0 |
| Economy.Home.Set-Enabled | Yes |
| Economy.Home.Set-Cost | 500.0 |
| Economy.Home.Teleport-Enabled | Yes |
| Economy.Home.Teleport-Cost | 0.0 |
| Economy.Unclaim.Refund-Enabled | Yes |
| Economy.Unclaim.Refund-Percent | 25.0 |
| Protection.Block-Break | Yes |
| Protection.Block-Place | Yes |
| Protection.Interact | Yes |
| Protection.Buckets | Yes |
| Protection.Explosions | Yes |

Defaults are not necessarily equal to the operator's live-server settings. To change settings safely, stop the server, edit YAML, restart or use the supported reload command, and retain a backup.

[Configuration index](Configuration-Files) · [Administration](Admin-Commands)

---

[← Wiki home](Home) · [All pages](All-Pages)
