# Nether Incursion — World Encounter

*[World](Home) · [All articles](All-Pages)*

> **Source of truth:** `config.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

Encounter spawns are governed by both this template and global `World-Encounters` settings (cooldowns, roll intervals, player distance, claim checks, active caps).

| Setting | Exact shipped value |
| --- | --- |
| Enabled | Yes |
| Name | Nether Incursion |
| Weight | 8 |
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
| Mobs.ZOMBIFIED_PIGLIN.Min | 4 |
| Mobs.ZOMBIFIED_PIGLIN.Max | 7 |
| Mobs.MAGMA_CUBE.Min | 1 |
| Mobs.MAGMA_CUBE.Max | 3 |
| Mobs.BLAZE.Min | 0 |
| Mobs.BLAZE.Max | 1 |
| Leader.Enabled | Yes |
| Leader.Chance | 0.22 |
| Leader.Type | ZOMBIFIED_PIGLIN |
| Leader.Name | Hellborn Brute |
| Leader.Health-Multiplier | 2.85 |
| Leader.Damage-Multiplier | 1.7 |
| Leader.Armor-Bonus | 6.0 |
| Leader.Ability | HELLFIRE |
| Leader.Ability-Interval-Seconds | 9 |
| Leader.Glowing | No |
| Boss.Enabled | No |
| Boss.Chance | 0.02 |
| Boss.Boss-Id |  |
| Rewards.Combat-XP | 150 |
| Rewards.Money | 240.0 |
| Rewards.Commands | List of 0 items: None |

## Complete configuration

```yaml
Nether-Incursion:
  Enabled: true
  Name: '&cNether Incursion'
  Weight: 8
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
    ZOMBIFIED_PIGLIN:
      Min: 4
      Max: 7
    MAGMA_CUBE:
      Min: 1
      Max: 3
    BLAZE:
      Min: 0
      Max: 1
  Leader:
    Enabled: true
    Chance: 0.22
    Type: ZOMBIFIED_PIGLIN
    Name: '&c&lHellborn Brute'
    Health-Multiplier: 2.85
    Damage-Multiplier: 1.7
    Armor-Bonus: 6.0
    Ability: HELLFIRE
    Ability-Interval-Seconds: 9
    Glowing: false
  Boss:
    Enabled: false
    Chance: 0.02
    Boss-Id: ''
  Rewards:
    Combat-XP: 150
    Money: 240.0
    Commands: []
```

[All encounters](World-Encounters)

---

[← Wiki home](Home) · [All pages](All-Pages)
