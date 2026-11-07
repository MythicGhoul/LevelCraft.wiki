# Clans, Claims and Territory Protection

*[Social](Home) · [All articles](All-Pages)*

> **Source of truth:** `Clans/ClanManager.java / ClanFlag.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

LevelCraft includes its own clan subsystem (`ClanManager`, `ClanCommand`, `ClanGUI`, `ClanProtectionListener`, `ClanTerritoryListener`). Clan territory protects block operations, fluids, explosions, mob spawns and combat according to configurable claim flags.

## Claim flags

| Flag | UI label | Default | Effect |
| --- | --- | --- | --- |
| BLOCK_BREAK | Block Break | Enabled | Allows clan members to break blocks inside clan claims. |
| BLOCK_PLACE | Block Place | Enabled | Allows clan members to place blocks inside clan claims. |
| INTERACT | Interactions | Enabled | Allows clan members to use doors, buttons, chests, levers, and similar blocks. |
| BUCKETS | Buckets | Enabled | Allows clan members to fill and empty buckets inside clan claims. |
| PISTONS | Pistons | Enabled | Allows pistons to move blocks inside clan claims. |
| REDSTONE | Redstone | Enabled | Allows redstone power changes inside clan claims. |
| WATER_FLOW | Water Flow | Enabled | Allows water to flow inside clan claims. |
| LAVA_FLOW | Lava Flow | Disabled | Allows lava to flow inside clan claims. |
| FIRE_SPREAD | Fire Spread | Disabled | Allows fire to spread, ignite, and burn blocks inside clan claims. |
| EXPLOSIONS | Explosions | Disabled | Allows explosions to damage blocks inside clan claims. |
| HOSTILE_MOB_SPAWNING | Hostile Mob Spawning | Disabled | Allows hostile mobs to naturally spawn inside clan claims. |
| PVP | PvP Combat | Disabled | Allows players to damage other players in clan claims. |
| PVE | PvE Combat | Enabled | Allows players and mobs to damage each other in clan claims. |

## Main operations

- Create and disband clans, send/accept invitations, manage members and hierarchy.
- Claim/unclaim chunks and manage home locations, clan chat, clan power and territory information.
- Configured economy costs and member/claim restrictions apply.
- Clan protection checks also apply to events where special magic or world terrain systems might cause damage.
- Map integrations can overlay clan territories on dynmap and other supported maps.

## Configuration defaults

| Config key | Default |
| --- | --- |
| Enabled | Yes |
| Claims.Mode | ECONOMY_UNLIMITED |
| Claims.Starting-Claims | 1 |
| Claims.Levels-Per-Claim | 25 |
| Economy.Enabled | Yes |
| Economy.Bypass-Permission | lc.clan.eco.bypass |
| Economy.Create.Enabled | Yes |
| Economy.Create.Cost | 5500.0 |
| Economy.Claim.Base-Cost | 1500.0 |
| Economy.Claim.Increase-Per-Existing-Claim | 500.0 |
| Economy.Home.Set-Enabled | Yes |
| Economy.Home.Set-Cost | 500.0 |
| Economy.Home.Teleport-Enabled | Yes |
| Economy.Home.Teleport-Cost | 0.0 |
| Economy.Unclaim.Refund-Enabled | Yes |
| Economy.Unclaim.Refund-Percent | 25.0 |
| Protection.Block-Break | Yes |
| Protection.Block-Place | Yes |
| Protection.Interact | Yes |
| Protection.Buckets | Yes |
| Protection.Explosions | Yes |

**Source:** `src/Clans/*`; permissions start with `lc.clan.`. See [permissions](Permissions-Reference) and [commands](Player-Commands).

---

[← Wiki home](Home) · [All pages](All-Pages)
