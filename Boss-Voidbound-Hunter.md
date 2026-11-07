# Voidbound Hunter — Boss Guide

*[Bosses](Home) · [All articles](All-Pages)*

> **Source of truth:** `BossData.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Boss ID:** `Voidbound_Hunter`

## Base attributes

| Setting | Value |
| --- | --- |
| Type | ENDERMAN |
| Name | Voidbound Hunter |
| Level | 900 |
| Weapon | NETHERITE_SWORD |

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
| Range | 36 |

## Natural Spawn

| Setting | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.0012 |
| Replace-Mob | ENDERMAN |
| Worlds | List of 1 items: world_the_end |
| Biomes | List of 4 items: THE_END, END_HIGHLANDS, END_MIDLANDS, SMALL_END_ISLANDS |
| Min-Y | 0 |
| Max-Y | 255 |
| Min-Light | 0 |
| Max-Light | 15 |
| Require-Night | No |
| Player-Radius | 56 |
| Min-Players-Nearby | 1 |

## Combat abilities

### Teleport

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.14 |
| Cooldown-Seconds | 8 |
| Radius | 9 |

### Shadow-Bolt

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.09 |
| Cooldown-Seconds | 11 |
| Damage | 21.0 |

### Gravity-Well

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.04 |
| Cooldown-Seconds | 25 |
| Radius | 6 |
| Damage | 12.0 |
| Pull-Strength | 1.15 |
| Duration-Ticks | 55 |


## Death rewards and external commands

| Reward key | Configured value |
| --- | --- |
| Commands | List of 2 items: eco give %player% 3000, give %player% ender_pearl 8 |

## Full shipped boss definition

```yaml
Voidbound_Hunter:
  Type: ENDERMAN
  Name: '&5&lVoidbound Hunter'
  Level: 900
  Weapon: NETHERITE_SWORD
  Armor:
    Helmet: AIR
    Chestplate: AIR
    Leggings: AIR
    Boots: AIR
  Aggro:
    Always-Aggressive: true
    Range: 36
  Natural-Spawn:
    Enabled: true
    Chance: 0.0012
    Replace-Mob: ENDERMAN
    Worlds:
    - world_the_end
    Biomes:
    - THE_END
    - END_HIGHLANDS
    - END_MIDLANDS
    - SMALL_END_ISLANDS
    Min-Y: 0
    Max-Y: 255
    Min-Light: 0
    Max-Light: 15
    Require-Night: false
    Player-Radius: 56
    Min-Players-Nearby: 1
  Abilities:
    Teleport:
      Enabled: true
      Chance: 0.14
      Cooldown-Seconds: 8
      Radius: 9
    Shadow-Bolt:
      Enabled: true
      Chance: 0.09
      Cooldown-Seconds: 11
      Damage: 21.0
    Gravity-Well:
      Enabled: true
      Chance: 0.04
      Cooldown-Seconds: 25
      Radius: 6
      Damage: 12.0
      Pull-Strength: 1.15
      Duration-Ticks: 55
  Rewards:
    Commands:
    - eco give %player% 3000
    - give %player% ender_pearl 8
    Items: {}
```

[All bosses](Bosses-Overview) · [Boss spawners](Boss-Spawners)

---

[← Wiki home](Home) · [All pages](All-Pages)
