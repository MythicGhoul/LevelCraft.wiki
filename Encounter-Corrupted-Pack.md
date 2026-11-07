# Corrupted Hunting Pack — World Encounter

*[World](Home) · [All articles](All-Pages)*

> **Source of truth:** `config.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

Encounter spawns are governed by both this template and global `World-Encounters` settings (cooldowns, roll intervals, player distance, claim checks, active caps).

| Setting | Exact shipped value |
| --- | --- |
| Enabled | Yes |
| Name | Corrupted Hunting Pack |
| Weight | 10 |
| Worlds | List of 0 items: None |
| Environments | List of 1 items: NORMAL |
| Biomes | List of 0 items: None |
| Min-Y | -64 |
| Max-Y | 320 |
| Surface-Only | Yes |
| Require-Night | No |
| Require-Rain | No |
| Minimum-Hive-Stage | CORRUPTED |
| Mark-As-Corrupted | Yes |
| Sunlight-Immune | Yes |
| Pack-Radius | 10 |
| Mobs.ZOMBIE.Min | 3 |
| Mobs.ZOMBIE.Max | 5 |
| Mobs.SKELETON.Min | 2 |
| Mobs.SKELETON.Max | 4 |
| Mobs.HUSK.Min | 1 |
| Mobs.HUSK.Max | 2 |
| Mobs.SPIDER.Min | 1 |
| Mobs.SPIDER.Max | 2 |
| Leader.Enabled | Yes |
| Leader.Chance | 0.28 |
| Leader.Type | HUSK |
| Leader.Name | Hiveborn Aberration |
| Leader.Health-Multiplier | 3.2 |
| Leader.Damage-Multiplier | 1.8 |
| Leader.Armor-Bonus | 7.0 |
| Leader.Ability | HIVE_PULSE |
| Leader.Ability-Interval-Seconds | 8 |
| Leader.Glowing | Yes |
| Boss.Enabled | No |
| Boss.Chance | 0.03 |
| Boss.Boss-Id |  |
| Rewards.Combat-XP | 210 |
| Rewards.Money | 350.0 |
| Rewards.Commands | List of 0 items: None |

## Complete configuration

```yaml
Corrupted-Pack:
  Enabled: true
  Name: '&5Corrupted Hunting Pack'
  Weight: 10
  Worlds: []
  Environments:
  - NORMAL
  Biomes: []
  Min-Y: -64
  Max-Y: 320
  Surface-Only: true
  Require-Night: false
  Require-Rain: false
  Minimum-Hive-Stage: CORRUPTED
  Mark-As-Corrupted: true
  Sunlight-Immune: true
  Pack-Radius: 10
  Mobs:
    ZOMBIE:
      Min: 3
      Max: 5
    SKELETON:
      Min: 2
      Max: 4
    HUSK:
      Min: 1
      Max: 2
    SPIDER:
      Min: 1
      Max: 2
  Leader:
    Enabled: true
    Chance: 0.28
    Type: HUSK
    Name: '&5&lHiveborn Aberration'
    Health-Multiplier: 3.2
    Damage-Multiplier: 1.8
    Armor-Bonus: 7.0
    Ability: HIVE_PULSE
    Ability-Interval-Seconds: 8
    Glowing: true
  Boss:
    Enabled: false
    Chance: 0.03
    Boss-Id: ''
  Rewards:
    Combat-XP: 210
    Money: 350.0
    Commands: []
```

[All encounters](World-Encounters)

---

[← Wiki home](Home) · [All pages](All-Pages)
