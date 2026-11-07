# Sky Lord — Boss Guide

*[Bosses](Home) · [All articles](All-Pages)*

> **Source of truth:** `BossData.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Boss ID:** `skyCaptain`

## Base attributes

| Setting | Value |
| --- | --- |
| Type | ZOMBIE |
| Name | Sky Lord |
| Level | 950 |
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
| Range | 34 |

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
| Player-Radius | 32 |
| Min-Players-Nearby | 1 |

## Combat abilities

### Teleport

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.1 |
| Cooldown-Seconds | 10 |
| Radius | 8 |

### Knockback

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.12 |
| Cooldown-Seconds | 9 |
| Strength | 1.75 |

### Lightning-Storm

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.07 |
| Cooldown-Seconds | 18 |
| Radius | 8 |
| Damage | 22.0 |
| Strikes | 5 |

### Meteor

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.04 |
| Cooldown-Seconds | 24 |
| Radius | 5 |
| Damage | 28.0 |

### Arcane-Barrage

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.07 |
| Cooldown-Seconds | 17 |
| Bolts | 6 |
| Damage | 17.0 |
| Spread-Radius | 8.0 |
| Impact-Radius | 2.0 |

### Void-Step

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.07 |
| Cooldown-Seconds | 15 |
| Blindness-Duration | 60 |


## Death rewards and external commands

| Reward key | Configured value |
| --- | --- |
| Commands | List of 1 items: crate key give %player% bosskey 1 |

## Full shipped boss definition

```yaml
skyCaptain:
  Type: ZOMBIE
  Name: '&e&lSky Lord'
  Level: 950
  Weapon: NETHERITE_SWORD
  Armor:
    Helmet: NETHERITE_HELMET
    Chestplate: NETHERITE_CHESTPLATE
    Leggings: NETHERITE_LEGGINGS
    Boots: NETHERITE_BOOTS
  Aggro:
    Always-Aggressive: true
    Range: 34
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
    Player-Radius: 32
    Min-Players-Nearby: 1
  Abilities:
    Teleport:
      Enabled: true
      Chance: 0.1
      Cooldown-Seconds: 10
      Radius: 8
    Knockback:
      Enabled: true
      Chance: 0.12
      Cooldown-Seconds: 9
      Strength: 1.75
    Lightning-Storm:
      Enabled: true
      Chance: 0.07
      Cooldown-Seconds: 18
      Radius: 8
      Damage: 22.0
      Strikes: 5
    Meteor:
      Enabled: true
      Chance: 0.04
      Cooldown-Seconds: 24
      Radius: 5
      Damage: 28.0
    Arcane-Barrage:
      Enabled: true
      Chance: 0.07
      Cooldown-Seconds: 17
      Bolts: 6
      Damage: 17.0
      Spread-Radius: 8.0
      Impact-Radius: 2.0
    Void-Step:
      Enabled: true
      Chance: 0.07
      Cooldown-Seconds: 15
      Blindness-Duration: 60
  Rewards:
    Commands:
    - crate key give %player% bosskey 1
    Items: {}
```

[All bosses](Bosses-Overview) · [Boss spawners](Boss-Spawners)

---

[← Wiki home](Home) · [All pages](All-Pages)
