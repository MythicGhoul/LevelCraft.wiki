# F-Rank: Carrot Baskets — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `f_errand_carrot_baskets`

## Objective

- Harvest 32 carrots for travelling rations.
- A quick job for a growing farm.

| Setting | Value |
| --- | --- |
| Display-Name | F-Rank: Carrot Baskets |
| Icon | CARROT |
| Type | HARVEST_CROP |
| Target | CARROTS |
| Amount | 32 |
| Quest-Line | f_rank_errands |
| Line-Order | 9 |
| Permission-Tier | F |
| Repeatable | Yes |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 60 |
| Skill-XP | Enabled: True; FARMING: 90 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-f-rank-errands)

## Full configuration record

```yaml
f_errand_carrot_baskets:
  Display-Name: '&7F-Rank: Carrot Baskets'
  Description:
  - '&7Harvest &632 carrots &7for travelling rations.'
  - '&8A quick job for a growing farm.'
  Icon: CARROT
  Type: HARVEST_CROP
  Target: CARROTS
  Amount: 32
  Quest-Line: f_rank_errands
  Line-Order: 9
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
        FARMING: 90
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
