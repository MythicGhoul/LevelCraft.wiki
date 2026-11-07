# Deepstone Tyrant — Boss Guide

*[Bosses](Home) · [All articles](All-Pages)*

> **Source of truth:** `BossData.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Boss ID:** `Deepstone_Tyrant`

## Base attributes

| Setting | Value |
| --- | --- |
| Type | ZOMBIE |
| Name | Deepstone Tyrant |
| Level | 550 |
| Weapon | DIAMOND_PICKAXE |

## Armor

| Setting | Configured value |
| --- | --- |
| Helmet | DIAMOND_HELMET |
| Chestplate | IRON_CHESTPLATE |
| Leggings | DIAMOND_LEGGINGS |
| Boots | IRON_BOOTS |

## Aggro

| Setting | Configured value |
| --- | --- |
| Always-Aggressive | Yes |
| Range | 26 |

## Natural Spawn

| Setting | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.001 |
| Replace-Mob | ZOMBIE |
| Worlds | List of 1 items: world |
| Biomes | List of 3 items: DRIPSTONE_CAVES, LUSH_CAVES, DEEP_DARK |
| Min-Y | -64 |
| Max-Y | 25 |
| Min-Light | 0 |
| Max-Light | 5 |
| Require-Night | No |
| Player-Radius | 40 |
| Min-Players-Nearby | 1 |

## Combat abilities

### Ground-Slam

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.075 |
| Cooldown-Seconds | 17 |
| Radius | 6 |
| Damage | 19.0 |
| Knockback | 1.6 |

### Shield-Pulse

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.035 |
| Cooldown-Seconds | 32 |
| Duration-Ticks | 100 |
| Resistance-Amplifier | 0 |


## Death rewards and external commands

| Reward key | Configured value |
| --- | --- |
| Commands | List of 2 items: eco give %player% 1600, give %player% diamond 1 |

## Full shipped boss definition

```yaml
Deepstone_Tyrant:
  Type: ZOMBIE
  Name: '&8&lDeepstone Tyrant'
  Level: 550
  Weapon: DIAMOND_PICKAXE
  Armor:
    Helmet: DIAMOND_HELMET
    Chestplate: IRON_CHESTPLATE
    Leggings: DIAMOND_LEGGINGS
    Boots: IRON_BOOTS
  Aggro:
    Always-Aggressive: true
    Range: 26
  Natural-Spawn:
    Enabled: true
    Chance: 0.001
    Replace-Mob: ZOMBIE
    Worlds:
    - world
    Biomes:
    - DRIPSTONE_CAVES
    - LUSH_CAVES
    - DEEP_DARK
    Min-Y: -64
    Max-Y: 25
    Min-Light: 0
    Max-Light: 5
    Require-Night: false
    Player-Radius: 40
    Min-Players-Nearby: 1
  Abilities:
    Ground-Slam:
      Enabled: true
      Chance: 0.075
      Cooldown-Seconds: 17
      Radius: 6
      Damage: 19.0
      Knockback: 1.6
    Shield-Pulse:
      Enabled: true
      Chance: 0.035
      Cooldown-Seconds: 32
      Duration-Ticks: 100
      Resistance-Amplifier: 0
  Rewards:
    Commands:
    - eco give %player% 1600
    - give %player% diamond 1
    Items: {}
```

[All bosses](Bosses-Overview) · [Boss spawners](Boss-Spawners)

---

[← Wiki home](Home) · [All pages](All-Pages)
