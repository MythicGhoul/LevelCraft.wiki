# F-Rank: Excavation Shift — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `f_errand_excavation_shift`

## Objective

- Dig 48 blocks of soil, sand or gravel.
- Help clear land for future Guild projects.

| Setting | Value |
| --- | --- |
| Display-Name | F-Rank: Excavation Shift |
| Icon | IRON_SHOVEL |
| Type | DIG_BLOCK |
| Target | ANY |
| Amount | 48 |
| Quest-Line | f_rank_errands |
| Line-Order | 10 |
| Permission-Tier | F |
| Repeatable | Yes |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 60 |
| Skill-XP | Enabled: True; EXCAVATION: 90 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-f-rank-errands)

## Full configuration record

```yaml
f_errand_excavation_shift:
  Display-Name: '&7F-Rank: Excavation Shift'
  Description:
  - '&7Dig &648 blocks &7of soil, sand or gravel.'
  - '&8Help clear land for future Guild projects.'
  Icon: IRON_SHOVEL
  Type: DIG_BLOCK
  Target: ANY
  Amount: 48
  Quest-Line: f_rank_errands
  Line-Order: 10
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
        EXCAVATION: 90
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
