# plugin.yml — Complete Reference

*[Configuration](Home) · [All articles](All-Pages)*

> **Source of truth:** `plugin.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**File:** `plugin.yml`

Bukkit root commands, aliases, permissions and plugin dependencies.

## Configuration content

| Path | Configured value |
| --- | --- |
| name | LevelCraft |
| author | MythicGhoul |
| version | 6.4.2 |
| main | me.Ghoul.LevelCraft.Main |
| api-version | 26.3 |
| description | A fylly intergrated RPG system for any minecraft server. |
| depend | List of 1 items: Vault |
| softdepend | List of 6 items: PlaceholderAPI, dynmap, FastAsyncWorldEdit, WorldEdit, MythicEnchant, BlueMap |
| commands.lc.descriptioon | Base Command For Plugin |
| commands.lc.aliases | List of 3 items: levelcraft, spells, spellbook |
| commands.lc.default | op |
| commands.stats.description | Open your stats |
| commands.stats.aliases | List of 1 items: profile |
| commands.quests.description | Open your quests |
| commands.quests.aliases | List of 2 items: q, quest |
| commands.clan.description | LevelCraft clan system |
| commands.clan.usage | /clan |
| commands.party.description | LevelCraft party command |
| commands.party.aliases | List of 1 items: p |
| commands.party.usage | /party |
| commands.questwall.description | Manage interactive 4x3 quest sign walls. |
| commands.questwall.aliases | List of 2 items: qw, questboard |
| commands.questwall.usage | /questwall |
| commands.trade.description | Invite a player to trade items without money |
| commands.trade.usage | /trade <player> |
| commands.trade.permission | lc.trade |
| permissions.lc.admin.description | Admin abilities |
| permissions.lc.admin.default | op |
| permissions.lc.questwall.admin.description | Create and manage physical quest walls. |
| permissions.lc.questwall.admin.default | op |
| permissions.lc.admin.quests.description | Admin abilities |
| permissions.lc.admin.quests.default | op |
| permissions.lc.admin.boss.description | Admin abilities |
| permissions.lc.admin.boss.default | op |
| permissions.lc.stats.description | Allows players to open the stats/profile GUI. |
| permissions.lc.stats.default | Yes |
| permissions.lc.top.description | Allows players to view the LevelCraft leaderboard. |
| permissions.lc.top.default | Yes |
| permissions.lc.forge.description | Allows players to open the upgrade forge. |
| permissions.lc.forge.default | Yes |
| permissions.lc.guide.description | Allows players to open the LevelCraft guide. |
| permissions.lc.guide.default | Yes |
| permissions.lc.sockets.description | allows removal of item socket gems. |
| permissions.lc.sockets.default | Yes |
| permissions.lc.prestige.description | Allows players to open the prestige menu. |
| permissions.lc.prestige.default | Yes |
| permissions.lc.quests.description | Allows players to open the prestige menu. |
| permissions.lc.quests.default | Yes |
| permissions.lc.rank.description | Allows players to open the rank path menu. |
| permissions.lc.rank.default | Yes |
| permissions.lc.info.description | Allows players to view rank/profile info. |
| permissions.lc.info.default | Yes |
| permissions.lc.clan.use.default | Yes |
| permissions.lc.clan.create.default | Yes |
| permissions.lc.clan.invite.default | Yes |
| permissions.lc.clan.join.default | Yes |
| permissions.lc.clan.kick.default | Yes |
| permissions.lc.clan.leave.default | Yes |
| permissions.lc.clan.disband.default | Yes |
| permissions.lc.clan.claim.default | Yes |
| permissions.lc.clan.unclaim.default | Yes |
| permissions.lc.clan.info.default | Yes |
| permissions.lc.clan.list.default | Yes |
| permissions.lc.clan.home.default | Yes |
| permissions.lc.clan.sethome.default | Yes |
| permissions.lc.clan.promote.default | Yes |
| permissions.lc.clan.demote.default | Yes |
| permissions.lc.clan.chat.default | Yes |
| permissions.lc.clan.members.default | Yes |
| permissions.lc.clan.map.default | Yes |
| permissions.lc.clan.admin.default | op |
| permissions.lc.clans.admin.bypass.description | Allows admins to build, break, and interact inside clan claims they are not part of. |
| permissions.lc.clans.admin.bypass.default | op |
| permissions.lc.party.use.default | Yes |
| permissions.lc.party.chat.default | Yes |
| permissions.lc.party.admin.default | op |
| permissions.lc.trade.description | Allows using direct player-to-player item trades |
| permissions.lc.trade.default | Yes |

[Configuration index](Configuration-Files)

---

[← Wiki home](Home) · [All pages](All-Pages)
