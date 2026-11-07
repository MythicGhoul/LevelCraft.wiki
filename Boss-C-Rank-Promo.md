# Vaelora, Stormbound Judge — Boss Guide

*[Bosses](Home) · [All articles](All-Pages)*

> **Source of truth:** `BossData.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Boss ID:** `C_Rank_Promo`

## Base attributes

| Setting | Value |
| --- | --- |
| Type | DROWNED |
| Name | Vaelora, Stormbound Judge |
| Level | 650 |
| Weapon | TRIDENT |

## Armor

| Setting | Configured value |
| --- | --- |
| Helmet | DIAMOND_HELMET |
| Chestplate | DIAMOND_CHESTPLATE |
| Leggings | DIAMOND_LEGGINGS |
| Boots | DIAMOND_BOOTS |

## Aggro

| Setting | Configured value |
| --- | --- |
| Always-Aggressive | Yes |
| Range | 32 |

## Natural Spawn

| Setting | Configured value |
| --- | --- |
| Enabled | No |
| Chance | 0.001 |
| Replace-Mob | DROWNED |
| Worlds | List of 0 items: None |
| Biomes | List of 0 items: None |
| Min-Y | -64 |
| Max-Y | 320 |
| Min-Light | 0 |
| Max-Light | 15 |
| Require-Night | No |
| Player-Radius | 40 |
| Min-Players-Nearby | 1 |

## Combat abilities

### Teleport

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.08 |
| Cooldown-Seconds | 12 |
| Radius | 7 |

### Lightning-Storm

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.08 |
| Cooldown-Seconds | 17 |
| Radius | 7 |
| Damage | 18.0 |
| Strikes | 4 |

### Arcane-Barrage

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.07 |
| Cooldown-Seconds | 17 |
| Bolts | 5 |
| Damage | 14.0 |
| Spread-Radius | 7.0 |
| Impact-Radius | 1.8 |

### Ice-Shard

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.09 |
| Cooldown-Seconds | 9 |
| Damage | 16.0 |

### Frost-Nova

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.06 |
| Cooldown-Seconds | 18 |
| Radius | 6 |
| Slowness-Duration | 80 |
| Slowness-Amplifier | 1 |


## Death rewards and external commands

| Reward key | Configured value |
| --- | --- |
| Commands | List of 2 items: crate key give %player% bosskey 1, eco give %player% 10000 |

## Full shipped boss definition

```yaml
C_Rank_Promo:
  Type: DROWNED
  Name: '&b&lVaelora, Stormbound Judge'
  Level: 650
  Weapon: TRIDENT
  Armor:
    Helmet: DIAMOND_HELMET
    Chestplate: DIAMOND_CHESTPLATE
    Leggings: DIAMOND_LEGGINGS
    Boots: DIAMOND_BOOTS
  Aggro:
    Always-Aggressive: true
    Range: 32
  Natural-Spawn:
    Enabled: false
    Chance: 0.001
    Replace-Mob: DROWNED
    Worlds: []
    Biomes: []
    Min-Y: -64
    Max-Y: 320
    Min-Light: 0
    Max-Light: 15
    Require-Night: false
    Player-Radius: 40
    Min-Players-Nearby: 1
  Abilities:
    Teleport:
      Enabled: true
      Chance: 0.08
      Cooldown-Seconds: 12
      Radius: 7
    Lightning-Storm:
      Enabled: true
      Chance: 0.08
      Cooldown-Seconds: 17
      Radius: 7
      Damage: 18.0
      Strikes: 4
    Arcane-Barrage:
      Enabled: true
      Chance: 0.07
      Cooldown-Seconds: 17
      Bolts: 5
      Damage: 14.0
      Spread-Radius: 7.0
      Impact-Radius: 1.8
    Ice-Shard:
      Enabled: true
      Chance: 0.09
      Cooldown-Seconds: 9
      Damage: 16.0
    Frost-Nova:
      Enabled: true
      Chance: 0.06
      Cooldown-Seconds: 18
      Radius: 6
      Slowness-Duration: 80
      Slowness-Amplifier: 1
  Rewards:
    Commands:
    - crate key give %player% bosskey 1
    - eco give %player% 10000
    Items: {}
```

[All bosses](Bosses-Overview) · [Boss spawners](Boss-Spawners)

---

[← Wiki home](Home) · [All pages](All-Pages)
