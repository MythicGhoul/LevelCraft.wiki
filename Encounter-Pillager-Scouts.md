# Pillager Scouts — World Encounter

*[World](Home) · [All articles](All-Pages)*

> **Source of truth:** `config.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

Encounter spawns are governed by both this template and global `World-Encounters` settings (cooldowns, roll intervals, player distance, claim checks, active caps).

| Setting | Exact shipped value |
| --- | --- |
| Enabled | Yes |
| Name | Pillager Scouts |
| Weight | 15 |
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
| Mobs.PILLAGER.Min | 4 |
| Mobs.PILLAGER.Max | 6 |
| Mobs.VINDICATOR.Min | 0 |
| Mobs.VINDICATOR.Max | 2 |
| Leader.Enabled | Yes |
| Leader.Chance | 0.2 |
| Leader.Type | PILLAGER |
| Leader.Name | Raid Commander |
| Leader.Health-Multiplier | 2.55 |
| Leader.Damage-Multiplier | 1.6 |
| Leader.Armor-Bonus | 5.0 |
| Leader.Ability | COMMANDER_RALLY |
| Leader.Ability-Interval-Seconds | 9 |
| Leader.Glowing | No |
| Boss.Enabled | No |
| Boss.Chance | 0.0 |
| Boss.Boss-Id |  |
| Rewards.Combat-XP | 110 |
| Rewards.Money | 175.0 |
| Rewards.Commands | List of 0 items: None |

## Complete configuration

```yaml
Pillager-Scouts:
  Enabled: true
  Name: '&6Pillager Scouts'
  Weight: 15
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
    PILLAGER:
      Min: 4
      Max: 6
    VINDICATOR:
      Min: 0
      Max: 2
  Leader:
    Enabled: true
    Chance: 0.2
    Type: PILLAGER
    Name: '&6&lRaid Commander'
    Health-Multiplier: 2.55
    Damage-Multiplier: 1.6
    Armor-Bonus: 5.0
    Ability: COMMANDER_RALLY
    Ability-Interval-Seconds: 9
    Glowing: false
  Boss:
    Enabled: false
    Chance: 0.0
    Boss-Id: ''
  Rewards:
    Combat-XP: 110
    Money: 175.0
    Commands: []
```

[All encounters](World-Encounters)

---

[← Wiki home](Home) · [All pages](All-Pages)
