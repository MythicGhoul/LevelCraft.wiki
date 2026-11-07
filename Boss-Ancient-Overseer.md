# Ancient Overseer — Boss Guide

*[Bosses](Home) · [All articles](All-Pages)*

> **Source of truth:** `BossData.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Boss ID:** `Ancient_Overseer`

## Base attributes

| Setting | Value |
| --- | --- |
| Type | ENDERMAN |
| Name | Ancient Overseer |
| Level | 350 |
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
| Range | 36 |

## Natural Spawn

| Setting | Configured value |
| --- | --- |
| Enabled | No |
| Chance | 0.0002 |
| Replace-Mob | ENDERMAN |
| Worlds | List of 1 items: world_the_end |
| Biomes | List of 2 items: THE_END, END_HIGHLANDS |
| Min-Y | 0 |
| Max-Y | 255 |
| Min-Light | 0 |
| Max-Light | 15 |
| Require-Night | No |
| Player-Radius | 64 |
| Min-Players-Nearby | 1 |

## Combat abilities

### Teleport

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.18 |
| Cooldown-Seconds | 7 |
| Radius | 10 |

### Void-Step

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.09 |
| Cooldown-Seconds | 13 |
| Blindness-Duration | 70 |

### Shadow-Bolt

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.12 |
| Cooldown-Seconds | 8 |
| Damage | 18.0 |

### Gravity-Well

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.06 |
| Cooldown-Seconds | 20 |
| Radius | 7 |
| Damage | 12.0 |
| Pull-Strength | 1.25 |
| Duration-Ticks | 60 |

### Arcane-Barrage

| Parameter | Configured value |
| --- | --- |
| Enabled | Yes |
| Chance | 0.06 |
| Cooldown-Seconds | 18 |
| Bolts | 5 |
| Damage | 14.0 |
| Spread-Radius | 7.0 |
| Impact-Radius | 2.0 |


## Death rewards and external commands

| Reward key | Configured value |
| --- | --- |
| Commands | List of 3 items: give %player% diamond 2, give %player% emerald 4, eco give %player% 250 |

## Full shipped boss definition

```yaml
Ancient_Overseer:
  Type: ENDERMAN
  Name: '&5&lAncient Overseer'
  Level: 350
  Weapon: NETHERITE_SWORD
  Armor:
    Helmet: NETHERITE_HELMET
    Chestplate: NETHERITE_CHESTPLATE
    Leggings: NETHERITE_LEGGINGS
    Boots: NETHERITE_BOOTS
  Aggro:
    Always-Aggressive: true
    Range: 36
  Natural-Spawn:
    Enabled: false
    Chance: 0.0002
    Replace-Mob: ENDERMAN
    Worlds:
    - world_the_end
    Biomes:
    - THE_END
    - END_HIGHLANDS
    Min-Y: 0
    Max-Y: 255
    Min-Light: 0
    Max-Light: 15
    Require-Night: false
    Player-Radius: 64
    Min-Players-Nearby: 1
  Abilities:
    Teleport:
      Enabled: true
      Chance: 0.18
      Cooldown-Seconds: 7
      Radius: 10
    Void-Step:
      Enabled: true
      Chance: 0.09
      Cooldown-Seconds: 13
      Blindness-Duration: 70
    Shadow-Bolt:
      Enabled: true
      Chance: 0.12
      Cooldown-Seconds: 8
      Damage: 18.0
    Gravity-Well:
      Enabled: true
      Chance: 0.06
      Cooldown-Seconds: 20
      Radius: 7
      Damage: 12.0
      Pull-Strength: 1.25
      Duration-Ticks: 60
    Arcane-Barrage:
      Enabled: true
      Chance: 0.06
      Cooldown-Seconds: 18
      Bolts: 5
      Damage: 14.0
      Spread-Radius: 7.0
      Impact-Radius: 2.0
  Rewards:
    Commands:
    - give %player% diamond 2
    - give %player% emerald 4
    - eco give %player% 250
    Items: {}
```

[All bosses](Bosses-Overview) · [Boss spawners](Boss-Spawners)

---

[← Wiki home](Home) · [All pages](All-Pages)
