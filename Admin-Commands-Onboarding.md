# Admin commands — Onboarding

*[Commands](Home) · [All articles](All-Pages)*

> **Source of truth:** `LevelCraftCommand.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

These are commands routed through `/lc admin` by `LevelCraftCommand` and its delegation managers. Some are aliases and sub-handlers; use in-game tab completion to verify optional arguments. Running data resets or destructive actions without a backup is not recommended.

| Command | Purpose |
| --- | --- |
| `/lc admin pathsign <path>` | Create managed path selection sign. |
| `/lc admin pathsign remove <path>` | Remove bound path sign. |
| `/lc admin pathsign list` | Show path sign bindings. |
| `/lc admin pathsign cancel` | Cancel sign creation. |
| `/lc admin pathsign reload` | Reload sign bindings. |
| `/lc admin racesign <race>` | Create managed race selection sign. |
| `/lc admin racesign remove <race>` | Remove bound race sign. |
| `/lc admin racesign list` | List managed race signs. |
| `/lc admin racesign cancel` | Cancel placement. |
| `/lc admin racesign reload` | Reload bindings. |
| `/lc admin onboarding race <pos1\|pos2\|return\|info>` | Define race room and return point. |
| `/lc admin onboarding path <pos1\|pos2\|return\|info>` | Define path room and return point. |
| `/lc admin onboarding <info\|reset\|complete\|enable\|disable>` | Manage onboarding progression. |

[All admin commands](Admin-Commands) · [Permissions](Permissions-Reference)

---

[← Wiki home](Home) · [All pages](All-Pages)
