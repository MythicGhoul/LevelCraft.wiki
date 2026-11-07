# Skeleton Warband — World Encounter

*[World](Home) · [All articles](All-Pages)*

> **Source of truth:** `config.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

Encounter spawns are governed by both this template and global `World-Encounters` settings (cooldowns, roll intervals, player distance, claim checks, active caps).

| Setting | Exact shipped value |
| --- | --- |
| Enabled | Yes |
| Name | Skeleton Warband |
| Weight | 18 |
| Worlds | List of 0 items: None |
| Environments | List of 1 items: NORMAL |
| Biomes | List of 0 items: None |
| Min-Y | -64 |
| Max-Y | 320 |
| Surface-Only | Yes |
| Require-Night | No |
| Require-Rain | No |
| Sunlight-Immune | Yes |
| Pack-Radius | 9 |
| Mobs.SKELETON.Min | 5 |
| Mobs.SKELETON.Max | 8 |
| Mobs.STRAY.Min | 0 |
| Mobs.STRAY.Max | 2 |
| Leader.Enabled | Yes |
| Leader.Chance | 0.18 |
| Leader.Type | SKELETON |
| Leader.Name | Bone Marshal |
| Leader.Health-Multiplier | 2.4 |
| Leader.Damage-Multiplier | 1.55 |
| Leader.Armor-Bonus | 4.0 |
| Leader.Ability | BONE_RALLY |
| Leader.Ability-Interval-Seconds | 10 |
| Leader.Glowing | No |
| Boss.Enabled | No |
| Boss.Chance | 0.0 |
| Boss.Boss-Id |  |
| Rewards.Combat-XP | 100 |
| Rewards.Money | 140.0 |
| Rewards.Commands | List of 0 items: None |

## Complete configuration

```yaml
Skeleton-Warband:
  Enabled: true
  Name: '&7Skeleton Warband'
  Weight: 18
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
  Pack-Radius: 9
  Mobs:
    SKELETON:
      Min: 5
      Max: 8
    STRAY:
      Min: 0
      Max: 2
  Leader:
    Enabled: true
    Chance: 0.18
    Type: SKELETON
    Name: '&f&lBone Marshal'
    Health-Multiplier: 2.4
    Damage-Multiplier: 1.55
    Armor-Bonus: 4.0
    Ability: BONE_RALLY
    Ability-Interval-Seconds: 10
    Glowing: false
  Boss:
    Enabled: false
    Chance: 0.0
    Boss-Id: ''
  Rewards:
    Combat-XP: 100
    Money: 140.0
    Commands: []
```

[All encounters](World-Encounters)

---

[← Wiki home](Home) · [All pages](All-Pages)
