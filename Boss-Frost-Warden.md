# Frost Warden — Boss Guide

*[Bosses](Home) · [All articles](All-Pages)*

> **Source of truth:** `BossData.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Boss ID:** `Frost_Warden`

## Base attributes

| Setting | Value |
| --- | --- |
| Type | ZOMBIE |
| Name | Frost Warden |
| Level | 550 |
| Weapon | DIAMOND_SWORD |

## Armor

| Setting | Configured value |
| --- | --- |
| Helmet | DIAMOND_HELMET |
| Chestplate | IRON_CHESTPLATE |
| Leggings | IRON_LEGGINGS |
| Boots | DIAMOND_BOOTS |

## Aggro

| Setting | Configured value |
| --- | --- |
| Always-Aggressive | Yes |
| Range | 30 |

## Natural Spawn

| Setting | Configured value |
| --- | --- |
| Enabled | No |
| Chance | 0.0007 |
| Replace-Mob | STRAY |
| Worlds | List of 1 items: world |
| Biomes | List of 3 items: SNOWY_PLAINS, ICE_SPIKES, FROZEN_PEAKS |
| Min-Y | 60 |
| Max-Y | 200 |
| Min-Light | 0 |
| Max-Light | 10 |
| Require-Night | No |
| Player-Radius | 40 |
| Min-Players-Nearby | 1 |

## Combat abilities

### Teleport

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.07 |
| Cooldown-Seconds | 12 |
| Radius | 7 |

### Frost-Nova

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.1 |
| Cooldown-Seconds | 13 |
| Radius | 6 |
| Slowness-Duration | 100 |
| Slowness-Amplifier | 1 |

### Ice-Shard

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.13 |
| Cooldown-Seconds | 7 |
| Damage | 14.0 |

### Arcane-Barrage

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.06 |
| Cooldown-Seconds | 18 |
| Bolts | 4 |
| Damage | 12.0 |
| Spread-Radius | 6.0 |
| Impact-Radius | 1.8 |


## Death rewards and external commands

| Reward key | Configured value |
| --- | --- |
| Commands | List of 1 items: crate key give %player% bosskey 1 |

## Full shipped boss definition

```yaml
Frost_Warden:
  Type: ZOMBIE
  Name: '&b&lFrost Warden'
  Level: 550
  Weapon: DIAMOND_SWORD
  Armor:
    Helmet: DIAMOND_HELMET
    Chestplate: IRON_CHESTPLATE
    Leggings: IRON_LEGGINGS
    Boots: DIAMOND_BOOTS
  Aggro:
    Always-Aggressive: true
    Range: 30
  Natural-Spawn:
    Enabled: false
    Chance: 0.0007
    Replace-Mob: STRAY
    Worlds:
    - world
    Biomes:
    - SNOWY_PLAINS
    - ICE_SPIKES
    - FROZEN_PEAKS
    Min-Y: 60
    Max-Y: 200
    Min-Light: 0
    Max-Light: 10
    Require-Night: false
    Player-Radius: 40
    Min-Players-Nearby: 1
  Abilities:
    Teleport:
      Enabled: true
      Chance: 0.07
      Cooldown-Seconds: 12
      Radius: 7
    Frost-Nova:
      Enabled: true
      Chance: 0.1
      Cooldown-Seconds: 13
      Radius: 6
      Slowness-Duration: 100
      Slowness-Amplifier: 1
    Ice-Shard:
      Enabled: true
      Chance: 0.13
      Cooldown-Seconds: 7
      Damage: 14.0
    Arcane-Barrage:
      Enabled: true
      Chance: 0.06
      Cooldown-Seconds: 18
      Bolts: 4
      Damage: 12.0
      Spread-Radius: 6.0
      Impact-Radius: 1.8
  Rewards:
    Commands:
    - crate key give %player% bosskey 1
    Items: {}
```

[All bosses](Bosses-Overview) · [Boss spawners](Boss-Spawners)

---

[← Wiki home](Home) · [All pages](All-Pages)
