# config.yml — Souls

*[Configuration](Home) · [All articles](All-Pages)*

> **Source of truth:** `config.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

These are **all leaf values** under `Souls` in the supplied source archive's `config.yml`. Dotted paths are shown relative to that root. For example, `Enabled` here corresponds to `Souls.Enabled` in `config.yml`.

| Relative YAML key | Actual shipped value |
| --- | --- |
| Starting | 5 |
| Maximum | 15 |
| Per-Prestige | 2 |
| Gain.Fragments.Enabled | Yes |
| Gain.Fragments.Drop-Chance | 0.02 |
| Gain.Fragments.Craft-Amount | 9 |
| Playtime-Rewards.Enabled | Yes |
| Playtime-Rewards.Hours-Per-Soul | 3 |
| Playtime-Rewards.Check-Interval-Seconds | 120 |
| Playtime-Rewards.Count-Spectators | No |
| Playtime-Rewards.Notify | Yes |
| Playtime-Rewards.Anti-AFK.Enabled | Yes |
| Playtime-Rewards.Anti-AFK.AFK-After-Minutes | 10 |
| Playtime-Rewards.Anti-AFK.Notify-When-AFK | No |
| Playtime-Rewards.Anti-AFK.Count-Movement-As-Activity | Yes |
| Playtime-Rewards.Anti-AFK.Ignore-Liquid-Movement | Yes |

Defaults are not necessarily equal to the operator's live-server settings. To change settings safely, stop the server, edit YAML, restart or use the supported reload command, and retain a backup.

[Configuration index](Configuration-Files) · [Administration](Admin-Commands)

---

[← Wiki home](Home) · [All pages](All-Pages)
