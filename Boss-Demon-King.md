# Demon King — Boss Guide

*[Bosses](Home) · [All articles](All-Pages)*

> **Source of truth:** `BossData.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Boss ID:** `Demon_King`

## Base attributes

| Setting | Value |
| --- | --- |
| Type | ZOMBIE |
| Name | Demon King |
| Level | 1600 |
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
| Range | 40 |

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
| Player-Radius | 48 |
| Min-Players-Nearby | 1 |

## Combat abilities

### Teleport

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.08 |
| Cooldown-Seconds | 12 |
| Radius | 8 |

### Fire-Magic

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.1 |
| Cooldown-Seconds | 11 |
| Fire-Ticks | 140 |

### Frost-Nova

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.06 |
| Cooldown-Seconds | 18 |
| Radius | 7 |
| Slowness-Duration | 100 |
| Slowness-Amplifier | 1 |

### Flame-Wave

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.07 |
| Cooldown-Seconds | 17 |
| Radius | 8 |
| Damage | 26.0 |

### Meteor

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.04 |
| Cooldown-Seconds | 25 |
| Radius | 6 |
| Damage | 34.0 |

### Void-Step

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.06 |
| Cooldown-Seconds | 17 |
| Blindness-Duration | 80 |

### Shadow-Bolt

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.09 |
| Cooldown-Seconds | 10 |
| Damage | 24.0 |

### Life-Drain

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.05 |
| Cooldown-Seconds | 22 |
| Radius | 7 |
| Damage | 20.0 |
| Heal-Percent | 0.5 |

### Soul-Explosion

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.04 |
| Cooldown-Seconds | 25 |
| Radius | 7 |
| Damage | 32.0 |

### Shield-Pulse

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.035 |
| Cooldown-Seconds | 32 |
| Duration-Ticks | 120 |
| Resistance-Amplifier | 0 |

### Summon-Minions

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.04 |
| Cooldown-Seconds | 28 |
| Mob-Type | WITHER_SKELETON |
| Amount | 4 |
| Radius | 7 |
| Duration-Seconds | 30 |

### Arcane-Barrage

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.05 |
| Cooldown-Seconds | 21 |
| Bolts | 7 |
| Damage | 20.0 |
| Spread-Radius | 9.0 |
| Impact-Radius | 2.25 |


## Death rewards and external commands

| Reward key | Configured value |
| --- | --- |
| Commands | List of 0 items: None |

## Full shipped boss definition

```yaml
Demon_King:
  Type: ZOMBIE
  Name: '&4&lDemon King'
  Level: 1600
  Weapon: NETHERITE_SWORD
  Armor:
    Helmet: NETHERITE_HELMET
    Chestplate: NETHERITE_CHESTPLATE
    Leggings: NETHERITE_LEGGINGS
    Boots: NETHERITE_BOOTS
  Aggro:
    Always-Aggressive: true
    Range: 40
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
    Player-Radius: 48
    Min-Players-Nearby: 1
  Abilities:
    Teleport:
      Enabled: true
      Chance: 0.08
      Cooldown-Seconds: 12
      Radius: 8
    Fire-Magic:
      Enabled: true
      Chance: 0.1
      Cooldown-Seconds: 11
      Fire-Ticks: 140
    Frost-Nova:
      Enabled: true
      Chance: 0.06
      Cooldown-Seconds: 18
      Radius: 7
      Slowness-Duration: 100
      Slowness-Amplifier: 1
    Flame-Wave:
      Enabled: true
      Chance: 0.07
      Cooldown-Seconds: 17
      Radius: 8
      Damage: 26.0
    Meteor:
      Enabled: true
      Chance: 0.04
      Cooldown-Seconds: 25
      Radius: 6
      Damage: 34.0
    Void-Step:
      Enabled: true
      Chance: 0.06
      Cooldown-Seconds: 17
      Blindness-Duration: 80
    Shadow-Bolt:
      Enabled: true
      Chance: 0.09
      Cooldown-Seconds: 10
      Damage: 24.0
    Life-Drain:
      Enabled: true
      Chance: 0.05
      Cooldown-Seconds: 22
      Radius: 7
      Damage: 20.0
      Heal-Percent: 0.5
    Soul-Explosion:
      Enabled: true
      Chance: 0.04
      Cooldown-Seconds: 25
      Radius: 7
      Damage: 32.0
    Shield-Pulse:
      Enabled: true
      Chance: 0.035
      Cooldown-Seconds: 32
      Duration-Ticks: 120
      Resistance-Amplifier: 0
    Summon-Minions:
      Enabled: true
      Chance: 0.04
      Cooldown-Seconds: 28
      Mob-Type: WITHER_SKELETON
      Amount: 4
      Radius: 7
      Duration-Seconds: 30
    Arcane-Barrage:
      Enabled: true
      Chance: 0.05
      Cooldown-Seconds: 21
      Bolts: 7
      Damage: 20.0
      Spread-Radius: 9.0
      Impact-Radius: 2.25
  Rewards:
    Commands: []
    Items: {}
```

[All bosses](Bosses-Overview) · [Boss spawners](Boss-Spawners)

---

[← Wiki home](Home) · [All pages](All-Pages)
