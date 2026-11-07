# Spider Nest — World Encounter

*[World](Home) · [All articles](All-Pages)*

> **Source of truth:** `config.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

Encounter spawns are governed by both this template and global `World-Encounters` settings (cooldowns, roll intervals, player distance, claim checks, active caps).

| Setting | Exact shipped value |
| --- | --- |
| Enabled | Yes |
| Name | Spider Nest |
| Weight | 20 |
| Worlds | List of 0 items: None |
| Environments | List of 1 items: NORMAL |
| Biomes | List of 0 items: None |
| Min-Y | -64 |
| Max-Y | 320 |
| Surface-Only | Yes |
| Require-Night | No |
| Require-Rain | No |
| Sunlight-Immune | Yes |
| Pack-Radius | 8 |
| Mobs.SPIDER.Min | 5 |
| Mobs.SPIDER.Max | 8 |
| Mobs.CAVE_SPIDER.Min | 1 |
| Mobs.CAVE_SPIDER.Max | 2 |
| Leader.Enabled | Yes |
| Leader.Chance | 0.17 |
| Leader.Type | SPIDER |
| Leader.Name | Broodmother |
| Leader.Health-Multiplier | 2.45 |
| Leader.Damage-Multiplier | 1.5 |
| Leader.Armor-Bonus | 3.0 |
| Leader.Ability | WEB_BURST |
| Leader.Ability-Interval-Seconds | 10 |
| Leader.Glowing | No |
| Boss.Enabled | No |
| Boss.Chance | 0.0 |
| Boss.Boss-Id |  |
| Rewards.Combat-XP | 85 |
| Rewards.Money | 110.0 |
| Rewards.Commands | List of 0 items: None |

## Complete configuration

```yaml
Spider-Nest:
  Enabled: true
  Name: '&5Spider Nest'
  Weight: 20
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
  Pack-Radius: 8
  Mobs:
    SPIDER:
      Min: 5
      Max: 8
    CAVE_SPIDER:
      Min: 1
      Max: 2
  Leader:
    Enabled: true
    Chance: 0.17
    Type: SPIDER
    Name: '&5&lBroodmother'
    Health-Multiplier: 2.45
    Damage-Multiplier: 1.5
    Armor-Bonus: 3.0
    Ability: WEB_BURST
    Ability-Interval-Seconds: 10
    Glowing: false
  Boss:
    Enabled: false
    Chance: 0.0
    Boss-Id: ''
  Rewards:
    Combat-XP: 85
    Money: 110.0
    Commands: []
```

[All encounters](World-Encounters)

---

[← Wiki home](Home) · [All pages](All-Pages)
