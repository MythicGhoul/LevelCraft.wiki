# Infernal Titan — Boss Guide

*[Bosses](Home) · [All articles](All-Pages)*

> **Source of truth:** `BossData.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Boss ID:** `Infernal_Titan`

## Base attributes

| Setting | Value |
| --- | --- |
| Type | ZOMBIE |
| Name | Infernal Titan |
| Level | 750 |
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
| Range | 30 |

## Natural Spawn

| Setting | Configured value |
| --- | --- |
| Enabled | No |
| Chance | 0.0004 |
| Replace-Mob | WITHER_SKELETON |
| Worlds | List of 1 items: world_nether |
| Biomes | List of 3 items: NETHER_WASTES, BASALT_DELTAS, SOUL_SAND_VALLEY |
| Min-Y | 20 |
| Max-Y | 120 |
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
| Chance | 0.14 |
| Cooldown-Seconds | 9 |
| Fire-Ticks | 120 |

### Flame-Wave

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.09 |
| Cooldown-Seconds | 14 |
| Radius | 7 |
| Damage | 20.0 |

### Meteor

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.05 |
| Cooldown-Seconds | 22 |
| Radius | 5 |
| Damage | 28.0 |

### Ground-Slam

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.08 |
| Cooldown-Seconds | 16 |
| Radius | 7 |
| Damage | 22.0 |
| Knockback | 2.0 |

### Berserk

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.04 |
| Cooldown-Seconds | 30 |
| Duration-Ticks | 140 |
| Strength-Amplifier | 1 |
| Speed-Amplifier | 0 |


## Death rewards and external commands

| Reward key | Configured value |
| --- | --- |
| Commands | List of 1 items: crate key give %player% bosskey 1 |

## Full shipped boss definition

```yaml
Infernal_Titan:
  Type: ZOMBIE
  Name: '&c&lInfernal Titan'
  Level: 750
  Weapon: NETHERITE_AXE
  Armor:
    Helmet: NETHERITE_HELMET
    Chestplate: NETHERITE_CHESTPLATE
    Leggings: NETHERITE_LEGGINGS
    Boots: NETHERITE_BOOTS
  Aggro:
    Always-Aggressive: true
    Range: 30
  Natural-Spawn:
    Enabled: false
    Chance: 0.0004
    Replace-Mob: WITHER_SKELETON
    Worlds:
    - world_nether
    Biomes:
    - NETHER_WASTES
    - BASALT_DELTAS
    - SOUL_SAND_VALLEY
    Min-Y: 20
    Max-Y: 120
    Min-Light: 0
    Max-Light: 15
    Require-Night: false
    Player-Radius: 48
    Min-Players-Nearby: 1
  Abilities:
    Fire-Magic:
      Enabled: true
      Chance: 0.14
      Cooldown-Seconds: 9
      Fire-Ticks: 120
    Flame-Wave:
      Enabled: true
      Chance: 0.09
      Cooldown-Seconds: 14
      Radius: 7
      Damage: 20.0
    Meteor:
      Enabled: true
      Chance: 0.05
      Cooldown-Seconds: 22
      Radius: 5
      Damage: 28.0
    Ground-Slam:
      Enabled: true
      Chance: 0.08
      Cooldown-Seconds: 16
      Radius: 7
      Damage: 22.0
      Knockback: 2.0
    Berserk:
      Enabled: true
      Chance: 0.04
      Cooldown-Seconds: 30
      Duration-Ticks: 140
      Strength-Amplifier: 1
      Speed-Amplifier: 0
  Rewards:
    Commands:
    - crate key give %player% bosskey 1
    Items: {}
```

[All bosses](Bosses-Overview) · [Boss spawners](Boss-Spawners)

---

[← Wiki home](Home) · [All pages](All-Pages)
