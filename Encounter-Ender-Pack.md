# Ender Pack — World Encounter

*[World](Home) · [All articles](All-Pages)*

> **Source of truth:** `config.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

Encounter spawns are governed by both this template and global `World-Encounters` settings (cooldowns, roll intervals, player distance, claim checks, active caps).

| Setting | Exact shipped value |
| --- | --- |
| Enabled | Yes |
| Name | Ender Pack |
| Weight | 6 |
| Worlds | List of 0 items: None |
| Environments | List of 1 items: NORMAL |
| Biomes | List of 0 items: None |
| Min-Y | -64 |
| Max-Y | 320 |
| Surface-Only | Yes |
| Require-Night | No |
| Require-Rain | No |
| Sunlight-Immune | Yes |
| Pack-Radius | 10 |
| Mobs.ENDERMAN.Min | 3 |
| Mobs.ENDERMAN.Max | 5 |
| Mobs.ENDERMITE.Min | 1 |
| Mobs.ENDERMITE.Max | 3 |
| Leader.Enabled | Yes |
| Leader.Chance | 0.24 |
| Leader.Type | ENDERMAN |
| Leader.Name | Void Stalker |
| Leader.Health-Multiplier | 3.0 |
| Leader.Damage-Multiplier | 1.75 |
| Leader.Armor-Bonus | 5.0 |
| Leader.Ability | VOID_STEP |
| Leader.Ability-Interval-Seconds | 8 |
| Leader.Glowing | No |
| Boss.Enabled | No |
| Boss.Chance | 0.02 |
| Boss.Boss-Id |  |
| Rewards.Combat-XP | 170 |
| Rewards.Money | 275.0 |
| Rewards.Commands | List of 0 items: None |

## Complete configuration

```yaml
Ender-Pack:
  Enabled: true
  Name: '&5Ender Pack'
  Weight: 6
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
  Pack-Radius: 10
  Mobs:
    ENDERMAN:
      Min: 3
      Max: 5
    ENDERMITE:
      Min: 1
      Max: 3
  Leader:
    Enabled: true
    Chance: 0.24
    Type: ENDERMAN
    Name: '&5&lVoid Stalker'
    Health-Multiplier: 3.0
    Damage-Multiplier: 1.75
    Armor-Bonus: 5.0
    Ability: VOID_STEP
    Ability-Interval-Seconds: 8
    Glowing: false
  Boss:
    Enabled: false
    Chance: 0.02
    Boss-Id: ''
  Rewards:
    Combat-XP: 170
    Money: 275.0
    Commands: []
```

[All encounters](World-Encounters)

---

[← Wiki home](Home) · [All pages](All-Pages)
