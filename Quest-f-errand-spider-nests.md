# F-Rank: Spider Nests — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `f_errand_spider_nests`

## Objective

- Cull 10 spiders before their nests spread.
- Routine work for a new adventurer.

| Setting | Value |
| --- | --- |
| Display-Name | F-Rank: Spider Nests |
| Icon | STRING |
| Type | KILL_MOB |
| Target | SPIDER |
| Amount | 10 |
| Quest-Line | f_rank_errands |
| Line-Order | 3 |
| Permission-Tier | F |
| Repeatable | Yes |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 70 |
| Skill-XP | Enabled: True; COMBAT: 90 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-f-rank-errands)

## Full configuration record

```yaml
f_errand_spider_nests:
  Display-Name: '&7F-Rank: Spider Nests'
  Description:
  - '&7Cull &810 spiders &7before their nests spread.'
  - '&8Routine work for a new adventurer.'
  Icon: STRING
  Type: KILL_MOB
  Target: SPIDER
  Amount: 10
  Quest-Line: f_rank_errands
  Line-Order: 3
  Permission-Tier: F
  Required-Quests: []
  Repeatable: true
  Rewards:
    Economy:
      Enabled: true
      Amount: 70
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 90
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
