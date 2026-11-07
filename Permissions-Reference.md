# Complete Permission Node Registry

*[Commands](Home) · [All articles](All-Pages)*

> **Source of truth:** `plugin.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

The following **37 permission nodes** are declared in the supplied `plugin.yml`. They are the current source authority, even if future builds register more nodes at runtime.

| Permission | Bukkit default | Description |
| --- | --- | --- |
| `lc.admin` | op | Admin abilities |
| `lc.questwall.admin` | op | Create and manage physical quest walls. |
| `lc.admin.quests` | op | Admin abilities |
| `lc.admin.boss` | op | Admin abilities |
| `lc.stats` | Yes | Allows players to open the stats/profile GUI. |
| `lc.top` | Yes | Allows players to view the LevelCraft leaderboard. |
| `lc.forge` | Yes | Allows players to open the upgrade forge. |
| `lc.guide` | Yes | Allows players to open the LevelCraft guide. |
| `lc.sockets` | Yes | allows removal of item socket gems. |
| `lc.prestige` | Yes | Allows players to open the prestige menu. |
| `lc.quests` | Yes | Allows players to open the prestige menu. |
| `lc.rank` | Yes | Allows players to open the rank path menu. |
| `lc.info` | Yes | Allows players to view rank/profile info. |
| `lc.clan.use` | Yes | — |
| `lc.clan.create` | Yes | — |
| `lc.clan.invite` | Yes | — |
| `lc.clan.join` | Yes | — |
| `lc.clan.kick` | Yes | — |
| `lc.clan.leave` | Yes | — |
| `lc.clan.disband` | Yes | — |
| `lc.clan.claim` | Yes | — |
| `lc.clan.unclaim` | Yes | — |
| `lc.clan.info` | Yes | — |
| `lc.clan.list` | Yes | — |
| `lc.clan.home` | Yes | — |
| `lc.clan.sethome` | Yes | — |
| `lc.clan.promote` | Yes | — |
| `lc.clan.demote` | Yes | — |
| `lc.clan.chat` | Yes | — |
| `lc.clan.members` | Yes | — |
| `lc.clan.map` | Yes | — |
| `lc.clan.admin` | op | — |
| `lc.clans.admin.bypass` | op | Allows admins to build, break, and interact inside clan claims they are not part of. |
| `lc.party.use` | Yes | — |
| `lc.party.chat` | Yes | — |
| `lc.party.admin` | op | — |
| `lc.trade` | Yes | Allows using direct player-to-player item trades |

Permissions with `default: true` apply to all players unless revoked; `default: op` applies to server operators. Some feature handlers perform additional checks outside `plugin.yml`, so consult the command or feature page when restricting access.

[Admin commands](Admin-Commands) · [Player commands](Player-Commands)

---

[← Wiki home](Home) · [All pages](All-Pages)
