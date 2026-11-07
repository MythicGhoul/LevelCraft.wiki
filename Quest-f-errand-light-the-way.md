# F-Rank: Light The Way — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `f_errand_light_the_way`

## Objective

- Craft 32 torches for nearby mine routes.
- Even minor Guild work has value.

| Setting | Value |
| --- | --- |
| Display-Name | F-Rank: Light The Way |
| Icon | TORCH |
| Type | CRAFT_ITEM |
| Target | TORCH |
| Amount | 32 |
| Quest-Line | f_rank_errands |
| Line-Order | 14 |
| Permission-Tier | F |
| Repeatable | Yes |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 55 |
| Skill-XP | Enabled: True; CRAFTING: 90 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-f-rank-errands)

## Full configuration record

```yaml
f_errand_light_the_way:
  Display-Name: '&7F-Rank: Light The Way'
  Description:
  - '&7Craft &e32 torches &7for nearby mine routes.'
  - '&8Even minor Guild work has value.'
  Icon: TORCH
  Type: CRAFT_ITEM
  Target: TORCH
  Amount: 32
  Quest-Line: f_rank_errands
  Line-Order: 14
  Permission-Tier: F
  Required-Quests: []
  Repeatable: true
  Rewards:
    Economy:
      Enabled: true
      Amount: 55
    Skill-XP:
      Enabled: true
      Rewards:
        CRAFTING: 90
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
