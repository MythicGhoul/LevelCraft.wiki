# All Player Commands and Aliases

## LevelCraft player commands

| Command | Operation |
| --- | --- |
| /lc | Show the base LevelCraft GUI/help. Alias `/levelcraft`. |
| /lc stats | Open LevelCraft stats/character GUI. |
| /stats | Open character card. Alias `/profile`. |
| /lc top | Top Total-Level leaderboard; `/lc leaderboard`. |
| /lc forge | Open Forge (needs Smithing level 10). |
| /lc sockets | Socket management; accepts `/lc socket` and `/lc socketforge`. |
| /lc guide | Open the in-game LevelCraft guide. |
| /lc prestige | Open prestige/ascension menu. |
| /lc spells | Open spellbook. `/spells` and `/spellbook` are `/lc` aliases. |
| /lc quests | Open quest hub. |
| /lc quests active | View active quests. |
| /lc quests claim <quest-id> | Claim a completed quest. |
| /quests | Open quest GUI; aliases `/q`, `/quest`. |
| /lc race | Open race selection/info GUI. |
| /lc rank | Open path/rank GUI. |
| /lc rank info | Display race/path, title and Total Level info. |
| /party | Party administration; alias `/p`. |
| /clan | Open clan command interface. |
| /trade <player> | Request direct secure trade. |
| /questwall | Manage/player-use interactable sign walls (admins control creation). |

## Commands explicitly registered in plugin.yml

| Root command | Aliases | Usage | Permission |
| --- | --- | --- | --- |
| `/lc` | levelcraft, spells, spellbook | — | — |
| `/stats` | profile | — | — |
| `/quests` | q, quest | — | — |
| `/clan` | None | /clan | — |
| `/party` | p | /party | — |
| `/questwall` | qw, questboard | /questwall | — |
| `/trade` | None | /trade <player> | lc.trade |

Some `/lc` subcommands are dispatched internally by `LevelCraftCommand`, and may not appear as separate top-level Bukkit registrations. Permissions are described in the reference.

Admin command catalogue · [Quests](Quests-Overview) · [Clans](Clans-and-Territory)

---

[← Wiki home](Home) · [Browse all features](All-Pages)
