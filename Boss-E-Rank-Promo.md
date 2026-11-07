# Warden Of The First Trial — Boss Guide

*[Bosses](Home) · [All articles](All-Pages)*

> **Source of truth:** `BossData.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Boss ID:** `E_Rank_Promo`

## Base attributes

| Setting | Value |
| --- | --- |
| Type | ZOMBIE |
| Name | Warden Of The First Trial |
| Level | 250 |
| Weapon | TRIDENT |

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
| Range | 24 |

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
| Cooldown-Seconds | 11 |
| Radius | 3 |

### Knockback

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.11 |
| Cooldown-Seconds | 10 |
| Strength | 1.25 |

### Void-Step

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.07 |
| Cooldown-Seconds | 15 |
| Blindness-Duration | 50 |


## Death rewards and external commands

| Reward key | Configured value |
| --- | --- |
| Commands | List of 2 items: crate key give %player% bosskey 1, eco give %player% 2500 |

## Full shipped boss definition

```yaml
E_Rank_Promo:
  Type: ZOMBIE
  Name: '&4&lWarden Of The First Trial'
  Level: 250
  Weapon: TRIDENT
  Armor:
    Helmet: NETHERITE_HELMET
    Chestplate: NETHERITE_CHESTPLATE
    Leggings: NETHERITE_LEGGINGS
    Boots: NETHERITE_BOOTS
  Aggro:
    Always-Aggressive: true
    Range: 24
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
      Cooldown-Seconds: 11
      Radius: 3
    Knockback:
      Enabled: true
      Chance: 0.11
      Cooldown-Seconds: 10
      Strength: 1.25
    Void-Step:
      Enabled: true
      Chance: 0.07
      Cooldown-Seconds: 15
      Blindness-Duration: 50
  Rewards:
    Commands:
    - crate key give %player% bosskey 1
    - eco give %player% 2500
    Items: {}
```

[All bosses](Bosses-Overview) · [Boss spawners](Boss-Spawners)

---

[← Wiki home](Home) · [All pages](All-Pages)
