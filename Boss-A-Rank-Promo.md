# Rhazek, The Crimson Calamity — Boss Guide

*[Bosses](Home) · [All articles](All-Pages)*

> **Source of truth:** `BossData.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Boss ID:** `A_Rank_Promo`

## Base attributes

| Setting | Value |
| --- | --- |
| Type | ZOMBIFIED_PIGLIN |
| Name | Rhazek, The Crimson Calamity |
| Level | 1250 |
| Weapon | NETHERITE_AXE |

## Armor

| Setting | Configured value |
| --- | --- |
| Helmet | NETHERITE_HELMET |
| Chestplate | NETHERITE_CHESTPLATE |
| Leggings | NETHERITE_LEGGINGS |
| Boots | NETHERITE_BOOTS |

## Aggro

| Setting | Configured value |
| --- | --- |
| Always-Aggressive | Yes |
| Range | 36 |

## Natural Spawn

| Setting | Configured value |
| --- | --- |
| Enabled | No |
| Chance | 0.001 |
| Replace-Mob | ZOMBIFIED_PIGLIN |
| Worlds | List of 0 items: None |
| Biomes | List of 0 items: None |
| Min-Y | -64 |
| Max-Y | 320 |
| Min-Light | 0 |
| Max-Light | 15 |
| Require-Night | No |
| Player-Radius | 48 |
| Min-Players-Nearby | 1 |

## Combat abilities

### Fire-Magic

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.1 |
| Cooldown-Seconds | 10 |
| Fire-Ticks | 150 |

### Flame-Wave

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.08 |
| Cooldown-Seconds | 16 |
| Radius | 8 |
| Damage | 25.0 |

### Meteor

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.05 |
| Cooldown-Seconds | 23 |
| Radius | 6 |
| Damage | 34.0 |

### Ground-Slam

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.07 |
| Cooldown-Seconds | 18 |
| Radius | 8 |
| Damage | 26.0 |
| Knockback | 2.1 |

### Soul-Explosion

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.045 |
| Cooldown-Seconds | 25 |
| Radius | 7 |
| Damage | 30.0 |

### Berserk

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.035 |
| Cooldown-Seconds | 32 |
| Duration-Ticks | 140 |
| Strength-Amplifier | 1 |
| Speed-Amplifier | 0 |


## Death rewards and external commands

| Reward key | Configured value |
| --- | --- |
| Commands | List of 2 items: crate key give %player% bosskey 1, eco give %player% 35000 |

## Full shipped boss definition

```yaml
A_Rank_Promo:
  Type: ZOMBIFIED_PIGLIN
  Name: '&c&lRhazek, The Crimson Calamity'
  Level: 1250
  Weapon: NETHERITE_AXE
  Armor:
    Helmet: NETHERITE_HELMET
    Chestplate: NETHERITE_CHESTPLATE
    Leggings: NETHERITE_LEGGINGS
    Boots: NETHERITE_BOOTS
  Aggro:
    Always-Aggressive: true
    Range: 36
  Natural-Spawn:
    Enabled: false
    Chance: 0.001
    Replace-Mob: ZOMBIFIED_PIGLIN
    Worlds: []
    Biomes: []
    Min-Y: -64
    Max-Y: 320
    Min-Light: 0
    Max-Light: 15
    Require-Night: false
    Player-Radius: 48
    Min-Players-Nearby: 1
  Abilities:
    Fire-Magic:
      Enabled: true
      Chance: 0.1
      Cooldown-Seconds: 10
      Fire-Ticks: 150
    Flame-Wave:
      Enabled: true
      Chance: 0.08
      Cooldown-Seconds: 16
      Radius: 8
      Damage: 25.0
    Meteor:
      Enabled: true
      Chance: 0.05
      Cooldown-Seconds: 23
      Radius: 6
      Damage: 34.0
    Ground-Slam:
      Enabled: true
      Chance: 0.07
      Cooldown-Seconds: 18
      Radius: 8
      Damage: 26.0
      Knockback: 2.1
    Soul-Explosion:
      Enabled: true
      Chance: 0.045
      Cooldown-Seconds: 25
      Radius: 7
      Damage: 30.0
    Berserk:
      Enabled: true
      Chance: 0.035
      Cooldown-Seconds: 32
      Duration-Ticks: 140
      Strength-Amplifier: 1
      Speed-Amplifier: 0
  Rewards:
    Commands:
    - crate key give %player% bosskey 1
    - eco give %player% 35000
    Items: {}
```

[All bosses](Bosses-Overview) · [Boss spawners](Boss-Spawners)

---

[← Wiki home](Home) · [All pages](All-Pages)
