# Malachar, The Fallen Monarch — Boss Guide

*[Bosses](Home) · [All articles](All-Pages)*

> **Source of truth:** `BossData.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Boss ID:** `S_Rank_Promo`

## Base attributes

| Setting | Value |
| --- | --- |
| Type | ZOMBIE |
| Name | Malachar, The Fallen Monarch |
| Level | 1750 |
| Weapon | NETHERITE_SWORD |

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
| Range | 42 |

## Natural Spawn

| Setting | Configured value |
| --- | --- |
| Enabled | No |
| Chance | 0.001 |
| Replace-Mob | ZOMBIE |
| Worlds | List of 0 items: None |
| Biomes | List of 0 items: None |
| Min-Y | -64 |
| Max-Y | 320 |
| Min-Light | 0 |
| Max-Light | 15 |
| Require-Night | No |
| Player-Radius | 56 |
| Min-Players-Nearby | 1 |

## Combat abilities

### Teleport

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.07 |
| Cooldown-Seconds | 13 |
| Radius | 9 |

### Void-Step

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.055 |
| Cooldown-Seconds | 18 |
| Blindness-Duration | 80 |

### Shadow-Bolt

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.08 |
| Cooldown-Seconds | 11 |
| Damage | 25.0 |

### Arcane-Barrage

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.055 |
| Cooldown-Seconds | 20 |
| Bolts | 8 |
| Damage | 21.0 |
| Spread-Radius | 10.0 |
| Impact-Radius | 2.3 |

### Gravity-Well

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.045 |
| Cooldown-Seconds | 24 |
| Radius | 8 |
| Damage | 16.0 |
| Pull-Strength | 1.5 |
| Duration-Ticks | 80 |

### Life-Drain

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.04 |
| Cooldown-Seconds | 25 |
| Radius | 7 |
| Damage | 20.0 |
| Heal-Percent | 0.5 |

### Meteor

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.035 |
| Cooldown-Seconds | 28 |
| Radius | 6 |
| Damage | 38.0 |

### Shield-Pulse

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.03 |
| Cooldown-Seconds | 35 |
| Duration-Ticks | 120 |
| Resistance-Amplifier | 0 |

### Summon-Minions

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.035 |
| Cooldown-Seconds | 32 |
| Mob-Type | WITHER_SKELETON |
| Amount | 4 |
| Radius | 8 |
| Duration-Seconds | 28 |

### Soul-Explosion

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.035 |
| Cooldown-Seconds | 28 |
| Radius | 8 |
| Damage | 34.0 |


## Death rewards and external commands

| Reward key | Configured value |
| --- | --- |
| Commands | List of 2 items: crate key give %player% bosskey 1, eco give %player% 50000 |

## Full shipped boss definition

```yaml
S_Rank_Promo:
  Type: ZOMBIE
  Name: '&4&lMalachar, The Fallen Monarch'
  Level: 1750
  Weapon: NETHERITE_SWORD
  Armor:
    Helmet: NETHERITE_HELMET
    Chestplate: NETHERITE_CHESTPLATE
    Leggings: NETHERITE_LEGGINGS
    Boots: NETHERITE_BOOTS
  Aggro:
    Always-Aggressive: true
    Range: 42
  Natural-Spawn:
    Enabled: false
    Chance: 0.001
    Replace-Mob: ZOMBIE
    Worlds: []
    Biomes: []
    Min-Y: -64
    Max-Y: 320
    Min-Light: 0
    Max-Light: 15
    Require-Night: false
    Player-Radius: 56
    Min-Players-Nearby: 1
  Abilities:
    Teleport:
      Enabled: true
      Chance: 0.07
      Cooldown-Seconds: 13
      Radius: 9
    Void-Step:
      Enabled: true
      Chance: 0.055
      Cooldown-Seconds: 18
      Blindness-Duration: 80
    Shadow-Bolt:
      Enabled: true
      Chance: 0.08
      Cooldown-Seconds: 11
      Damage: 25.0
    Arcane-Barrage:
      Enabled: true
      Chance: 0.055
      Cooldown-Seconds: 20
      Bolts: 8
      Damage: 21.0
      Spread-Radius: 10.0
      Impact-Radius: 2.3
    Gravity-Well:
      Enabled: true
      Chance: 0.045
      Cooldown-Seconds: 24
      Radius: 8
      Damage: 16.0
      Pull-Strength: 1.5
      Duration-Ticks: 80
    Life-Drain:
      Enabled: true
      Chance: 0.04
      Cooldown-Seconds: 25
      Radius: 7
      Damage: 20.0
      Heal-Percent: 0.5
    Meteor:
      Enabled: true
      Chance: 0.035
      Cooldown-Seconds: 28
      Radius: 6
      Damage: 38.0
    Shield-Pulse:
      Enabled: true
      Chance: 0.03
      Cooldown-Seconds: 35
      Duration-Ticks: 120
      Resistance-Amplifier: 0
    Summon-Minions:
      Enabled: true
      Chance: 0.035
      Cooldown-Seconds: 32
      Mob-Type: WITHER_SKELETON
      Amount: 4
      Radius: 8
      Duration-Seconds: 28
    Soul-Explosion:
      Enabled: true
      Chance: 0.035
      Cooldown-Seconds: 28
      Radius: 8
      Damage: 34.0
  Rewards:
    Commands:
    - crate key give %player% bosskey 1
    - eco give %player% 50000
    Items: {}
```

[All bosses](Bosses-Overview) · [Boss spawners](Boss-Spawners)

---

[← Wiki home](Home) · [All pages](All-Pages)
