# Mire Hexer — Boss Guide

*[Bosses](Home) · [All articles](All-Pages)*

> **Source of truth:** `BossData.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Boss ID:** `Mire_Hexer`

## Base attributes

| Setting | Value |
| --- | --- |
| Type | WITCH |
| Name | Mire Hexer |
| Level | 340 |
| Weapon | AIR |

## Armor

| Setting | Configured value |
| --- | --- |
| Helmet | AIR |
| Chestplate | AIR |
| Leggings | AIR |
| Boots | AIR |

## Aggro

| Setting | Configured value |
| --- | --- |
| Always-Aggressive | Yes |
| Range | 28 |

## Natural Spawn

| Setting | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.0015 |
| Replace-Mob | ZOMBIE |
| Worlds | List of 1 items: world |
| Biomes | List of 2 items: SWAMP, MANGROVE_SWAMP |
| Min-Y | 45 |
| Max-Y | 110 |
| Min-Light | 0 |
| Max-Light | 8 |
| Require-Night | Yes |
| Player-Radius | 36 |
| Min-Players-Nearby | 1 |

## Combat abilities

### Shadow-Bolt

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.1 |
| Cooldown-Seconds | 10 |
| Damage | 15.0 |

### Life-Drain

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.045 |
| Cooldown-Seconds | 24 |
| Radius | 5 |
| Damage | 11.0 |
| Heal-Percent | 0.35 |


## Death rewards and external commands

| Reward key | Configured value |
| --- | --- |
| Commands | List of 2 items: eco give %player% 900, give %player% redstone 8 |

## Full shipped boss definition

```yaml
Mire_Hexer:
  Type: WITCH
  Name: '&2&lMire Hexer'
  Level: 340
  Weapon: AIR
  Armor:
    Helmet: AIR
    Chestplate: AIR
    Leggings: AIR
    Boots: AIR
  Aggro:
    Always-Aggressive: true
    Range: 28
  Natural-Spawn:
    Enabled: true
    Chance: 0.0015
    Replace-Mob: ZOMBIE
    Worlds:
    - world
    Biomes:
    - SWAMP
    - MANGROVE_SWAMP
    Min-Y: 45
    Max-Y: 110
    Min-Light: 0
    Max-Light: 8
    Require-Night: true
    Player-Radius: 36
    Min-Players-Nearby: 1
  Abilities:
    Shadow-Bolt:
      Enabled: true
      Chance: 0.1
      Cooldown-Seconds: 10
      Damage: 15.0
    Life-Drain:
      Enabled: true
      Chance: 0.045
      Cooldown-Seconds: 24
      Radius: 5
      Damage: 11.0
      Heal-Percent: 0.35
  Rewards:
    Commands:
    - eco give %player% 900
    - give %player% redstone 8
    Items: {}
```

[All bosses](Bosses-Overview) · [Boss spawners](Boss-Spawners)

---

[← Wiki home](Home) · [All pages](All-Pages)
