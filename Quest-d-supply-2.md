# D-Rank: Potato Stores — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `d_supply_2`

## Objective

- Complete the Guild order for 256 Potatoes.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | D-Rank: Potato Stores |
| Icon | POTATO |
| Type | HARVEST_CROP |
| Target | POTATOES |
| Amount | 256 |
| Quest-Line | d_rank_supply |
| Line-Order | 2 |
| Permission-Tier | D |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 1150 |
| Skill-XP | Enabled: True; FARMING: 1430 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-d-rank-supply)

## Full configuration record

```yaml
d_supply_2:
  Display-Name: '&fD-Rank: Potato Stores'
  Description:
  - '&7Complete the Guild order for &e256 Potatoes&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: POTATO
  Type: HARVEST_CROP
  Target: POTATOES
  Amount: 256
  Quest-Line: d_rank_supply
  Line-Order: 2
  Permission-Tier: D
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 1150
    Skill-XP:
      Enabled: true
      Rewards:
        FARMING: 1430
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
