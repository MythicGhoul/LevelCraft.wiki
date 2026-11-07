# Drowned Tidecaller — Boss Guide

*[Bosses](Home) · [All articles](All-Pages)*

> **Source of truth:** `BossData.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Boss ID:** `Drowned_Tidecaller`

## Base attributes

| Setting | Value |
| --- | --- |
| Type | DROWNED |
| Name | Drowned Tidecaller |
| Level | 600 |
| Weapon | TRIDENT |

## Armor

| Setting | Configured value |
| --- | --- |
| Helmet | TURTLE_HELMET |
| Chestplate | CHAINMAIL_CHESTPLATE |
| Leggings | CHAINMAIL_LEGGINGS |
| Boots | CHAINMAIL_BOOTS |

## Aggro

| Setting | Configured value |
| --- | --- |
| Always-Aggressive | Yes |
| Range | 32 |

## Natural Spawn

| Setting | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.0015 |
| Replace-Mob | DROWNED |
| Worlds | List of 1 items: world |
| Biomes | List of 7 items: RIVER, OCEAN, DEEP_OCEAN, COLD_OCEAN, DEEP_COLD_OCEAN, LUKEWARM_OCEAN, DEEP_LUKEWARM_OCEAN |
| Min-Y | 20 |
| Max-Y | 75 |
| Min-Light | 0 |
| Max-Light | 15 |
| Require-Night | No |
| Player-Radius | 48 |
| Min-Players-Nearby | 1 |

## Combat abilities

### Lightning-Storm

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.06 |
| Cooldown-Seconds | 20 |
| Radius | 7 |
| Damage | 17.0 |
| Strikes | 3 |

### Frost-Nova

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.05 |
| Cooldown-Seconds | 21 |
| Radius | 5 |
| Slowness-Duration | 70 |
| Slowness-Amplifier | 1 |


## Death rewards and external commands

| Reward key | Configured value |
| --- | --- |
| Commands | List of 2 items: eco give %player% 1800, give %player% prismarine_shard 8 |

## Full shipped boss definition

```yaml
Drowned_Tidecaller:
  Type: DROWNED
  Name: '&3&lDrowned Tidecaller'
  Level: 600
  Weapon: TRIDENT
  Armor:
    Helmet: TURTLE_HELMET
    Chestplate: CHAINMAIL_CHESTPLATE
    Leggings: CHAINMAIL_LEGGINGS
    Boots: CHAINMAIL_BOOTS
  Aggro:
    Always-Aggressive: true
    Range: 32
  Natural-Spawn:
    Enabled: true
    Chance: 0.0015
    Replace-Mob: DROWNED
    Worlds:
    - world
    Biomes:
    - RIVER
    - OCEAN
    - DEEP_OCEAN
    - COLD_OCEAN
    - DEEP_COLD_OCEAN
    - LUKEWARM_OCEAN
    - DEEP_LUKEWARM_OCEAN
    Min-Y: 20
    Max-Y: 75
    Min-Light: 0
    Max-Light: 15
    Require-Night: false
    Player-Radius: 48
    Min-Players-Nearby: 1
  Abilities:
    Lightning-Storm:
      Enabled: true
      Chance: 0.06
      Cooldown-Seconds: 20
      Radius: 7
      Damage: 17.0
      Strikes: 3
    Frost-Nova:
      Enabled: true
      Chance: 0.05
      Cooldown-Seconds: 21
      Radius: 5
      Slowness-Duration: 70
      Slowness-Amplifier: 1
  Rewards:
    Commands:
    - eco give %player% 1800
    - give %player% prismarine_shard 8
    Items: {}
```

[All bosses](Bosses-Overview) · [Boss spawners](Boss-Spawners)

---

[← Wiki home](Home) · [All pages](All-Pages)
