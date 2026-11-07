# F-Rank: Stone Quota — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `f_errand_stone_quota`

## Objective

- Mine 64 stone for road repairs.
- Basic labour still keeps the realm moving.

| Setting | Value |
| --- | --- |
| Display-Name | F-Rank: Stone Quota |
| Icon | STONE |
| Type | MINE_BLOCK |
| Target | STONE |
| Amount | 64 |
| Quest-Line | f_rank_errands |
| Line-Order | 6 |
| Permission-Tier | F |
| Repeatable | Yes |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 65 |
| Skill-XP | Enabled: True; MINING: 100 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-f-rank-errands)

## Full configuration record

```yaml
f_errand_stone_quota:
  Display-Name: '&7F-Rank: Stone Quota'
  Description:
  - '&7Mine &f64 stone &7for road repairs.'
  - '&8Basic labour still keeps the realm moving.'
  Icon: STONE
  Type: MINE_BLOCK
  Target: STONE
  Amount: 64
  Quest-Line: f_rank_errands
  Line-Order: 6
  Permission-Tier: F
  Required-Quests: []
  Repeatable: true
  Rewards:
    Economy:
      Enabled: true
      Amount: 65
    Skill-XP:
      Enabled: true
      Rewards:
        MINING: 100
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
