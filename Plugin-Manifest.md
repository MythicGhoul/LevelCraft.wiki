# plugin.yml — Actual Plugin Registration

*[Configuration](Home) · [All articles](All-Pages)*

> **Source of truth:** `plugin.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

The plugin manifest determines which root commands, permissions and dependencies Bukkit sees. This is the full text of the exact supplied `plugin.yml`:

```yaml
name: LevelCraft
author: MythicGhoul
version: 6.4.2
main: me.Ghoul.LevelCraft.Main
api-version: 26.3
description: A fylly intergrated RPG system for any minecraft server.
depend: [Vault]
softdepend: [PlaceholderAPI, dynmap, FastAsyncWorldEdit, WorldEdit, MythicEnchant, BlueMap]
commands:
    lc:
        descriptioon: Base Command For Plugin
        aliases: [levelcraft, spells, spellbook]
        default: op
    stats:
        description: Open your stats
        aliases: [profile]
    quests:
        description: Open your quests
        aliases: [q, quest]
    clan:
        description: LevelCraft clan system
        usage: /clan
    party:
        description: LevelCraft party command
        aliases: [p]
        usage: /party
    questwall:
        description: Manage interactive 4x3 quest sign walls.
        aliases: [qw, questboard]
        usage: /questwall
    trade:
        description: Invite a player to trade items without money
        usage: /trade <player>
        permission: lc.trade

permissions:
    lc.admin:
        description: Admin abilities
        default: op
    lc.questwall.admin:
        description: Create and manage physical quest walls.
        default: op
    lc.admin.quests:
        description: Admin abilities
        default: op
    lc.admin.boss:
        description: Admin abilities
        default: op
    lc.stats:
        description: Allows players to open the stats/profile GUI.
        default: true
    lc.top:
        description: Allows players to view the LevelCraft leaderboard.
        default: true
    lc.forge:
        description: Allows players to open the upgrade forge.
        default: true
    lc.guide:
        description: Allows players to open the LevelCraft guide.
        default: true
    lc.sockets:
        description: allows removal of item socket gems.
        default: true
    lc.prestige:
        description: Allows players to open the prestige menu.
        default: true
    lc.quests:
        description: Allows players to open the prestige menu.
        default: true
    lc.rank:
        description: Allows players to open the rank path menu.
        default: true
    lc.info:
        description: Allows players to view rank/profile info.
        default: true
    lc.clan.use:
        default: true
    lc.clan.create:
        default: true
    lc.clan.invite:
        default: true
    lc.clan.join:
        default: true
    lc.clan.kick:
        default: true
    lc.clan.leave:
        default: true
    lc.clan.disband:
        default: true
    lc.clan.claim:
        default: true
    lc.clan.unclaim:
        default: true
    lc.clan.info:
        default: true
    lc.clan.list:
        default: true
    lc.clan.home:
        default: true
    lc.clan.sethome:
        default: true
    lc.clan.promote:
        default: true
    lc.clan.demote:
        default: true
    lc.clan.chat:
        default: true
    lc.clan.members:
        default: true
    lc.clan.map:
        default: true
    lc.clan.admin:
        default: op
    lc.clans.admin.bypass:
        description: Allows admins to build, break, and interact inside clan claims they are not part of.
        default: op
    lc.party.use:
        default: true
    lc.party.chat:
        default: true
    lc.party.admin:
        default: op
    lc.trade:
        description: Allows using direct player-to-player item trades
        default: true
```

[Player commands](Player-Commands) · [Permissions](Permissions-Reference)

---

[← Wiki home](Home) · [All pages](All-Pages)
