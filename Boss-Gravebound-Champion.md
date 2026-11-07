# Gravebound Champion — Boss Guide

*[Bosses](Home) · [All articles](All-Pages)*

> **Source of truth:** `BossData.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Boss ID:** `Gravebound_Champion`

## Base attributes

| Setting | Value |
| --- | --- |
| Type | ZOMBIE |
| Name | Gravebound Champion |
| Level | 280 |
| Weapon | IRON_SWORD |

## Armor

| Setting | Configured value |
| --- | --- |
| Helmet | IRON_HELMET |
| Chestplate | IRON_CHESTPLATE |
| Leggings | CHAINMAIL_LEGGINGS |
| Boots | IRON_BOOTS |

## Aggro

| Setting | Configured value |
| --- | --- |
| Always-Aggressive | Yes |
| Range | 24 |

## Natural Spawn

| Setting | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.0012 |
| Replace-Mob | ZOMBIE |
| Worlds | List of 1 items: world |
| Biomes | List of 4 items: PLAINS, SUNFLOWER_PLAINS, FOREST, DARK_FOREST |
| Min-Y | 50 |
| Max-Y | 110 |
| Min-Light | 0 |
| Max-Light | 7 |
| Require-Night | Yes |
| Player-Radius | 36 |
| Min-Players-Nearby | 1 |

## Combat abilities

### Knockback

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.1 |
| Cooldown-Seconds | 11 |
| Strength | 1.25 |

### Ground-Slam

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.06 |
| Cooldown-Seconds | 18 |
| Radius | 5 |
| Damage | 13.0 |
| Knockback | 1.35 |


## Death rewards and external commands

| Reward key | Configured value |
| --- | --- |
| Commands | List of 2 items: eco give %player% 750, give %player% iron_ingot 3 |

## Full shipped boss definition

```yaml
Gravebound_Champion:
  Type: ZOMBIE
  Name: '&7&lGravebound Champion'
  Level: 280
  Weapon: IRON_SWORD
  Armor:
    Helmet: IRON_HELMET
    Chestplate: IRON_CHESTPLATE
    Leggings: CHAINMAIL_LEGGINGS
    Boots: IRON_BOOTS
  Aggro:
    Always-Aggressive: true
    Range: 24
  Natural-Spawn:
    Enabled: true
    Chance: 0.0012
    Replace-Mob: ZOMBIE
    Worlds:
    - world
    Biomes:
    - PLAINS
    - SUNFLOWER_PLAINS
    - FOREST
    - DARK_FOREST
    Min-Y: 50
    Max-Y: 110
    Min-Light: 0
    Max-Light: 7
    Require-Night: true
    Player-Radius: 36
    Min-Players-Nearby: 1
  Abilities:
    Knockback:
      Enabled: true
      Chance: 0.1
      Cooldown-Seconds: 11
      Strength: 1.25
    Ground-Slam:
      Enabled: true
      Chance: 0.06
      Cooldown-Seconds: 18
      Radius: 5
      Damage: 13.0
      Knockback: 1.35
  Rewards:
    Commands:
    - eco give %player% 750
    - give %player% iron_ingot 3
    Items: {}
```

[All bosses](Bosses-Overview) · [Boss spawners](Boss-Spawners)

---

[← Wiki home](Home) · [All pages](All-Pages)
