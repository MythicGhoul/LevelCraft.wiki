# A-Rank: Guild Beacons — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `a_supply_4`

## Objective

- Complete the Guild order for 4 Beacon.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | A-Rank: Guild Beacons |
| Icon | BEACON |
| Type | CRAFT_ITEM |
| Target | BEACON |
| Amount | 4 |
| Quest-Line | a_rank_supply |
| Line-Order | 4 |
| Permission-Tier | A |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 8650 |
| Skill-XP | Enabled: True; SMITHING: 10800 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-a-rank-supply)

## Full configuration record

```yaml
a_supply_4:
  Display-Name: '&cA-Rank: Guild Beacons'
  Description:
  - '&7Complete the Guild order for &e4 Beacon&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: BEACON
  Type: CRAFT_ITEM
  Target: BEACON
  Amount: 4
  Quest-Line: a_rank_supply
  Line-Order: 4
  Permission-Tier: A
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 8650
    Skill-XP:
      Enabled: true
      Rewards:
        SMITHING: 10800
    Items:
      Enabled: false
      Rewards: []
    Commands:
      Enabled: false
      Rewards: []
```

[Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
