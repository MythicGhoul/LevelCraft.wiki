# E-Rank: Breadbasket Duty — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `e_supply_2`

## Objective

- Complete the Guild order for 192 Wheat.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | E-Rank: Breadbasket Duty |
| Icon | WHEAT |
| Type | HARVEST_CROP |
| Target | WHEAT |
| Amount | 192 |
| Quest-Line | e_rank_supply |
| Line-Order | 2 |
| Permission-Tier | E |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 650 |
| Skill-XP | Enabled: True; FARMING: 780 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-e-rank-supply)

## Full configuration record

```yaml
e_supply_2:
  Display-Name: '&bE-Rank: Breadbasket Duty'
  Description:
  - '&7Complete the Guild order for &e192 Wheat&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: WHEAT
  Type: HARVEST_CROP
  Target: WHEAT
  Amount: 192
  Quest-Line: e_rank_supply
  Line-Order: 2
  Permission-Tier: E
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 650
    Skill-XP:
      Enabled: true
      Rewards:
        FARMING: 780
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
