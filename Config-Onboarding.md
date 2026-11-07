# config.yml — Onboarding

*[Configuration](Home) · [All articles](All-Pages)*

> **Source of truth:** `config.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

These are **all leaf values** under `Onboarding` in the supplied source archive's `config.yml`. Dotted paths are shown relative to that root. For example, `Enabled` here corresponds to `Onboarding.Enabled` in `config.yml`.

| Relative YAML key | Actual shipped value |
| --- | --- |
| Enabled | Yes |
| Bypass-Permission | levelcraft.onboarding.bypass |
| Starting-Group | Newbie |
| Completion-Group | F |
| Promote-Command | manuadd %player% F |
| Reset-Command | manuadd %player% Newbie |
| Messages.Race-Blocked | ✦ The Goddess bars your passage. Choose your Race before continuing. |
| Messages.Path-Blocked | ✦ Your journey is not yet decided. Choose your Path before leaving the hall. |
| Messages.Completed | ✦ Your choices are accepted. You are now recognised as an F-Rank Adventurer! |
| Areas.Race.Region.Pos1.World | world |
| Areas.Race.Region.Pos1.X | 1147 |
| Areas.Race.Region.Pos1.Y | 252 |
| Areas.Race.Region.Pos1.Z | -7906 |
| Areas.Race.Region.Pos2.World | world |
| Areas.Race.Region.Pos2.X | 1122 |
| Areas.Race.Region.Pos2.Y | 225 |
| Areas.Race.Region.Pos2.Z | -7942 |
| Areas.Race.Return-Location.World | world |
| Areas.Race.Return-Location.X | 1141.672701973505 |
| Areas.Race.Return-Location.Y | 230.0 |
| Areas.Race.Return-Location.Z | -7925.495390313701 |
| Areas.Race.Return-Location.Yaw | 90.69636 |
| Areas.Race.Return-Location.Pitch | 15.79146 |
| Areas.Path.Region.Pos1.World | world |
| Areas.Path.Region.Pos1.X | -2556 |
| Areas.Path.Region.Pos1.Y | 67 |
| Areas.Path.Region.Pos1.Z | 9364 |
| Areas.Path.Region.Pos2.World | world |
| Areas.Path.Region.Pos2.X | -2522 |
| Areas.Path.Region.Pos2.Y | 38 |
| Areas.Path.Region.Pos2.Z | 9390 |
| Areas.Path.Return-Location.World | world |
| Areas.Path.Return-Location.X | -2540.4631611043756 |
| Areas.Path.Return-Location.Y | 44.0 |
| Areas.Path.Return-Location.Z | 9366.922105553866 |
| Areas.Path.Return-Location.Yaw | -0.18215972 |
| Areas.Path.Return-Location.Pitch | 1.1494131 |

Defaults are not necessarily equal to the operator's live-server settings. To change settings safely, stop the server, edit YAML, restart or use the supported reload command, and retain a backup.

[Configuration index](Configuration-Files) · [Administration](Admin-Commands)

---

[← Wiki home](Home) · [All pages](All-Pages)
