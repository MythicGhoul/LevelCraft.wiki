# F-Rank: Wheat Crates — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `f_errand_wheat_crates`

## Objective

- Harvest 40 wheat for the village stores.
- Small harvests make a dependable living.

| Setting | Value |
| --- | --- |
| Display-Name | F-Rank: Wheat Crates |
| Icon | WHEAT |
| Type | HARVEST_CROP |
| Target | WHEAT |
| Amount | 40 |
| Quest-Line | f_rank_errands |
| Line-Order | 8 |
| Permission-Tier | F |
| Repeatable | Yes |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 60 |
| Skill-XP | Enabled: True; FARMING: 100 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-f-rank-errands)

## Full configuration record

```yaml
f_errand_wheat_crates:
  Display-Name: '&7F-Rank: Wheat Crates'
  Description:
  - '&7Harvest &e40 wheat &7for the village stores.'
  - '&8Small harvests make a dependable living.'
  Icon: WHEAT
  Type: HARVEST_CROP
  Target: WHEAT
  Amount: 40
  Quest-Line: f_rank_errands
  Line-Order: 8
  Permission-Tier: F
  Required-Quests: []
  Repeatable: true
  Rewards:
    Economy:
      Enabled: true
      Amount: 60
    Skill-XP:
      Enabled: true
      Rewards:
        FARMING: 100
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
