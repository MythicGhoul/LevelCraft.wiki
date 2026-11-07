# Ashen Warlord — Boss Guide

*[Bosses](Home) · [All articles](All-Pages)*

> **Source of truth:** `BossData.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Boss ID:** `Ashen_Warlord`

## Base attributes

| Setting | Value |
| --- | --- |
| Type | WITHER_SKELETON |
| Name | Ashen Warlord |
| Level | 750 |
| Weapon | NETHERITE_SWORD |

## Armor

| Setting | Configured value |
| --- | --- |
| Helmet | NETHERITE_HELMET |
| Chestplate | DIAMOND_CHESTPLATE |
| Leggings | DIAMOND_LEGGINGS |
| Boots | NETHERITE_BOOTS |

## Aggro

| Setting | Configured value |
| --- | --- |
| Always-Aggressive | Yes |
| Range | 30 |

## Natural Spawn

| Setting | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.003 |
| Replace-Mob | WITHER_SKELETON |
| Worlds | List of 1 items: world_nether |
| Biomes | List of 4 items: NETHER_WASTES, BASALT_DELTAS, SOUL_SAND_VALLEY, CRIMSON_FOREST |
| Min-Y | 20 |
| Max-Y | 125 |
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
| Cooldown-Seconds | 11 |
| Fire-Ticks | 110 |

### Flame-Wave

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.06 |
| Cooldown-Seconds | 19 |
| Radius | 6 |
| Damage | 21.0 |

### Berserk

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.03 |
| Cooldown-Seconds | 34 |
| Duration-Ticks | 100 |
| Strength-Amplifier | 0 |
| Speed-Amplifier | 0 |


## Death rewards and external commands

| Reward key | Configured value |
| --- | --- |
| Commands | List of 2 items: eco give %player% 2400, give %player% blaze_rod 2 |

## Full shipped boss definition

```yaml
Ashen_Warlord:
  Type: WITHER_SKELETON
  Name: '&4&lAshen Warlord'
  Level: 750
  Weapon: NETHERITE_SWORD
  Armor:
    Helmet: NETHERITE_HELMET
    Chestplate: DIAMOND_CHESTPLATE
    Leggings: DIAMOND_LEGGINGS
    Boots: NETHERITE_BOOTS
  Aggro:
    Always-Aggressive: true
    Range: 30
  Natural-Spawn:
    Enabled: true
    Chance: 0.003
    Replace-Mob: WITHER_SKELETON
    Worlds:
    - world_nether
    Biomes:
    - NETHER_WASTES
    - BASALT_DELTAS
    - SOUL_SAND_VALLEY
    - CRIMSON_FOREST
    Min-Y: 20
    Max-Y: 125
    Min-Light: 0
    Max-Light: 15
    Require-Night: false
    Player-Radius: 48
    Min-Players-Nearby: 1
  Abilities:
    Fire-Magic:
      Enabled: true
      Chance: 0.1
      Cooldown-Seconds: 11
      Fire-Ticks: 110
    Flame-Wave:
      Enabled: true
      Chance: 0.06
      Cooldown-Seconds: 19
      Radius: 6
      Damage: 21.0
    Berserk:
      Enabled: true
      Chance: 0.03
      Cooldown-Seconds: 34
      Duration-Ticks: 100
      Strength-Amplifier: 0
      Speed-Amplifier: 0
  Rewards:
    Commands:
    - eco give %player% 2400
    - give %player% blaze_rod 2
    Items: {}
```

[All bosses](Bosses-Overview) · [Boss spawners](Boss-Spawners)

---

[← Wiki home](Home) · [All pages](All-Pages)
