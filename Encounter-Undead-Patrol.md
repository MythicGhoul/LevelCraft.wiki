# Undead Patrol — World Encounter

*[World](Home) · [All articles](All-Pages)*

> **Source of truth:** `config.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

Encounter spawns are governed by both this template and global `World-Encounters` settings (cooldowns, roll intervals, player distance, claim checks, active caps).

| Setting | Exact shipped value |
| --- | --- |
| Enabled | Yes |
| Name | Undead Patrol |
| Weight | 30 |
| Worlds | List of 0 items: None |
| Environments | List of 1 items: NORMAL |
| Biomes | List of 0 items: None |
| Min-Y | -64 |
| Max-Y | 320 |
| Surface-Only | Yes |
| Require-Night | No |
| Require-Rain | No |
| Sunlight-Immune | Yes |
| Pack-Radius | 7 |
| Mobs.ZOMBIE.Min | 4 |
| Mobs.ZOMBIE.Max | 7 |
| Mobs.SKELETON.Min | 1 |
| Mobs.SKELETON.Max | 3 |
| Mobs.HUSK.Min | 0 |
| Mobs.HUSK.Max | 1 |
| Leader.Enabled | Yes |
| Leader.Chance | 0.18 |
| Leader.Type | ZOMBIE |
| Leader.Name | Grave Captain |
| Leader.Health-Multiplier | 2.5 |
| Leader.Damage-Multiplier | 1.55 |
| Leader.Armor-Bonus | 4.0 |
| Leader.Ability | UNDEAD_RALLY |
| Leader.Ability-Interval-Seconds | 10 |
| Leader.Glowing | No |
| Boss.Enabled | No |
| Boss.Chance | 0.01 |
| Boss.Boss-Id |  |
| Rewards.Combat-XP | 90 |
| Rewards.Money | 125.0 |
| Rewards.Commands | List of 0 items: None |

## Complete configuration

```yaml
Undead-Patrol:
  Enabled: true
  Name: '&4Undead Patrol'
  Weight: 30
  Worlds: []
  Environments:
  - NORMAL
  Biomes: []
  Min-Y: -64
  Max-Y: 320
  Surface-Only: true
  Require-Night: false
  Require-Rain: false
  Sunlight-Immune: true
  Pack-Radius: 7
  Mobs:
    ZOMBIE:
      Min: 4
      Max: 7
    SKELETON:
      Min: 1
      Max: 3
    HUSK:
      Min: 0
      Max: 1
  Leader:
    Enabled: true
    Chance: 0.18
    Type: ZOMBIE
    Name: '&4&lGrave Captain'
    Health-Multiplier: 2.5
    Damage-Multiplier: 1.55
    Armor-Bonus: 4.0
    Ability: UNDEAD_RALLY
    Ability-Interval-Seconds: 10
    Glowing: false
  Boss:
    Enabled: false
    Chance: 0.01
    Boss-Id: ''
  Rewards:
    Combat-XP: 90
    Money: 125.0
    Commands: []
```

[All encounters](World-Encounters)

---

[← Wiki home](Home) · [All pages](All-Pages)
