# Frostfang Huntmaster — Boss Guide

*[Bosses](Home) · [All articles](All-Pages)*

> **Source of truth:** `BossData.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Boss ID:** `Frostfang_Huntmaster`

## Base attributes

| Setting | Value |
| --- | --- |
| Type | STRAY |
| Name | Frostfang Huntmaster |
| Level | 450 |
| Weapon | BOW |

## Armor

| Setting | Configured value |
| --- | --- |
| Helmet | CHAINMAIL_HELMET |
| Chestplate | LEATHER_CHESTPLATE |
| Leggings | CHAINMAIL_LEGGINGS |
| Boots | LEATHER_BOOTS |

## Aggro

| Setting | Configured value |
| --- | --- |
| Always-Aggressive | Yes |
| Range | 32 |

## Natural Spawn

| Setting | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.002 |
| Replace-Mob | STRAY |
| Worlds | List of 1 items: world |
| Biomes | List of 4 items: SNOWY_PLAINS, ICE_SPIKES, SNOWY_TAIGA, FROZEN_PEAKS |
| Min-Y | 55 |
| Max-Y | 220 |
| Min-Light | 0 |
| Max-Light | 10 |
| Require-Night | No |
| Player-Radius | 44 |
| Min-Players-Nearby | 1 |

## Combat abilities

### Ice-Shard

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.11 |
| Cooldown-Seconds | 9 |
| Damage | 16.0 |

### Frost-Nova

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.055 |
| Cooldown-Seconds | 20 |
| Radius | 5 |
| Slowness-Duration | 80 |
| Slowness-Amplifier | 1 |


## Death rewards and external commands

| Reward key | Configured value |
| --- | --- |
| Commands | List of 2 items: eco give %player% 1250, give %player% packed_ice 6 |

## Full shipped boss definition

```yaml
Frostfang_Huntmaster:
  Type: STRAY
  Name: '&b&lFrostfang Huntmaster'
  Level: 450
  Weapon: BOW
  Armor:
    Helmet: CHAINMAIL_HELMET
    Chestplate: LEATHER_CHESTPLATE
    Leggings: CHAINMAIL_LEGGINGS
    Boots: LEATHER_BOOTS
  Aggro:
    Always-Aggressive: true
    Range: 32
  Natural-Spawn:
    Enabled: true
    Chance: 0.002
    Replace-Mob: STRAY
    Worlds:
    - world
    Biomes:
    - SNOWY_PLAINS
    - ICE_SPIKES
    - SNOWY_TAIGA
    - FROZEN_PEAKS
    Min-Y: 55
    Max-Y: 220
    Min-Light: 0
    Max-Light: 10
    Require-Night: false
    Player-Radius: 44
    Min-Players-Nearby: 1
  Abilities:
    Ice-Shard:
      Enabled: true
      Chance: 0.11
      Cooldown-Seconds: 9
      Damage: 16.0
    Frost-Nova:
      Enabled: true
      Chance: 0.055
      Cooldown-Seconds: 20
      Radius: 5
      Slowness-Duration: 80
      Slowness-Amplifier: 1
  Rewards:
    Commands:
    - eco give %player% 1250
    - give %player% packed_ice 6
    Items: {}
```

[All bosses](Bosses-Overview) · [Boss spawners](Boss-Spawners)

---

[← Wiki home](Home) · [All pages](All-Pages)
