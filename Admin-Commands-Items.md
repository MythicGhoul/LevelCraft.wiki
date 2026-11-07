# Admin commands — Items

*[Commands](Home) · [All articles](All-Pages)*

> **Source of truth:** `LevelCraftCommand.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

These are commands routed through `/lc admin` by `LevelCraftCommand` and its delegation managers. Some are aliases and sub-handlers; use in-game tab completion to verify optional arguments. Running data resets or destructive actions without a backup is not recommended.

| Command | Purpose |
| --- | --- |
| `/lc admin misc list` | List all custom misc item IDs. |
| `/lc admin misc <item> [player] [amount]` | Give specific custom item. |
| `/lc admin misc all [player]` | Give entire set of misc items. |
| `/lc admin bomb list` | List bomb tiers. |
| `/lc admin bomb <player> <bomb\|all> [amount]` | Give throwable bomb. |
| `/lc admin furnace list` | List furnace tiers. |
| `/lc admin furnace <player> <tier\|all> [amount]` | Give custom furnace. |
| `/lc admin gem <player> <gem\|all>` | Give socket gem. |
| `/lc admin give <player>` | Give LevelCraft admin starter/test kit (check source). |

[All admin commands](Admin-Commands) · [Permissions](Permissions-Reference)

---

[← Wiki home](Home) · [All pages](All-Pages)
