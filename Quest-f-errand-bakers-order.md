# F-Rank: Baker's Order — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `f_errand_bakers_order`

## Objective

- Craft 8 loaves of bread for the Guild hall.
- Simple supplies earn a simple wage.

| Setting | Value |
| --- | --- |
| Display-Name | F-Rank: Baker's Order |
| Icon | BREAD |
| Type | CRAFT_ITEM |
| Target | BREAD |
| Amount | 8 |
| Quest-Line | f_rank_errands |
| Line-Order | 13 |
| Permission-Tier | F |
| Repeatable | Yes |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 50 |
| Skill-XP | Enabled: True; CRAFTING: 80 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-f-rank-errands)

## Full configuration record

```yaml
f_errand_bakers_order:
  Display-Name: '&7F-Rank: Baker''s Order'
  Description:
  - '&7Craft &e8 loaves of bread &7for the Guild hall.'
  - '&8Simple supplies earn a simple wage.'
  Icon: BREAD
  Type: CRAFT_ITEM
  Target: BREAD
  Amount: 8
  Quest-Line: f_rank_errands
  Line-Order: 13
  Permission-Tier: F
  Required-Quests: []
  Repeatable: true
  Rewards:
    Economy:
      Enabled: true
      Amount: 50
    Skill-XP:
      Enabled: true
      Rewards:
        CRAFTING: 80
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
