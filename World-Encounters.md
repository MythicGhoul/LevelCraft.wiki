# Roaming World Encounters

*[World](Home) · [All articles](All-Pages)*

> **Source of truth:** `config.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

World Encounters dynamically create packs of mobs around eligible players. They are distinct from natural boss spawns and corruption outbreak systems.

## System settings

| Setting | Default |
| --- | --- |
| Enabled | Yes |
| Check-Interval-Seconds | 25 |
| Spawn-Chance-Per-Player | 0.08 |
| Per-Player-Cooldown-Seconds | 600 |
| Min-Spawn-Distance | 35 |
| Max-Spawn-Distance | 70 |
| Spawn-Attempts | 24 |
| Spawn-Protection-Radius | 200 |
| Disabled-Worlds | List of 0 items: None |
| Avoid-Clan-Claims | Yes |
| Max-Active-Global | 20 |
| Max-Active-Near-Player | 1 |
| Nearby-Encounter-Radius | 128 |
| Max-Encounter-Mobs-Near-Player | 24 |
| Minimum-Encounter-Separation | 80 |
| Shared-Aggro-Radius | 64 |
| Reward-Radius | 80 |
| Max-Lifetime-Seconds | 360 |
| Despawn-Distance | 140 |
| Spawn-Particles | Yes |
| Announce-Spawns | Yes |
| Announce-Completions | Yes |
| Announcement-Radius | 110 |

## All encounter templates

| Template | Weight | Leader enabled | Boss enabled | Rewards |
| --- | --- | --- | --- | --- |
| [Undead Patrol](Encounter-Undead-Patrol) | 30 | Yes | No | Combat-XP: 90, Money: 125.0, Commands: [] |
| [Slime Swarm](Encounter-Slime-Swarm) | 24 | Yes | No | Combat-XP: 75, Money: 90.0, Commands: [] |
| [Spider Nest](Encounter-Spider-Nest) | 20 | Yes | No | Combat-XP: 85, Money: 110.0, Commands: [] |
| [Skeleton Warband](Encounter-Skeleton-Warband) | 18 | Yes | No | Combat-XP: 100, Money: 140.0, Commands: [] |
| [Pillager Scouts](Encounter-Pillager-Scouts) | 15 | Yes | No | Combat-XP: 110, Money: 175.0, Commands: [] |
| [Nether Incursion](Encounter-Nether-Incursion) | 8 | Yes | No | Combat-XP: 150, Money: 240.0, Commands: [] |
| [Ender Pack](Encounter-Ender-Pack) | 6 | Yes | No | Combat-XP: 170, Money: 275.0, Commands: [] |
| [Corrupted Hunting Pack](Encounter-Corrupted-Pack) | 10 | Yes | No | Combat-XP: 210, Money: 350.0, Commands: [] |

[Mob scaling](Combat-and-Mob-Scaling)

---

[← Wiki home](Home) · [All pages](All-Pages)
