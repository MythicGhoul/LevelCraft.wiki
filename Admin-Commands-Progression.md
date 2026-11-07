# Admin commands — Progression

*[Commands](Home) · [All articles](All-Pages)*

> **Source of truth:** `LevelCraftCommand.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

These are commands routed through `/lc admin` by `LevelCraftCommand` and its delegation managers. Some are aliases and sub-handlers; use in-game tab completion to verify optional arguments. Running data resets or destructive actions without a backup is not recommended.

| Command | Purpose |
| --- | --- |
| `/lc admin xpcrystal <player> <skill\|random\|all> [amount]` | Give skill XP crystals. |
| `/lc admin xpcrystal reload` | Reload ExpCrystals.yml. |
| `/lc admin racereset <player>` | Reset chosen race. |
| `/lc admin raceset <player> <race>` | Override a player race. |
| `/lc admin pathreset <player>` | Reset selected path. |
| `/lc admin starterkit <player>` | Give starter equipment/food. |
| `/lc admin addlevel <player> <skill\|all> <amount>` | Add skill levels. |
| `/lc admin scale <player> <scale>` | Set health display scale. |
| `/lc admin scale reset <player>` | Reset health display. |
| `/lc admin reset <player>` | Reset player data; irreversible without backup. |
| `/lc admin set <player> <skill\|all> <level>` | Set skill level. |

[All admin commands](Admin-Commands) · [Permissions](Permissions-Reference)

---

[← Wiki home](Home) · [All pages](All-Pages)
