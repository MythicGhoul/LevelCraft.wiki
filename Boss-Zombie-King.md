# Dread Lord — Boss Guide

*[Bosses](Home) · [All articles](All-Pages)*

> **Source of truth:** `BossData.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Boss ID:** `Zombie_King`

## Base attributes

| Setting | Value |
| --- | --- |
| Type | ZOMBIE |
| Name | Dread Lord |
| Level | 400 |
| Weapon | DIAMOND_SWORD |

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
| Range | 28 |

## Natural Spawn

| Setting | Configured value |
| --- | --- |
| Enabled | No |
| Chance | 0.001 |
| Replace-Mob | ZOMBIE |
| Worlds | List of 1 items: world |
| Biomes | List of 3 items: DARK_FOREST, SWAMP, PLAINS |
| Min-Y | 40 |
| Max-Y | 90 |
| Min-Light | 0 |
| Max-Light | 7 |
| Require-Night | Yes |
| Player-Radius | 32 |
| Min-Players-Nearby | 1 |

## Combat abilities

### Teleport

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.1 |
| Cooldown-Seconds | 10 |
| Radius | 6 |

### Knockback

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.12 |
| Cooldown-Seconds | 9 |
| Strength | 1.35 |

### Flame-Wave

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.08 |
| Cooldown-Seconds | 14 |
| Radius | 5 |
| Damage | 14.0 |

### Ground-Slam

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.08 |
| Cooldown-Seconds | 15 |
| Radius | 6 |
| Damage | 16.0 |
| Knockback | 1.5 |

### Summon-Minions

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.05 |
| Cooldown-Seconds | 24 |
| Mob-Type | ZOMBIE |
| Amount | 3 |
| Radius | 5 |
| Duration-Seconds | 25 |


## Death rewards and external commands

| Reward key | Configured value |
| --- | --- |
| Commands | List of 1 items: crate key give %player% bosskey 1 |

## Full shipped boss definition

```yaml
Zombie_King:
  Type: ZOMBIE
  Name: '&5&lDread Lord'
  Level: 400
  Weapon: DIAMOND_SWORD
  Armor:
    Helmet: DIAMOND_HELMET
    Chestplate: DIAMOND_CHESTPLATE
    Leggings: DIAMOND_LEGGINGS
    Boots: DIAMOND_BOOTS
  Aggro:
    Always-Aggressive: true
    Range: 28
  Natural-Spawn:
    Enabled: false
    Chance: 0.001
    Replace-Mob: ZOMBIE
    Worlds:
    - world
    Biomes:
    - DARK_FOREST
    - SWAMP
    - PLAINS
    Min-Y: 40
    Max-Y: 90
    Min-Light: 0
    Max-Light: 7
    Require-Night: true
    Player-Radius: 32
    Min-Players-Nearby: 1
  Abilities:
    Teleport:
      Enabled: true
      Chance: 0.1
      Cooldown-Seconds: 10
      Radius: 6
    Knockback:
      Enabled: true
      Chance: 0.12
      Cooldown-Seconds: 9
      Strength: 1.35
    Flame-Wave:
      Enabled: true
      Chance: 0.08
      Cooldown-Seconds: 14
      Radius: 5
      Damage: 14.0
    Ground-Slam:
      Enabled: true
      Chance: 0.08
      Cooldown-Seconds: 15
      Radius: 6
      Damage: 16.0
      Knockback: 1.5
    Summon-Minions:
      Enabled: true
      Chance: 0.05
      Cooldown-Seconds: 24
      Mob-Type: ZOMBIE
      Amount: 3
      Radius: 5
      Duration-Seconds: 25
  Rewards:
    Commands:
    - crate key give %player% bosskey 1
    Items: {}
```

[All bosses](Bosses-Overview) · [Boss spawners](Boss-Spawners)

---

[← Wiki home](Home) · [All pages](All-Pages)
