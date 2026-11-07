# Gorath, The Iron Breaker — Boss Guide

*[Bosses](Home) · [All articles](All-Pages)*

> **Source of truth:** `BossData.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Boss ID:** `D_Rank_Promo`

## Base attributes

| Setting | Value |
| --- | --- |
| Type | HUSK |
| Name | Gorath, The Iron Breaker |
| Level | 425 |
| Weapon | DIAMOND_AXE |

## Armor

| Setting | Configured value |
| --- | --- |
| Helmet | DIAMOND_HELMET |
| Chestplate | NETHERITE_CHESTPLATE |
| Leggings | DIAMOND_LEGGINGS |
| Boots | DIAMOND_BOOTS |

## Aggro

| Setting | Configured value |
| --- | --- |
| Always-Aggressive | Yes |
| Range | 28 |

## Natural Spawn

| Setting | Configured value |
| --- | --- |
| Enabled | No |
| Chance | 0.001 |
| Replace-Mob | HUSK |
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

### Knockback

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.12 |
| Cooldown-Seconds | 9 |
| Strength | 1.5 |

### Ground-Slam

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.09 |
| Cooldown-Seconds | 15 |
| Radius | 6 |
| Damage | 17.0 |
| Knockback | 1.7 |

### Flame-Wave

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.06 |
| Cooldown-Seconds | 17 |
| Radius | 5 |
| Damage | 14.0 |

### Summon-Minions

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.04 |
| Cooldown-Seconds | 26 |
| Mob-Type | HUSK |
| Amount | 2 |
| Radius | 5 |
| Duration-Seconds | 22 |


## Death rewards and external commands

| Reward key | Configured value |
| --- | --- |
| Commands | List of 2 items: crate key give %player% bosskey 1, eco give %player% 5000 |

## Full shipped boss definition

```yaml
D_Rank_Promo:
  Type: HUSK
  Name: '&6&lGorath, The Iron Breaker'
  Level: 425
  Weapon: DIAMOND_AXE
  Armor:
    Helmet: DIAMOND_HELMET
    Chestplate: NETHERITE_CHESTPLATE
    Leggings: DIAMOND_LEGGINGS
    Boots: DIAMOND_BOOTS
  Aggro:
    Always-Aggressive: true
    Range: 28
  Natural-Spawn:
    Enabled: false
    Chance: 0.001
    Replace-Mob: HUSK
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
    Knockback:
      Enabled: true
      Chance: 0.12
      Cooldown-Seconds: 9
      Strength: 1.5
    Ground-Slam:
      Enabled: true
      Chance: 0.09
      Cooldown-Seconds: 15
      Radius: 6
      Damage: 17.0
      Knockback: 1.7
    Flame-Wave:
      Enabled: true
      Chance: 0.06
      Cooldown-Seconds: 17
      Radius: 5
      Damage: 14.0
    Summon-Minions:
      Enabled: true
      Chance: 0.04
      Cooldown-Seconds: 26
      Mob-Type: HUSK
      Amount: 2
      Radius: 5
      Duration-Seconds: 22
  Rewards:
    Commands:
    - crate key give %player% bosskey 1
    - eco give %player% 5000
    Items: {}
```

[All bosses](Bosses-Overview) · [Boss spawners](Boss-Spawners)

---

[← Wiki home](Home) · [All pages](All-Pages)
