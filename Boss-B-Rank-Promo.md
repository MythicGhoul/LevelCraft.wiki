# Nharos, Keeper Of The Abyss — Boss Guide

*[Bosses](Home) · [All articles](All-Pages)*

> **Source of truth:** `BossData.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Boss ID:** `B_Rank_Promo`

## Base attributes

| Setting | Value |
| --- | --- |
| Type | WITHER_SKELETON |
| Name | Nharos, Keeper Of The Abyss |
| Level | 900 |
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
| Replace-Mob | WITHER_SKELETON |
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

### Void-Step

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.08 |
| Cooldown-Seconds | 14 |
| Blindness-Duration | 70 |

### Shadow-Bolt

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.11 |
| Cooldown-Seconds | 9 |
| Damage | 21.0 |

### Gravity-Well

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.06 |
| Cooldown-Seconds | 20 |
| Radius | 7 |
| Damage | 14.0 |
| Pull-Strength | 1.4 |
| Duration-Ticks | 70 |

### Life-Drain

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.05 |
| Cooldown-Seconds | 22 |
| Radius | 6 |
| Damage | 16.0 |
| Heal-Percent | 0.45 |

### Summon-Minions

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.04 |
| Cooldown-Seconds | 28 |
| Mob-Type | WITHER_SKELETON |
| Amount | 3 |
| Radius | 6 |
| Duration-Seconds | 25 |


## Death rewards and external commands

| Reward key | Configured value |
| --- | --- |
| Commands | List of 2 items: crate key give %player% bosskey 1, eco give %player% 20000 |

## Full shipped boss definition

```yaml
B_Rank_Promo:
  Type: WITHER_SKELETON
  Name: '&5&lNharos, Keeper Of The Abyss'
  Level: 900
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
    Replace-Mob: WITHER_SKELETON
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
    Void-Step:
      Enabled: true
      Chance: 0.08
      Cooldown-Seconds: 14
      Blindness-Duration: 70
    Shadow-Bolt:
      Enabled: true
      Chance: 0.11
      Cooldown-Seconds: 9
      Damage: 21.0
    Gravity-Well:
      Enabled: true
      Chance: 0.06
      Cooldown-Seconds: 20
      Radius: 7
      Damage: 14.0
      Pull-Strength: 1.4
      Duration-Ticks: 70
    Life-Drain:
      Enabled: true
      Chance: 0.05
      Cooldown-Seconds: 22
      Radius: 6
      Damage: 16.0
      Heal-Percent: 0.45
    Summon-Minions:
      Enabled: true
      Chance: 0.04
      Cooldown-Seconds: 28
      Mob-Type: WITHER_SKELETON
      Amount: 3
      Radius: 6
      Duration-Seconds: 25
  Rewards:
    Commands:
    - crate key give %player% bosskey 1
    - eco give %player% 20000
    Items: {}
```

[All bosses](Bosses-Overview) · [Boss spawners](Boss-Spawners)

---

[← Wiki home](Home) · [All pages](All-Pages)
