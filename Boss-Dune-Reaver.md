# Dune Reaver — Boss Guide

*[Bosses](Home) · [All articles](All-Pages)*

> **Source of truth:** `BossData.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Boss ID:** `Dune_Reaver`

## Base attributes

| Setting | Value |
| --- | --- |
| Type | HUSK |
| Name | Dune Reaver |
| Level | 400 |
| Weapon | DIAMOND_AXE |

## Armor

| Setting | Configured value |
| --- | --- |
| Helmet | GOLDEN_HELMET |
| Chestplate | IRON_CHESTPLATE |
| Leggings | IRON_LEGGINGS |
| Boots | GOLDEN_BOOTS |

## Aggro

| Setting | Configured value |
| --- | --- |
| Always-Aggressive | Yes |
| Range | 26 |

## Natural Spawn

| Setting | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.002 |
| Replace-Mob | HUSK |
| Worlds | List of 1 items: world |
| Biomes | List of 1 items: DESERT |
| Min-Y | 50 |
| Max-Y | 130 |
| Min-Light | 0 |
| Max-Light | 10 |
| Require-Night | Yes |
| Player-Radius | 40 |
| Min-Players-Nearby | 1 |

## Combat abilities

### Knockback

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.11 |
| Cooldown-Seconds | 10 |
| Strength | 1.45 |

### Flame-Wave

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.055 |
| Cooldown-Seconds | 19 |
| Radius | 5 |
| Damage | 15.0 |


## Death rewards and external commands

| Reward key | Configured value |
| --- | --- |
| Commands | List of 2 items: eco give %player% 1100, give %player% gold_ingot 2 |

## Full shipped boss definition

```yaml
Dune_Reaver:
  Type: HUSK
  Name: '&6&lDune Reaver'
  Level: 400
  Weapon: DIAMOND_AXE
  Armor:
    Helmet: GOLDEN_HELMET
    Chestplate: IRON_CHESTPLATE
    Leggings: IRON_LEGGINGS
    Boots: GOLDEN_BOOTS
  Aggro:
    Always-Aggressive: true
    Range: 26
  Natural-Spawn:
    Enabled: true
    Chance: 0.002
    Replace-Mob: HUSK
    Worlds:
    - world
    Biomes:
    - DESERT
    Min-Y: 50
    Max-Y: 130
    Min-Light: 0
    Max-Light: 10
    Require-Night: true
    Player-Radius: 40
    Min-Players-Nearby: 1
  Abilities:
    Knockback:
      Enabled: true
      Chance: 0.11
      Cooldown-Seconds: 10
      Strength: 1.45
    Flame-Wave:
      Enabled: true
      Chance: 0.055
      Cooldown-Seconds: 19
      Radius: 5
      Damage: 15.0
  Rewards:
    Commands:
    - eco give %player% 1100
    - give %player% gold_ingot 2
    Items: {}
```

[All bosses](Bosses-Overview) · [Boss spawners](Boss-Spawners)

---

[← Wiki home](Home) · [All pages](All-Pages)
