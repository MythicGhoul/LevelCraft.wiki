# Admin commands — Magic

*[Commands](Home) · [All articles](All-Pages)*

> **Source of truth:** `LevelCraftCommand.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

These are commands routed through `/lc admin` by `LevelCraftCommand` and its delegation managers. Some are aliases and sub-handlers; use in-game tab completion to verify optional arguments. Running data resets or destructive actions without a backup is not recommended.

| Command | Purpose |
| --- | --- |
| `/lc admin mana <player> <set\|add\|remove> <amount>` | Adjust mana. |
| `/lc admin wand <player> [initialSpell]` | Give universal Arcane Wand. |
| `/lc admin tome <player> <spell> [amount]` | Give spell tome(s). |
| `/lc admin learnspells <player> <spell\|all>` | Unlock a spell/all spells. |
| `/lc admin forgetspells <player> <spell\|all>` | Revoke known spell(s). |

[All admin commands](Admin-Commands) · [Permissions](Permissions-Reference)

---

[← Wiki home](Home) · [All pages](All-Pages)
