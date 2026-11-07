# Slime Swarm — World Encounter

*[World](Home) · [All articles](All-Pages)*

> **Source of truth:** `config.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

Encounter spawns are governed by both this template and global `World-Encounters` settings (cooldowns, roll intervals, player distance, claim checks, active caps).

| Setting | Exact shipped value |
| --- | --- |
| Enabled | Yes |
| Name | Slime Swarm |
| Weight | 24 |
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
| Mobs.SLIME.Min | 6 |
| Mobs.SLIME.Max | 11 |
| Leader.Enabled | Yes |
| Leader.Chance | 0.16 |
| Leader.Type | SLIME |
| Leader.Name | Gelatinous Behemoth |
| Leader.Health-Multiplier | 2.7 |
| Leader.Damage-Multiplier | 1.45 |
| Leader.Armor-Bonus | 2.0 |
| Leader.Ability | SLIME_BURST |
| Leader.Ability-Interval-Seconds | 9 |
| Leader.Glowing | No |
| Boss.Enabled | No |
| Boss.Chance | 0.0 |
| Boss.Boss-Id |  |
| Rewards.Combat-XP | 75 |
| Rewards.Money | 90.0 |
| Rewards.Commands | List of 0 items: None |

## Complete configuration

```yaml
Slime-Swarm:
  Enabled: true
  Name: '&aSlime Swarm'
  Weight: 24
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
    SLIME:
      Min: 6
      Max: 11
  Leader:
    Enabled: true
    Chance: 0.16
    Type: SLIME
    Name: '&2&lGelatinous Behemoth'
    Health-Multiplier: 2.7
    Damage-Multiplier: 1.45
    Armor-Bonus: 2.0
    Ability: SLIME_BURST
    Ability-Interval-Seconds: 9
    Glowing: false
  Boss:
    Enabled: false
    Chance: 0.0
    Boss-Id: ''
  Rewards:
    Combat-XP: 75
    Money: 90.0
    Commands: []
```

[All encounters](World-Encounters)

---

[← Wiki home](Home) · [All pages](All-Pages)
